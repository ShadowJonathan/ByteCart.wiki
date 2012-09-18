###Definition

A track is a railroad in loop. A track is the basic cell of a ByteCart network. On a LAN view, a track is a subnet containing 16 address.

Designing a track consists on building a 2-way railroad and closing its ends in a loop, then building stations along it.

If a router is needed, it will be located at one end of the track. A second router may be built at the other end.

###Constraints

* All stations of a track and its subtracks must have an [address](https://github.com/catageek/ByteCart/wiki/Address) in the subnet of the track and a physical access to the track or its subtracks.

* All external traffic to or from another track or region must pass through a router.

###Subtracks

A subtrack is a physical extension of the track. All address of a subtrack must meet the [subnet](https://github.com/catageek/ByteCart/wiki/Howto-:-Subnets) requirements. At the intersection between the main track and a subtrack, a device must manage the selection of the right direction according to destination address and anti-collision policy.

###LAN view

In the LAN topology, tracks have a network mask of 63.63.0.