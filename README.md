# Network Administrator Home Lab (VMware Workstation)

A self-built lab that mirrors the day-to-day duties of a municipal network administrator: firewall and network segmentation, Active Directory, DNS/DHCP, VPN, monitoring, vulnerability scanning, VoIP, and disaster recovery. Built on a single Windows 11 PC with VMware Workstation Pro.

> Status: **Phase 1 in progress**: firewall installed and online.

## Lab goals

- Segment a network into separate zones and control traffic between them with a firewall.
- Stand up a Windows domain (Active Directory, DNS, DHCP, Group Policy) and join a client to it.
- Add remote access, monitoring, security tooling, and a recovery test, and document it the way a real IT team would.

## Network design

Each zone is its own VMware **LAN segment** (an isolated virtual switch). Only VMs plugged into the same segment can see each other. The pfSense firewall has one adapter in each segment and routes between them, the same role a firewall plays between VLANs (virtual LANs) in an office.

```mermaid
flowchart TB
    NET((Internet)) --- WAN["WAN (VMware NAT)<br/>DHCP from VMware"]
    WAN --- FW["FW01 · pfSense CE 2.9.2"]
    FW --- A["VLAN10-Admin<br/>10.10.10.0/24"]
    FW --- U["VLAN20-Users<br/>10.10.20.0/24"]
    FW --- S["VLAN30-Servers<br/>10.10.30.0/24"]
    FW --- V["VLAN40-Voice<br/>10.10.40.0/24"]
    FW --- D["VLAN50-DMZ<br/>10.10.50.0/24"]
```

### IP plan

| Zone | Subnet | Gateway | Purpose |
| --- | --- | --- | --- |
| Admin | 10.10.10.0/24 | 10.10.10.1 | IT admin workstation; firewall management |
| Users | 10.10.20.0/24 | 10.10.20.1 | Staff computers |
| Servers | 10.10.30.0/24 | 10.10.30.1 | Domain controller, monitoring, security tools |
| Voice | 10.10.40.0/24 | 10.10.40.1 | Phone system (VoIP) and softphones |
| DMZ | 10.10.50.0/24 | 10.10.50.1 | Public-facing web server |

**Addressing convention:** `.1` is the gateway, `.2–.99` are reserved for static devices (servers, switches, printers), and the DHCP pool sits above that (for example, `.100–.150` on Admin). Keeping static and dynamic addresses separate prevents conflicts, and a small pool makes unknown devices easier to spot.

## Phase 1: Firewall (FW01)

### 1. Build the VM and virtual networks
- VM: FreeBSD 64-bit guest (pfSense is built on FreeBSD), 2 vCPU, 2 GB RAM, 20 GB disk.
- Six network adapters: adapter 1 = NAT (the WAN/internet side), adapters 2–6 = the five LAN segments.
- Recorded every adapter's **MAC address** (its unique hardware ID). The OS names adapters `em0`–`em5`, which don't always match VMware's order. Matching by MAC guarantees each network lands on the right interface.

![Adapter MAC notes](images/01-mac-notes.png)

### 2. Install pfSense Community Edition
- Used Netgate's online installer, which downloads pfSense through the WAN adapter.

![Installer welcome](images/02-installer-welcome.png)

- Assigned **WAN = em0** (DHCP client from VMware NAT) and **LAN = em1** (Admin), confirmed by MAC address.

![Selecting the LAN interface by MAC](images/03-lan-interface-select.png)

- Set the Admin LAN to `10.10.10.1/24` with a DHCP pool of `10.10.10.100–150`, replacing the default `192.168.1.1`, which commonly clashes with home routers.

![LAN IP and DHCP settings](images/04-lan-ip-dhcp.png)
![Interface assignment confirmed](images/05-interface-confirm.png)

- Storage: **ZFS** (a filesystem that checksums data and supports snapshots) on a **GPT** partition table. Single-disk "stripe", so no redundancy. On real hardware with two drives, a mirror (like RAID 1) would be the choice.

![ZFS and GPT options](images/06-zfs-gpt.png)

### 3. Verify
- The console shows the WAN with a DHCP address and the LAN on `10.10.10.1/24`.

![pfSense console](images/07-console-menu.png)

- Pinged `8.8.8.8` from the firewall: 3/3 replies, 0% loss, confirming outbound internet through the WAN.

![WAN ping test](images/08-wan-ping.png)

## Phase 1: Admin workstation (CL01)

### 1. Build the VM
- Windows 11 Enterprise (90-day evaluation), 2 vCPU, 4 GB RAM, 64 GB disk, virtual TPM (Trusted Platform Module, which Windows 11 requires).
- One network adapter on the **VLAN10-Admin** LAN segment, the same virtual switch as the firewall's LAN port.
- Chose "install the OS later" to skip VMware Easy Install, then attached the Windows ISO.

![CL01 hardware](images/09-cl01-hardware.png)

### 2. Install Windows
- At first-time setup, chose **Set up for work or school > Domain join instead** to create a local account (`labuser`) instead of a Microsoft account. The PC joins the lab domain later, once the domain controller exists.
- Installed VMware Tools for display, mouse, and clean-shutdown drivers.

![CL01 desktop](images/10-cl01-desktop.png)

### 3. Rename and verify
- Renamed the PC with `Rename-Computer -NewName CL01 -Restart`. It failed with "Access is denied" until PowerShell was run as Administrator, because of UAC (User Account Control).

![Elevated PowerShell](images/12-cl01-rename-admin.png)

- `ipconfig /all` confirms that pfSense is doing its job: CL01 leased `10.10.10.100` (the first address in the pool), and its gateway, DHCP server, and DNS server are all `10.10.10.1`.

![CL01 ipconfig](images/13-cl01-renamed-ipconfig.png)

## Key concepts so far
- **Segmentation:** separate zones limit how far a problem (like an infected laptop) can spread. The firewall decides what crosses between them.
- **WAN vs. LAN:** WAN is the untrusted outside; LANs are internal zones.
- **DHCP vs. static:** servers and network gear get fixed addresses, and clients get leased ones.
- **Verify each layer before building on it:** a quick ping now rules out the WAN if something breaks later.
- **DHCP process:** a client broadcasts a request on its segment, and the DHCP server on that segment leases it an address, gateway, and DNS server. A `169.254.x.x` (APIPA, Automatic Private IP Addressing) address means no DHCP server answered.
- **Layers of NAT (Network Address Translation):** lab traffic is translated by pfSense, then by VMware's NAT network, then by the home router.
- **Local vs. Microsoft vs. domain accounts:** businesses manage logins centrally through Active Directory instead of personal Microsoft accounts.
- **Enterprise DNS:** the domain's DNS server answers internal names itself, forwards public names to outside resolvers, and holds SRV (service) records that let computers find the domain controller.
- **Least privilege and UAC:** even an admin account runs programs with standard rights until it is explicitly elevated.

## Next steps
- [x] Windows 11 admin workstation (CL01) on the Admin LAN
- [ ] pfSense web setup, remaining interfaces, firewall rules
- [ ] Windows Server 2022 domain controller: AD DS, DNS, DHCP, Group Policy
- [ ] Join CL01 to the domain
- [ ] Phase 2: WireGuard VPN, DMZ web server, Suricata IDS, Wazuh SIEM, Greenbone vulnerability scans
- [ ] Phase 3: FreePBX VoIP, Zabbix monitoring, disaster-recovery test
