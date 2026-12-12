<img width="1912" height="913" alt="0" src="https://github.com/user-attachments/assets/247cc0c2-ebd5-49f8-b4ce-9181c08b2154" />

-----
RIPv2 and Authentication Lab
1. Lab Overview
Objective
Configure RIPv2 as a dynamic routing protocol across a four-router network and secure RIP routing updates using MD5 Authentication.
Lab Description
In this hands-on lab, I configured RIPv2 across four routers connected through multiple paths. MD5 Authentication was implemented on all router-to-router links to ensure that routers accept routing updates only from neighbors configured with the matching authentication credentials.
Key Technologies
- RIPv2: Dynamic routing protocol.
- MD5 Authentication: Secures RIP routing updates.
- Key Chain: Defines authentication keys.
- Loopback Interfaces: Used to simulate internal networks and test end-to-end connectivity.
- No Auto-Summary: Prevents automatic classful route summarization.

The network consists of four routers:
- R1 connects to R2 and R3.
- R2 connects to R4.
- R3 connects to R4.
- R1 and R4 use Loopback interfaces to represent internal networks.
IP Addressing Table
Device	Interface	IP Address	Subnet Mask
R1	Fa0/0	10.0.0.1	/30
R1	Fa1/0	11.0.0.1	/30
R1	Lo1	1.1.1.1	/32
R1	Lo2	2.2.2.2	/32
R1	Lo3	3.3.3.3	/32
R2	Fa0/0	10.0.0.2	/30
R2	Fa1/0	12.0.0.1	/30
R3	Fa0/0	13.0.0.1	/30
R3	Fa1/0	11.0.0.2	/30
R4	Fa0/0	13.0.0.2	/30
R4	Fa1/0	12.0.0.2	/30
R4	Lo3	4.4.4.4	/32
R4	Lo5	5.5.5.5	/32
R4	Lo6	6.6.6.6	/32

2. Lab Instructions – Steps
Step 1 – Configure IP Addressing
Configure IP addresses on all router interfaces according to the IP Addressing Table.

Configure the Loopback interfaces on R1 and R4 to simulate internal networks.

Make sure all interfaces are operational.
Step 2 – Configure RIPv2
Enable RIPv2 on all four routers.
- Enable RIP version 2.
- Advertise all directly connected networks.
- Disable automatic route summarization using no auto-summary.
Step 3 – Configure RIP Authentication
Configure MD5 Authentication on all router-to-router interfaces.
- Create a Key Chain named cisco.
- Configure Key ID 1.
- Set the authentication key string to 1234.
- Enable MD5 Authentication on each participating interface.
- Ensure both ends of every link use matching authentication settings.
Step 4 – Verify RIP Neighbor Communication
Verify that routers are exchanging routing updates successfully.

Check the RIP configuration and learned routes.
Step 5 – Test End-to-End Connectivity
Test connectivity between the Loopback interfaces on R1 and R4.

Verify that all internal networks are reachable through RIPv2.

3. Devices Configuration
The following configurations contain the relevant lab commands, including the missing Key Chain configuration.
R1 Configuration
! Hostname
hostname R1

! Loopback Interfaces
interface Loopback1
 ip address 1.1.1.1 255.255.255.255
!
interface Loopback2
 ip address 2.2.2.2 255.255.255.255
!
interface Loopback3
 ip address 3.3.3.3 255.255.255.255
!

! Router Interfaces
interface FastEthernet0/0
 ip address 10.0.0.1 255.255.255.252
 ip rip authentication mode md5
 ip rip authentication key-chain cisco
 no shutdown
!
interface FastEthernet1/0
 ip address 11.0.0.1 255.255.255.252
 ip rip authentication mode md5
 ip rip authentication key-chain cisco
 no shutdown
!

! Key Chain Configuration
key chain cisco
 key 1
  key-string 1234
!

! RIPv2 Configuration
router rip
 version 2
 network 1.0.0.0
 network 2.0.0.0
 network 3.0.0.0
 network 10.0.0.0
 network 11.0.0.0
 no auto-summary
!


R2 Configuration
! Hostname
hostname R2

! Router Interfaces
interface FastEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 ip rip authentication mode md5
 ip rip authentication key-chain cisco
 no shutdown
!
interface FastEthernet1/0
 ip address 12.0.0.1 255.255.255.252
 ip rip authentication mode md5
 ip rip authentication key-chain cisco
 no shutdown
!

! Key Chain Configuration
key chain cisco
 key 1
  key-string 1234
!

! RIPv2 Configuration
router rip
 version 2
 network 10.0.0.0
 network 12.0.0.0
 no auto-summary
!


R3 Configuration
! Hostname
hostname R3

! Router Interfaces
interface FastEthernet0/0
 ip address 13.0.0.1 255.255.255.252
 ip rip authentication mode md5
 ip rip authentication key-chain cisco
 no shutdown
!
interface FastEthernet1/0
 ip address 11.0.0.2 255.255.255.252
 ip rip authentication mode md5
 ip rip authentication key-chain cisco
 no shutdown
!

! Key Chain Configuration
key chain cisco
 key 1
  key-string 1234
!

! RIPv2 Configuration
router rip
 version 2
 network 11.0.0.0
 network 13.0.0.0
 no auto-summary
!


R4 Configuration
! Hostname
hostname R4

! Loopback Interfaces
interface Loopback3
 ip address 4.4.4.4 255.255.255.255
!
interface Loopback5
 ip address 5.5.5.5 255.255.255.255
!
interface Loopback6
 ip address 6.6.6.6 255.255.255.255
!

