This text compares Raft and Valkey replication with the goal identifying minimal
changes needed to turn Valkey replication into Raft.

This page focuses on a single replication stream. The Raft-based replication can
later be used as a building block to implement unsharded or sharded clusters.

## How does Raft work and how does it ensure durability?

Raft is a replicated log + leader election.

A leader appends entries to a replicated log. The followers acknowledge these
entries back to the leader. Entries acknowledged by a majority of followers are
considered *committed*.

Raft ensures that all committed entries are available after a leader failure.
Only a follower that has all the committed entries can win the votes from a
majority and become the new leader. To see why, consider this simplified
overview of the algorithm.

This is how the entries are added to the replicated log:

1. The leader appends an entry to the log and replicates it to the followers.
2. The followers adds the entry to their local copies of the log and sends an ACK back to the leader.
3. When the leader has received ACK from a majority of the followers, it
   *commits* the entry to it's local state machine and notifies the followers that this entry is committed.
4. The followers apply the entry to their local state and remember the last entry that has been committed.

If the leader fails, this is how leader election makes sure that only a follower
(candidate) that has all committed entries can become the new leader:

1. A follower detects that its leader is down, after not receiving any messages from it for some time.
2. After some random delay, it proposes itself as a new candidate and sends out a
   request for votes. In the request, it includes the index of the last log
   entry it has. (The index is the position of each entry in the log.)
3. When another follower receives this vote request, it refuses to vote if its
   own log is more up-to-date than that of the candidate. The index of its last
   log entry compared to that of the candidate.

This ensures that only one among the most up-to-date half of the followers can
get votes from a majority and win an election, which in turn means that the
elected leader has all the *committed* entries. See the Raft paper for the
complete steps and proofs of these properties: https://raft.github.io/raft.pdf

## What do we already have?

| Raft                             | Valkey replication            |
|----------------------------------|-------------------------------|
| Leader                           | Primary                       |
| Follower                         | Replica                       |
| Log entry                        | Replicated command            |
| Term                             | Replication ID                |
| Last applied log entry index     | Replication offset            |
| Follower ACK an entry            | Replica sending REPLCONF ACK  |
| Log compaction                   | RDB snapshotting, AOF rewrite |

### TCP gives us ordered messages

In the Raft pager, the leader sends log entries to the followers using an
`AppendEntries` RPC call. This request contains multiple fields:

* current term (similar to epoch in Valkey cluster)
* leader ID
* prevLogIndex (ensures packet ordering if unordered protocols like UDP are used)
* prevLogTerm
* leader's commitIndex
* a list of log entries to append

The leader includes these variables every time, becaUse Raft does not rely on
ordered packet transmission.

Valkey replication OTOH relies on a ordered packet stream using TCP (or similar
protocols including Unix socket, RDMA, etc.) so instead of including this information in every replicated command,
the primary and the replica can send a control commands like REPLCONF whenever
any of these variables change. It's equivalent.

### Can we use replication offset instead of log entry index?

In Raft, the pair (term, log entry index) identifies an exact version of the
dataset. In Valkey, the pair (replication ID, offset) is used for the same
purpose. Replicas learn the replication ID and offset in the PSYNC. The
replication ID doesn't change during the lifetime of the connection.

Replication ID is a random string and a primary can understand the previous primary's replication ID to allow replicas to continue replicating after a failover. It's explained in man page **valkey-replication**(7) = https://github.com/valkey-io/valkey-doc/blob/main/topics/replication.md

The replication offset is calculated by the primary and the replica
independently by counting bytes.

The primary learns which commands have been ACK'ed by a replica using the
replica's REPLCONF ACK message. This already works today and it's used for trimming the replication buffer and for the
WAIT command.

The replica doesn't need to send the ACK after every command, but to ensure a
command is ACK'ed as soon as possible, the replica can send it after reading one
or more commands from the replication stream, before going back to the event
loop.

Similarly, Raft's commitIndex would be represented as a replication offset rather
than an index. The primary can inform the replicas which commands have been
committed (acked by a majority of the replicas) by adding a command to the
replication stream such as:

    REPLCONF COMMIT replication-offset

