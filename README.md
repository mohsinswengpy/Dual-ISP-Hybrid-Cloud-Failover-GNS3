# Dual-ISP-Hybrid-Cloud-Failover-GNS3
• Zero-downtime Hybrid Cloud Failover architecture in GNS3 using HSRP gateway redundancy, dual GRE over IPsec VPN tunnels, and OSPF cost-based automatic ISP failover.

🛡️ Dual-ISP Hybrid Cloud Failover Architecture (HSRP + GRE over IPsec + OSPF)





🎯 Project Purpose & Problem Statement (Maqsad)

In enterprise networks connecting on-premises offices to cloud environments (like AWS), relying on a single ISP link or a single gateway router creates a Single Point of Failure (SPOF). If the primary internet link or router fails, business operations halt immediately.
The Solution: This project simulates a Zero-Downtime Hybrid Cloud Failover Architecture in GNS3, replicating how AWS Site-to-Site VPN uses dual redundant tunnels to ensure uninterrupted, encrypted connectivity between a corporate LAN and a cloud VPC.

🏗️ Architecture & How It Works

• Gateway Redundancy (HSRP): Office-R1 (Active, Priority 110, Preempt enabled) and Office-R2 (Standby, Priority 100) share Virtual IP 192.168.10.1. If Office-R1 fails, Office-R2 takes over seamlessly.
• Encrypted Dual Tunnels (GRE over IPsec): Two encrypted tunnels (Tunnel1 via ISP-1 and Tunnel2 via ISP-2) connect the office to Cloud-VPC-R1. IPsec (ESP + AES/SHA) secures the payload over public transit, while GRE allows dynamic routing (OSPF) to run inside the encrypted tunnel.
• Automatic Path Failover (OSPF Cost Tuning): Tunnel1 uses ip ospf cost 10 (Primary) and Tunnel2 uses ip ospf cost 100 (Backup). When ISP-1 fails, OSPF automatically reroutes traffic over ISP-2 within seconds.

🛠️ Troubleshooting Issues Faced & Resolved (Masail aur Hal)

1. Slot/Port Naming Mismatch (Gi0/1 vs Gi1/0): Adapted router configs from standard ISR naming to GNS3 Cisco 7200/IOSv slot-port syntax (GigabitEthernet1/0 and GigabitEthernet2/0) and updated GRE tunnel source interfaces.
2. IPsec Profile Binding Order: Fixed an IOS CLI error by defining the crypto ipsec transform-set (mode transport) before attaching it to the crypto ipsec profile.
3. Swapped WAN Subnets on ISP Transit: Diagnosed a 0% ping failure between Office-R1 and ISP-1 via show ip interface brief, identified swapped IPs across Gi0/0 and Gi1/0 on ISP-1, corrected the addressing, and restored full tunnel adjacency.

✅ Verification Commands

• show standby brief — Confirmed Active/Standby HSRP states.
• show crypto isakmp sa & show crypto ipsec sa — Confirmed QM_IDLE state and active ESP packet encryption.
• show ip ospf neighbor & show ip route ospf — Confirmed OSPF adjacency over GRE tunnels.
• ping 10.0.1.10 -t — Disconnected ISP-1 mid-ping; after 2–3 dropped packets, traffic automatically shifted to ISP-2.
