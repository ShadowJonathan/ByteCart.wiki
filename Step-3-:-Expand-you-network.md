In the [previous tutorial](https://github.com/catageek/ByteCart/wiki/Step-2-:-Connect-rings-together) we saw how to build a simple network around a central router.

Routers have visibility on the topology of the network, so they can "see" networks that are not attached to them. We will use this feature to add rings.

## Build

First check that "updaters" cart are destroyed or stopped. Let's build a new router in the West of the Westerly ring and plug it to the ring. Build some rings around the new router. On each sign, leave 4th line blank.

![step 3](http://catageek.free.fr/bytecart/pictures/2017-03-24_22.10.43.png)

## Configure

We must (re)configure the 2 routers to tell to each other about the new network(s) reachable.

From the ring 0 (the free side of the first router), run **/bcupdater region 1** and right-click on a cart and launch it in the network. Wait until all rings have been crossed by the cart. Repeat with **/bcupdater local 1** (for this command, you can start from any ring, not necessarily ring 0). It's done.

## Test

Now any cart entering the network at any point (driving left) will reach its destination, possibly using a succession of routers to go to right direction until reaching a router directly attached to its destination ring. Routes values are configured in chest to reflect the position of each ring relative to the router holding the chest.

Pick up an a destination address on BC9001 sign and test with a storage cart and the well-known command **sendto**. Test with command **mego** for travelling yourself in a cart.

## Lesson

Each time we want to add a new ring with up to 255 stations to an existing network we must:
* stop or destroy updaters cart
* build a router (if needed) and attach it to an existing ring 
* build and attach some new rings to the new router
* configure all with **bcupdater**

When building an additional router to a network, we add the possibility to plug up to 3 new rings in it (up to 765 stations). We can expand the network by adding routers at the edge of the network, building 3 rings on each of it,  then building 3 routers and 9 rings, etc.

It is important to understand that you can build and plug a router safely on an existing ring : It will not break anything. There are constraints on the creation of rings:

* each router can attach up to 4 rings
* each ring of the network must be attached to one or more routers
* there is a maximum of 2047 rings a router can manage : this limit defines what is called a _region_ in ByteCart terminology. **You can't have more than 2047 rings** in a single region: to have more rings, you must build another region and connect the 2 regions together through a backbone network.

From this we learn that we are not limited in quantity for routers, but we are limited to 2047 rings, meaning that the last station address we can use is 1.2047.255 (giving 521.985 possible stations in a single region...).

With this principles, we are able to build up to 2047 rings and connect them together with any numbers of routers.

Here is an example of what we can do with several regions containing each several rings:

![sample world](http://catageek.free.fr/bytecart/sample_world.jpeg)
Routers create connectivity between rings, so you must multiply routers to improve connectivity, optimize pathfinding algorithm and shorten trips.

A little word about the **bcupdater** command: this command sets a cart as an _Updater_. An Updater is a special cart that configures permanently a region. It is safe to make it start from ring 0 and let it run until timeout. You can have as many updaters as you want in your network (at the price of small memory usage), but only one in each category (region 1, local 1, region 2, etc.). Updaters loose their property after a timeout depending on the size of the network.

A last thing to do is to build a recycling ring for the region where all garbage carts will go. You already have heard about it: it's ring 0, the spot from where updaters carts are launched. See this [Howto](https://github.com/catageek/ByteCart/wiki/Howto-:-The-recycling-ring) to put one or several recycling rings in place.

In this tutorial we learn how to have up to 521.985 stations connected by linking together up to 2047 rings with routers in what is called a region and we set up one or several recycling rings. We learned how to use **bcupdater** to maintain the configuration of the network.

In the next [tutorial](https://github.com/catageek/ByteCart/wiki/Step-4:-Put-everything-together) we will see how to connect several regions together.