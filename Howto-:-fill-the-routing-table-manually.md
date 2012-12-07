Consider 4 rings around a router. Let's say they have for respective address 1.1.0, 1.2.0, 1.3.0 and 1.4.0 (beginning with the ring on West).

We would have to fill the chest above the router with following quantities, beginning with the upper left corner:
* in 1st cell, nothing
* in 2nd cell, 64 cobblestone (or any item)
* in 3rd cell, 16 cobblestone (or any item)
* in 4th cell, 32 cobblestone (or any item)
* in 5th cell, 48 cobblestone (or any item)

These values are chosen according to a convention described [here](https://github.com/catageek/ByteCart/wiki/Howto-:-Filling-a-routing-table).

Each cell of the chest describes a route to the corresponding network :
* network number "1. **1** .0" is described in 2nd cell and has code 64 meaning that it is located to the West of this router
* network number "1. **2** .0" is described in 3rd cell and has code 16 meaning that it is located to the North of this router
* network number "1. **3** .0" is described in 4th cell and has code 32 meaning that it is located to the East of this router
* network number "1. **4** .0" is described in 5th cell and has code 48 meaning that it is located to the South of this router

If there are other routers and rings in the network (in same region), they must be described in each router.

for example, if there is a ring 1.5.0 plugged in a router where ring 1.1.0 is plugged in, we must tell the router that ring 1.5.0 is routable through 1.1.0. We would fill the 6th cell with same value as 2nd cell to describe the same route, that is to say 64.

but to tell the router that there is 1 ring between it and the ring 1.5.0, we add 1 to the route. So, we must fill the 6th cell with 1 item (64+1 = 1 in modulo 64). If there were 2 rings between the router and the ring 1.5.0, we woud have added 2 and fill the 6th cell with 2 items.

Each ring is described by the direction to take to go there (16, 32, 48 or 64) + distance in "rings" between the router and it.

**Each time you add a ring to your region, you must update all routers of the region to describe the route to the new ring.**

