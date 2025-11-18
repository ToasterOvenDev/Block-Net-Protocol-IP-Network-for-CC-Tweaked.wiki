# Servers

Servers are devices that provide a service to clients such as holding files that clients can access with a password

## File Servers

File Servers are servers that hold files accessible with a password, or if no password is provided it becomes a public File Server accessible by anyone.

To set up a file server you must add a BPN and a password.

To make the File Server public just don't add a password and reset the device.

Files are only accessible when they exist in the '/Files/' folder to prevent clients from accessing unauthorized files


## Host Servers aka. DNS

Host Servers or DNS Servers are servers that hold hostname translations

Setting up a host server is essential to having an easy to use network because this way clients don't have to remember all the BNP addressing for servers they want to access and they can even discover servers through the tags or names of the host translation entries

To set up a Host Server all you need is to add a BNP and add host name translations with the 'addhost' command


##### Add host command examples
> 'addhost' 'hostname' 'hostBNP' 'Flags'

###### Single flag simple hostname example

> addhost BNSPFileServer 201.200.10.1 FTPSVR

###### Simple hostname multiple flags example

> addhost DargIncFileServer 201.200.40.1 DargInc FTPSVR

###### Domain-like hostname with multiple flags example

> addhost DargInc.com/FTP 201.200.40.1 DargInc FTPSVR 

> addhost DargInc.com/Bank 201.200.40.2 DargInc BANKSVR




