In the [previous tutorial](https://github.com/catageek/ByteCart/wiki/Step-2-:-Extended-ring) we saw how to design a network that can manage up to 15 stations in the same network (namely 1.1.0).

We will see in this tutorial how to connect together up to 4 networks with a router.

## Build

Use this [Howto](https://github.com/catageek/ByteCart/wiki/Howto-:-Build-a-router) to build a router next to the ring we built at previous step. On the BC8010 sign next to the ring, put 1.1.0 on 4th line.

Build 2 rings like at previous step around the router (use address 1.2.0 and 1.3.0 on BC8010 signs with range 1.2.1 to 1.2.15 and 1.3.1 to 1.3.15 for stations, respectively) and plug the 3 rings in the router. Under the last free slot of the router, put a BC8010 sign with address 1.0.0.

## Configuration

Put an empty storage cart on the half loop (the one with 1.0.0 on BC8010 sign) and type command **/bcupdater**, then right-click the cart. Lauch the cart in the router and wait until all rings have been crossed by the cart. The router is now configured.

## Test

We have a router with 3 rings connected, each ring with up to 15 stations. Each cart entering the network (clockwise) at any point will go to its destination target even if it is in another ring, going through the router if needed. You can test with a storage cart and the command **/sendto** previously used. If the first "updater" cart is still in the network, you can see than they will never collide.

## Lesson

There is room left for a 4th ring to be plugged in the router, where we put a half loop. Why don't we use it ? Because this room is left for the ring 0 (address 1.0.0) of the region. This special ring must be present somewhere in the region. Of course we could have use the room for an additional ring and 15 more stations, but the ring 0 must be built somewhere. This tutorial was the opportunity to tell you that you must build a ring 0. We will see this more precisely later.

In this tutorial we saw how to build a network with 60 stations (in this case, only 45) using 1 central router. We saw that the router can be configured automatically with **bcupdater** command.

In the [next tutorial](https://github.com/catageek/ByteCart/wiki/Step-3-:-Decentralize) we will generalize the concept to build a decentralized network with up to 795 stations.