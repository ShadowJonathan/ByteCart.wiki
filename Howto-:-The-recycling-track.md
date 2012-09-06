The recycling track must be placed in specific location in the network topology.

### The most frequent case : 1 region, 1 recycling track

If you have only one region, then the recycling track is track #0 and is used only as a recycling track where misaddressed carts will land. You must dedicate this track to this purpose, and build something to manage those carts. The most simple is to throw them in lava.

A good practice is to put this track #0 on the edge of your network, attached to only one router. If you need to extend your networks to other regions, you can easily convert this track to an interlink track (see below).

### The complex case : 1 region, several recycling tracks

You can have several recycling track #0 if you wish, but be wise when filling cell #0 of the routing tables. All possible paths to track #0 must avoid loops, so check that you don't have a loop, for example when a router sees track #0 on North, and the next router sees track #0 on South.

### The Guru case : several regions

If you have several regions, then you must have a backbone. in this case, all track #0 internal to regions must become an interlink track to the backbone, or must be deleted, and the recycling track is moved to region #0 and is global to your world. You can have several region #0 providing that you avoid loops between your backbone routers.