# Network Setup

###### Disclaimer
There are features and systems listed in this wiki that are not yet implemented or made look in [roadmap](https://github.com/users/ToasterOvenDev/projects/1/views/4) to see what's actually done.

## Wired

### Network Topology

###### Introduction

There are many ways to set up your network physically, but this section will talk about the way I personally went about it.

First, I made a what's called a logical topology[₁](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#logical-topology), these[ₑₓ](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#examples) are the plans I use to visualize building the network. We'll get on to the second example later and refer back to the first example when talking about BNP addressing. [This website](https://isoflow.io) could help with the making of the topology (click on the playground).

###### Physical setup

Then, to start the physical setup, I dug 3x3 tunnels underground that act as a way for my wires to access the different endpoints[₃](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#examples). I also suggest the [cable facades mod](https://www.curseforge.com/minecraft/mc-mods/cable-facades), if it's available on your version.

Next is completely optional and only really good if you're on a server or world where you can't trust other players, but you don't actually keep routers close to the endpoints. You keep them in a building only you have access to, and connect them accordingly (much like a real network). This way only wires are exposed and it becomes easy to both protect and fix if something goes wrong. You can do this by making "racks" of devices; the minimum distance to still connect devices with modems is 2 blocks, which, yes, can eventually make the building quite large, but it can be worth it for better security. Another option is to make more smaller ones closer to certain groups of endpoints.

###### BNP Addressing

Once you have your ISP building(s) complete (if you decided to build it) you need to wire up the devices according to the topology you made, and then you need to make a BNP addressing scheme. In my network, you don't actually need to follow any real addressing scheme like in real life; you just need 4 numbers separated by '.' like so '192.168.1.1', but if you wanted to, you could also use something like '5649.4987.2135.6781' or '1.4.9.7', but personally, I prefer to follow normal IP conventions like the first example.

To teach how I made an addressing scheme, we'll look at the Small Network Topology [here](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#examples) 

To make it easy to visualize, I put my addressing scheme in a table like so:

`Device Name               BNP Address`

`ROUTERS                              `

`Central Router            10.10.10.0 `

`Main Network Router 1     10.10.10.1 `

`Main Network Router 2     10.10.10.2 `

`Office 1 Router           10.10.10.3 `

`Office 2 Router           10.10.10.4 `

`Office 3 Router           10.10.10.5 `

`Office 4 Router           10.10.10.6 `

`Office 5 Router           10.10.10.7 `

`Office 6 Router           10.10.10.8 `

`Office 7 Router           10.10.10.9 `

`SUBNETS                              `

`Office 1                  192.168.1.0`

`Office 2                  192.168.2.0`

`Office 3                  192.168.3.0`

`Office 4                  192.168.4.0`

`Office 5                  192.168.5.0`

`Office 6                  192.168.6.0`

`Office 7                  192.168.7.0`

`OFFICE 1 DEVICES                     `

`PC-1                      192.168.1.1`

`PC-2                      192.168.1.2`

`PC-3                      192.168.1.3`

`Server                    192.168.1.4`

Routers automatically generate their BNP address by first using '10.10.10.' and then attaching their computer ID on the end, so when you start to set up devices, you don't need to set their BNPs if you don't care that their BNPs are all on the same subnet[₂](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#subnet).

To learn more about routers, head [here](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#routers)

You may have noticed that switches don't have an BNP address in the table. This is because switches are as lightweight and simple as possible in my network, and all they do is learn about attached devices and forward traffic based on their routing table.

###### Central Routers

Central Routers can be useful for simpler set up with the trade off of more work, the central router will need to know where **all** subnets are.

Meaning in our Small Network example, the central router will know where all the office subnets are (192.168.1-7.0). On the *left* port, the central router will know to send traffic destined for 192.168.1-3.0. For the 192.168.4.0 subnet, it knows that the network is connected directly on the *back* port, and finally, for subnets 192.168.5-7.0, it knows to send it out the *right* port.

If you have a network that is simply too big to have one central router, you could make a [Central Network](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#central-network-topology-example). A central network still has a true central router, but sometimes that central router can be overloaded, so you make it so that more chatty networks are grouped together. 

Let's say in our example that cities 1,2 and 5 generate much more traffic with each other than they do with any of the other cities, they do not send much traffic to cities 3,4,7, and generate normal traffic to city 8 and 6 we could easily group them on one side of our central network that way our central router isn't keeping the entire network load on it's back.

As for other routers that are not central routers, they need to know all subnets that come behind them (behind meaning relative to the central router) and have a default route pointing toward the central router or network (This applies to central networks, too, with all routers pointing to the true central router)

Devices set up

[Routers](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#Routers)

[Switches](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#Switches)

[Clients](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#Clients)

[Servers](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#Servers)

#### Examples
 
###### Small Network Topology Example

<img width="418" height="271" alt="Small Network Example" src="https://github.com/user-attachments/assets/3fe7b7c7-fed0-44f0-9a16-a86a758055c4" />

###### Central Network Topology Example

<img width="420" height="237" alt="Central Network Example" src="https://github.com/user-attachments/assets/b6ecc3f4-5318-48de-bdb0-80e6599f3653" />

### Routers

#### Introduction

Routers are definitely the most complex devices you can set up in the BNP network, and it may be confusing when setting up more complex systems such as RDP, NAT, and DLR (RDP, NAT, and DLR are not implemented on Stable Version)

#### Basic Set up

###### Desc

This section tells what you need to set up for the router to work with the least amount of setup possible.

###### BNP

First, to start the setup, you must enter the default password 'Admin'. Sometimes, the display asking for the password is overwritten, but entering the password still works fine.

The router's BNP address is already set up by default as 10.10.10.(computerID) Ex. computer 1 will have 10.10.10.1.
Important Note: Routers learn subnets automatically, but learning the Main Router Subnet (10.10.10) would mess certain routes up, so they are ignored. If you want to change the subnet that the router's ignore you can edit the router file and change the variable routerNet to whatever you want.

Routers will discover the directly connected devices; switches are invisible to the router's routing table, so devices connected to a switch are seen as directly connected by the router.

If RDP is not enabled, you need to add routes manually (and set a default route if it's not a Central Router), to know what routes to add, refer back to your logical topology.

And with that, your router should be set up with the least amount of configuration possible for now.

##### RDP

The Route Discovery Protocol is a way that routers can "talk" to each other and learn each other's routes.

###### Step 1
To start setting up RDP, first enable it on the router. You can enable full mode which will make the router both send replies to requests and read the data sent in the RDP Hello packets. You can also enable a listen mode where they will ignore requests to send their routing tables, but still read the data sent in RDP Hello packets when it sends it's own RDP requests.

Why would I want listener mode?

RDP is a simple implementation of it's real life counterparts, and it has no way to verify if routes are actually working, sometimes you need a router to not send it's routing information because it's a central decision making router that most routers point to with default routes, so telling the neighboring routers that it know where everything is wastes bandwidth and storage on computers.

###### Step 2
Then you need to set the ports that RDP will send updates out of.

For example, the Small network's Office 1 Router would only send updates out of the front port, while the Main Network Router would send updates out of its front, back, left, and right ports. In an actual network, you most likely wouldn't even enable RDP on an endpoint router like the Office 1 Router, since it would only know its network's subnet, and setting up RDP would be more work than just telling the connected Main Network Router about the subnet.

##### DLR

Denial of local routing is a way that you can implement security on routers so that unauthorized networks can't access sensitive networks. This is a very simple implementation of the real life technology of ACL's.

###### Step 1
Add subnets or hosts to the deny list

Subnet example: 192.168.1.0 (any address that matches up until the 0 will be denied)
Host example: 201.200.10.1 (Only this specific address will be denied)

###### Step 2
Enable the deny list as either a whitelist or a blacklist

Important Note:
Make sure you add the connected subnets to the deny list if you use it as a whitelist, example Office 2 router needs to have 192.168.2.0 in their deny list if they add a whitelist DLR, and if you want the router to respond to HELLO's then you must also add the connected router subnets in the example Office 2 router would add 10.10.10 to the deny list to respond to HELLO's
Vise versa for Blacklist, make sure NOT to add the connected subnets

###### Step 3
Now that you have your DLR set up and made sure that you're not denying all connectivity to the connected subnets you can enable it, to do this you must choose to deny by either source or destination address

###### source blacklist example

We want to deny traffic from Office 1 to Office 2, we put the deny list on Office 2 router because we want to stop Office 1 from reaching Office 2 without cutting them off from the entire network

First we need to add the office 1 subnet to the Office 2 router 'add 192.168.1.0'

Next we need to tell the router that the deny list we built is a blacklist 'blacklist'

Finally we enable the deny list by telling the router to deny entries in the deny list by source 'deny src'

`add 192.168.1.0`

`blacklist      `

`deny src       `

###### source whitelist example

We want to only let Office 7 communicate with Office 3, we apply these commands to the Office 3 router because we don't want Office 7 to lose connectivity to the other networks, just making it the only network able to communicate with Office 3

First we need to build the deny list, we have to make sure the router can still detect the hosts in Office 3 by allowing the Office 3 subnet 192.168.3.0 and then we need to allow the router detect the Main Network and vise versa by allowing the router network 10.10.10.0 finally we need Office 7 to be able to pass through the router by allowing 192.168.7.0 'add 192.168.3.0' 'add 10.10.10.0' 'add 192.168.7.0'

next we tell the router that the deny list is a whitelist 'whitelist'

Finally we enable the deny list by telling the router to allow entries in the deny list by source 'deny src'

`add 192.168.3.0`

`add 10.10.10.0 `

`add 192.168.7.0`

`whitelist      `

`deny src       `

###### destination blacklist example

We want to stop employees in Office 5 from accessing the game servers that exist in Office 4, we apply this to Office 5 to waste as little bandwidth as possible

First we need to add the office 4 game server to the Office 5 router 'add 192.168.4.14'

Next we need to tell the router that the deny list we built is a blacklist 'blacklist'

Finally we enable the deny list by telling the router to deny entries in the deny list by destination 'deny dst'

`add 192.168.4.14`

`blacklist      `

`deny dst       `

###### destination whitelist example

We want to only let Office 6 communicate with Office 1, we apply these commands to the Office 6 router because we want to save as much bandwidth as possible

First we need to build the deny list, we have to make sure the router can still process/forward broadcast packets so we must add 0 to the denyList, we also need it to process it's own packets so we have to allow the subnet to be reached by adding 192.168.6.0 to the deny list and finally we add Office 1 to the deny list so Office 6 can reach them 'add 0' 'add 192.168.6.0' 'add 192.168.1.0'

next we tell the router that the deny list is a whitelist 'whitelist'

Finally we enable the deny list by telling the router to allow entries in the deny list by source 'deny dst'

`add 0`

`add 192.168.6.0 `

`add 192.168.1.0`

`whitelist      `

`deny dst       `

##### NAT

###### Step 1
change the default BNP to something that does **NOT** include "10.10.10" as the subnet, this is because routers explicitly ignore the 10.10.10 subnet when learning routes since they can be connected to routers on more than one port, and could mess up the routing table

###### Step 2
Enable NAT, duh.

###### Step 3
You **MUST** define all ports as either an inside port or an outside port, port being a side that has a modem connected, if you skip this step the NAT translations will never take place and could ruin connectivity

### Switches

Switches are like really primitive Routers, they know directly connected devices and how to route traffic, but to keep them lightweight they act invisible to any logic that any other devices do.

Switches are decently simple to set up and most of their commands are for debugging and troubleshooting, 'clear' and 'show' are commands that won't often be used unless you're changing/removing devices connected to the switch, 'defaultroute' is the only command you need to set up as long as you're turning the switch on last, you need to provide it with the side to send unmatched traffic and the channel of the router or switch connected on that side, if you didn't turn on the switch last you also should run the 'discover' command which will send out the switches hello packets to discover connected devices

Switches try to save as much bandwidth as possible and also try to be as fast as possible while still not being reckless so they don't send out periodic hellos, and there is no need to set up any more after the switches know about all connected devices since switches already share their routing tables with each other automatically

### Clients

Clients don't need much set up at all, and if you're using ToasterOvenOS it become trivial to set up a client.

Once you set an IP for a client they are completely set up and have full functionality with the rest of the network

### Servers

Servers have varied levels of set-up difficulty and because they have so much variability there is a page for setting up each server [here](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Servers)

All servers will need an BNP address and if you want to follow my addressing conventions it should follow the 201.200._._ format, but obviously if you want to attach the server to a network that already has a subnet it can't follow this convention

## Wireless

Wireless is extremely primitive compared to the wired network at the current moment, but that is planned to be fixed once I have the wired network where I want it to be.

### Clients

Wireless clients have the same functionality as the wired client and is also set up once you add a BNP.

A ToasterOvenOS wireless version does not exist right now.

### Cell Towers

Cell Towers are kinda like routers, but wireless, they don't require much set up and they won't have a DLR or RDP since they should ALWAYS be directly connected to a Router and once I have the wireless network complete and integrated into the wired network all Cell Tower addresses should be 10.10.ComputerID.1 since they use NAT and the entire Wired network will have to know where each Cell Tower is on their side of the central router if not where ALL Cell Towers are. 

# Glossary

#### Logical topology
Simplified view of a network that only takes connections into consideration and not actual real-world locations, used for plans and troubleshooting problems in real life. In my case, I just used it for planning.

#### Subnet
In real life, this is a complicated thing that just makes it easy to route things. In my network, subnets are just the first 3 numbers in the BNP address.
ex. the subnet of 192.168.34.14 is 192.168.34

#### Endpoint
A endpoint is where users interact with the network, this is usually a computer, but it can also be a server. A endpoint router is just the router that endpoints are directly connected to. ie. the Office 1 router in the example
