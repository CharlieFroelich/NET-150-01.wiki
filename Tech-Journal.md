**Lab 1-1: Network Connectivity**

For what I did in this lab, I tested a series of commands - namely ipconfig, ping, tracert, and nslookup - to learn information about my computer.

I used the ipconfig command, ping command, tracert command, and nslookup commands in this lab. All four of these were new commands.

For troubleshooting, at the beginning of the lab, I was asked to use a school-assigned computer that was supposedly handed out to everyone. I suppose that I opted out of receiving the school-assigned computer, because I never got one. So instead of the school-assigned computer, I used my own computer for this assignment instead, which was something I did for last year’s assignments too.

_Ipconfig - A command used to find lots of personal info about one’s own computer. One can use it by typing in “ipconfig”, but can also include “/all” at the end to show all the connections that the computer has._

_Ping - Used to test the connectivity of your computer. Can be used by typing “ping” followed by one’s IP address, which can be found using the previous ipconfig command._

_Tracert - Used to report each router encountered in the connection, or rather each hop, between your computer and the website you are trying to connect to. To use it, simply type “tracert” with a URL after it._

_Nslookup - Queries the DNS to obtain the domain name, IP address mapping, or another specified DNS record. DNS stands for Domain Name System. To use the command, type “nslookup” and hit enter. After that, type a URL of your choice._

**Lab 2-1: Intro to Packet Tracer and Deploying/Pinging Devices**

During this lab, I used the Packet Tracer program to set up a model network of PCs and switches by using cables.

In this lab, I only used the ping command. No new commands were learned.

I did not have too much difficulty with this lab, but finding the right window to set up the PCs and switches was not easy. I had to do some searching, and eventually found it on the bottom-left corner of the application.

To deploy workstations and switches in Packet Tracer, one must use the Device-Type Selection Box located at the bottom left corner of the screen. To select a Switch, hit “Network Devices” and then “Switches” below. To access a PC, hit “End Devices” and then “End Devices” below.

Connecting devices with a cable is also done in the Device-Type Selection Box. To connect different devices with a cable, hit “Connections” and then “Connections” below. To attach the first end of a cable, click on the middle of the first device and select a cable service. Then to attach the second end of a cable, click on the middle of the second device and select a cable service that corresponds to the first one you picked.

If one clicks on a Packet Tracer PC with no other tools being “held” by the program, then it will bring you to a new window with new selections specific to that PC. Select “Desktop” at the top of the window, and then the “Command Prompt” icon that appears to access the command-line terminal.


**Lab 2-2 - Observing LAN Activity**

In this lab, I used Wireshark to find MAC addresses after initiating the ping command and looking through its packets.

The commands used during this lab were recorded in a previous lab. Specifically, I used “ping” and “ipconfig” for this lab.

For the troubles I had during this lab, I had a lot of troubles. I was very upset with how unclear the directions for Lab 2-2 have been, even after looking through the recorded lectures. I was unable to find the ICMP ping request packet. Supposedly since my address uses ICMPv6, the ICMPv6 packets I found were worded differently than regular ICMP packets would be. I had similar troubles with the ICMPv6 ping response packet. All I could do to get around this was to snip the picture of the approximate location where I thought the IMCPv6 ping request and response packets were.

To find the Ethernet interface, I needed to make sure that all of the addons to Wireshark were installed along with the main program, as otherwise the program could not capture packets. After that, I looked for the tiny line graphs next to each interface listed which show activity, and chose the one with the most activity.

I did use the icmpv6 filter to try to find the ICMP ping request and response packets.

In the middle menu, there is metadata for the selected packet. The second line in there contains the source and destination MAC addresses, labeled by “Src:” and “Dest:” respectively.

**Lab 3-1: ARP Observation**

During this lab, I used Wireshark again to learn the structure of ARP packets.

We used the ping command again in this lab, but we also got a first glimpse of what the netsh command can do.

During the lab, I didn’t have many issues, but I did have my VM’s window go black sometimes if I didn’t do anything with it for a long enough time. I could easily fix this by clicking on the window again, though