! Router Interfaces
interface FastEthernet0/0
 ip address 13.0.0.2 255.255.255.252
 ip rip authentication mode md5
 ip rip authentication key-chain cisco
 no shutdown
!
interface FastEthernet1/0
 ip address 12.0.0.2 255.255.255.252
 ip rip authentication mode md5
 ip rip authentication key-chain cisco
 no shutdown
!

! Key Chain Configuration
key chain cisco
 key 1
  key-string 1234
!

! RIPv2 Configuration
router rip
 version 2
 network 4.0.0.0
 network 5.0.0.0
 network 6.0.0.0
 network 12.0.0.0
 network 13.0.0.0
 no auto-summary
!


Configuration note: I replaced the broad network 0.0.0.0 statements with explicit classful network statements matching your interfaces and Loopbacks. The redundant RIP network statements on R4 were also removed.

4. Checks and Expected Outputs
Check 1 – Verify Interface Status
Command:
show ip interface brief


Expected Output:
Interface              IP-Address      Status
FastEthernet0/0        10.0.0.1        up
FastEthernet1/0        11.0.0.1        up
Loopback1              1.1.1.1         up
Loopback2              2.2.2.2         up
Loopback3              3.3.3.3         up


The expected output above illustrates R1. Other routers should show their corresponding configured interfaces.
Check 2 – Verify RIPv2 Configuration
Command:
show ip protocols


Expected Output (relevant section):
Routing Protocol is "rip"
  Sending updates every 30 seconds
  Default version control: send version 2, receive version 2
  Automatic network summarization is not in effect
  Routing for Networks:
    1.0.0.0
    2.0.0.0
    3.0.0.0
    10.0.0.0
    11.0.0.0


Check 3 – Verify Key Chain Configuration
Command:
show key chain


Expected Output:
Key-chain cisco:
    key 1 -- text "1234"


The displayed format may vary depending on the IOS version.
Check 4 – Verify Interface Authentication
Command:
show running-config interface FastEthernet0/0


Expected Output (R1):
interface FastEthernet0/0
 ip address 10.0.0.1 255.255.255.252
 ip rip authentication mode md5
 ip rip authentication key-chain cisco


Check 5 – Verify Routing Table
Command:
show ip route


Expected Output (R1 – relevant routes):
R    4.4.4.4/32 [120/1] via 11.0.0.2
R    5.5.5.5/32 [120/1] via 11.0.0.2
R    6.6.6.6/32 [120/1] via 11.0.0.2

R    10.0.0.0/30 [120/1] via 11.0.0.2
R    12.0.0.0/30 [120/1] via 11.0.0.2
R    13.0.0.0/30 [120/1] via 11.0.0.2


Illustrative expected routes only. Actual next hops and metrics depend on the installed RIP routes and topology convergence.

Important: RIP uses Administrative Distance 120 and a hop-count metric. The [120/1] notation represents AD 120 and metric 1.

5. End-to-End Connectivity Tests
The objective is to verify that R1 and R4 can communicate across the network using the routes learned through RIPv2.
Test 1 – R1 to R4 Loopback Connectivity
Commands on R1:
ping 4.4.4.4 source 1.1.1.1
ping 5.5.5.5 source 1.1.1.1
ping 6.6.6.6 source 1.1.1.1


Expected Output:
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 4.4.4.4
!!!!!
Success rate is 100 percent (5/5)


Test 2 – R4 to R1 Loopback Connectivity
Commands on R4:
ping 1.1.1.1 source 4.4.4.4
ping 2.2.2.2 source 4.4.4.4
ping 3.3.3.3 source 4.4.4.4


Expected Output:
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 1.1.1.1
!!!!!
Success rate is 100 percent (5/5)


Test 3 – Verify the Routing Path
Command:
traceroute 4.4.4.4


Expected Result:

The traceroute should reach R4 through one of the available paths:
- R1 → R2 → R4
- R1 → R3 → R4
The selected path depends on RIP's routing metrics and the installed routing entries.

6. Troubleshooting
The following commands and checks can help identify common issues in RIPv2 and Authentication configurations.
Issue	Possible Cause	Solution
RIP routes are missing	Incorrect RIP network statements	Verify advertised networks
Authentication failure	Different authentication keys	Configure matching Key Chains
RIP updates are rejected	Authentication mode mismatch	Configure MD5 on both ends
Neighbor connectivity failure	Incorrect IP addressing	Verify interface IP addresses and masks
Interfaces are down	Interface is administratively shut down	Apply no shutdown
Loopback networks are unreachable	Missing RIP advertisements	Verify Loopback network statements
Routes are not updating	RIPv2 configuration issue	Verify RIP version and protocol operation

Useful Troubleshooting Commands
1. Check interface status
show ip interface brief


2. Check RIP protocol configuration
show ip protocols


3. Check learned routes
show ip route rip


4. Check Key Chain configuration
show key chain


5. Check interface authentication settings
show running-config interface FastEthernet0/0


6. Debug RIP updates
debug ip rip


7. Stop debugging
undebug all

------
<img width="747" height="561" alt="1" src="https://github.com/user-attachments/assets/b73619e4-48e2-4447-b29a-7c5bce8b86e6" />
<img width="742" height="523" alt="2" src="https://github.com/user-attachments/assets/a1e02a88-e7dc-480c-84bb-459290714f63" />



Important Authentication Notes
- MD5 Authentication ensures that RIP updates are authenticated before being accepted.
- Both routers on the same link must use compatible authentication settings.
- The Key Chain name and key-string must match on both ends.
- MD5 Authentication does not encrypt routing updates. It provides authentication and integrity protection.
- The key-string in this lab is a demonstration credential. Avoid using plaintext shared secrets in production configurations.
