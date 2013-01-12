### Abstract
The BC9001 sign is the sign dedicated to stations in the network.

### Function
This sign is placed under the rail and reads the destination of all carts passing above it. When a cart passes above it, if the destination address ofthe cart matches exactly the address on line #4 of the sign, BC9001 sign powers a "station" lever placed on its left or its right, otherwise it unpowers it. The signal given by the lever can be used to change a rail intersection to extract the matching cart and send it to the station.

If the first cart is the head of a train, all subsequent carts passing above BC9001 before the _[train time slot](https://github.com/catageek/ByteCart/wiki/Train-time-slot)_ timer expiry will follow the head of the train without address evaluation: the "station" lever will be maintained in its position. Each cart of the train will reset the _train time frame_ timer. After expiry of the _train time slot_ timer, BC9001 will operate normally and evaluate destination address of carts to come.

### Input and output

**_Outputs_**

* Direction lever (mandatory)
* Section occupancy, or "red light" (optional)

**_Inputs_**

**All inputs are optional.**

* counter from BC7002 (cart detector)
* busy line, or "occupied" signal

### Anti-collision feature
Associated with a [BC7002](https://github.com/catageek/ByteCart/wiki/BC7002) sign, BC9001 can optionnaly deliver a "red light" signal when a portion of track between it and the BC7002 is not free of cart. The "red light" signal will be powered if there is at least one cart on the portion of track between the BC7002 and the BC9001, and unpowered a short while after the last cart hast left the portion of track. The signal can be used to prevent carts leaving the station to enter the network in unsafe way. In other words, it can detect a free space slot in the circulation flow where a limited number of carts can be inserted. The further the BC7002 is upstream from BC9001, the larger the free space slot is, allowing more carts to be inserted.

There is a default timeout of 10 seconds before "red light" turns green, after last redstone pulse received from BC7002, to avoid lockage due to (rare) buggy behaviour.

### Busy station
BC9001 can take a optional "busy" signal as input. When "busy" signal is up, BC9001 will unpower the "station" lever and maintain it in this position until "busy" signal is off, thus preventing carts on the network to go to the station. "Busy" signal is ignored while a train passes above BC9001 to avoid to break the train.

"Busy" station may be used to avoid crowded stations, but be aware that carts prevented from entering the station will not stay in the network for an infinite time and will go to garbage collector after [TTL](https://github.com/catageek/ByteCart/wiki/TTL) expiry, so don't abuse of "busy" signal or you will loose material.

### Usage
BC9001 sign must be placed under a rail. At least a lever should be present on the left or on the right of the sign to command an intersection.

Optionnally a BC7002 can be placed upstream on the main track, with output connected on redstone dust on the left or the right block next to the sign, opposite to the "direction" lever. **Due to a bug you must use at least a 1-tick repeater to repeat the signal from BC7002**. "Red light" signal is available on a lever placed 2 blocks behind the sign.

"Busy" signal is an input. It is taken from redstone dust on the left or on the right block next to the "red light" output lever described above, i.e 2 blocks behind the 9001 sign and 1 block left or right.

### Syntax

Line #1 : Free

Line #2 : [BC9001]

Line #3 : Station name (will be used to make arrival annoucement)

Line #4 : the address of the station in the form XX.YY.ZZ

### Example

The blue line indicates the main track, the red line is the track to the station. Some blocks were removed for better visibility.

There must be redstone dust or a redstone torch on the block with the lever so that the rail changes position when the lever is ON. There is a redstone torch here, but it is not visible behind the block.

A simple station access without anti-collision or "busy" feature:

![BC9001 usage example](http://imageshack.us/a/img600/8351/20121028101423.png)

Here is the same example with all blocks:

![BC9001 usage example](http://imageshack.us/a/img607/4628/20121028101454.png)

A general view of full access with all features, way in and way out:

![BC9001 - full](http://imageshack.us/a/img844/7074/20121201140931.png)

Here a view of all input and output. "direction" lever is on the other side:

![BC9001 connectors](http://imageshack.us/a/img208/377/20121201140839.png)

View from oppsite side. From right to left:"red light" and "direction" output levers are visible, BC7001 sign is partially visible with BC7002 at a short distance:

![BC9001 view](http://imageshack.us/a/img827/5222/20121201141011.png)

A general view of a 5-cart train station (tutorial [here](https://github.com/catageek/ByteCart/wiki/Howto-:-A-station-for-5-cart-trains)). you can see the long redstone wire going to a BC7002 sign upstream.

![Train station](http://imageshack.us/a/img819/3282/20130111112437bis.png)