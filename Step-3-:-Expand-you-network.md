In the [previous tutorial](https://github.com/catageek/ByteCart/wiki/Step-2-:-Connect-rings-together) we saw how to build a simple network around a central router.

Routers have visibility on the topology of the network, so they can "see" networks that are not attached to them. We will use this feature to add rings.

## Build

First check that "updaters" cart are destroyed or stopped. Let's build a new router in the West of the Westerly ring and plug it to the ring. Build some rings around the new router. On each sign, leave 4th line blank.

![step 3](http://imageshack.us/a/img405/5303/20130112104655.png)

## Configure

We must (re)configure the 2 routers to tell to each other about the new network(s) reachable.

From the ring 0 (the free side of the first router), run **/bcupdater region 1** and right-click on a cart and launch it in the network. Wait until all rings have been crossed by the cart. Repeat with **/bcupdater local 1** (for this command, you can start from inside the new ring, not necessarily ring 0). It's done.

## Test

Now any cart entering the network at any point (driving left) will reach its destination, possibly using a succession of routers to go to right direction until reaching a router directly attached to its destination ring. Routes values are configured in chest to reflect the position of each ring relative to the router holding the chest.

Pick up an a destination address on BC9001 sign and test with a storage cart and the well-known command **sendto**. Test with command **mego** for travelling yourself in a cart.

## Lesson

Each time we want to add a new ring with up to 15 stations to an existing network we must:
* stop or destroy updaters cart
* build a router (if needed) and attach it to an existing ring 
* build and attach some new rings to the new router
* configure all with **bcupdater**

When building an additional router to a network, we add the possibility to plug up to 3 new rings in it (up to 45 stations). We can expand the network by adding routers at the edge of the network, building 3 rings on each of it,  then building 3 routers and 9 rings, etc.

A network with a dozen of rings (a line on the picture represents a 2-way track, a blue square is a router) could look like this:

![network](http://img823.imageshack.us/img823/1263/networkstep4.png)

It is important to understand that you can build and plug a router safely on an existing ring : It will not break anything. There are constraints on the creation of rings:

* each router can attach up to 4 rings
* each ring of the network must be attached to one or more routers
* there is a maximum of 53 rings a router can manage : this limit defines what is called a _region_ in ByteCart terminology. **You can't have more than 53 rings** in a single region: to have more rings, you must build another region and connect the 2 regions together through a backbone network.
* There is a maximum value for the diameter of a region (the longest route to cross the region) which is 15 routers crossed. You should avoid exceed this value.

From this we learn that we are not limited in quantity for routers, but we are limited to 53 rings, meaning that the last station address we can use is 1.53.15 (giving 795 possible stations).

With this principles, we are able to build up to 53 rings and connect them together with any numbers of routers.

Routers create connectivity between rings, so you must multiply routers to improve connectivity, optimize pathfinding algorithm and shorten trips.

A little word about the **bcupdater** command: this command sets a cart as an _Updater_. An Updater is a special cart that configures permanently a region. It is safe to make it start from ring 0 and let it run until timeout. You can have as many updaters as you want in your network (at the price of small memory usage), but only one in each category (region 1, local 1, region 2, etc.). Updaters loose their property at restart of the server, or after a timeout of 1 hour.

A last thing to do is to build a recycling ring for the region where all garbage carts will go. You already have heard about it: it's ring 0, the spot from where updaters carts are launched. See this [Howto](https://github.com/catageek/ByteCart/wiki/Howto-:-The-recycling-ring) to put one or several recycling rings in place.

In this tutorial we learn how to have up to 795 stations connected by linking together up to 53 rings with routers in what is called a region and we set up one or several recycling rings. We learned how to use **bcupdater** to maintain the configuration of the network.

In the next tutorial we will see how to connect several regions together.