We can open the Command Prompt as an admin by right-clicking on it in the Start Menu, showing more options, and then clicking “Run as administrator.”

To clear an ARP cache, one should type “netsh interface ip delete arpcache” into the Command Prompt window.

You can filter a packet capture in Wireshark to just ARP packets by typing “arp” into the search bar near the top and pressing the Enter key.

Some things about Wireshark that are good to know is that for the packets captured, the “No.” column displays which packet was captured, ordering from the first packet captured to the last one. Meanwhile, the “Time” column displays when the packet was captured.

_Netsh - A command-line utility that allows one to display or modify the network configuration of one’s computer. Has many different command options, but one highlight is  “netsh interface ip delete arpcache” which will delete the ARP cache, useful when capturing packets._

**Lab 3-2: Observing ARP in Packet Tracer**

Today I used Packet Tracer to assign IP addresses and subnet masks to simulated computers, run ping commands between several of those computers and contact CLI to view a table of every computer’s port and MAC address.

I didn’t run into too much trouble today, but I wasn’t really sure how many pings I needed to do to have everything recorded in the CLI table. Just to be safe, I used each computer to ping every computer ported into the switch, one by one.

Today we used the ping command, but also took a look at the arp command, which is a new command. I don’t know much about this command so I will do some research on it.

After selecting a PC, one can assign IP addresses and subnet masks by clicking on Conig, then Fast Ethernet, and then inputting a valid IP address or subnet mask into the IP Configuration section.

To enter admin mode on CLI in Packet Tracer, first check if the prompt says Switch> or Switch#. If it says Switch#, you are already in admin mode. If it says Switch>, you are not currently in admin mode, but you can switch to it by entering “enable” into the prompt.

To view the MAC address table in CLI, you will first need to be in admin mode. Once you are in admin mode you can type “show mac-address-table” into the prompt to view it.

_Arp - A command which performs actions related to the ARP cache. Type “arp -a” to view the current ARP cache. Type “arp -d” to remove the ARP cache’s contents. According to Wikipedia, “An ARP cache is a collection of Address Resolution Protocol entries (mostly dynamic) that are created when an IP address is resolved to a MAC address (so the computer can effectively communicate with the IP address). ... An ARP cache helps the attackers hide behind a fake IP address.”_

**Lab 4-1 - Simple Routing Lab (Packet Tracer)**

In this lab, I used Packet Tracer to set up multiple PCs and a multilayer switch, sent a ping from one of the PCs, and watched how the packet changed as it went from PC to PC.

I only used the ping command for this lab. There were no new commands learned during this lab.

I didn't have too many problems with this lab. The only thing I had to check twice was that I was putting the IP addresses and subnet masks in the right fill-out boxes after doing a ping with one PC and not getting any responses.

To set the gateway address for a Packet Tracer workstation, first click on a PC and go to the Config tab. In the list of config categories, choose the one that simply says Settings. Once you mark the Gateway/DNS IPv4 section to be Static, you may put a gateway address in the Gateway fill-out box.

To set the IP addresses and subnet masks on the different interfaces of a multilayer switch, make sure that each PC is connected to a different Ethernet connection port. Back in the multilayer switch's Config section, you can go the respective Ethernet connection ports you used and fill out the different IP addresses and subnet masks there.

To enter simulation mode in Packet Tracer, locate the Simulation panel on the bottom-right of the Packet Tracer menu. From there, you can press the triangle play button to enter simulation mode.

Simulation Mode has several filters for choosing which packets you want it to show or ignore. Edit Filters lets you see only specific types of packets such as ICMP packets, and Show All/None will simply toggle the packet filters on or off.

**Lab 5-1: IP/Subnet Mask Exercises**

In this lab, I took a short quiz to test how well I could identify and convert IP addresses and subnet masks.

Since I was only taking a quiz, there were no commands I used in this lab.

The first section of the quiz asked for me to convert octets into binary numbers, but in reality it was intended for me to convert decimal numbers to binary numbers.

