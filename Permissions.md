ByteCart uses PermissionsEx authorization model to manage access to signs and commands.

See the dump of the [permission file](https://github.com/catageek/ByteCart/blob/master/plugin.yml).

###Profiles

When building a staff to build and operate the network, the following organization can be put in place:

* Administrator(s) have the profile `bytecart.*`

Administrators are in charge of the general management of the network. They configure routers and rings.

* Subnetworkers have the profile `bytecart.subnetwork`

Subnetworkers are in charge of the design of the ring and its 255 stations. They can add and remove subnets.

* Helpers have the profile `bytecart.helper`

Helpers are in charge of small subnets, with up to 4 stations. They can help players to build their stations.