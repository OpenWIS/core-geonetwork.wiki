We have three proporsals on how to achieve it:

## Master server and slaves with daily synchronization
This is the solution currently used in http://www.geoportal.de/ There are one master server and several read-only instances that are restored daily to synchronize with the master instance.

![https://docs.google.com/a/geocat.net/drawings/d/sqfj4YfOJAAgVUf9YO-1fQA/image?w=624&h=424&rev=2&ac=1](https://docs.google.com/a/geocat.net/drawings/d/sqfj4YfOJAAgVUf9YO-1fQA/image?w=624&h=424&rev=2&ac=1)

As indexes are rebuilt every day, the indexes of slave instances are faster and cleaner than older instances. Sometimes copy the index is faster than rebuilding it.

On the other hand, all settings (slave and master’s) are the same, which does not allow customized instances. For example, it has problems with harvesters and IP configurations.

## Master server with slaves with daily harvesting
This option is similar to the previous one, but using harvesting between the master and the slaves instead of removing and rebuilding the database and index. This option has rejected in favour of the daily synchronization when testing on BKG proved that harvesting between geoNetwork nodes was slower mostly because of the index being rebuilt on large metadata amount.

If this option is finally used, we will have to improve the speed of harvesting between geoNetwork instances. Maybe moving to SOLR?

## Balanced Servers with JMS
Current developments and the proposal are described here. We have several GeoNetwork instances, all of them writable, and all of them connected to the same database. On current proposal, every instance have its own Lucene index, but if this Lucene index is changed by a SOLR index, then all instances of GeoNetwork can use the same index too, which means that all instances will be sync on real time.

The index will have to be placed on some shared filesystem, which means that on the administration part, both the database and the shared filesystem have to be scaled accordingly to the number of instances used.

![https://lh3.googleusercontent.com/HzeXGS76IpSd3g-z-K5jsmAZQGuyPVDoS7gNNH4F_3wcX7Q7cZrBUAAVgmYMbYg2CPxlheIUj-HsXI2BXNqxOwTtuvroYa5oij8ZXhsoDGtvWzQtMeHbYNP80A](https://lh3.googleusercontent.com/HzeXGS76IpSd3g-z-K5jsmAZQGuyPVDoS7gNNH4F_3wcX7Q7cZrBUAAVgmYMbYg2CPxlheIUj-HsXI2BXNqxOwTtuvroYa5oij8ZXhsoDGtvWzQtMeHbYNP80A)

## Developments Needed

![table](https://lh4.googleusercontent.com/8tRn9CPCPkmsUQptJ0c4UysFRMO9IMZviI3CnnGHBf4F1l0Dez55XQ41itGYCwC8nl3LGW8NwRM)

### Master server and slaves with daily synchronization
None. It is using read-only instances.
* **Merge into development branch** the scripts to sync slaves and master
* Document it

### Master server with slaves with daily harvesting

* **Improve harvesting** between GeoNetwork instances
   * Move to **SOLR** indexes
   * Faster process of metadata, maybe parallel threads?
* Document it

### Balanced Servers with JMS

* Move to **SOLR** indexes
* **Merge proposal**
   * Based on old version, update it to adapt to new geoNetwork version
   * **Add JMS** capabilities to geoNetwork
   * Improve **database** management (primary keys)
* **Merge into development branch**
* Document it

