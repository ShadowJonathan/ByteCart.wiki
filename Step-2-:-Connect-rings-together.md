In the [previous tutorial](https://github.com/catageek/ByteCart/wiki/Step-1-:-A-simple-circular-line) we saw how to design a network that can manage up to 255 stations in the same network (namely 1.1.0).

We will see in this tutorial how to connect together up to 3 networks with a router.

## Build

Download and paste this [schematic](http://bytecart.catageek.info/router.schematic) (or use this [Howto](https://github.com/catageek/ByteCart/wiki/Howto-:-Build-a-router)) to build a router next to the ring we built at previous step. Don't put any address on the 4th line of BC8010 sign.

Build 2 rings like at previous step around the router and plug the 3 rings in the router. Do not care of address on the 4th line of signs, and leave it empty. Leave a side of the router free.

![step 2](http://catageek.free.fr/bytecart/pictures/2017-03-24_21.53.05.png)

## Configuration

Put an empty storage cart at the free entry of the router and type command `/bcupdater region 1 new`, then right-click the cart. Lauch the cart in the router and wait until all rings have been crossed by the cart. The router is now configured. You can delete the cart or let it run : it will eventually come back to the router and go out by the free side after a 1h timeout.

**Note 1** You can run the command `/bctracker` while the updater is in the network to see its position.

**Note 2** You can run the command `/bcupdater remove` to transform the updater into a normal cart and to resume the configuration.

From the same position as earlier, put an empty storage cart and type command `/bcupdater local 1`. Right-click the cart and launch it. After all rings have been crossed, stations are configured: You can check that all BC9001 signs were updated with an address. You can destroy it or let it run until timeout is reached.

## Test

We have a router with 3 rings connected, each ring with up to 255 stations. Each cart entering the network (clockwise) at any point will go to its destination target even if it is in another ring, going through the router if needed. You can test with a storage cart and the command `/sendto` previously used. You need to to pick up address on the BC9001 signs to use them. If the 2 "updater" carts are still in the network, you can see that they never collide.

## Lesson

A router can link up to 4 rings. the **bcupdater** command will setup your network automatically, updating signs with address to use as destination address. **bcupdater** needs at least one router to operate, that is why we did not use it previously. You can also note that the ring with address 1.1.0 we previously created may have changed of address. This is because **bcupdater** use information present in router chest to know which rings are already configured. Since the router was new, the chest was empty and **bcupdater** did not see address 1.1.0 as a valid used ring address, and performed a complete rewriting of signs. Of course, since the router is now configured, **bcupdater** will preserve address of existing rings if run again.

There is room left for a 4th ring to be plugged in the router. Why don't we use it ? Because this room is left for the ring 0 (check address 1.0.0 on the BC8010 sign on this side) of the region. This special ring must be present somewhere in the region and can't contain a station. Of course we could have use the room for an additional ring and 255 more stations, but the ring 0 must be built somewhere. This tutorial was the opportunity to tell you that you must have a ring 0. We will see this more precisely later.

In this tutorial we saw how to build a network with 1020 stations (in this case, only 765 since on side must be ring 0 and has no station) using 1 central router. We saw that the router and rings can be configured automatically with **bcupdater** command.

In the [next tutorial](https://github.com/catageek/ByteCart/wiki/Step-3-:-Expand-you-network) we will generalize the concept to expand the network to millions of stations.