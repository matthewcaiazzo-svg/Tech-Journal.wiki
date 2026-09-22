Tech Journal: DHCP Protocol Exploration
Overview

In this task, I explored three advanced behaviors of the DHCP protocol by analyzing live traffic using Wireshark. These behaviors ensure that network configuration is automated, stable, and efficient.
1. DHCP Release

    Theory: The DHCPRelease message is sent by a client to the server to voluntarily "give back" its IP address. This prevents IP address exhaustion by making the address available for other devices immediately.
    Wireshark Observation: I identified a DHCPRelease packet where the client successfully notified the server of its departure, allowing the server to clear the lease.

2. DHCP Renewal (T1/T2 Timers)

    Theory: DHCP leases are temporary. To prevent a connection from dropping, clients use T1 (Renewal) and T2 (Rebinding) timers. At 50% of the lease time, the client sends a request to the server to extend the current lease.
    Wireshark Observation: I captured a DHCPRequest where the "Requested IP Address" matched the client's current IP. This confirms the workstation was automatically renewing its lease to maintain connectivity.

3. DHCP Options Analysis

    Theory: DHCP does more than just assign IPs; it provides the "instructions" for the network via Options. This includes the Default Gateway (Router), DNS Servers, and the local Domain Name.
    Wireshark Observation: By inspecting the DHCPACK packet, I was able to see the server pushing the Router (Option 3), DNS (Option 6), and Domain Name (Option 15) to the workstation, automating the entire network setup.
