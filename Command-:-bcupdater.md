# Synopsis

`bcupdater [region|local|reset_region|reset_local] [n]` : creates an updater for region 'n'.
`bcupdater [backbone|reset_backbone] : creates an updater for the backbone.

# Description

This command designates an empty storage cart as an updater. Updaters are special carts used by ByteCart to configure the network.

To use this command, go to a possible launching spot, type the command and right-click on an empty storage cart.

# Launching spot

* Local updaters may be launched from anywhere in the region considered, or from anywhere in the backbone.
* Region updaters must be launched from outside the region.
* Backbone updaters must be launched from outside the backbone.

'outside' means the first ring that is not in the perimeter. Ring 0 (for a region) and region 0 (for the backbone) are always considered 'outside', so the preferred launching spot are ring 0 (for region updater) and region 0 (for backbone updaters).

