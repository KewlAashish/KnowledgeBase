If there's a specific data which lives only on Node A and Node A's hard drive crashes/dies, you've lost all data from Node A.  
Cassandra solves this with **replication factor**  

**Replication Factor (RF)** = "Store N copies of every partition on N different nodes"

With RF = 3, every time you write a row to Node A, Cassandra automatically also copies it to the Nodes B and C. This write to Node B and C happens automatically and synchronously in the background.

There is no backup Job here in the picture all the three nodes are always in sync, always ready to serve the reads if another node dies