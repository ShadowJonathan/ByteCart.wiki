Let's begin with the most simple system Bytecart can manage.

Build a loop with rails, and put several [BC9001](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign) around it. For the purpose of this tutorial, I built a circle but you can shape it as you want. On the picture below, signs are under wood blocks to see their location.

Since this network is too simple to use the autoconfiguration command, we will put address manually, but this is the last time we do it.

On one of the BC9001 signs, fill the 2nd line with [BC9001] and the 4th line with the following data : 1.1.1

Repeat on the second one (the order is not meaningful) with data : 1.1.2

And so on with other signs : 1.1.3, 1.1.4, etc.

Please note that when levers are powered off, rails are "left-curved" (when the crossing is seen as a 'T', the track turns left). Stations are not built in this example, it is not the purpose of this tutorial to design stations. We'll see later a station model that can manage trains. For the moment, you can just put a booster rail with a block at the end of rail to figure stations.

You must have something like this example with 4 stations (order of stations in the ring is not meaningful):

![Circular line](http://imageshack.us/a/img832/6552/20121028101150.png)

### Time to test it !

Put a storage cart on the track, put a full stack of something in it and type command **/sendto 1.1.3**. right click on the cart and make it run clockwise. It will turn and exit at station 1.1.3.

### Lesson to learn

The blue line indicates the main loop. Carts must run clockwise in this loop. The red arrows indicates _in_ and _out_ ways to the stations.

The main loop, in blue, is a **ring** from where carts will be extracted according to their destination address. This **ring** is the basic cell of a ByteCart network. We will later use the term **ring** to designate a loop from where carts can be extracted to go to their destination station.

A ring can hold up to 15 stations, from number 1 to 15. All stations must be in the same network, in this example we chose the network 1.1.0: all stations have an address of the form 1.1.X, from 1.1.1 to 1.1.15.

We designed a basic circular line : any cart entering the ring and turning clockwise will be routed to the right station.

We will see in the [next tutorial](https://github.com/catageek/ByteCart/wiki/Step-2-:-Connect-rings-together) how to extend this concept to improve our network.