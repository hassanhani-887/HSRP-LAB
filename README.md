HSRP Lab – Cisco Redundancy Configuration
📌 Lab Objective

The objective of this lab exercise is to learn how to configure and verify Hot Standby Router Protocol (HSRP) to provide redundancy at the core layer.

🎯 Lab Purpose

HSRP allows two routers to act as a single default gateway for end devices, ensuring network availability and failover capability. By assigning priority levels, one router becomes the active gateway while the other acts as a standby.

This lab will teach you how to:

Configure HSRP group numbers and priorities.

Assign a virtual IP address shared between routers.

Enable HSRP authentication.

Verify HSRP failover using Cisco IOS commands.

This is an important concept for Cisco engineers and is also part of the Cisco CCNA exam.

🖥️ Lab Topology

R1 and R2 both connect to the Internet.

R3 is the end host router that uses the HSRP virtual IP as its default gateway.

Note: 192.168.10.254 will serve as the HSRP virtual IP between R1 and R2.

📝 Tasks
Task 1 – Configure Hostnames

Set hostnames for R1, R2, and R3.

Task 2 – Configure IP Addresses

Assign IP addresses to Gig0/0 interfaces on R1, R2, and R3 as per the topology.

The HSRP virtual IP will be: 192.168.10.254.

Task 3 – Configure HSRP on R1 and R2

HSRP Group Number: 100

Virtual IP Address: 192.168.10.254

R1: Primary gateway (Priority 100)

R2: Secondary gateway (Priority 90)

Hello Timer: 1 second

Hold Timer: 3 seconds

Authentication Key: CCNA

Task 4 – Configure R3 Default Gateway

Set R3’s default gateway to the HSRP virtual IP: 192.168.10.254.

Task 5 – Verify HSRP Status

