# Welcome to the NetTwerking wiki!

## Use-cases, requirements, assumptions.  
TODO....

## Frameworks and tools you are using.  
* Docker for containerization.
* Json for communication.
* and more...

## System architecture description and an overview of the implementation. Motivate all design choices you have made.
Insert UML...
Node: 160bit id

  
## Links to code
This page!!

## Objective 1 - Understanding kademlia
## Nodes
A node is a server running the process.

### K-Buckets
A node has log(2^160) buckets, each bucket has k(20 in our case) slots.
A bucket contains information about other nodes (ip, port, id) in the network.
The nodes are placed in the corresponding bucket for how close it is to the current node(How many bits match this current node id).

### Bucket insertions
1. choose correct bucket.
2. If node already exists, move to bottom.
3. If node does not exist, and bucket not full, add to bottom.
4. If bucket full, ping least recently seen node. 
     * If disconnected, remove it and add new node to bottom.
     * If still alive, move to bottom, discard new node.

### Protocol
* Lookup Node:
    1. Make asynchronous call for k-closest nodes from alpha closest nodes.
    2. If closer nodes are found.
         * For each response, repeat (1).
    3. If no node finds closer node than current, make asynchronous calls from remaining k closest nodes.
* Ping:  
    Check if server is still alive.
* Find value:  
    Like Lookup Node but if value is found, return it.
* Store:  
    to be continued....


## Objective 2 - Fully working kademlia

## Objective 3 - File system