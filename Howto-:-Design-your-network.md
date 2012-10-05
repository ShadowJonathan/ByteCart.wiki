**Step 1**:

Make a map of your network on a sheet of paper. Draw the tracks and the intersections. Forget the stations for the moment, but be aware that each track can contain only 15 stations.

![step 1](http://img232.imageshack.us/img232/9713/networkstep1.png)

**Step 2**:

Number you tracks between each intersection, starting from 1. A track must not have the same number after crossing an intersection.

![step 2](http://img607.imageshack.us/img607/5162/networkstep2.png)

**Step 3**:

Place a track #0 somewhere on the edge of the network. This track will be used as recyclyng track for misaddressed carts.

**Step 4**:

Choose a region number for your network from 1 to 53. Let's say 1. In this example, all tracks have an address of the form 1.XX.0

![step 3](http://img849.imageshack.us/img849/692/networkstep3.png)

**Step 5**:

At each intersection, [build a router](https://github.com/catageek/ByteCart/wiki/Howto-:-Build-a-router). With region number 1, all address should look like 1.YY.0 on BC8010 sign.

![Step 5a](http://img839.imageshack.us/img839/1263/networkstep4.png)

**Step 6**:

Build your tracks and connect them to the routers. You should build double tracks with carts driving left. Tracks should end on a router or a U-turn. The track and all subtracks must form a loop.

Place [BC90XX signs](https://github.com/catageek/ByteCart/wiki/Signs) under the tracks to create stations or [subnets](https://github.com/catageek/ByteCart/wiki/Subnets). The simplest is to put [BC9001 sign](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign) to create stations. Remember that you should extract the cart from the main track, using BC90XX sign, before stopping it, to avoid to block the traffic.

Here is an example of track built between 2 routers. The numbers are the address that you must put on the 4th line of the corresponding BCXXX signs. In this example only one half of the main track - betwwen the 2 routers - is connected to stations, but you are free to use the other half to put stations. Please note that station 1.7.1 is missing for no special reason except careless mistake. Tracks must hold between 0 and 15 stations, here is a 14-station track:

![track design example](http://img832.imageshack.us/img832/3639/networkstep5.png) 

The main track links the left router to the right router. Note that the main and secondary tracks form a loop. On the main track, from left to right, you have :

1. a single station with address 1.7.8
1. a 4-station subnet "1.7.4" with address range 1.7.4 to 1.7.7
1. a 2-station subnet "1.7.2" with address range 1.7.2 to 1.7.3

The 4-station subnet is subdivided in two 2-station subnets. All stations in subnets have their own BC9001 sign. Each router have 3 or 4 BC8010, on this example only 1 is shown. Note that the BC8010 sign must have the address of the track (here : 1.7.0) on its 4th line.

**Step 7**:

[Fill the routing tables](https://github.com/catageek/ByteCart/wiki/Howto-:-Filling-a-routing-table) if it is not done yet.