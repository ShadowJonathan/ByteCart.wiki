We saw in the previous tutorial how to build a basic circular line with up to 15 stations.

There are some cases where building a cicular line is not the solution. If our network is very large, but the main traffic is concentrated on a specific area, there is no need to go through all the line to manage a local traffic.

In this case, we would like to have a main ring to dispatch local traffic, with the possibility to go to remote stations when needed. This is where ByteCart defines the concept of **extended ring**.

Consider the construction below:

![Extended ring](http://imageshack.us/a/img7/5397/20121028151032.png)

On the right we have our ring of the previous tutorial. We removed station 1.1.4 (please do the same, keep only stations 1.1.1, 1.1.2 and 1.1.3 on the right).

On the left we have a new ring with 4 stations 1.1.4 to 1.1.7.

On the link, the light wood block indicates the location of a [BC9000](https://github.com/catageek/ByteCart/wiki/BC9000) sign. The dark wood block (on  the left ring) indicates the location of a [BC9004](https://github.com/catageek/ByteCart/wiki/BC9004) sign with 1.1.0 on the 4th line. Please note the position of the rails when levers are off.

The blue line designates the main ring, the green light designates the extended ring. Any cart entering this network (clockwise) will go through the main ring and may go to the extended ring only if needed, otherwise it will stay in the main ring.

Main ring and Extended ring(s) follow the same constraints: they may hold **together** up to 15 stations in the same network (1.1.0 in the example)

Moreover, extended ring must follow the constraint of subnetting: station address must be consecutive (1.1.1, 1.1.2 and 1.1.3) and must be aligned with the number of stations the extended ring can hold. For example, a BC9004 defines a 4-station extended ring that can hold stations in the range **0**-3, **4**-7, **8**-11 or **12**-15 (0, 4, 8 and 12 are multiples of 4). Please note that the range 0-3 is in fact 1-3 since there is no station "0".

In this example, the BC9004 with address 1.1. **0** defines the extended ring **0**-3, which in fact hold stations 1.1.1, 1.1.2 and 1.1.3.

Extended rings are used to attach a small set of stations to a near network.

It is possible to nest extended rings : an extended ring can be attached to another extended ring. The constraints of maximum number of stations is still applied : You can't have more than 15 stations in your network.

Here is an example where the left ring of the previous example becomes an extended ring defined by a BC9008 with address 1.1. **0** defining the range **0**-7 and holding stations 1.1.1 to 1.1.7, with, attached to it, the extended ring previously defined.

Please note that nesting extended rings implies to include all address of nested rings : the BC9008 must include the station address that the nested BC9004 holds. In this example, the BC9008 includes all stations from 1 to 7, and the BC9004 includes all stations from 1 to 3. Scope of BC9004 is included in the scope of BC9008, so this is correct.

At the end of this tutorial we know that 15 stations numorotated 1 to 15 can be built on a simple network using rings. Extended rings and nested extended rings can help to group stations together apart from the main ring.

In the [next tutorial](https://github.com/catageek/ByteCart/wiki/Step-3-:-Connect-rings-together), we will see how to connect together several rings with up to 15 stations each to build a bigger network.