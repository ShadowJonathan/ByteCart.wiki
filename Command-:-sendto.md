This command sets a destination address in the inventory of a storage minecart. After its execution, the storage minecart can use the network to go to the destination given as parameter.

This command has the same effect as if the cart was passing on a BC7011 sign.

###Usage

`/sendto x.y.z [train]`

where x, y are numeric values between 1 and 53 representing region and ring numbers, respectively, and z representing station number.

The optional `train` parameter will mark the storage minecart as the head of a train. All carts following this cart closely will go to same destination without additional commands.