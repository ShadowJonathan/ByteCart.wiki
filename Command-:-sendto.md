This command puts a ticket in the inventory of a storage minecart. After its execution, the storage minecart can use the network to go to the destination stored in the ticket.

This command has the same effect as if the cart was passing on a BC7011 sign.

### Usage

`/sendto x.y.z|name [train]`

where x, y are numeric values between 1 and 2047 representing region and ring numbers, respectively, and z representing station number between 1 and 255, and name a [station name](https://github.com/catageek/ByteCart/wiki/Station-name).

The optional `train` parameter will mark the storage minecart holding the ticket as the head of a train. All carts following this cart closely will go to same destination without additional commands.

### Permission

bytecart.sendto