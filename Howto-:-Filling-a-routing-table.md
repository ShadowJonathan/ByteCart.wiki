In each router you must set a routing table containing the data needed to send each cart in the right direction. Filling the routing table may look difficult at first sight, but it is very easy to understand.

The routing table is contained in the double chest placed 3 blocks above the central torch of the router. Each cell of the chest inventory is meaningful for the path determination. In fact, only the quantity of items in each cell is meaningful. You can use any item of the game to fill the routing table, and even use various types of item in the same routing table.

### Conventional values
Here is a convention to match each quantitity with directions in the routing table :

North : 16

East : 32

South : 48

West : 64 (or 0)

Please note that quantity in cells are floored to the nearest multiple of 16, so we may use all values from 16 to 31 to match North. For West, possible ascending order values are 64 (or 0), 1, 2,..., 15.

### The virtual track #0 case
Track #0 is (are) virtual track(s) where all misaddressed carts or carts going to a different region will land. Each router must point to one and only one virtual track #0. there MUST be at least 1 virtual track #0 and there MAY be several virtual track #0 in the same region. 

First you must define the location of all virtual track(s) #0. Routers on the edge of the network with a free space for a track are good candidates to hold virtual track #0.

All routers of the region must hold a route to the selected routers as track #0.

Choose a router your your network, and open its double chest.

To fill the routing table, you need to look the network from the point of view of this router. You must ask yourself the question "How to go to track #0 from this router ? North ? East ? South ? West ?".

Once you have the answer, prepare the conventional quantity for this direction, using the convention grid above. For example, if track #0 is at North, prepare a stack of 16 items. 

Just fill the cell #0 of the chest (the one in upper left corner) with this quantity, using any item. That's all.

Repeat the operation for all routers. You MUST be consistent in your choice of best path to avoid loops. For example, if you have 2 possible best paths called 'Left' wing path and 'Right' wing path to go the track #0, all routers on the path of 'Right' wing MUST set routes to this track following 'Right' wing path. Same rule for 'Left' wing. There may be a loop if a router has a route through the 'Right' wing, and the next router on the path has a route through the 'Left' wing for the same destination. A cart will do perpetual round trips between the 2 routers.

### The other tracks
Again, choose a router in your network and open its double chest.

Let's set the first route to track #1. To fill the routing table, you need to look the network from the point of view of this router. You must ask yourself the question "How to go to track #1 from this router ? North ? East ? South ? West ?".

Once you have the answer, prepare the conventional quantity for this direction, using the convention grid above. For example, if track #1 is at North, prepare a stack of 16 items. 

Just fill the cell #1 of the chest (the second one in upper left corner) with this quantity, using any item.

Repeat the operation for track #2. Fill the cell #2 with the value for track #2, and so on for all tracks of your network.

To finish, fill all remaining empty cells with the same quantity as in cell #0.

Repeat the operation for all routers. You MUST be consistent in your choice of best path for each track across the region to avoid loops, as explained above.

### Best practices
If you have a simple network, you can do this directly in game, but if it's a more complex network, it's better to write down each routing table on a sheet of paper and check its consistency with the network map. Writing down the chest content of each routing table is also a good practice for backup.

For clearness, you can also encode distance in routing tables, by adding it to the direction code. for example, if track #5 is not directly connected, but connected to another router you can reach directly by North, we can say that there is "1 hop" to reach track #5. You can add 1 to 16 (16 = North), giving 17, so we have the direction and the number of "hops" together in the routing table. This is also a good practice to make the routing tables more readable.