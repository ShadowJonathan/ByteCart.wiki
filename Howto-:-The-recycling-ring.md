The recycling ring must be situated in a specific location in the network topology.

### The most frequent case : 1 region, 1 recycling ring
If you have only one region, then the recycling ring is ring #0 (with address 1.0.0 in region 1 for example) and is used only as a recycling ring where misaddressed carts will land. You must dedicate this ring to this purpose, and build something to manage those carts. The most simple method is to destroy carts.

A good practice is to put this ring #0 on the edge of your network, attached to only one router. If you need to extend your networks to other regions, you can easily convert this ring to an interlink ring (see below).

To put in place a recycling ring, after having built it somewhere and attached it to a router, you must tell to all the routers in the region where this recycling ring is, using upper-left cell of chests overhanging routers and [routing value convention](https://github.com/catageek/ByteCart/wiki/Howto-:-Filling-a-routing-table).

### The complex case : 1 region, several recycling rings

You can have several recycling rings if you wish, configuring for each router one of the recycling rings. but be careful when filling upper-left cell of the chests with route value. All possible paths to each ring #0 must avoid loops, so check that you don't have a loop, for example when a router sees its ring #0 in the North, and the northern router sees its ring #0 in the South. A triangular loop is also possible. Not talking about more complex loops.

A best practice is to delimitate a catchment area for each recycling ring : all routers in the same catchment area are configured with the corresponding recycling ring.

### The Guru case : several regions

If you have several regions, then you MUST have a backbone. in this case, ALL recycling rings internal to regions MUST be transformed to become an interlink ring attached to the backbone, and you MUST rebuild a global recycling ring in virtual region #0 (holding address 0.0.0).

You may have several global recycling rings providing that you avoid loops between your backbone routers (see previous case).