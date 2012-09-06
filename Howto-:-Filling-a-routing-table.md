In each router you must set a routing table containing the data needed to send each cart in the right direction.

The routing table is contained in the double chest placed 3 blocks above the central torch of the router. Each cell of the chest inventory is meaningful for the path determination. In fact, only the quantity of items in each cell is meaningful. You can use any item of the game to fill the routing table, and even use varous types of item in the same routing table.

Here is a convention to match each quantitity with directions in the routing table :
North : 16
East : 32
South : 48
West : 64

Please note that quantity in cells are floored to the nearest multiple of 16, so we can use all values from 16 to 31 to match North. For West, possible values are 64, 0, 1, ..., 15.

Let's set the first route to track #1. To fill the routing table, you need to look the network from the point of view of this router. You must ask yourself the question "How to go to track #1 from this router ? North ? East ? South ? West ?".
Once you have the answer, define the conventional quantity for this direction, using the convention grid above.
Just fill the cell #1 of the chest with this quantity, using any item. That's all.
Fill the cell #2 with the value for track #2, and so on for all tracks.

