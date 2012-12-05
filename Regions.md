A region is a group of [rings](https://github.com/catageek/ByteCart/wiki/Rings) plugged in routers and sharing the same region number. A region may contain 53 rings.

In a region, all internal traffic is managed inside the region by an autonomous system provided by the routers of the region.

All external traffic from or to another region must pass through a backbone network.

###LAN view

In the LAN topology, regions have a network mask of 63.0.0. 