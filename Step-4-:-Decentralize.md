In the last tutorial we saw how to build a simple network around a central router.

Routers have visibility on the topology of the network, so they can "see" networks that are not attached to them. 

Let's build a new router and attach it to an existent ring on one side (1.1.0 for example), and to a new ring on the other side (1.5.0 for example). We must update the 2 chests, filling cell #6 with 64 items on both routers. Now network 1.5.0 is seen from the first router to the West (remember 64 = West), and from the second router to the West too. We must fill the second router's chest with information about existing networks : they are all on the East, so we must fill 2nd cell to 5th cell with 32 items.

Each time we want to add a new ring to an existing network we must:
* build a router (if needed) and attach it to an existing cell 
* attach the new ring to the router
* update all chests of all routers with new ring value
* fill (or update) the chest of the new router with new ring value

We will now focus on routers and enumerate their properties and constraints:
* each router can attach up to 4 rings
* each ring must be attached to one or more routers
* extended rings cannot be attached to routers
* there is a maximum of 53 rings a router can manage

From this we learn that we are not limited in quantity for routers, but we are limited to 53 rings, meaning that the last station address we can use is 1.53.15 (giving 795 possible stations).

With this principles, we are able to build any number of rings and connect them together with routers.

Routers create connectivity between rings, so you must multiply routers to improve connectivity, optimize pathfinding algorithm and shorten trips.