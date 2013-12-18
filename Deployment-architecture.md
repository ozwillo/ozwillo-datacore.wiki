## Infrastructure requirements of OASIS

The following requirements will be completed step by step as the project goes forward.

### Datacore deployment architecture
Datacore's MongoDB storage is replicated for resilience and high availability, and sharded to allow to scale writes. Application servers are stateless (or as if, by using web caches), and they must be clustered to provide high availability.

Software is computing-bound while database is IO-bound, but both consume RAM, especially the latter. Therefore software will classically be on different VMs, which will also allow scaling independently data and software.

Best practices say that code should be near data it uses. Mongodb provides optimal and transparent routing from its client to where it actually stores data, through its mongos routing process, therefore each Datacore application server should have a mongos process. Where data is stored depends only on how it is sharded, i.e. the shard key. It will be defined by Open Wide to best answer requirements of all common Datacore use cases, see D21 deliverable for best practices to select a good shard key.

One such particular requirement is geographical distribution of data. It is possible in MongoDB using tag-aware sharding, at the condition that each piece of data that has to be geographically distributed has a field(s) that specifies how. For instance, it can be a zipcode and / or country, ranges of those being then associated to a geographical tag ex. FR or IT, and those tags themselves associated to specific shards ex. EU (rather than US).

In Datacore, pieces of data should be near their biggest users, which often means their owner, though it ultimately depends on how data governance is configured for its type. Anyway, whether this key field(s) is the same on all data and filled by applications (or later Datacore type rules), or for each type is different and requires separate tag aware sharding configuration, has to be decided by Open Wide according to practicality. See details at [Geolocalized shards of Models](https://github.com/pole-numerique/oasis-datacore/issues/27).

In addition, each geographically distributed shard has to be fronted by similarly geographically distributed Datacore API application servers, and all of them have to be fronted by routers that respect geographical distribution, i.e. that deduces target shard from the HTTP request (shard tag ex. in URL of GET Data Resource, possibly even extracted from HTTP parameters of GET Data query) if any (some queries are cross shard, and possibly some piece of data have no geographical repartition).

### VM requirements
Besides the following requirements, additional VMs may be required on demand for testing purpose.

In a first phase, only on-demand VMs (as offered by Reply at Valence workshop in September) will be required.
* Datacore : one VM (for the Java REST API and mongodb) with 1 CPU, 4go RAM, 20go HD ext4, network, running Debian stable (wheezy) 64 bits, to be available on Friday 11th

In a second phase, the full production environment of a full OASIS standard Container will be required, to be available at the start of February (so that the end March pilot deployment)

Datacore :
* three MongoDB Config servers (each residing on a different discrete system)
* at least 2 shards, each being replicated on at least 1 additional VM ; so at least 4 VMs. Each VM is as initially, save for : 4CPU, 8go RAM, 2x500go RAID-1, 1gb network (TODO to be discussed and updated). For reliability, in each shard, there should be at least one replica (if possible all) on a different discrete system. Note that if a shard has an even member count, an arbiter must be started on a (typically related, see below) application server.
* Application servers : in front of each shard (to let it serve its data according to geographical repartition), a cluster of at least 2 VMs behind (DNS) load balancing (each also running its own mongos client process), at least one (if possible all) being on a different discrete system. Each VM is as initially, save for : 4CPU, 4go RAM, 1gb network (TODO to be discussed and updated). And in front of all clusters, routing (possibly itself clustered and fronted by DNS routing) that respects geographical distribution.
* maybe later (post April 2014) more VMs for analytics use : VMs with mongos client process for using MongoDB's own map/reduce, up to an entirely separate dedicated setup for ex. Hadoop and its ecosystem.

Social Graph and Kernel Services :
* replicated on at least 1 additional VM ; so at least 2 VMs, at least one (if possible all) on a different discrete system
* Application servers : at least 2 VMs behind (DNS) load balancing, at least one (if possible all) on a different discrete system

And maybe :
* maybe (TODO Question to service providers) VMs for service providers to deploy their services
* maybe (TODO Question to Open Wide and Atol) load balancing DNS (though clients should use a given shard as declared in catalog ; so only for queries & mass updates ?)
* maybe (TODO Question to Open Wide and (external) data providers) "proxy application" VM(s) i.e. to host service provider-specific glue code

Other deployment environments might be required, but few seem necessary. Here is a discussion of why.
* developer-private development environment : each application developer has its own unitary tests and continuous integration setup.
* technical platform integration environment : will probably be necessary once the first production deployment has been done.
* business i.e. service provider staging environment : can probably be merged with the above platform integration environment.
* performance testing environment : before production is live, the production environment will be used for that. Later, the platform integration environment may be used for that, or specific environments be designed for specific performance campaigns.
* end user i.e. demonstration environment : the actual OASIS is the best demonstration there is.

### Monitoring and scalability requirements
Monitoring is paramount to achieve elasticity, because it crucially allows to know when OASIS has to be scaled up.

Scaling up is achieved
* in a first phase, by adding RAM (ex. from 8 to 36go or even 128go...) so that more data can be mapped in memory, or putting MongoDB Journal on its own physical volume (if possible SSD ex. 2x64go RAID-1 which are very efficient but costly), or CPU if monitoring shows that it is the limiting factor, but not beyond what infrastructure and cost efficiency allow
* in a second phase, by adding new VMs :
   - scaling reads (for Social Graph and Datacore) is achieved by adding a new read-only data VM to the database cluster (neo4j or mongodb resp.)
   - scaling writes (for Datacore only) is achieved by adding a full shard i.e. at least 2 VMs to the database cluster (mongodb)

Scaling up can't be automated, because it is not known ex. which type will encounter the most load, or even which technical or business KPI(s) will best tell when which kind of scaling up is required. This will be learned step by step along the project's deployment and increasing use, thanks to knowledge of infrastructure and application behaviour by operators and resp. developers. But the best information must be easily and timely available to infrastructure operators, to help them make the right decision about when and how to scale up.

The said 3 processes of adding VMs (read-only Social Graph or Datacore VM, Datacore shard VMs) must be documented and automated / industrialized enough by their application providers to be efficient and not error prone. Further industrialization at the infrastructure level (up to being able to add such VMs by merely clicking on a button, by ex. using Puppet and / or dedicated APIs...) has to be studied by the operator, and if useful he'll put it in place.

Reply is expected to design the monitoring architecture to gather the technical infrastructure-related KPIs among those listed in D5.1b.
Application-level KPIs (such as number of users, number of piece of Data of each type and overall average, biggest piece of Data & type & user...) must be provided by application providers, that is Open Wide (Datacore) and Atol (Kernel Service, Social Graph).
All KPIs must be gathered in a single monitoring UI, whose (infrastructure and application) architecture is to be designed together by all KPI providers (that is Reply, Atol and Open Wide), so that it allows easily (but not necessarily graphically, ex. scripting) to set up alerts, to highlight some KPIs rather than others and to add new ones (assuming they are already provided by infrastructure or application).

### Backup and high availability
Backup is achieved by live replication of data. Therefore being able to replace faulty data VMs in a timely manner is paramount. Reply will design an appropriate answer, which includes SLA and KPIs such as Time to repair, but possibly also requiring at least 2 additional replica data VM rather than a single one in addition to the master one.

However, some backup is required to get a copy of all or some data to feed other environments with meaningful business data. Indeed, especially with a generic business (meta)model such as Datacore's, the only meaningful enough data is the production data (or at least the end user staging environment data, but this one should also be fed from production). Whether it is done by snapshotting at VM level (which MongoDB allows) and copying all production VMs to a new environment, or by database commands (ex. MongoDB slave mechanism, rather than mongodump), or application utilities that ease export (because those procedures require additional operations, such as temporarily disabling MongoDB's own load balancer ; useful ones are Open Source, ex. Wordnik's), or several of those methods at once, will be studied by infrastucture and application providers together. The chosen design will then be put in place, documented and up to some point automated as well.

Other maintenance processes (MongoDB compaction...) must be documented and up to some point automated as well. See in D21 deliverable pieces of advices and operational best practices that will have to be followed.

High availability is achieved :
* at data level, by live replication and sharding of data.
* at web service level, by putting in front of each shard its own load balanced cluster of stateless application server nodes.

### Others
For other topics such as security, elasticity, service levels, see Christophe Blanchot's "OASIS Infrastructure - Work to do" document.
