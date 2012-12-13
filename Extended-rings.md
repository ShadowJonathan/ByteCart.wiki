### Abstract
An extended ring, or ExtRing, is an extension of a [ring](https://github.com/catageek/ByteCart/wiki/Rings) leading to a group of [stations](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign). It allows an economy of time and material to build the railroad, since the main ring can be optimized to go straight from one router to another, leaving extended rings to manage local distribution.

### Definition
To make extended rings, you need first to choose a group of 2, 4 or 8 consecutive free station [address](https://github.com/catageek/ByteCart/wiki/Address) in the [subnet](https://github.com/catageek/ByteCart/wiki/Subnets) corresponding to the ring. Extended rings address are aligned with their respective length in term of address range, so you must align the first address of the extended ring with a multiple of its size.

_example_:
a 4-station ExtRing will be aligned on 0, 4, 8 or 12, giving 4 possible 4-station ExtRing in a single main ring:
* **ExtRing XX.YY.0** : 3 stations from XX.YY.1 to XX.YY.3 (the first address is not XX.YY.0 because XX.YY.0 is not a valid station address)
* **ExtRing XX.YY.4** : 4 stations from XX.YY.4 to XX.YY.7
* **ExtRing XX.YY.8** : 4 stations from XX.YY.8 to XX.YY.11
* **ExtRing XX.YY.12** : 4 stations from XX.YY.12 to XX.YY.15

You must use signs to plug an ExtRing in the main ring:

* [BC9002](https://github.com/catageek/ByteCart/wiki/BC9002) creates a 2-station ExtRing
* [BC9004](https://github.com/catageek/ByteCart/wiki/BC9004) creates a 4-station ExtRing
* [BC9008](https://github.com/catageek/ByteCart/wiki/BC9008) creates a 8-station ExtRing
* [BC90016](https://github.com/catageek/ByteCart/wiki/BC9016) allows the deviation of the traffic of the whole ring.

In our exemple, to create a 4-station ExtRing leading to stations XX.YY.8 to XX.YY.11, we would put a BC9004 under the intersection with XX.YY.8 on the 4th line (replace XX and YY by the real region and ring numbers).

Obviously, station address used in ExtRings must not be used in main rings. In other words, **station address are unique in a network** and can't be reused.

### Partition
You may define several ExtRings of distinct size to create a partition of the subnet of the ring.

Here are some examples of partitioning:
* 8-station ExtRing including stations #1 to #7, and another 8-station ExtRing including stations #8 to #15

or
* four 4-station ExtRings as in the example above

or
* 2 8-station ExtRings including stations #1 to #7, and from #8 to #15, themselves partitioned in two 4-station Extrings (Nested Extended Rings)

or
* 8-station ExtRings including stations #1 to #7 and two 4-station ExtRings including stations #8 to #11 and #12 to #15, respectively.

### Best practice
When designing you physical network, identify groups of stations that could be addressed together. Instead of having all theses stations directly plugged in your main ring, you can put a ExtRing sign to extract carts going to these stations to dispatch them locally with single station sign [BC9001](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign).

Using ExtRings, you will save material and travel time, since ExtRing can relieve the main ring of distributing traffic individually, allowing non-local traffic to cross the ring more efficiently.