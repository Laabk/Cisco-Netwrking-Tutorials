Subnetting and Inter-Department Connectivity in Cisco Packet Tracer


![Subnetting task](../Networking-Of-Networking/packets1.JPG)

Part of my cybersecurity and networking learning journey.

Objective

Design a network in Cisco Packet Tracer that connects the Accounts and Delivery departments, using the network address 192.168.40.0. The requirements were:

At least 2 PCs in each department
An appropriate number of switches and routers
All interfaces configured with the correct IP address, subnet mask, and gateway
All devices connected with appropriate cables
Proof that PCs in Delivery can ping PCs in Accounts
Step 1: Subnetting

There are 2 departments, so I need at least 2 subnets. The formula is:

2^n ≥ number of subnets
2^1 = 2  →  n = 1 bit borrowed

Borrowing 1 bit from the host portion of the default Class C mask (/24) gives a /25 mask:

11111111.11111111.11111111.10000000  =  255.255.255.128

Each subnet has 2^7 = 128 addresses, of which 126 are usable for devices (minus the network and broadcast addresses).

![Networking-Of-Networking](../Networking-Of-Networking/packets2.JPG)

	Accounts	Delivery
Subnet mask	255.255.255.128 (/25)	255.255.255.128 (/25)
Network ID	192.168.40.0	192.168.40.128
Valid host range	192.168.40.1 – 192.168.40.126	192.168.40.129 – 192.168.40.254
Broadcast ID	192.168.40.127	192.168.40.255
Step 2: Topology
Delivery: 192.168.40.128/25
Accounts: 192.168.40.0/25
Gi0/0
Gi0/1
PC0
PC1
Laptop0
Printer0
Switch: Accounts
Delivery PC
Delivery PC
Switch: Delivery
Router

Design choices:

One switch per department keeps each subnet as its own broadcast domain.
One router connects the two subnets and routes traffic between them. Devices in different subnets cannot talk to each other without a Layer 3 device.
Straight-through copper cables connect PCs to switches and switches to the router, since these are connections between different device types.

📸 Add a full screenshot of your topology here (the Accounts group is in orange and Delivery in green).

Step 3: Configuration
Router interfaces (default gateways)
Each router interface acts as the default gateway for its subnet. I used the first usable address in each subnet.

![Networking-Of-Networking](../Networking-Of-Networking/pck3.JPG)

Interface	IP address	Subnet mask	Role
Gi0/0	192.168.40.1	255.255.255.128	Gateway for Accounts
Gi0/1	192.168.40.129	255.255.255.128	Gateway for Delivery
Router> enable
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 192.168.40.1 255.255.255.128
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip address 192.168.40.129 255.255.255.128
Router(config-if)# no shutdown
Router(config-if)# end
Router# write memory

Because both subnets are directly connected to the router, it learns the routes automatically and no static routes are needed.

End devices
Setting	Accounts devices	Delivery devices
IP address	within 192.168.40.2 – .126	within 192.168.40.130 – .254
Subnet mask	255.255.255.128	255.255.255.128
Default gateway	192.168.40.1	192.168.40.129
Step 4: Testing Connectivity

From PC0 (Accounts), I pinged a device in Delivery at 192.168.40.130:

C:\>ping 192.168.40.130

Pinging 192.168.40.130 with 32 bytes of data:

Request timed out.
Reply from 192.168.40.130: bytes=32 time=4ms TTL=127
Reply from 192.168.40.130: bytes=32 time<1ms TTL=127
Reply from 192.168.40.130: bytes=32 time=13ms TTL=127

Ping statistics for 192.168.40.130:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
    Approximate round trip times in milli-seconds:
        Minimum = 0ms, Maximum = 13ms, Average = 5ms

Result: the test passed. Accounts can reach Delivery across the router.

Reading the output
The first request timed out. This is normal. The first ping triggers ARP (Address Resolution Protocol), which looks up the MAC address of the next hop, and the packet is dropped while that happens. Once ARP completes, the replies succeed. Running the ping again typically gives 0% loss.
TTL=127 shows the packet crossed one router. Windows-style hosts start with TTL 128, and each router hop subtracts 1. A TTL of 127 tells me exactly one router sat between the two PCs, which matches the design. A same-subnet ping would show TTL=128.
Reply times of under 1 ms to 13 ms are normal for a simulated network.

![TCP Three-Way Handshake]








Key Concepts Practiced
Concept	How it appeared in this lab
Subnetting	Split 192.168.40.0 into two /25 subnets
Network and broadcast addresses	Identified the unusable first and last address of each subnet
Default gateway	Router interfaces serve as exits from each subnet
Inter-subnet routing	The router connects the two networks
ARP	Explained the first dropped ping
ICMP and TTL	Used ping and TTL to verify the path
Switching vs. routing	Switches connect devices within a subnet, and routers connect subnets
Security Takeaway

Separating departments into subnets is also a security practice called network segmentation:

A problem in one department, such as malware or a broadcast storm, is contained rather than spread network-wide.
Traffic between departments must pass through the router, which is a natural point to apply access control lists (ACLs) or firewall rules. For example, Delivery could be allowed to reach only specific Accounts resources.
Segmentation limits the damage of an attack like the ICMP flood in my incident report.
What I Learned
Subnetting is mostly a pattern once you understand the binary behind the mask.
Wrong gateways and mismatched masks are the most common reasons a ping fails.
Reading ping output (timeouts, TTL, latency) tells you what the network is doing, which is useful for troubleshooting and incident analysis.
Next Steps
Add ACLs to restrict traffic between the departments
Add DHCP so devices get addresses automatically
Add a VLAN-based design with router-on-a-stick
Test with traceroute (tracert) to see the router hop directly

![Networking-Of-Networking](../Networking-Of-Networking/sub1.JPG)