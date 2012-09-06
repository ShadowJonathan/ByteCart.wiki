This howto will guide you to build a router (the blue square on the design map). Each track must be doubled in each direction from a router to provide a way in and a way out.

![Router](http://img827.imageshack.us/img827/3765/20120517114516.png)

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

![Step 5](http://img801.imageshack.us/img801/8904/20120517113703.png)

# Step 5b:
Cover the BC8010 sign with block and rail.

![Step 5b](http://img19.imageshack.us/img19/2208/20120517113819.png)

# Step 5c:
Repeat 5a and 5b steps for each side (with distinct track address). The router should look like this :

![Step 5c](http://img109.imageshack.us/img109/760/20120517113919.png)

# Step 6:
Put a double chest 3 blocks above the central torch. The orientation of the double chest does not matter.

![Step 6](http://img821.imageshack.us/img821/4066/20120517114152.png)

# Step 7:
Put fences to prevent carts from getting out of the rails.

![Step 7](http://img827.imageshack.us/img827/3765/20120517114516.png)

# Step 8:
[Fill the routing table](https://github.com/catageek/ByteCart/wiki/Howto-:-Filling-a-routing-table)

# Optional (step 9 and 10) : Build optional congestion-control system
The router provides a busy line to indicate when a cart has entered the router. The busy line is triggered for 2 seconds, which is barely the time taken by a cart to be processed. This busy line can be used to prevent other carts to enter the router while it is busy. For example, carts can be deviated to a delaying loop and come back later.

# Step 9:
Dig 2 blocks on the right of the BC8010 sign and put a button there. Repeat on each direction of the router.

![Step 9](http://img594.imageshack.us/img594/2793/20120517114937.png)

# Step 10:
The 4 buttons in each direction will be activated simultaneously for 2 seconds each time a cart enters the router, but with a small delay to let one cart enter the router. All the carts behind him will be deviated in a delay loop, for example. Bytecart does not provide a way to delay carts, but provides only a way to avoid several carts entering the router while processing the path determination. Deviated carts can make a loop to try to enter the router later.

![Step 10](http://img196.imageshack.us/img196/6894/20120517114853.png)