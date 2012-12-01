This howto will guide you to build a router (the blue square on the design map). Each track must be doubled in each direction from a router to provide a way in and a way out.

This picture shows the router with arrows pointing to entries. Rings will be plugged there.

![Router](http://imageshack.us/a/img717/6634/20121201091854.png)

**IMPORTANT : Please note that carts must drive on left on double tracks when entering routers.**

# Step 1:
Create a 3x3x2 hole and put repeaters and redstone like in the picture below (**IMPORTANT : NORTH is upside**)

![Step 1](http://img443.imageshack.us/img443/1805/20120517112641a.png)

# Step 2:
Put 4 levers behind each block with redstone dust on it.

![Step 2](http://img842.imageshack.us/img842/6809/20120517112717.png)

# Step 3:
Cover the hole with blocks to create a platform where the rails will be put. Put boosters and rails

![Step 3](http://img829.imageshack.us/img829/2640/20120517113044.png)

# Step 4:
Put rails to create the path for carts to get out from the router.

![Step 4](http://img151.imageshack.us/img151/3131/20120517113404.png)

# Step 5a:
On one side, leave 2 blocks free and dig 2 blocks to put a BC8010. The address on the BC8010 sign must be the address of the track above it (ends with ".0"). On the picture, we can see that we are in region #5, and on track #1.

If you are currently building a backbone router, you must replace BC8010 with BC8020 sign, and use address of type x.0.0, for example 5.0.0.

![Step 5](http://img801.imageshack.us/img801/8904/20120517113703.png)

# Step 5b:
Cover the BC8010 sign with block and rail.

![Step 5b](http://img19.imageshack.us/img19/2208/20120517113819.png)

# Step 5c:
Repeat 5a and 5b steps for each side (with distinct track address, for example 5.2.0, 5.3.0 and 5.4.0).

If you are currently building a backbone router, address will be for example 1.0.0, 2.0.0 and 3.0.0.

The router should look like this :

![Step 5c](http://img109.imageshack.us/img109/760/20120517113919.png)

**If you don't want anti-collision system, jump to step 8 directly.**

# Step 6:
Put a lever beside the sign with redstone dust or torch on the block where it is attached to. Activation of lever must change the orientation of rails. Orientation of rails must be like on the picture when lever is off.  Build a track to link this one to the one on the left.

![Step 6](http://imageshack.us/a/img259/940/20121201083938.png)

The track seen from another point of view. Check where the track must attach and the orientation of rails.

![Step 6](http://imageshack.us/a/img842/5572/20121201083955.png)

Repeat on each side.

Your router should look now like this (North is up, all levers are off):

![step 6](http://imageshack.us/a/img542/8053/20121201084951.png)

# Step 7:
Put a lever like on the picture with redstone dust or torch on the block where it is attached to. Activation of lever must change the orientation of rails. Orientation of rails must be like on the picture when lever is off.

![Step 7](http://imageshack.us/a/img4/9306/20121201082320.png)

Repeat on each side.

Your router should look now like this (North is up, all levers are off):

![step 7](http://imageshack.us/a/img534/525/20121201085226.png)

# Step 8:
Put a double chest 3 blocks above the central torch. The orientation of the double chest does not matter.

![Step 8](http://imageshack.us/a/img10/9744/20121201091431.png)

Remove the blocks under the chest, they are on the picture only to illustrate. Your router is now ready. You can plug 1 ring on each side.

# Step 9:
[Fill the routing table](https://github.com/catageek/ByteCart/wiki/Howto-:-Filling-a-routing-table)