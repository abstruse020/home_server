
For installing Pihole I use docker image (you can also directly install it). Here is the [directory](https://github.com/pi-hole/docker-pi-hole?tab=readme-ov-file)


- There will be some problem with the DNS IP from docker's side, so make an entry in the docker compose file of pihole 
`
dns:
  - <ip_address_of_server>
`
A sample docker cmopose file for Pihole is [here](/src/pihole.yaml).

- Also since we would setup and use Nextcloud later which we want to run on port 80 and 433, so we should map pihole to port 8080 and 8433 in the host, as it would not require direct access. For this in the docker compose file, change entry 
from '80:80/tcp' to '8080:80/tcp' and 
from '433:433/tcp' to '8433:433/tcp'
This will enable us to directly access Nextcloud from just server's ip address and later if we want to open it to the world.
Note: For a more complex setup of routing we need reverse proxy like Nginx or Apache.

- Next you can setup the device to use pihole's DNS instead of using the default DNS. Only after this step you will see pihole blocking adds in a device (which we would configure next).
For this you will have to manually change the wifi/network setting of each device.
You can set the ip to a static value and in the place of servername/DNS provide the IP address of Pihole (i.e., ip_address_of_server).

Verification
- The first step is to check the docker logs file of the container.
Eg. If the name of the container is pihone the run `sudo docker logs pihole`. This will dump the logs for the and will have detailed information of what failed.

Tip: Make sure the pihole get's the database of the list of blocked urls.

- To debug pihole, it's a good idea to try to block a popular site which ideally works and is not used for adds. You can tweak pihole and docker and test whether pihole blocks the traffic to that site.

### TODO:

[x] Looks like when setting a global DNS for docker is not working with few docker images. It fixed an issue I had with Nextcloud (don't remember what) however the pihole container does not picks this. I am basing this on the fact that when I explicitly write `dns: ...` entry in docker compose file of the pihole then it works fine (can download the blocked list from net and block the adds).

  Will might have to look more into how to setup this DNS, The problem seems when I stopped systemd-resolve from running on port 53 (default DNS port) by following [this guide](http://web.archive.org/web/20220612212822/https://www.bklynit.net/ubuntu-20-04-lts-docker-pihole/) found from [here](https://askubuntu.com/questions/1394034/port-conflict-in-pi-hole-docker-installation-with-systemd-resolve-process). I can no longer see the default DNS which I set in `/etc/netplan/*-init.yaml` file.

  > Follow-up: This is the expected behavior, In the [above tutorial](http://web.archive.org/web/20220612212822/https://www.bklynit.net/ubuntu-20-04-lts-docker-pihole/), they also have an entry for dns in pihole's docker compose file.

