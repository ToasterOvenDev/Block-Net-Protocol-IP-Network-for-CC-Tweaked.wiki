# Network Setup

## Wired

### Network Topology

###### Introduction

There are many ways to set up your network physically, but this section will talk about the way I personally went about it.

First, I made a what's called a logical topology[₁](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#logical-topology), these[ₑₓ](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#examples) are the plans I use to visualize building the network. We'll get on to the second example later and refer back to the first example when talking about IP addressing.

###### Physical setup

Then, to start the physical setup, I dug 3x3 tunnels underground that act as a way for my wires to access the different endpoints.

Next is completely optional and only really good if you're on a server or world where you can't trust other players, but you don't actually keep routers close to the endpoints, you keep them in a building only you have access to, and connect them accordingly (much like a real network), this way only wires are exposed and that becomes easy to both protect and fix if something goes wrong. You can do this by making "racks" of devices; the minimum distance to still connect devices with modems is 2 blocks, which, yes, can eventually make the building quite large, but it can be worth it for better security. Another option is to make more smaller ones closer to certain groups of endpoints.

###### IP Addressing

Once you have your ISP building(s) complete, if you have decided to build it, either way, you need to wire up the devices according to the topology you made, and then you need to make an IP addressing scheme. In my network, you don't actually need to follow any real addressing scheme like in real life; you just need 4 numbers separated by '.' like so '192.168.1.1', but if you wanted to, you could also use something like '5649.4987.2135.6781' or '1.4.9.7', but personally, I prefer to follow normal IP conventions like the first example.

To teach how I made an addressing scheme, we'll look at the Small Network Topology [here](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#examples) 

To make it easy to visualize, I put my addressing scheme in a table like so:

`Device Name               IP Address `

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

Routers automatically generate their IP address by first using '10.10.10.' and then attaching their computer ID on the end, so when you start to set up devices, you don't need to set their IPs if you don't care that their IPs are all on the same subnet[₂](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#subnet).

To learn more about routers, head [here](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/wiki/Network-Setup/#routers)

You may have noticed that switches don't have an IP address in the table. This is because switches are as lightweight and simple as possible in my network, and all they do is learn about attached devices and forward traffic based on their routing table.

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

Routers are definitely the most complex devices you can set up in the BNP network, and it may be confusing when setting up more complex systems such as RIP and DLR

#### Basic Set up

###### Desc

This section tells what you need to set up for the router to work with the least amount of setup possible

###### IP

This section tells IP set up

### Switches

### Clients

### Servers

## Wireless

### Clients

### Cell Towers

# Glossary

#### Logical topology
Simplified view of a network that only takes into consideration connections and not actual real-world locations, used for plans and troubleshooting problems in real life. In my case, I just used it for planning.

#### Subnet
In real life, this is a complicated thing that just makes it easy to route things. In my network, subnets are just the first 3 numbers in the IP address.
ex. the subnet of 192.168.34.14 is 192.168.34
