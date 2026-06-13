Project Steps
1. Create Redis Containers

Created six Redis containers using Docker.

2. Configure Redis Cluster

Enabled:

cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
3. Create Cluster

Executed:

redis-cli --cluster create \
redis-node-1:6379 \
redis-node-2:6379 \
redis-node-3:6379 \
redis-node-4:6379 \
redis-node-5:6379 \
redis-node-6:6379 \
--cluster-replicas 1
Cluster Validation

Verified cluster status:

docker exec redis-node-1 redis-cli cluster info

Result:

cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_known_nodes:6
cluster_size:3
Data Testing

Inserted test data:

for i in $(seq 1 1000)
do
 docker exec redis-node-1 redis-cli -c SET key:$i value:$i
done

Verified data:

docker exec redis-node-1 redis-cli -c GET key:100

Output:

value:100
Failover Testing

Stopped a master node:

docker stop redis-node-1

Verified cluster continued serving requests:

docker exec redis-node-2 redis-cli -c GET key:100

Output:

value:100

Result:

No data loss
Cluster remained available
Replica promoted automatically
Recovery Testing

Restarted failed node:

docker start redis-node-1

Verified node rejoined cluster:

docker exec redis-node-1 redis-cli cluster nodes

Result:

myself,slave

Node successfully joined back as replica.

Final Validation
docker exec redis-node-1 redis-cli cluster info

Output:

cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_slots_fail:0
cluster_known_nodes:6
Key Learnings
Redis Cluster Architecture
Hash Slot Distribution
Data Sharding
Replication
Automatic Failover
High Availability Concepts
Docker Networking
Redis Cluster Administration
Conclusion

Successfully built a Redis Cluster with:

3 Masters
3 Replicas
Automatic Failover
Node Recovery
Data Availability

The cluster remained operational during node failures and recovered successfully, demonstrating Redis High Availability capabilities.
