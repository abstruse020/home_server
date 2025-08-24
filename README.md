# Setting up Home Server

Here are the steps I followed to setup a basic home server.
I am using ubuntu server and on it with docker installing Pihole, Nextcloud and Syncthing. Ubuntu server is the main operating system (it's light but don't have a gui, other options include openmediavalue, TrueNAS, etc). Pihole is used to configure the DNS and add blocking. Nextcloud provides streaming and maintaining options and syncthing provides distributed file storage (eg. for the reserach papers I read).

## Make server accessible on the network.
The first step is to connect your server to the internet and use static IP for it. (Will be very helpful later)

Install ssh for server and run it.

Now you should be able to connect from another machine to the server through ssh.
`ssh harsh@<ip_address_of_server>`

## Install and setup Pihole
The [file](/pihole.md) describes how to install pihole using docker and verify the installation.

## Install and setup Nextcloud
