# Assessment Preparation Plan: Lab Rebuild

## I. Network Diagram Specifications
*Use [diagrams.net](https://app.diagrams.net) to create a map containing the following:*

*   **Devices & Hostnames:**
    *   **fw01** (PfSense Firewall)
    *   **ad01** (Windows Server 2022 - Domain Controller)
    *   **dhcp01** (Rocky Linux - DHCP Server)
    *   **wks01** (Windows 10 - Workstation)
*   **IP Addressing Scheme:**
    *   **WAN Gateway:** 10.0.17.2
    *   **LAN Gateway (fw01):** 10.0.5.2
    *   **DNS Server (ad01):** 10.0.5.5
    *   **DHCP Server (dhcp01):** 10.0.5.3
    *   **Workstation (wks01):** 10.0.5.x (Dynamic)
*   **Services:**
    *   **fw01:** Routing, NAT, Firewall.
    *   **ad01:** ADDS (Active Directory), DNS (A/PTR Records).
    *   **dhcp01:** DHCP Service, Secured SSH (Root login disabled).
    *   **wks01:** Domain Joined Client.
*   **Cabling:**
    *   Connect **fw01** to WAN (External) and LAN (Internal).
    *   Connect **ad01, dhcp01,** and **wks01** to the LAN segment behind **fw01**.

---

## II. Rebuild Execution Order
*Follow these steps in order to rebuild the environment from scratch.*

### Step 1: Firewall Setup (fw01)
1.  Assign network adapters (net0 to WAN, net1 to LAN).
2.  Configure WAN IP (Assigned IP from Canvas).
3.  Configure LAN IP (10.0.5.2) with no upstream gateway.
4.  Configure DNS (8.8.8.8) and enable HTTPS.
5.  Verify connectivity via `ping` from the shell.

### Step 2: Linux Configuration (dhcp01)
1.  Set static IP (10.0.5.3), Gateway (10.0.5.2), and DNS (10.0.5.5).
2.  Create a privileged user and add to the `wheel` group.
3.  Configure the DHCP service with the required scope and lease times.
4.  Secure SSH: Edit `/etc/ssh/sshd_config` to set `PermitRootLogin no`.
5.  Restart `sshd` and verify login via SSH from `wks01`.

### Step 3: Active Directory & DNS (ad01)
1.  Set static IP (10.0.5.5) and point DNS to itself (127.0.0.1).
2.  Install ADDS Role and promote to Domain Controller (`yourname.local`).
3.  Create DNS Records:
    *   **A Records:** Create entries for `fw01` and `dhcp01`.
    *   **Reverse Lookup Zones:** Create for `10.0.5.0/24` and add PTR records.
4.  **OU Structure:** Create `SYS255` with child OUs: `Accounts`, `Computers`, and `Groups`.
5.  **Users & Groups:** 
    *   Create Alice, Bob, Charlie.
    *   Create `custom-desktop` group (Members: Alice, Bob).
    *   Move `wks01` to `SYS255\Computers`.

### Step 4: Group Policy Objects (GPO)
1.  **sys255-desktop:** Apply to `SYS255` OU.
    *   Security Filter: `custom-desktop` group only.
    *   Policy: Enable "Remove Recycle Bin."
2.  **DisableLastLogin:** Apply to `SYS255\Computers` OU.
    *   Security Filter: Domain Computers only.
    *   Policy: Enable "Do not display last user name."

### Step 5: Workstation Join (wks01)
1.  Set DNS to `10.0.5.5`.
2.  Rename hostname to `wks01-yourfirstname`.
3.  Join the domain `yourname.local`.
4.  Verify login with a domain user account and test `nslookup` for `fw01` and `yourname.local`.
