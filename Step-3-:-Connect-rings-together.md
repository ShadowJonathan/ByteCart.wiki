In the [previous tutorial](https://github.com/catageek/ByteCart/wiki/Step-2-:-Extended-ring) we saw how to design a network that can manage up to 15 stations in the same network (namely 1.1.0).

We will see in this tutorial how to connect together up to 4 networks with a router.

Use this [Howto](https://github.com/catageek/ByteCart/wiki/Howto-:-Build-a-router) to build a router.

Build 4 rings like the one in the first tutorial around the router. Give to each network their respective address 1.1.0, 1.2.0, 1.3.0 and 1.4.0 (beginning with West), and give proper address to stations on [BC9001](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign) signs. The map looks now like this:


Now fill from left to right the chest above the router with following items, beginning with the upper left corner:
* in 1st cell, nothing
* in 2nd cell, 64 cobblestone (or any item)
* in 3rd cell, 16 cobblestone (or any item)
* in 4th cell, 32 cobblestone (or any item)
* in 5th cell, 48 cobblestone (or any item)

These values are chosen according to a convention described [here](https://github.com/catageek/ByteCart/wiki/Howto-:-Filling-a-routing-table). The content of this chest can be read as :
* network number 1. **1** .0 has code 64 meaning that it is located to the West of this router
* network number 1. **2** .0 has code 16 meaning that it is located to the North of this router
* network number 1. **3** .0 has code 32 meaning that it is located to the East of this router
* network number 1. **4** .0 has code 48 meaning that it is located to the South of this router

Now we have a full functional router with 4 rings connected. Each cart entering the network (clockwise) at any point will go to its destination target even if it is in another network, going through the router if needed.

In this tutorial we saw how to build a network with 60 stations using 1 central router.

In the [next tutorial](https://github.com/catageek/ByteCart/wiki/Step-4-:-Decentralize) we will generalize the concept to build a decentralized network with up to 795 stations.