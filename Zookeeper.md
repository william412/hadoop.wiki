## Installation(single Node, Ubuntu 14.4)
1. Download zookeeper3.4.6 

   `zookeeper-3.4.6.tar.gz`
2. Edit data directory 

   `../zookeeper/conf/zoo.cfg   
   dataDir=/usr/zookeeper/data/`
3. Start server

  `bin/zkServer.sh start`
4. Check process 
    
   `$ jps` 
   `ZooKeeperMain`
   `QuorumPeerMain`
5. bin/zkCli.sh -server localhost:2181 