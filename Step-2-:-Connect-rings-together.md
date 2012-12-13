In the [previous tutorial](https://github.com/catageek/ByteCart/wiki/Step-2-:-Extended-ring) we saw how to design a network that can manage up to 15 stations in the same network (namely 1.1.0).

We will see in this tutorial how to connect together up to 4 networks with a router.

Use this [Howto](https://github.com/catageek/ByteCart/wiki/Howto-:-Build-a-router) to build a router next to the ring we built at previous step.

Build 2 rings like at previous step around the router (use address 1.2.0 and 1.3.0) and plug the 3 rings in the router.

We have a router with 3 rings connected, each ring with up to 15 stations. Each cart entering the network (clockwise) at any point will go to its destination target even if it is in another ring, going through the router if needed.

There is room left for a 4th ring to be plugged in the router. Why don't we use it ? Because this room is left for the ring 0 (address 1.0.0) of the region. This special ring must be present somewhere in the region. Of course we could have use the room for an additional ring and 15 more stations, but this tutorial was the opportunity to tell you about the ring 0 that we will see later.

In this tutorial we saw how to build a network with 60 stations (in this case, only 45) using 1 central router.

In the [next tutorial](https://github.com/catageek/ByteCart/wiki/Step-3-:-Decentralize) we will generalize the concept to build a decentralized network with up to 795 stations.