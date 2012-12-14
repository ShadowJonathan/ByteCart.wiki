In the [previous tutorial](https://github.com/catageek/ByteCart/wiki/Step-2-:-Connect-rings-together) we saw how to build a simple network around a central router.

Routers have visibility on the topology of the network, so they can "see" networks that are not attached to them. We will use this feature to add rings.

## Build

Let's build a new router in the west of the westerly ring (1.1.0) and plug ring 1.1.0 in it. Build a new ring (leave blank address on signs) in the west of the new router and plug it in the new router.

## Configure

We must (re)configure the 2 routers to tell to each other about the new network(s) reachable.

There are 2 ways to do that.

* Run **/bcupdater force** and right-click on a cart and launch it in the network. Wait until all rings have been crossed by the cart. It's done. Jump to "test" chapter.

* Make a manual update like explained below.

## Manual update

Ring 1.5.0 is seen from the first router in the West (remember 64 = West) at 1 ring of distance, and from the second router in the West too, at a distance of 0, so we put 1 (64+1=1) in the 6th cell of the chest of the first router, and 64 in the 6th cell of the other router. 

We must fill the second router's chest with information about existing rings : they are all in the East at distance 1, so we must fill from 2nd cell to 5th cell with 33 items (32 = East, + distance 1).

## Test

Now any cart entering the network at any point (clockwise) will reach its destination, possibly using a succession of routers to go to right direction until reaching a router directly attached to its destination ring. Routes values are configured in chest to reflect the position of each ring relative to the router holding the chest.

Test with a storage cart and the well-known command **sendto**. Test with yourself using command **mego** before riding a cart.

## Lesson

Each time we want to add a new ring to an existing network we must:
* build a router (if needed) and attach it to an existing ring 
* build and attach some new rings to the new router
* configure all routers with new ring routes

When building an additional router to a network, we add the possibility to plug up to 3 new rings in it. We can expand the network by adding routers at the edge of the network, building 3 rings on each of it,  then building 3 routers and 9 rings, etc.

A network with a dozen of rings (stretched to a line here) could look like this:

![network](http://img839.imageshack.us/img839/1263/networkstep4.png)

We will now focus on routers and enumerate their properties and constraints:
* each router can attach up to 4 rings
* each ring of the network must be attached to one or more routers
* there is a maximum of 53 rings a router can manage : this limit defines what is called a _region_ in ByteCart terminology. You can't have a ring with address 1.54.0 or more.

From this we learn that we are not limited in quantity for routers, but we are limited to 53 rings, meaning that the last station address we can use is 1.53.15 (giving 795 possible stations).

With this principles, we are able to build up to 53 rings and connect them together with any numbers of routers.

Routers create connectivity between rings, so you must multiply routers to improve connectivity, optimize pathfinding algorithm and shorten trips.

A little word about the **bcupdater** command: this command sets a cart as an _Updater_. An Updater is a special cart that configures permanently a region. It is safe to let it run permanently. The 'force' option allows the Updater to update the signs found on its way. Be careful when using option 'force' since it can make stations or networks unavailable until reaching a stable state. This option is useful to autoconfigure a network without knowledge of the topology. For everyday updates, don't use 'force'. You can have as many updaters as you want in your network (at the price of small memory usage). Updaters loose their property at restart of the server, or if they don't meet a router during more than 1 hour.

A last thing to do is to build a recycling ring for the region where all garbage carts will go. You already have heard about it: it's ring 0 of previous tutorial. See this [Howto](https://github.com/catageek/ByteCart/wiki/Howto-:-The-recycling-ring) to put one or several recycling rings in place.

In this tutorial we learn how to link up to 53 rings with routers in what is called a region and we set up one or several recycling rings. We learned how to use **bcupdater** to maintain the configuration of the network.

In the next tutorial we will see how to connect several regions together.