To convert an octet into a binary number, take note that octets use a different digit for every 8 units, while binary number use a different digit for every 2 units. It may be helpful to first convert the octet into a decimal number, and then the decimal number into a binary number.

To find the network ID and host ID of an IP address, you must first use the first byte of the IP address to figure out what class it belongs to. Class A's first byte is a value between 1 and 127, Class B's first byte is a value between 128 and 191, Class C's is between 192 and 223, Class D's is between 224 and 239, and Class E's is between 240 and 255. Each class uses a specific amount of itself to determine the network Id and the host ID. Class A uses only the first byte for the network ID, and the other three bytes for the host ID. Class B uses the first two bytes for the network ID, and the other two bytes for the host ID. Class C uses then first three bytes for the network ID, and only the last byte for the host ID. Class D and E use all four bytes for the network ID, and as a result cannot be used by hosts.

To create a subnet ID within an IP address, you'll first need to convert the IP address into binary notation in order to find the subnet mask. Then you will need to perform what is called a bit-wise AND operation on the IP address and subnet mask. For each pair of bits of order-identical bits between the IP address and subnet mask, if BOTH of their digits are a 1, then write a 1 down. Otherwise, write a 0 instead. Next, find the host range. The host ID part of the IP address defines the host range, where the first hose is identified by all 0s and a 1, the last host is identified by all 1s and a 0, and the broadcast address is all 1s. Lastly, one can calculate the total number of subnets and hosts per subnet by using the counting range of the subnet and the counting range of the host.

**Lab 5-2: Subnetting Charts**

In this lab, I took a short quiz on creating subnet addresses and finding the host ranges for those subnets.

Since this was a quiz lab, I didn't use any commands.

Before the first quiz attempt I didn't understand subnet creation very well, so I got next to no points on the quiz. So I looked at some external sources before attempting the quiz again, and retried the quiz after I got a better understanding of how to create subnets and find their host ranges.

To subnet a network, I would first get the IP address of the network. Then I would perform a bit-wise AND operation on the IP address and subnet mask to find the subnet address.

The host range and the broadcast address can both be found with the same steps. I would line up the subnet mask and the subnet address, and then (assuming it was a Class C IP address) use the first 5 bits of the last byte of the subnet address as the subnet bits. We find the first host as all 0s and a 1, and the last host as all 1s and a 0, and these two hosts define the boundaries of the host range. The broadcast address is all 1s.

**Lab 6-1: Simple Subnet Design**

During this lab, I learned about how the specifics of subnet creation worked.

It was a quiz lab, so I didn't use any commands for this lab.

I was not very troubled or confused during this lab. The only thing I had to figure out were how many bits on a subnet ID needed to be used for each subnet.

If I need to support X equal-sized subnets, I will need X/2 bits in my subnet ID's host ID area to represent them. The bits are arranged at the end For example, if I need to make 2 subnets, I only need 4 bits to express them.

**Lab 6-2: Subnetting in Packet Tracer**

In this lab, I gained a better understanding of how subnets worked in Packet Tracer.

The only command I used in this lab was the ping command, which behaved the same as it did previously.

During this lab I had some issues with getting the switches connected to the router, and some more issues later with pinging from one subnet to another. After some toiling with the program, I got help from the course professor. For the switches to connect to the router, I needed to set their Port Status to “On”. To get the subnets to ping each other, I had the IP addresses and subnet masks all correct but needed to add default gateways to the PCs.

**Lab 7-1: Tracing Routes**

In this lab, I learned about how route tracing changes when using different source addresses, host addresses, and methods of route tracing.

The tracert command was used in this lab. In addition, the ping command was used.

The only problem I had with the lab was that I forgot to come back to it and ended up finishing it two weeks after the due date. Because of this I had to look over the lab's instructions again before answering the remaining questions.

**Lab 9-1: Packet Tracer: Static Routing**

In this lab, I used Packet Tracer to practice static routing between a network of 3 subnets.

