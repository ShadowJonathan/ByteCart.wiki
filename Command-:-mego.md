This command gives a ticket to the player. After its execution, the player can use the network to go to this destination with a minecart.

This command has the same effect as right-clicking a BC7010 sign.

### Usage

`/mego x.y.z|name [train]`

where x, y are numeric values between 1 and 2047 representing region and ring numbers, respectively, and z representing station number between 1 and 255, and name a [station name](https://github.com/catageek/ByteCart/wiki/Station-name).

The optional `train` parameter will mark the owner of the ticket as the head of a train. All carts following the cart of the player closely will go to same destination, allowing the player to take storage carts with him.

### Permission

bytecart.mego