$ sudo -u hdfs hdfs dfsadmin -report
Configured Capacity: 8578400256 (7.99 GB)
Present Capacity: 3883421696 (3.62 GB)
DFS Remaining: 3883417600 (3.62 GB)
DFS Used: 4096 (4 KB)
DFS Used%: 0.00%
Replicated Blocks:
        Under replicated blocks: 0
        Blocks with corrupt replicas: 0
        Missing blocks: 0
        Missing blocks (with replication factor 1): 0
        Low redundancy blocks with highest priority to recover: 0
        Pending deletion blocks: 0
Erasure Coded Block Groups: 
        Low redundancy block groups: 0
        Block groups with corrupt internal blocks: 0
        Missing block groups: 0
        Low redundancy blocks with highest priority to recover: 0
        Pending deletion blocks: 0

-------------------------------------------------
Live datanodes (1):
$ sudo -u hdfs hdfs dfsadmin -report  
Name: 172.31.77.90:9866 (ip-172-31-77-90.ec2.internal)
Hostname: ip-172-31-77-90.ec2.internal
Decommission Status : Normal
Configured Capacity: 8578400256 (7.99 GB)
DFS Used: 4096 (4 KB)
Non DFS Used: 4694978560 (4.37 GB)
DFS Remaining: 3883417600 (3.62 GB)
DFS Used%: 0.00%
DFS Remaining%: 45.27%
Configured Cache Capacity: 0 (0 B)
Cache Used: 0 (0 B)
Cache Remaining: 0 (0 B)
Cache Used%: 100.00%
Cache Remaining%: 0.00%
Xceivers: 1
Last contact: Tue Jan 07 13:01:10 UTC 2020
Last Block Report: Tue Jan 07 13:00:43 UTC 2020