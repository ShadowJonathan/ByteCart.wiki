Step 1:
Make a map of your network. Draw the tracks and the intersections. Forget the stations for the moment, but be aware that each track can contain only 15 stations.

Step 2:
Number you tracks between each intersection, starting from 1. A track must not have the same number after crossing an intersection.

Step 3:
Choose a region number for your network from 1 to 53. Let's say 1.

Step 4a:
At each intersection, [build a router](https://github.com/catageek/ByteCart/wiki/Howto-:-Build-a-router). Write down the 4 track numbers connected to the intersection and report them on corresponding BC8010 whith the region number chosen. With region number 1, all address should look like 1.YY.0 on BC8010 sign.

Step 4b:
Build your tracks and connect them to the routers. You should build double tracks with carts driving left. Tracks should end on a router or a U-turn. 

Step 5:
Fill the routing tables.

Step 6:
Place [BC90XX signs](https://github.com/catageek/ByteCart/wiki/Signs) under the tracks to create stations or [subnets](https://github.com/catageek/ByteCart/wiki/Subnets). The simplest is to put [BC9001 sign](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign) to create stations. Remember that you should extract the cart from the main track, using BC90XX sign, before stopping it, to avoid to block the traffic.