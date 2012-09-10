In each router you must set a routing table containing the data needed to send each cart in the right direction. Filling the routing table may look difficult at first sight, but it is very easy to understand.

The routing table is contained in the double chest placed 3 blocks above the central torch of the router. Each cell of the chest inventory is meaningful for the path determination. In fact, only the quantity of items in each cell is meaningful. You can use any item of the game to fill the routing table, and even use various types of item in the same routing table.

### Conventional values
Here is a convention to match each quantitity with directions in the routing table :

North : 16

East : 32

South : 48

West : 64

Please note that quantity in cells are floored to the nearest multiple of 16, so we can use all values from 16 to 31 to match North. For West, possible values are 64, 0, 1, ..., 15.

### Main loop
Let's set the first route to track #1. To fill the routing table, you need to look the network from the point of view of this router. You must ask yourself the question "How to go to track #1 from this router ? North ? East ? South ? West ?".

Once you have the answer, define the conventional quantity for this direction, using the convention grid above.

Just fill the cell #1 of the chest with this quantity, using any item. That's all. remember that cell #1 of the inventory is the second cell, because there is a cell #0.

Fill the cell #2 with the value for track #2, and so on for all tracks of your network. Leave other cells empty for the moement.

### The track #0 case
Now you have set all routes to each track of you network, except one : cell #0 is still empty. Remember that track #0 is a special track where all misaddressed carts or carts going to a different region will land. Each router must point to only one track #0 at a time, and there may be several track #0 in the same region. For each router, you must select one track #0 and set the route accordingly. To be consistent, the routers later crossed by the misaddressed carts must point to the same track #0. If you have only one track #0, the choice is easy.

Setting a route to track #0 is the same as for other tracks : use the convention grid and fill the cell #0 with matching quantity.

To finish, fill all remaining empty cells with the same quantity as in cell #0.

### Best practices
If you have a simple network, you can do this directly in game, but if it's a more complex network, it's better to write down each chest content on a sheet of paper and check its consistency with the network map. Writing down the chest content of each routing table is also a good practice for backup.

For clearness, you can also encode distance in routing tables, by adding it to the direction code. for example, if track #5 is not directly connected, but connected to another router you can reach directly by North, we can say that there is "1 hop" to reach track #5. You can add 1 to 16 (16 = North), giving 17, so we have the direction and the number of "hops" together in the routing table. This is also a good practice to make the routing tables more readable.