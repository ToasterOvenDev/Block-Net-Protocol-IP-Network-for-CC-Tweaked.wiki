# WARNING
**This information is outdated, and I am currently in the process of doing an overhaul of ToasterOvenOS, the new version will have many more features and will run on basalt version 2**

# Introduction

ToasterOvenOS is just a GUI version of Client that I've dubbed ToasterOvenOS

It has all the features of the CLI and an easy to understand settings for configuration of the client

###### Disclaimer

ToasterOvenOS is in beta and does not have all the features listed in Apps and the OSInstaller is still untested as of 11/18/25

# Dependencies

ToasterOvenOS has a few dependencies before it's able to function, these dependencies can be installed either manually or with the OSInstaller.lua file found in [Github](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/blob/Stable/WiredNetwork/ToasterOvenOS%20(GUI%20Client)/OSInstaller.lua) 

* [Basalt Version 1.7](https://github.com/Pyroxenium/Basalt)
* [Client GUI helper](https://github.com/ToasterOvenDev/Block-Net-Protocol-IP-Network-for-CC-Tweaked/blob/Stable/WiredNetwork/ToasterOvenOS%20(GUI%20Client)/Dependencies/client.lua)

# Setup

Setting up ToasterOvenOS is easy all you have to do is run OSInstaller.lua and then once you open ToasterOvenOS you enter the password 'Password'

Then navigate to one of the desktops by clicking the white bar on the side, then navigate to settings and enter new password, BNP address, and optionally a username.

DNS BNP is automatic and should only be edited if you know what your doing

# Features

CLI functionality, able to receive packets and process them and resolve host name translations from it's known hosts text file

More planned in the future

# Apps

FTP - This is an app that adds FTP as a GUI app it saves the password you enter at the top during the session making transferring multiple files from a single server easier, it shows all known hosts in a side GUI scrollable list, it also allows for Peer to peer FTP

Bank Client - Client side of Banking over BNP shows current balance and enables shopping over the internet, also allows wire transfers

More planned in the future

