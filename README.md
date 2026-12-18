## Kartik Gupta

Software engineer at [Schrödinger](https://www.schrodinger.com/) in Hyderabad. I work on the C++/Python layer of a scientific desktop application, where native compute engines and Python-side state have to stay in sync. CSE from IIIT Delhi, 2025.

What I actually enjoy is systems where "probably correct" isn't good enough: consensus, replication, low-latency data structures, and testing techniques that find the bugs you didn't think to write a test for.

### Building now

**[kestrel](https://github.com/kartik4gupta/kestrel)** is a limit order book matching engine replicated with Raft, plus a deterministic simulator that tries to break it. C++20, no dependencies.

- The order book is price-time priority with flat level arrays and a hierarchical bitmap for best-price lookup. It runs 27M ops/s on a thin book, and 4-5x the throughput of a `std::map` book on a deep one, with roughly 10x lower p99.9 latency.
- Raft is written as an I/O-free state machine, with PreVote, CheckQuorum, pipelining and snapshots. The same code also runs as a real 3-node TCP cluster on a CRC-checked, fsync'd write-ahead log. It survives `kill -9` of the leader under load, and retried orders still execute exactly once.
- The simulator does FoundationDB-style deterministic simulation with swarm testing. It injects partitions, crashes that lose unsynced writes, clock skew and client retries, and it checks election safety, state machine safety, exactly-once execution and linearizability.
- 10,000 seeds cover 333k injected crashes and 151k elections with 0 violations. Getting there, the simulator found three real Raft bugs: a livelock, a stuck follower and a message amplification loop. Each is written up in the README.

### Earlier

- [Map-Reduce for K-Means](https://github.com/kartik4gupta/Map-Reduce-for-K-Means): MapReduce from scratch over gRPC, with master, mapper and reducer processes, task distribution and fault tolerance
- [Low-level chat + video platform](https://github.com/kartik4gupta/Low-Level-Chat-Messaging-Application-and-YouTube): group messaging over ZeroMQ, and a YouTube-style upload/notification pipeline on RabbitMQ
- [Shell](https://github.com/kartik4gupta/Shell), [IPC](https://github.com/kartik4gupta/Inter-Process-Communication) and [kernel module](https://github.com/kartik4gupta/Kernel_mod): OS coursework in C
- Undergrad research at the IIIT Delhi Networks Lab, simulating Wi-Fi 7 throughput and latency in ns-3

### Contact

[LinkedIn](https://linkedin.com/in/kartik-gupta-262589222) · kartik4gupta@gmail.com
