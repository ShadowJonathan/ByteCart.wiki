### Abstract
A subtrack is an extension of a [track](https://github.com/catageek/ByteCart/wiki/Tracks) leading to a group of [stations](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign). It allows an economy of time and material to build the railroad, since the main track can be optimized to go straight from one router to another, leaving subtracks for local traffic.

### Definition
To make subtracks, you need first to choose a group of 2, 4 or 8 consecutive free station [address](https://github.com/catageek/ByteCart/wiki/Address) in the [subnet](https://github.com/catageek/ByteCart/wiki/Subnets) corresponding to the track. Subtracks address are aligned with their respective length in term of address range, so you must align the first address of the subtrack with a multiple of its size.

_example_:
a 4-station subtrack will be aligned on 0, 4, 8 or 12 station address, giving 4 possible 4-station subtrack in a single track :
* from XX.YY.1 to XX.YY.3 (the first address is not XX.YY.0 because XX.YY.0 is not a valid station address)
* from XX.YY.4 to XX.YY.7
* from XX.YY.8 to XX.YY.11
* from XX.YY.12 to XX.YY.15

You must put signs under the intersection to create a subtrack:

* [BC9002](https://github.com/catageek/ByteCart/wiki/BC9002) creates a 2-station subtrack
* [BC9004](https://github.com/catageek/ByteCart/wiki/BC9004) creates a 4-station subtrack
* [BC9008](https://github.com/catageek/ByteCart/wiki/BC9008) creates a 8-station subtrack
* [BC90016](https://github.com/catageek/ByteCart/wiki/BC9016) allows the deviation of the traffic of the whole subnet.

The sign will hold the address range of your subtrack.

In our exemple, to create a 4-station subtrack leading to stations XX.YY.8 to XX.YY.11, we would put a BC9004 under the intersection with XX.YY.8 on the 4th line (replace XX and YY by the real region and track numbers)

### Partition
You may define several subtracks of distinct size to create a partition of the subnet of the track.

Here are some examples of partitioning:
* 8-station subtrack from stations #1 to #7, and another 8-station subtrack from stations #8 to #15

or
* four 4-station subtracks as in the example above

or
* 2 8-station subtracks from stations #1 to #7, and from #8 to #15, themselves partitioned in two 4-station subtracks (Tree subtracks)

or
* 8-station subtrack from #1 to #7 and two 4-station subtracks, from #8 to #11 and from #12 to #15, respectively (Mixed subtracks)

### Howto
When designing you physical network, identify groups of stations that could be addressed together. Instead of having all theses stations directly on your main track using several sequential single station sign [BC9001](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign), you can put a subtrack sign to extract carts going to these stations and extract them later individually with single station sign [BC9001](https://github.com/catageek/ByteCart/wiki/BC9001-or-station-sign).

Using subtracks, you will save travel time since you don't need to have all your carts on the main track to go individually to each station to check if their destination address matches, but instead you will check a wild range of address in a single block and will distribute local traffic to a secondary subtrack network.