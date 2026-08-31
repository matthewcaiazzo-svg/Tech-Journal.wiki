# Module X: Firewall & Network Routing Lab

**Class:** SYS-255-01
**Date:** 2026-08-31

## Objectives
- Verify connectivity from fw01 (pfSense) to an external host via shell ping
- Access and use PowerShell on wks01 for basic network diagnostics
- Confirm browser-level connectivity from wks01 through Chrome
- Trace the route packets take from the private LAN to the WAN using tracert

## Key Concepts / Commands
- `ping` - from the pfSense shell (option 8) to test basic reachability to champlain.edu
- PowerShell diagnostics: `whoami`, `hostname`, `ping -n 1 google.com`, `ipconfig`
- `tracert -h 3 champlain.edu` - traces the first 3 hops from wks01 out to the WAN, showing how packets leave the private LAN
- Navigating from a VM (wks01) to an external site via Edge to confirm full-stack connectivity (DNS, routing, browser)

## Screenshots
1. fw01 shell ping to champlain.edu
<img width="1217" height="258" alt="Screenshot from 2026-08-31 11-15-38" src="https://github.com/user-attachments/assets/2a9bfd24-ac33-405b-9df1-ce7f9dfa761e" />

2. wks01 PowerShell output (whoami, hostname, ping, ipconfig)
<img width="691" height="646" alt="Screenshot from 2026-08-31 11-40-57" src="https://github.com/user-attachments/assets/33ad2327-faeb-4509-b15d-23f03b1d0096" />

3. wks01 Edge navigation to champlain.edu, with VM window banner visible
<img width="691" height="646" alt="Screenshot from 2026-08-31 11-41-52" src="https://github.com/user-attachments/assets/1c2d3d25-58f7-4e00-866d-7bab25f2f976" />

4. wks01 tracert to champlain.edu, hops 1-3
<img width="620" height="254" alt="Screenshot from 2026-08-31 11-44-11" src="https://github.com/user-attachments/assets/fbdacfa0-e6e0-48b6-8361-ceb3ed4226a3" />


## What I Learned
Walking through this lab reinforced how to check connectivity at different layers, from the firewall shell itself, down to a workstation's OS-level tools, and finally the browser. It also made the routing path from LAN to WAN more concrete by watching the actual hops in tracert.

## Problems & Fixes
- Not as sharp on Proxmox and a bit rusty with pfSense - didn't hit any specific term I couldn't figure out, but these two tools in general were the least familiar part of the lab.
