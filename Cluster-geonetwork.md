We have three proporsals on how to achieve it:

## Master server and slaves with daily synchronization
This is the solution currently used in http://www.geoportal.de/ There are one master server and several read-only instances that are restored daily to synchronize with the master instance.

## Master server with slaves with daily harvesting
This option is similar to the previous one, but using harvesting between the master and the slaves instead of removing and rebuilding the database and index. 

## Balanced Servers with JMS
This is a non-merged old proporsal. We have several GeoNetwork instances, all of them writable, and all of them connected to the same database. On current proposal, every instance have its own Lucene index, but if this Lucene index is changed by a SOLR index, then all instances of GeoNetwork can use the same index too, which means that all instances will be sync on real time.

![table](https://lh4.googleusercontent.com/8tRn9CPCPkmsUQptJ0c4UysFRMO9IMZviI3CnnGHBf4F1l0Dez55XQ41itGYCwC8nl3LGW8NwRM)

