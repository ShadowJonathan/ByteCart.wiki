In this howto, we will see how to build a station to manage trains up to 5 carts.

**There is schematics for the 5-cart station [here](http://catageek.free.fr/bytecart/)**: 1 file for each orientation. A piece of redstone is missing in the hole behind the BC9001 sign, don't forget to put it back.

This station can receive trains with up to 5 carts, and make it start with a button.

This station can obviously receive standalone carts.

This howto is divided in 2 parts. First we will build the access to the station, then we will build the station itself with its platform.

![General view](http://imageshack.us/a/img819/3282/20130111112437bis.png)

## Access

![Step 1](http://imageshack.us/a/img812/1949/20130111114911.png)

![Step 2](http://imageshack.us/a/img266/147/20130111114820.png)

![Step 3](http://imageshack.us/a/img837/6852/20130111114548.png)

![Step 4](http://imageshack.us/a/img820/4353/20130111114454.png)

![Step 5](http://imageshack.us/a/img255/7384/20130111114358.png)

*EDIT*:please read "a line AND a torch"

![Step 6](http://imageshack.us/a/img651/649/20130111114147.png)

![Step 7](http://imageshack.us/a/img545/5052/20130111114027.png)

*EDIT*:This value of 40 blocks is empirical. By experience, a distance of 20 blocks is too small since we must have time to make the train leave the station if a cart triggers the detector when cancelling the start is no more possible. Benchmarking would be welcome.

![Step 8](http://imageshack.us/a/img163/7648/20130111113905.png)

![Step 9](http://imageshack.us/a/img819/8085/20130111113818.png)

![Step 10](http://imageshack.us/a/img839/3355/20130111113511.png)

## Station

![Step 11](http://imageshack.us/a/img831/1986/20130111113048.png)

![Step 12](http://imageshack.us/a/img210/2142/20130111113226.png)

![Step 13](http://imageshack.us/a/img163/1827/20130111113302.png)

![Step 14](http://imageshack.us/a/img195/2444/20130111112859.png)

![Step 15](http://imageshack.us/a/img822/874/20130111112605.png)

![Step 16](http://imageshack.us/a/img51/1121/20130111112437.png)

Other models can be built from this tutorial. Technically, there is no limitation on train length, except limitations required to avoid network congestion. If you plan to build a network for very long trains, you must scale it accordingly. The scaling parameter is the distance between a BC7002 detector and a BC9001 station: it must be long enough to detect a free window in the traffic to insert a long train.