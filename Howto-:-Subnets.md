### Abstract
Subnets are a way to set groups of consecutive address in the same track.

### Definition
To make subnets, you need to choose a group of 2, 4 or 8 consecutive stations using dedicated signs. Subnets are aligned with their respective length, so you must align the first address of the subnet with a multiple of its size.

* BC9002 creates a 2-station subnet
* BC9004 creates a 4-station subnet
* BC9008 creates a 8-station subnet

_example_:
a 4-subnet will be aligned on 0, 4, 8 or 12 station address, giving 4 possible 4-station subnet in a single track :
* from XX.YY.1 to XX.YY.3 (and not XX.YY.0 because XX.YY.0 is not a valid station address)
* from XX.YY.4 to XX.YY.7
* from XX.YY.8 to XX.YY.11
* from XX.YY.12 to XX.YY.15

### Partition
You may define several subnets of distinct size to create a partition of the track.

Here are some examples of partitioning:
* 8-station subnet from 1 to 7, and another 8-station subnet from 8 to 15
* four 4-station subnets as in the example above
* 8-station subnet from 1 to 7 partitioned in two 4-station subnets (Tree subneting)
* 8-station subnet from 1 to 7 and two 4-station subnets, from 8 to 11 and from 12 to 15, respectively (Mixed subneting)

### Howto
When designing you physical network, identify groups of stations that could be addressed together. Instead of having all theses stations directly on your main track using several sequential single station sign [BC9001](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign), you can put a subnet sign to extract carts going to these stations and extract them later individually with single station sign [BC9001](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign).

Using subnets, you will save travel time since you don't need to have all your carts on the main track to go individually to each station to check if their destination address matches, but instead you will check a wild range of address in a single block and will distribute local traffic to a secondary network.