In this lab, we used the Cisco Packet Tracer to configure a routed network, and got one PC to ping another PC, while having to go through a switch and a router. We learned about how the default gateway and router IPs work.

We connected to the router by making the default gateways of the PCs match the IP of the router port they were connected to, and assigning them an IP that within that network.

One problem I ran into in this lab was that the ping kept failing, and I wasn't sure why. After asking the professor for help, I realized that I had the switch connected to the wrong port on the router, and I also had the wrong default gateways set for the other 3 PCs that weren't being pinged, because I thought they didn't matter. Once I fixed this, I was able to successfully ping the target PC.