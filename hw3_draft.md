# CS157C Assignment 3 Draft 

Aligned to the provided handouts:
- ReplicationSingleNodeSetup.html
- ReplicationClusterSetup.html
- ShardingSingleNodeSetup.html

Hostname visible in terminal frame for screenshots: JANAVIs-MacBook-Air.

## Task 1 (Single-Server Replica Set)

Setup used per handout intent:
- Replica set name: testset
- Member ports mapped as 27021, 27022, 27023
- Member 3 set to hidden=true and priority=0

Screen1 commands:
- docker exec t1m1 mongosh --quiet --eval 'printjson(rs.status())'
- docker exec t1m1 mongosh --quiet --eval 'printjson(rs.config())'

Verification highlights:
- set: testset
- t1m1 PRIMARY
- t1m2 SECONDARY
- t1m3 SECONDARY
- rs.config().members[2]: hidden=true, priority=0

Data population:
- test.test_collection loaded with 1,000,000 docs.

Screen2 (PRIMARY read, limit 10):
- docker exec t1m1 mongosh --quiet --eval 'db.getSiblingDB("test").test_collection.find().limit(10).toArray().forEach(doc=>printjson(doc))'

Screen3 (SECONDARY read, limit 10):
- docker exec t1m2 mongosh --quiet --eval 'db.getMongo().setReadPref("secondary"); db.getSiblingDB("test").test_collection.find().limit(10).toArray().forEach(doc=>printjson(doc))'

## Task 2 (3-Node Replica Set in Cluster Style)

Used hostnames:
- mongodb0.example.net
- mongodb1.example.net
- mongodb2.example.net

Screen4 commands:
- docker exec mongodb0.example.net mongosh --quiet --eval 'printjson(rs.status())'
- docker exec mongodb0.example.net mongosh --quiet --eval 'printjson(rs.config())'

Screen5 command (PRIMARY read, limit 10):
- docker exec mongodb0.example.net mongosh --quiet --eval 'db.getSiblingDB("test").test_collection.find().limit(10).toArray().forEach(doc => printjson(doc))'

Screen6 command (SECONDARY read, limit 10):
- docker exec mongodb1.example.net mongosh --quiet --eval 'db.getMongo().setReadPref("secondaryPreferred"); db.getSiblingDB("test").test_collection.find().limit(10).toArray().forEach(doc => printjson(doc))'

Primary step-down command:
- docker exec mongodb2.example.net mongosh --quiet --eval 'db.adminCommand({ replSetStepDown: 60, force: true })'

Screen7 (before step-down):
- docker exec mongodb0.example.net mongosh --quiet --eval 'printjson(rs.status())'
- Primary before: mongodb2.example.net:27017

Screen8 (after step-down):
- docker exec mongodb2.example.net mongosh --quiet --eval 'printjson(rs.status())'
- New primary after: mongodb0.example.net:27017

Observations after stopping containers:
- Stop primary: remaining 2/3 nodes keep quorum, new primary elected.
- Stop one more node: quorum lost (1/3), no primary, writes requiring primary unavailable.

## Task 3 (Single-Server Sharding, Handout Flow)

Setup used per handout flow:
- Config RS: config
- Shard RS: a, b, c (3 members each)
- Mongos internal port: 27021
- DB/collection: testdb.testcollection
- Shard key: {testkey:1}
- Chunk size set to 1MB

Flow followed:
1. Added shards a and b first.
2. Enabled sharding on testdb and sharded testdb.testcollection.
3. Inserted first 100,000 docs (key0..key99999).
4. Added shard c.
5. Captured VI-3 distribution.
6. Inserted additional 100,000 docs (key100000..key199999).
7. Captured VI-4 distribution and VI-5 status.

VI-3 command and observed counts:
- docker exec t3-mongos mongosh --port 27021 --quiet --eval 'db.getSiblingDB("testdb").testcollection.getShardDistribution()'
- a: 24384 docs
- b: 100000 docs
- c: 24384 docs

VI-4 insert command:
- docker exec t3-mongos mongosh --port 27021 --quiet --eval 'const dbx=db.getSiblingDB("testdb"); for (let i=100000;i<200000;i++){ dbx.testcollection.insertOne({testkey:"key"+i}); } printjson({total:dbx.testcollection.countDocuments()});'
- Total after insert: 200000

VI-4 distribution after additional 100,000 docs:
- docker exec t3-mongos mongosh --port 27021 --quiet --eval 'db.getSiblingDB("testdb").testcollection.getShardDistribution()'
- a: 124384 docs
- b: 100000 docs
- c: 48214 docs

VI-5 final shard status command:
- docker exec t3-mongos mongosh --port 27021 --quiet --eval 'printjson(sh.status())'

VI-5 summary:
- Shards present: a, b, c
- Balancer enabled: yes
- testdb.testcollection remains sharded on {testkey:1}
- Distribution snapshots reflect ongoing migrations/orphan cleanup timing.
∆