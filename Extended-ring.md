There are some cases where building a line is not the solution. If our network is very large, but the main traffic is concentrated on a specific area, there is no need to go through all the ring to go to a near station.

In this case, we would like to have a way to go faster to nearest stations, with the possibility to go to distant stations when needed. This is where ByteCart defines the concept of **extended ring**.

Consider the construction below:

![Extended ring](http://imageshack.us/a/img7/5397/20121028151032.png)

On the left we have one of our classic ring, that we will call now the main ring.

On the right we have a new ring with 4 stations, and no router between the two rings. this is the extended ring. Note that the rule of infinite loop is maintained, and that the loop includes the main ring. This is an essential condition.

On the junction, the light wood block indicates the location of a [BC9000](https://github.com/catageek/ByteCart/wiki/BC9000) sign. The dark wood block (on  the left ring) indicates the location of a [BC9004](https://github.com/catageek/ByteCart/wiki/BC9004) sign. Please note the position of the rails when levers are off.

**Note: Since release 2.0.1,rail orientation above BC9000 must be inverted and BC9000 can be replaced by a 2nd BC9004 to improve pathfinding.**

The blue line designates the main ring, the green light designates the extended ring. Any cart entering this network (clockwise) will go through the main ring and may go to the extended ring only if needed, otherwise it will stay in the main ring.

**The principle is having a BC90XX sign that opens an extended ring, and a second sign of the same type to close the extended ring.**

Main ring and Extended ring(s) follow the same constraints: they may hold **together** up to 255 stations in the same network (1.1.0 in the example)

Moreover, extended ring must follow the constraint of subnetting: station address must be consecutive (1.1.1, 1.1.2 and 1.1.3) and must be aligned with the number of stations the extended ring can hold. For example, a BC9004 defines a 4-station extended ring that can hold stations in the range **0**-3, **4**-7, **8**-11 or **12**-15, etc. (0, 4, 8, 12, etc. are multiples of 4). Please note that the range 0-3 is in fact 1-3 since there is no station "0".

In this example, the BC9004, if it was given the address 1.1. **4**, defines the extended ring **4**-7, which in fact hold stations 1.1.4, 1.1.5, 1.1.6 and 1.1.7.

[bcupdater command](https://github.com/catageek/ByteCart/wiki/Command-:-bcupdater) manages all this so you don't have to care about which stations go where, but you should know the constraints when building ExtRings.

Extended rings are used to attach a small set of stations to a near network.

It is possible to nest extended rings : an extended ring can be attached to another extended ring, providing that the child ExtRing is included in the parent ExtRing. The constraints of maximum number of stations is still applied : You can't have more than 255 stations in your ring including ExtRings.

For example an extended ring defined by a BC9008 with address 1.1. **0** defining the range **0**-7 and holding stations 1.1.1 to 1.1.7, can include a 4-station extended ring that will take 4 stations: either stations 0 to 3, either stations 4 to 7. Of course the group of station taken from the parent ring must be built in the child ring.