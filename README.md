# MapleJuice: Distributed Batch Processing System

Final Project for CS 425 @ UIUC

Collaboration with Robert Zhang

A detailed report can be found [here](https://github.com/xinshuoLei/MapleJuice-Distributed-Batch-Processing/blob/main/CS425%20MP4%20Report.pdf).

## Overview

MapleJuice is a fault-tolerant distributed batch processing system that can run MapReduce jobs across a cluster of machines, even when nodes fail. It includes:

- **Membership Service** — Gossip-based failure detection
- **Leader Election** — Quorum-based coordinator selection
- **SDFS (Simple Distributed File System)** — Replicated file storage
- **MapleJuice** — MapReduce implementation (Maple = Map, Juice = Reduce)
- **SQL Layer** — Filter and join queries on top of MapleJuice

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    SQL Layer (SELECT queries)               │
├─────────────────────────────────────────────────────────────┤
│                 MapleJuice (MapReduce)                      │
│           MRJobManager (leader) ↔ MRNodeManager (workers)   │
├─────────────────────────────────────────────────────────────┤
│                         SDFS                                │
│   FileMetadataService (leader) ↔ FileService (all nodes)    │
├─────────────────────────────────────────────────────────────┤
│                    Leader Election                          │
│              (quorum-based, lowest ID wins)                 │
├─────────────────────────────────────────────────────────────┤
│                  Membership Service                         │
│            (gossip heartbeats, failure detection)           │
└─────────────────────────────────────────────────────────────┘
```

Each layer depends on the one below it. The membership service forms the foundation, providing failure detection that all other components rely on.

### How It Works

1. **Nodes join a cluster** — One machine runs as the "introducer." Other machines contact it to join. Once joined, every node gossips heartbeats to detect failures.

2. **A leader is elected** — The cluster picks one node as the leader through a quorum vote. The leader tracks file metadata and coordinates MapReduce jobs.

3. **Every node runs the same code** — Each node is both a potential worker and a potential leader. If the leader dies, a new one is elected.

### Fault Tolerance

- **Node fails mid-job?** The gossip protocol detects it within ~2 seconds. The leader reassigns that node's tasks to surviving workers.
- **Leader fails?** A new leader is elected. It rebuilds metadata by polling all nodes.
- **Files are replicated** (configurable, default 3 copies) so data survives node failures.

## Component Details

### Membership Service (Gossip Protocol)

The membership service uses a **gossip protocol** to detect node failures without a single point of failure.

**How it works:**
1. Each node maintains a membership list containing all known nodes, their status, and a sequence number
2. Every 300ms, each node increments its own sequence number and sends its membership list to 3 randomly selected neighbors
3. When a node receives a membership list, it merges it with its own — higher sequence numbers win
4. If a node's sequence number hasn't increased within 1800ms, it's marked as failed
5. Failed/left entries are cleaned up after 5000ms

**Two protocol modes:**
- **G (Gossip)**: Node is marked failed immediately after timeout
- **GS (Gossip + Suspicion)**: Node is first marked "suspected" before being marked failed, reducing false positives

**Joining the cluster:**
- New nodes contact the introducer with a `JOIN` request
- The introducer responds with the current membership list
- The new node merges this list and begins gossiping

### Leader Election

The system uses a **quorum-based election** where the node with the lowest ID wins.

**Algorithm:**
1. When no leader exists, any node can start an election round by multicasting an `ELECTION_REQUEST` to all members
2. Each node collects election requests for 2 seconds, tracking the lowest node ID it sees (the "candidate")
3. After the collection period, each node votes for the lowest ID candidate by sending a `VOTE` message to that node
4. The first node to receive `quorum_size` votes becomes leader and broadcasts a `LEADER_NOTIFICATION`
5. If the election times out (5 seconds) without a winner, a new round starts

**Leader failure handling:**
- All nodes monitor membership events for leader failure
- When the leader is marked as failed, `LeaderId` is cleared and a new election begins automatically

### SDFS (Simple Distributed File System)

SDFS provides replicated file storage with a **leader-follower model** for each file.

**File organization:**
- Each file has one **leader** node (handles writes) and multiple **follower** nodes (replicas)
- The cluster leader maintains a global index: `filename → {file_leader, followers[]}`
- Each node stores files locally in `~/sdfs/`

**Write path (`put`):**
1. Client contacts the cluster leader's `FileMetadataService` requesting to write a file
2. Cluster leader allocates a replica group: picks a file leader and (replication_factor - 1) followers from nodes with capacity
3. Cluster leader returns the file leader's address to the client
4. Client uploads the file to the file leader via TCP
5. File leader replicates the file to all followers

**Read path (`get`):**
1. Client contacts the cluster leader to get file location
2. Cluster leader returns the file leader's address
3. Client fetches the file directly from the file leader

**Reconciliation loop (cluster leader only):**
Every 2 seconds, the cluster leader:
1. Polls all nodes via RPC (`FileService.ReportMetadata`) asking what files they have
2. Compares reports against expected state
3. If a file has fewer replicas than `REPLICATION_FACTOR`, recruits new followers
4. If a file leader is dead, promotes a follower to file leader
5. Pushes updated metadata to all affected nodes

**Deletion:**
- Uses a tombstone mechanism — the file is marked for deletion to pause reconciliation, then deleted from all replicas

### MapleJuice (MapReduce)

MapleJuice implements MapReduce with **Maple** (map) and **Juice** (reduce) phases.

**Job submission:**
1. Client sends job request to the leader's `MRJobManager`
2. Jobs are queued and processed one at a time

**Maple (Map) phase:**
1. Leader partitions the input file into chunks (one per task)
2. Leader assigns each chunk to a worker node
3. Workers download their chunk from SDFS, run the maple executable, and upload intermediate results to SDFS
4. Intermediate files are named with a prefix + key for the reduce phase

**Juice (Reduce) phase:**
1. Leader assigns keys to workers (using hash or range partitioning)
2. Workers download all intermediate files for their assigned keys
3. Workers run the juice executable and upload final results to SDFS

**Fault tolerance:**
- If a worker fails mid-task, the leader detects it via membership events and reassigns the task to another worker
- Each task can retry up to 5 times before the job fails
- Task timeout: 5 minutes for both Maple and Juice

**SQL layer:**
- Built on top of MapleJuice
- `SELECT ... WHERE` compiles to a filter Maple job
- `SELECT ... JOIN` compiles to a two-phase MapleJuice job

## Running the Program

1. Install Go
2. Clone the repo and cd into the project folder
3. Run the setup script (server id is for log identification):

   ```
   sh setup.sh <server-id>
   ```

   **Note:** Ensure there isn't a folder named `log` under your home directory.

4. Edit `~/config.txt`:
   - Set `IS_INTRODUCER=TRUE` on at least one VM
   - Set `INTRODUCER_IP` to that VM's IP on all other VMs

5. Run the program:
   ```
   go run main.go
   ```

6. Follow the prompts to start services, then enter commands.

## Commands

| Command | Description |
|---------|-------------|
| `put <local> <sdfs>` | Upload a local file to SDFS |
| `get <sdfs> <local>` | Download a file from SDFS |
| `delete <sdfs>` | Delete a file from SDFS |
| `ls <sdfs>` | List VMs storing replicas of a file |
| `store` | List files stored locally |
| `maple <exe> <num> <input> <prefix>` | Run a Maple (map) job |
| `juice <exe> <num> <prefix> <output>` | Run a Juice (reduce) job |
| `SELECT ...` | Run SQL filter/join queries |
| `list_mem` | Show membership list |
| `list_self` | Show local node info |
| `leave` | Voluntarily leave the cluster |
| `enable_suspicion` | Switch to Gossip+Suspicion protocol |
| `disable_suspicion` | Switch to basic Gossip protocol |
| `help` | Show all commands |

## Configuration

Key settings in `~/config.txt`:

| Setting | Description |
|---------|-------------|
| `MEMBERSHIP_SERVICE_PORT` | Port for gossip protocol |
| `MEMBERSHIP_PROTOCOL` | `G` (gossip) or `GS` (gossip+suspicion) |
| `IS_INTRODUCER` | `TRUE` on the introducer node |
| `INTRODUCER_IP` | IP address of the introducer |
| `LEADER_ELECTION_QUORUM_SIZE` | Votes needed to elect a leader |
| `REPLICATION_FACTOR` | Number of file replicas to maintain |
| `RPC_SERVER_PORT` | Port for RPC services |
| `FILE_RECEIVE_PORT` | Port for file transfers |
| `MAPLE_TASK_NUM` | Default worker count for Maple jobs |
| `JUICE_TASK_NUM` | Default worker count for Juice jobs |

## Project Structure

```
├── main.go                 # Entry point and command loop
├── config/                 # Configuration loading
├── routines/
│   ├── member_list_server.go       # Gossip protocol
│   ├── introducer_server.go        # Node join handling
│   ├── leader_election_server.go   # Leader election
│   ├── file_metadata_server.go     # File index (leader only)
│   ├── file_server.go              # Local file storage
│   ├── file_receiver.go            # File transfer receiving
│   ├── SDFS_operations.go          # put/get/delete/ls
│   ├── MR_job_manager.go           # MapReduce coordination (leader)
│   ├── MR_node_manager.go          # Task execution (workers)
│   ├── MR_client.go                # Maple/Juice command parsing
│   └── SQL_client.go               # SQL query layer
├── util/                   # Data structures and utilities
│   ├── member_list.go              # Membership list
│   ├── file_metadata.go            # File metadata structures
│   └── maple_juice.go              # MapReduce types
└── demo/                   # Demo executables
```

## Notes

1. Configure `LEADER_ELECTION_QUORUM_SIZE` and `REPLICATION_FACTOR` based on your cluster size and fault-tolerance needs.
2. The log file (`~/log`) is truncated on each program start.
3. Ensure the introducer IP is correctly configured on all nodes before starting.

