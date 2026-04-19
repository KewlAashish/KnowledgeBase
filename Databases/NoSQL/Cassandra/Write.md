There are actually 2 phases when we are storing/writing data

### Phase 1: Routing (How does Cassandra know where to send the data?)

The answer is a concept called **consistent hash ring**. Every node in the cluster is assigned a range of numbers (called tokens).  
When you insert a row, Cassandra hashes your partition key (customer_id = partition key for example) and checks which node "owns" that number's range. That node is the **primary replica**

Example: Your app fires an INSERT for partition key customer_id="alice". It connects to any node in the cluster whichever is closes or least loaded.  
Let's say it hits Node C first. That node becomes the coordinator for this request. It doesn't matter that Node C won't store alice's data - It just manages the write on your behalf.

hash("alice") = 12, hence Node A is the primary replica for alice.


Node A = tokens 0 - 33  
Node B = tokens 34 - 66  
Node C = tokens 67 - 99 (Coordinator Node in this case)

- Now the Node C writes the data directly to Node A - the commit log and the memtable happens on the Node A. Because RF = 3, it also simultaneously sends the write to Node B. All 3 writes happen in parallel and not sequentially
- Node A and Node B each write to their own commit log (disk) and memtable (RAM). Node C also writes to its memtable since it's the 3rd replica.
- Once enough nodes confirm (based on the consistency level), Node C **ACK** back to our app.

Question: How does the hash works? and why doesn't every node needs to ask around?  
The token assignment is cluster-wide knowledge baked into every node. Every node has a copy of the full ring map - which node owns which token range. There is no need of a central directory to lookup.

### Memtable fills up? SSTables?

*When memtables fills up (~32MB), Cassandra flushes it to disk as an SSTable. Over time you accumulate many SSTables. Compaction merges them into one*

The above-mentioned things happen on each replica node independently. Node A flushes its own memtable to its own SSTables on it's disk. Node B does the same on it's own disk. They don't coordinate for this. Each node manages its own local storage lifecycle

This is a background process:  
memtable fills up  
-> flush to SSTable (a sorted file on the node's disk)  
-> commit log cleared

Many SSTables pile up  
-> compaction merges them into one sorted file  
-> read performance improves  

Questions:  
a. Commit log? What is it and why it gets cleaned?  
Think of the commit log as a security camera recording, Its only job is: If the machine crashes mid-write, we can replay the tape and recover. Once the data is safely written to a permanent file (SSTable), the tape is no longer needed - So it gets wiped to free up space. 

b. Compaction? What is this and why read gets slower without it?  
Everytime the memtable flushes, it creates a new SSTable on disk. After a few hours of traffic, you might have dozens of SSTables to see if any of them have data for that key - including possible newer versions of the same row, or deletes. That's expensive

Compaction merges those many files into one clean sorted file. For example: 3 SSTables from 3 separate memtable flushes over time. Notice something important: alice's Mouse row appears in BOTH SSTable 1 (dollar 25) and SSTable 2 (dollar 30). The laptop row in SSTable 3 is marked DELETED.  
These inconsistencies exist because SSTables are immutable - you can never edit them, only write new ones. So when some reads Alice rows, Cassandra must check every SSTable and based on the recent timestamp show the newest stuff (like mouse price from SSTable 2 - 30 dollar as it has the recent timestamp)  

Compaction kicks in background and it reads all the SSTables simultaneously and merges them - like merging sorted lists. It keeps only the newest version fo each row and completely throws away rows that have a tombstone (delete marker).  Finally a clean merged SSTable remains. Hence read performance improves