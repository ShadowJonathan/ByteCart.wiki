Consider 4 rings around a router. Let's say they have for respective address 1.1.0, 1.2.0, 1.3.0 and 1.4.0 (beginning with the ring on West).

Now we would fill from left to right the chest above the router with following items, beginning with the upper left corner:
* in 1st cell, nothing
* in 2nd cell, 64 cobblestone (or any item)
* in 3rd cell, 16 cobblestone (or any item)
* in 4th cell, 32 cobblestone (or any item)
* in 5th cell, 48 cobblestone (or any item)

These values are chosen according to a convention described [here](https://github.com/catageek/ByteCart/wiki/Howto-:-Filling-a-routing-table). The content of this chest can be read as :
* network number "1. **1** .0" has code 64 meaning that it is located to the West of this router
* network number "1. **2** .0" has code 16 meaning that it is located to the North of this router
* network number "1. **3** .0" has code 32 meaning that it is located to the East of this router
* network number "1. **4** .0" has code 48 meaning that it is located to the South of this router

