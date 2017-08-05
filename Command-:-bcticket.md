This command gives a ticket to a player. It can be used in a command block. for normal usage, see [mego](https://github.com/catageek/ByteCart/wiki/Command-:-mego).

### Usage

`/bcticket [player] x.y.z [train]`

where x, y are numeric values between 1 and 2047 representing region and ring numbers, respectively, and z representing station number between 1 and 255.

If the parameter `player` is omitted, the ticket is given to the command sender just like the `mego` command does.

The optional `train` parameter will mark the owner of the ticket as the head of a train. All carts following the cart of the player closely will go to same destination, allowing the player to take storage carts with him.

### Permission

bytecart.bcticket

