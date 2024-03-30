# Databases and Storage
To ensure our storage needs we will be using a 2-tier storage system with flash and HDD memory. Flash storage will be used for all the applications requiring high-speed storage, such as our distibuted PostgreSQL and MongoDB databases. HDD storage will be used for applications that require large storage quantities.


## SSD Storage
All nodes are equiped with SSDs used for the OS and pods.

In the K8s context, SSD storage is used for the distributed databases and for the distributed block storage system (currently Longhorn) to be used for general distributed reliable storage.


## HDD Storage
HDD storage is concentrated in the storage node.

This node is responsible for holding large quantities of less frequently accessed data, like backups and long ter file storage (drive). This storage will be accessible through a NFS server, which will be accessible by the other nodes in the cluster and available to be used by pods with these storage requirements.

Data kept in HDD storage will not be backed up to offsite storage, as it is considered to be less critical data. However, the storage node will have a RAID ? configuration to ensure some level data integrity in case of disk failure.


## Databases
The cluster hosts PostgreSQL and MongoDB instances. These instances are distributed and are backed up to the storage node and to offsite storage.


### PostgreSQL
Distributed PostgreSQL databse using [CloudNativePG](https://cloudnative-pg.io/).
#### Configuration
#### Backups


### MongoDB
We have two versions of MongoDB deployed using different storage strategies.

#### MongoDB instance using distributed block storage
Because of the outdated version of MongoDB used by the [old website](https://github.com/NIAEFEUP/Website-NIAEFEUP) and because we needed it to be up and running as fast as possible, we decided to configure a MongoDB instance without any kind of high-availability apart from using the distributed block storage. This way we can have some form of redundancy and data high availability, despite having only one instance running at a time.
##### Configuration
##### Backups
Backups of the data are ensured by the distributed block storage backup mechanism.

#### Distributed MongoDB instance
##### Configuration
##### Backups

## Longhorn - Distributed flash block storage
### Configuration
### Backups
### Exclude volume from backups
### Ensuring workloads run in nodes hosting a copy of the volume