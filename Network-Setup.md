# Network Setup

###### Disclaimer
There are features and systems listed in this wiki that are not yet implemented or made look in [roadmap](https://github.com/users/ToasterOvenDev/projects/1/views/4) to see what's actually done.

## Wired

### Network Topology

###### Introduction

There are many ways to set up your network physically, but this section will talk about the way I personally went about it.

First, I made a what's called a logical topology[₁](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#logical-topology), these[ₑₓ](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#examples) are the plans I use to visualize building the network. We'll get on to the second example later and refer back to the first example when talking about BNP addressing.

###### Physical setup

Then, to start the physical setup, I dug 3x3 tunnels underground that act as a way for my wires to access the different endpoints.

Next is completely optional and only really good if you're on a server or world where you can't trust other players, but you don't actually keep routers close to the endpoints, you keep them in a building only you have access to, and connect them accordingly (much like a real network), this way only wires are exposed and that becomes easy to both protect and fix if something goes wrong. You can do this by making "racks" of devices; the minimum distance to still connect devices with modems is 2 blocks, which, yes, can eventually make the building quite large, but it can be worth it for better security. Another option is to make more smaller ones closer to certain groups of endpoints.

###### BNP Addressing

Once you have your ISP building(s) complete, if you have decided to build it, either way, you need to wire up the devices according to the topology you made, and then you need to make a BNP addressing scheme. In my network, you don't actually need to follow any real addressing scheme like in real life; you just need 4 numbers separated by '.' like so '192.168.1.1', but if you wanted to, you could also use something like '5649.4987.2135.6781' or '1.4.9.7', but personally, I prefer to follow normal IP conventions like the first example.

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

In my network, you will almost always need a central router. This is because the way routers work, they don't share their routing table with neighboring routers in the current version; the central router will **have** to know where all subnets are. Meaning in our Small Network example, the central router will know where all the office subnets are (192.168.1-7.0). On the *left* port, the central router will know to send traffic destined for 192.168.1-3.0 for 192.168.4.0; it knows that the network is connected directly on the *back* port, and finally, for subnets 192.168.5-7.0, it knows to send it out the *right* port.

If you have a network that is simply too big to have one central router, you could make a [Central Network](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#central-network-topology-example). A central network still has a true central router, but sometimes that central router can be overloaded, so you make it so that more chatty networks are grouped together. Let's say in our example that city 1,2 and city 5 generate much more traffic with each other than they do with any of the other cities, but especially avoiding cities 3,4,7, and generating normal traffic to city 8 and 6 we could easily group them on one side of our central network that way our central router isn't keeping the entire network load on it's back.

In the future, I will add NAT to wired routers to make it less tedious to make a network.

As for other routers that are not central routers, they need to know all subnets that come behind them (behind meaning relative to the central router) and have a default route pointing toward the central router or network (This applies to central networks, too, with all routers pointing to the true central router)

To learn how to configure the devices look at their associated headings on this page

#### Examples
 
###### Small Network Topology Example

<img width="418" height="271" alt="Small Network Example" src="https://github.com/user-attachments/assets/3fe7b7c7-fed0-44f0-9a16-a86a758055c4" />

###### Central Network Topology Example

<img width="420" height="237" alt="Central Network Example" src="https://github.com/user-attachments/assets/b6ecc3f4-5318-48de-bdb0-80e6599f3653" />

### Routers

#### Introduction

Routers are definitely the most complex devices you can set up in the BNP network, and it may be confusing when setting up more complex systems such as RIP and DLR (RIP and DLR are not implemented yet)

#### Basic Set up

###### Desc

This section tells what you need to set up for the router to work with the least amount of setup possible

###### BNP

First, to start the setup, you must enter the default password Admin. Sometimes, the display asking for the password is overwritten, but entering the password still works fine.

The router's BNP address is already set up by default as 10.10.10.(computerID) Ex. computer 1 will have 10.10.10.1.

Routers will discover the directly connected devices; switches are invisible to the router's routing table, so devices connected to a switch are seen as directly connected by the router.

If RIP is not enabled, you need to add routes manually and set a default route if it's not a Central Router to know what routes to add, refer back to your logical topology.

And with that, your router should be set up with the least amount of configuration possible for now

##### RIP

The Routing Information Protocol is a way that routers can "talk" to each other and learn each other's routes.

###### Step 1
To start setting up RIP, first enable it on the router. 

###### Step 2
Then you need to set the ports that RIP will send updates out of. For example, the Small network's Office 1 Router would only send updates out of the front port, while the Main Network Router would send updates out of its front, back, left, and right ports. In actual RIP, you most likely wouldn't even enable RIP on an endpoint router like the Office 1 Router, since it would only know its network's subnet, and setting up RIP would be more work than just telling the connected Main Network Router about the subnet.

###### Step 3
Set a distance that the router will advertise its networks. For example, say I want to have a Central Router and I'm configuring a router that is 5 routers away from the central router, I would set my distance to 5, meaning the TTL (Time to Live) would be 5, and it would be 0 by the time the central router receives it and after processing the packet the central router will drop it preventing it from being sent to the other side of the network

##### DLR

Denial of local routing is a way that you can implement security on routers so that unauthorized networks can't access sensitive networks. So, let's say that you need Office 2 to be accessible only by the other Offices owned by Life Co. (Office 1,3,7), you would need to be able to deny anyone who does not match the subnets of Office 1,2,3, and 7. Let's say that Office 4 is owned by a competitor of Life Co., and Life Co. wants to block them from accessing any of their offices, but Office 7 has the public server for Life Co., so they can't only allow their offices again and instead have to specifically block Office 4 from accessing Office 7.

###### Step 1
Enable DLR on the router for our first example, the whitelist we enable it on Office 2, and for our second example, the blacklist, we enable it on Office 7

###### Step 2

Add subnets to the deny list and enable the deny list as either a whitelist or a blacklist

Example one: We need to add office 1,2,3, and 7 subnets to the deny list, which we will also enable the deny list as a whitelist

Example two: We need to add office 4 to the deny list, which we will also enable the deny list as a blacklist

###### Step 3

Enable DLR on destination ports (Port the packet would exit on Ex. Denies source of 192.168.34, host 192.168.34.1 tries to ping 192.168.2.1 but DLR is enabled on the port facing the 192.168.2 network so it gets denied and 192.168.34.1 never gets a ping reply because 192.168.2.1 never got the ping)

We now need to tell DLR which ports to apply the denial to our Office 2 we apply it to the port facing the Office Network (Back) and for our office 7 we apply it to the

##### NAT

Just need to enable NAT the rest is completely automatic

### Switches

Switches are decently simple to set up and most of their commands are for debugging and troubleshooting, 'clear' and 'show' are commands that won't often be used unless you're changing/removing devices connected to the switch, 'defaultroute' is the only command you need to set up as long as you're turning the switch on last you need to provide it with the side to send unmatched traffic and the channel of the router or switch connected on that side, if you didn't turn on the switch last you also should run the 'discover' command which will send out the switches hello packets to discover connected devices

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

Cell Towers are kinda like routers, but wireless, they don't require much set up and they won't have a DLR or RIP since they should ALWAYS be directly connected to a Router and once I have the wireless network complete and integrated into the wired network all Cell Tower addresses should be 80.80.80.ComputerID since they use NAT and the entire Wired network will have to know where each Cell Tower is on their side of the central router if not where ALL Cell Towers are.

# Glossary

#### Logical topology
Simplified view of a network that only takes into consideration connections and not actual real-world locations, used for plans and troubleshooting problems in real life. In my case, I just used it for planning.

#### Subnet
In real life, this is a complicated thing that just makes it easy to route things. In my network, subnets are just the first 3 numbers in the BNP address.
ex. the subnet of 192.168.34.14 is 192.168.34