I did not learn any new command line commands today, but I did use the ping command in command line, and I also used the enable, config t and show ip route CLI commands.

I did not have any real difficulty with this lab. I just had to take a moment to read everything in the lab correctly and I was good to go.

**Lab 10-1 Packet Tracer - RIP Lab**

In this lab, I set up rip routing between three routers, and used Simulation Mode to watch and understand the packets being sent between the routers.

I used the ping command to test connectivity for this lab, but more importantly I used the CLI router rip, and its associated commands.

I didn’t have much trouble with this lab. I was a little confused about which network address each router was using, though, because I didn’t seem to have used the right ones for each router at first. I fixed that quickly and the rest of the lab was fine.

To enable RIPv2 on a router, go into the CLI console, and type “router rip” when you are in the config mode. Then, type “version 2”.

A RIP-enabled router should advertise both its own network and the network it is sending the packet to.

The “network” command is used to advertise a network, just after inputting “router rip” and “version 2”.

To view the PDU details of a packet in Simulation Mode, click on the packet to open up the details menu. The PDU tab is the second tab on the top of the new window.

**Lab 10-2: Rip Routing - Packet Tracer 2**

In this lab, I used rip routing to configure two routers and multiple subnets.

As well as the ping command, I used the router rip CLI command and some of its associated CLI commands in this lab.

I had some difficulty figuring out what a good forwarding table would look like for this lab. I found out that it was in the class resources. After that, it was trial and error trying to use the right IPs with rip routing, and trying to find the correct gateway addresses and subnet addresses.

To view the routes in a router's routing table, one should go into the CLI console, type "exit" until the CLI is at its base permissions, and type in "show ip route". The routes connected will all reveal themselves in the console's response.

**Lab 11-1: VLANs in Packet Tracer Part 1**

In this journal, I set up a bunch of VLANs and sent pings between members of the same VLAN across switches.

The only command I used in this lab was the ping command.

I’m happy to report that I didn’t experience any trouble at all doing this lab. I think this was because the instructions were very well outlined, with small important details like using both Gigabit 0/1 and Gigabit 0/2 for the second switch clearing up confusion I would have likely had otherwise.

To create a VLAN on a switch, first one needs to set up an access port from which every VLAN on the switch will be connected. If there are other switches from which the VLAN will also operate (likely the case since this is kind of the point of using VLANs) then one needs to connect each switch with a trunk port.

To set up an access port, each VLAN needs its own number recorded on the access port’s VLAN database. Then, one must add the correct VLAN number to the connected PCs in the connection between the switch and its PCs.

To set up a trunk port, the numbers assigned for each VLAN need to be marked as being used on the interface of the connections that will be using. Then, one must add ALL of the VLANs on the switches to be used by that trunk port, in the connection between a switch and another switch.

**Lab 11-2: VLANs in Packet Tracer Part 2**

In this lab, I set up a router to a VLAN and switch to allow pinging between PCs of different VLANs.

The only command line command I used in this lab was the ping command, but I used several CLI commands. Those include ---

I had some difficulty with this lab, as following the instructions didn’t quite result in a ping, but I am proud to say this was the first lab in a long time that I managed to troubleshoot myself and figure out the answer to on my own. It’s honestly really reaffirming for my understanding of the NET-150 class. The first thing I did was to register the three VLANs in the VLAN database of the router. Then I checked the Ethernet 0/4 trunk port connection to make sure that the newly added VLANs were being recognized. After that, I made the default gateway address for the router, which was 192.168.0.1. The last thing I had to do assign that default gateway address to every one of the PCs contained in the VLANs.

In order for devices on different VLANs to ping each other, they will need a connecter router, and that connected router must get the proper router treatment that most networks get. That is to say that the router must be hooked up to a switch, the router must have its default gateway determined and assigned, and that every PC on the network - including those contained by the VLAN that only need trunk and access ports to ping others on the VLAN - should have the default gateway assigned to it. In addition to this process, the router’s VLAN database should be updated to include each of the VLANs.