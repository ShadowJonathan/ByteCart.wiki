Let's begin with the most simple system Bytecart can manage.

Build a loop with rails, and put several stations with a booster rail with a block at the end of rail.

![Station](http://catageek.free.fr/bytecart/pictures/2017-03-24_21.23.06.png)

Please note that when levers (or buttons) opposite to the stations are powered off, rails are "left-curved" (when the crossing is seen as a 'T', the track turns left). For the purpose of this tutorial, I built a line but you can shape it as you want. On the picture below, Bytecart signs will be under wood blocks to see their location.

You must have something like this example with 4 stations (order of stations in the ring is not meaningful):

![Circular line](http://catageek.free.fr/bytecart/pictures/2017-03-24_21.23.44.png)

Since this network is too simple to use the autoconfiguration command, we will put address manually, but this is the last time we do it.

We will put [BC9001](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign) signs.

Under one of the wood block, put a sign with the 2nd line filled with [BC9001] string (with brackets) and the 4th line with the following address: 1.1.1. You should have a Bytecart notification on your screen.

![BC9001](http://catageek.free.fr/bytecart/pictures/2017-03-24_21.24.16.png)

Repeat on the second one (the order is not meaningful) with data: 1.1.2

And so on with other signs: 1.1.3 and 1.1.4.

### Time to test it !

Put a storage cart on a station and type command **/sendto 1.1.3**. Right click on the cart and make it leave the station. It will exit at station 1.1.3.

### Lesson to learn

The blue line indicates the main loop. Carts must run clockwise in this loop.

![Simple ring](http://catageek.free.fr/bytecart/pictures/simple_ring.png)

The main loop, in blue, is a **ring** from where carts will be extracted according to their destination address. This **ring** is the basic cell of a ByteCart network. We will later use the term **ring** to designate a loop from where carts can be extracted to go to their destination station.

A ring can hold up to 255 stations, from number 1 to 255.

We designed a basic circular line : any cart entering the ring and turning clockwise will be routed to the right station.

We will see in the [next tutorial](https://github.com/catageek/ByteCart/wiki/Step-2-:-Connect-rings-together) how to extend this concept to improve our network.