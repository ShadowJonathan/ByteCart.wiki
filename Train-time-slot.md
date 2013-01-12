The train time slot is a parameter that defines the maximum interval between 2 wagons of the same train.

Any cart following a cart, marked as a train or part of a train, within the time slot will be considered part of the train. Any cart that is not in betweentimes is not part of the preceeding train. All ByteCart devices are aware of trains and will not change position when a train is passing, possibly ignoring routing algorithm. Routing layer is resilient to these events and will put things right at next device, with possible delays in delivery.

If a wagon is accidentaly delayed, it is no more in betweentimes and the train may be eventually broken. The broken part will eventually turn zombie carts (i.e. with no destination) and will be discarded in garbage collector. In rare cases it will be wrongly delivered to a station if the destination address is accidentally valid.

The train time slot is 14 server ticks, about 0.7 sec (5,60 m at a speed of 8 m/s).

Be careful : a train or a cart can "catch" another train or cart if moving too close, leaving some possibility of "cart hijacking" in the network.

A station like the [5-cart train station](https://github.com/catageek/ByteCart/wiki/Howto-:-A-station-for-5-cart-trains) can be used to prepare a train before start, or receiving a train.