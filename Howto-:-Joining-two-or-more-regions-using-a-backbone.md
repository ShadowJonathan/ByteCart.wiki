If you have built several Bytecart networks with distinct region numbers, you can build a backbone to link them together and build an extended network.

A backbone is a Bytecart network made of [BC8020](https://github.com/catageek/ByteCart/wiki/BC8020) routers with no station.

Each track #0 of each region must be linked with a backbone router. In this case, it is called an interlink track. backbone routers can be linked to 1 up to 3 interlink tracks of same or different regions. The closer a backbone router is from a region, the earlier it will be routed. Backbone routers must be positioned following theses rules. A good practice is to have 1 backbone router per interlink track in a region, and suppress routers that can be replaced by a shared router linking several interlink tracks that are close enough.

You must build backbone routers. The first difference with regular routers is that you must place BC8020 signs instead of BC8010 signs.

The second difference is that you must forget tracks number and think of region numbers when filling the routing tables: Cell #1 will contain route to region #1, cell #2 will contain route to region #2.

Cell #0 will contain the route to the new recycling track that must be linked directly to a backbone router and must be dedicated.