Is this enough? Edit this page to comment.

If there are multiple failovers in a short time, such as in in the example in Figure 8 (page 8) in the Raft paper, the two replication IDs may not be enough to avoid a full sync.

Do we need to compare terms? In Raft, a follower ignores an entry if its term < currentTerm. In Valkey replication, a replica only connects to the primary that it knows is the primary.

> :thinking: The reasoning feels a bit weak. Read section "5.4.2 Committing entries from previous terms" in the paper.
> / Viktor

## Log compaction = RDB dump and AOF rewrite

Raft's log-compaction is essentially snapshotting. For us, this correspond to RDB dump and AOF rewrite.

The snapshot only contains the committed data. The entries that have been committed (acked by a majority of followers) are applied to the data set and then they can be removed from the log (as in replication backlog trimming). What's not
committed stays in the log so that it can be overwritten after a leader election.

A new leader is guaranteed to have all the committed entries from the previous term.  If the new leader doesn't have all the latest uncommitted entries from the previous leader, the followers discard these when synchronize with the new leader.

### Write-ahead log (WAL)

Using a WAL means that writes are written to a log, then replicated and only later, when acked by a majority of the followers, applied to the data set. As noted in the previous section, Raft requires a write-ahead log, the way the paper is written.

The WAL also gives us read-committed isolation. Clients reading from the data set only see the committed (replicated) writes.

How can we represent the WAL? Can we use the replication backlog as the WAL? This looks quite strait-forward, but there is one problem: Scripts and transactions need to see their own uncommitted writes.

Reading uncommitted writes turns out to be a non-trivial problem. There are some options:

1. Implement complex logic for each datatype and command to read from the data set and the replication backlog combined.
2. Use MVCC.
3. Apply the writes to the data set immediately and undo them afterwards, and apply them again when they are committed (acked by the quorum of replicas).
4. Don't let transactions and scripts only see their own writes.
5. Ignore Raft's requirements and apply the writes to the data set immediately.

Options 1 and 2 seem very difficult to implement and may also make the database slow.

Options 3 might be simpler, but it's not trivial. We need to implement undo logic for each write command. For module-implemented commands, we may need to fallback to option 5.

Option 4 is very surprising and is probably a breaking change to existing scripts and transactions.

Option 5 looks illegal! Aren't we stepping away from Raft then? Yes, we are, and if a new primary doesn't have all the writes the replicas have received from the old primary, then they will need to do a full sync, which will discarded those lost writes. This is what the plain old Valkey replication does.

With 5, we can still provide durable writes by blocking write commands until they've been acked by the quorum, and/or let the WAIT command block until the writes are acked by the quorum, so we can provide durability guarantees.

Another problem of 5 is that we expose dirty reads to clients, [read-uncommitted](https://en.wikipedia.org/wiki/Isolation_(database_systems)#Read_uncommitted). We may be able to prevent this with exclusive read locks, preventing reads of any keys that have uncommitted writes, but it may make the database very slow, so it's may not a good idea. Speed may be preferred over isolation.

Side note: The above problem doesn't apply to readonly replicas. We could provide read-committed on replicas if we use a WAL for the incoming replication stream and only apply them once the they're committed.)

## Failure detection and leader election (failover)

* When a replica hasn't received anything from the primary in some time, it detects that the primary is down.
* If there are no commands to replicate, the primary sends keep-alive messages, such as PING, on the replication stream.
* Leader election can be done simply by a replica connecting to the other replicas and requesting votes using RESP commands.

We should probably add the Pre-Vote mechanism to improve some splitbrain scenario, described in the follow-up paper *Consensus: Bridging Theory and Practice*, https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf

## Membership and configuration changes

Adding and removing replicas need to be tracked in the replication stream. Raft
uses a two-phase *joint consensus* model. During a configuration change, entries
are replicated using both the old and the new configuration. It means that when a replica is added or removed, the change needs to be acked by both the new and the old quorum.

Leadership transfer (manual failover) is described in the follow-up paper
*Consensus: Bridging Theory and Practice* linked above.
