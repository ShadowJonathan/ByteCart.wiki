#usage

This command is used by administrators to configure the network.

# Synopsis

**`bcupdater region|local n`**: creates an updater for region 'n'.

**`bcupdater reset_region|reset_local n [full]`**: creates a reset updater for region 'n'.

**`bcupdater backbone`**: creates an updater for the backbone.

**`bcupdater reset_backbone [full]`**: creates a reset updater for the backbone.

# Description

This command designates an empty storage cart as an updater. Updaters are special carts used by ByteCart to configure the network. This command works only if there is at least one router in the network.

To configure a network, commands must be launched in this order:
* `bcupdater region n` then `bcupdater local n` in each region.
* `bcupdater backbone` in the backbone if you have a backbone network.

To use this command, go to a possible launching spot (see below), type the command and right-click on an empty storage cart.

# Launching spot

**During first configuration, updater will configure the ring from where it is launched as ring 0** (or region 0 in the case of a backbone updater). You must carefully choose the first launching spot since it is near it that you will build the garbage collector or make connection with other regions. **If unsure, choose a ring that will not have stations plugged in and connected to only 1 router.**

If you did not launch the first updater from the spot where there will be the garbage collector, or want to change the location of the garbage collector, you must perform a **full** reset (see below) before retrying.

Subsequently, updaters created after configuration completion must follow these requirements:

* Local updaters may be launched from anywhere in the region considered, or from anywhere in the backbone.
* Region updaters must be launched from outside the region.
* Backbone updaters must be launched from outside the backbone.

'outside' means the first ring that is not in the perimeter. Ring 0 (for a region) and region 0 (for the backbone) are always considered 'outside', so the preferred launching spot are ring 0 (for region updater) and region 0 (for backbone updaters). **If unsure, launch updaters from the first launching point near the garbage collector**.

# Completion

An updater has completed its configuration if it has run through all the entries of all routers, and through all entire rings. Additional travels may be required, sometimes doing until 3 times the same travel. Unless you know what you are doing, keep updater running until automatic timeout (when timeout is reached, the updater will go to the garbage collector).

* Local and region updaters go in all rings of the region they are attached to.
* Backbone updaters go in all backbone link of the backbone network.

The network is generally not usable until initial configuration is done.

After initial configuration, it is safe to launch again updaters if an update was done in the tracks: updaters respect existing configuration if it is consistent. 

# Interruption

Interruptions are transparent for updaters. You may even delete a running updater and launch a new one (from launching spot) to finish the job. It will keep work done and reinitialize unfinished jobs, at the cost of time spent to reanalyze the situation.

# Reset updaters

Updaters with type prefixed with reset (reset_region, reset_local and reset_backbone) will cancel all configuration done in the considered perimeter:

* Region reset updaters will erase all routes registered of the region (except route to ring 0).
* Local reset updaters will erase malformed address on BC9XXXs. 
* Backbone reset updaters will erase all routes describing interconnection between regions (except route to region 0)

After a simple reset, stations address, ring and region numbers are preserved, but a region updater (or a backbone updater in the backbone case) must be launched to recreate routes.

# Full reset
By adding the option **`full`**  to the command when creating a reset updater, a deeper reset is done:

* Region reset updaters will erase ring numbers on BC8010 signs of each router of the region.
* Local reset updaters will erase address on BC9XXXX signs. 
* Backbone reset updaters will erase region numbers on BC8020 signs of each router of the backbone.

After a full reset, the network is restored to factory default configuration and must be entirely reconfigured. **All station address are lost**, and BC701X signs must be rewritten manually.

# Timeout
All updaters have a timeout of twice the time spent to configure the network, starting from the time of the last write operation performed. If the updater took 1 hour to update the network, it runs for 2 hours and is deactivated if no write operation was done during this time.

# Permission

bytecart.bcupdater