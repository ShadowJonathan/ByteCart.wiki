In each router must be set a routing table containing the data needed to send each cart in the right direction. How the routing table is filled may look difficult at first sight, but it is very easy to understand.

**bcupdater** command do this automatically, so this information is given for your convenience.

The routing table is contained in the double chest placed 3 blocks above the central torch of the router. Each cell of the chest inventory is meaningful for the path determination. In fact, only the quantity of items in each cell is meaningful. You can use any item of the game to fill the routing table, and even use various types of item in the same routing table.

### Conventional values
Here is a convention to match each quantitity with directions in the routing table :

North : 16

East : 32

South : 48

West : 64 (or 0 but DO NOT USE ZERO since it means "no route" by convention)

Please note that quantity in cells are floored to the nearest multiple of 16, so we may use all values from 16 to 31 to match North. For West, possible ascending order values are 64, 1, 2,..., 15.

### Relative distance
The distance to a ring relatively to the router must be added to the direction. If 2 routers must be crossed to reach the current router, then the distance is 2. The distance is 0 for rings plugged in the router.

The distance must not exceed 15. Greater distances must be levelled to 15.

Relative distance must be used if the **bcupdater** command is used.

### Best practices
If you have a simple network, you can fill the routing table manually in game, but if it's a more complex network, it's better to write down each routing table on a sheet of paper and check its consistency with the network map. Writing down the chest content of each routing table is also a good practice for backup.

Alternatively **bcupdater** manages the routing tables automatically, so you don't have to care about it.