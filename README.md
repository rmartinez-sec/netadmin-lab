# Network Administrator Home Lab (VMware Workstation)

A self-built lab that mirrors the day-to-day duties of a municipal network administrator: firewall and network segmentation, Active Directory, DNS/DHCP, VPN, monitoring, vulnerability scanning, VoIP, and disaster recovery. Built on a single Windows 11 PC with VMware Workstation Pro.

> Status: **Phase 1 in progress**: Firewall rules built and tested on all VLANs; admin workstation online.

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

## Phase 1: pfSense setup wizard

pfSense only serves its web configurator from the LAN side by default, so the wizard was run from CL01's browser at `https://10.10.10.1`. Edge warned that the connection wasn't private because pfSense uses a **self-signed certificate** (one the firewall generated itself, not a trusted public authority). That warning is expected on an isolated lab network when you know you're talking to your own device; it would not be safe to click past on a random website.

### 1. General Information
- Signed in with the factory default (`admin` / `pfsense`) and changed the password immediately. Default credentials are public knowledge, so leaving them in place would let anyone who reached this page take over the firewall.
- Hostname `fw01`, domain `corp.test`.
- Primary DNS: `1.1.1.1` (Cloudflare). Secondary: `9.9.9.9` (Quad9, which also blocks domains known to be malicious).
- Unchecked **Override DNS** so VMware's WAN DHCP server cannot replace those choices with its own.

![General Information](images/14-pfsense-general-info.png)

By default, pfSense's DNS Resolver does not forward client lookups to those two servers. It resolves them **recursively**, starting at the internet's root DNS servers. The servers entered here mainly handle pfSense's own lookups.

### 2. Time and WAN
- Left the time server at the default, `2.pfsense.pool.ntp.org`, a public pool of Network Time Protocol (NTP) servers, and set the timezone to `America/Chicago`. Accurate time keeps logs in order, and Kerberos (the protocol Active Directory uses to authenticate) rejects sign-ins when clocks differ by more than five minutes.

![Time Server Information](images/15-pfsense-time-server.png)

- Left WAN as DHCP, since VMware hands out that address.
- Unchecked **Block RFC1918 Private Networks**. Request for Comments (RFC) 1918 reserves private ranges like `192.168.x.x` and `10.x.x.x`. This WAN sits on VMware's private `192.168.145.0/24` network, so the block would drop traffic from the lab's own upstream path.
- Unchecked **Block bogon networks**. Bogons are address ranges that should not appear on the public internet. Behind several layers of NAT, this block can cause confusing drops.

![WAN RFC1918 and bogon blocks unchecked](images/16-pfsense-wan-blocks.png)

- Left the LAN at `10.10.10.1/24`. Changing it mid-wizard would have cut off CL01.

### 3. Dashboard
The wizard completed, and the browser tab now shows `fw01.corp.test`.

![Wizard completed](images/17-pfsense-wizard-complete.png)

The dashboard confirms the settings took effect: name `fw01.corp.test`, signed in as `admin@10.10.10.100` (CL01's DHCP address), version 2.9.2-RELEASE (already the latest), and both interfaces up — WAN `192.168.145.138` and LAN `10.10.10.1`. The DNS server list starts with `127.0.0.1` and `::1` (localhost, IPv4 and IPv6), meaning pfSense queries its own DNS Resolver first, then falls back to `1.1.1.1` and `9.9.9.9`.

![pfSense dashboard](images/18-pfsense-dashboard.png)

## Phase 1: VLAN interfaces (Step 7)

**Interfaces > Assignments** is where unused ports are added to pfSense. Assignment maps a port to a name; configuration (Enable, IP address, and so on) happens on each interface's own page. The four unused ports were added and matched to the earlier MAC notes:

| Interface | Port (MAC) | Name | Address |
| --- | --- | --- | --- |
| OPT1 (Optional 1) | em2 (`00:0c:29:a6:93:30`) | USERS | 10.10.20.1/24 |
| OPT2 | em3 (`00:0c:29:a6:93:3a`) | SERVERS | 10.10.30.1/24 |
| OPT3 | em4 (`00:0c:29:a6:93:44`) | VOICE | 10.10.40.1/24 |
| OPT4 | em5 (`00:0c:29:a6:93:4e`) | DMZ | 10.10.50.1/24 |

![Unused ports added by MAC](images/19-pfsense-assign-ports.png)

On each interface: **Enable**, IPv4 **Static IPv4**, IPv6 **None**, and **IPv4 Upstream gateway** left at **None**. Setting a gateway makes pfSense treat the interface as a WAN-type interface. These are inside networks, so they have no next hop.

After Save, a banner said the changes must be applied. **Save** writes the settings; **Apply Changes** makes them active.

![USERS interface configured](images/20-pfsense-users-interface.png)

Renaming LAN to ADMIN failed with input errors because the DHCPv6 (DHCP for IPv6) Server and Router Advertisements services were still active on LAN, while its IPv6 type was already **None**. Disabled the DHCPv6 server under **Services > DHCPv6 Server** on LAN, set Router Advertisement mode to **Disabled**, and the rename then saved.

![LAN rename blocked by IPv6 services](images/21-pfsense-lan-ipv6-error.png)

![Interfaces renamed](images/22-pfsense-assignments-named.png)

The dashboard Interfaces box shows all six links up at 1000baseT full-duplex: WAN `192.168.145.138`, ADMIN `10.10.10.1`, USERS `10.10.20.1`, SERVERS `10.10.30.1`, VOICE `10.10.40.1`, and DMZ `10.10.50.1`.

![All six interfaces up](images/23-pfsense-interfaces-up.png)

There is no DHCP server on the four new segments yet, so a client plugged into one of them would get an APIPA (`169.254.x.x`) address until DHCP is set up.

## Phase 1: DHCP on the new VLANs

Enabled a DHCP server on USERS, SERVERS, VOICE, and DMZ under **Services > DHCP Server**. Each pool is `10.10.X.100–10.10.X.150` (where X is 20, 30, 40, or 50), matching ADMIN. Addresses `.2–.99` stay reserved for static devices. DNS and gateway were left blank, so pfSense hands out its own interface address for both; DNS will point at DC01 later. pfSense filled in the subnet and available range from the interface configuration.

![USERS DHCP pool](images/24-dhcp-users-pool.png)
![SERVERS DHCP server](images/25-dhcp-servers.png)

**Deny Unknown Clients** can be set to allow leases only for known MAC addresses, which is useful on a sensitive segment. It was left at **Allow all clients** for the lab.

A banner noted that ISC (Internet Systems Consortium) DHCP has reached end-of-life and will be removed in a future pfSense version. **Kea** is the replacement backend. A switch is planned later; the pools stay the same either way.

![ISC DHCP end-of-life banner](images/26-dhcp-isc-eol-banner.png)
![DMZ DHCP server](images/27-dhcp-dmz.png)

### Test
The hypothesis before the test: CL01 would get a USERS lease, but a ping to the gateway would fail because the new interfaces have no firewall rules, and moving back to ADMIN would work.

Moved CL01's VMware LAN segment to VLAN20-Users, then ran `ipconfig /release` and `ipconfig /renew`. CL01 received `10.10.20.100`, mask `255.255.255.0`, gateway `10.10.20.1`, and DNS suffix `corp.test`. A ping to `10.10.20.1` timed out with 100% loss. That is expected: pfSense default-denies traffic on a new interface until you add rules, but it automatically adds hidden allow rules for DHCP, so the lease still works. ADMIN can still reach the firewall because of the anti-lockout rule and the default "allow LAN to any" rule.

![CL01 lease and failed ping on USERS](images/28-cl01-users-test.png)

Moved CL01 back to VLAN10-Admin. It received `10.10.10.100` again, and pings to `10.10.10.1` replied with TTL (Time To Live) 64. FreeBSD and Linux default to 64; Windows defaults to 128. That difference is a common OS fingerprinting hint. Both predictions were correct.

![CL01 back on ADMIN, ping replies](images/29-cl01-back-to-admin.png)

## Phase 1: Firewall rules for the USERS VLAN

After DHCP was working, the next step was deciding what a staff PC on VLAN20-Users is allowed to reach. USERS can reach the internet (to browse, check email, and get updates), the Servers network, and the DMZ (demilitarized zone, the public-facing web server network). It must stay away from ADMIN (where everything is managed) and VOICE (the phone network).

**How pfSense evaluates rules**
- Rules are checked on the interface where traffic **enters** the firewall, from top to bottom. The **first match wins**, and later rules are not checked.
- Traffic that matches no rule is dropped. This is called **default deny**, and it is why a new VLAN starts with no access.
- **Block** drops traffic silently, so the client waits until it times out. **Reject** drops it too, but sends back a "refused" reply, which tells a scanner that something is there. Block was used here.
- pfSense is **stateful**: it tracks each connection, so replies to traffic a client started are let back in automatically. NAT (Network Address Translation) hides the internal `10.10.x.x` addresses behind the firewall's WAN address. So Users get outbound internet, but nothing on the internet can start a connection inbound through WAN, which also has no allow rules.

**Lesson learned: check the interface tab.** The first rule was accidentally created on the **WAN** tab. The **Interface** field on the Add page defaults to whichever tab you opened Add from. A rule on WAN only sees traffic coming in from the internet, so it would never match USERS traffic. It was fixed by editing the rule and changing **Interface** to USERS.

![Rule accidentally created on the WAN tab](images/30-fw-rule-on-wan-mistake.png)
![DNS rule moved to the USERS tab](images/31-fw-users-dns-rule.png)

**Rules on USERS, top to bottom**

| # | Action | Protocol | Source | Destination | Port | Description |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Pass | TCP/UDP | USERS subnets | USERS address | 53 (DNS) | Allow DNS to firewall |
| 2 | Block | Any | USERS subnets | ADMIN subnets | * | Block Users to Admin |
| 3 | Block | Any | USERS subnets | VOICE subnets | * | Block Users to Voice |
| 4 | Block | Any | USERS subnets | This Firewall (self) | * | Block Users to firewall |
| 5 | Pass | Any | USERS subnets | Any | * | Allow Users to everything else |

- **Rule 1 (DNS):** allows name lookups to the firewall, which DHCP currently hands out as the DNS (Domain Name System) server. DNS mostly uses UDP (User Datagram Protocol), but falls back to TCP (Transmission Control Protocol) for large answers, so both are allowed.
- **Rules 2 and 3:** keep user PCs, and any malware on them, off the admin and phone networks.
- **Rule 4:** the firewall answers on *every* one of its addresses, so blocking ADMIN's `10.10.10.1` alone is not enough. **This Firewall (self)** covers all of them at once, including the web GUI (graphical user interface) at `https://10.10.20.1`.
- **Rule 5:** anything that gets past the blocks is traffic Users are supposed to have (internet, Servers, DMZ). Without it, default deny would block all of it.

**Why rule 1 must sit above rule 4:** rule 4 blocks everything to the firewall, including DNS to `10.10.20.1`. Because rule 1 comes first, a DNS query matches it and is passed before rule 4 is ever checked. If the order were reversed, Users would lose DNS.

![All five USERS firewall rules](images/32-fw-users-all-rules.png)

After saving, clicked **Apply Changes** to put the rules into effect.

### Test
Predictions before testing: DNS lookups and web browsing would work, and reaching ADMIN or the firewall's web page would fail.

Moved CL01's VMware LAN segment to VLAN20-Users and ran `ipconfig /release` and `ipconfig /renew` to get a new lease: `10.10.20.100`.

| Test | Result | Rule shown |
| --- | --- | --- |
| `nslookup google.com` | Returned Google's IP addresses | 1 (DNS pass) |
| `https://www.google.com` in a browser | Loaded | 5 (allow the rest) |
| `ping 10.10.10.1` | 4 × "Request timed out" (100% loss) | 2 (block ADMIN) |
| `https://10.10.20.1` | `ERR_CONNECTION_TIMED_OUT` | 4 (block firewall) |

- `nslookup google.com` asks the DNS server to look up a name. "Server: UnKnown" is harmless: nslookup tries to find a name for the DNS server `10.10.20.1`, and there is no reverse-lookup (PTR, pointer record) set up for it.
- Both timeouts are the signature of **Block**: the packets are dropped with no reply.

All four results matched the predictions.

![CL01 tests on VLAN20-Users](images/33-fw-users-tests.png)

Moved CL01 back to VLAN10-Admin to regain management access to pfSense.

**Planned follow-up:** rule 5 currently allows all of the Servers network. Once DC01 (the domain controller) exists, USERS-to-Servers access will be narrowed to DC01's services only, following least privilege (giving only the access that is needed).

## Phase 1: Firewall rules for SERVERS, VOICE, and DMZ

**Key idea: each tab only controls traffic that *starts* on its VLAN.** pfSense checks the rules on the interface where traffic enters the firewall. What can reach *into* a VLAN is decided on the other VLANs' tabs. For example, the USERS rules block USERS from ADMIN and VOICE but allow Servers, so they already control what Users can do to Servers. The SERVERS tab only controls traffic the servers start themselves.

### SERVERS: one rule
Servers need wide outbound reach. The vulnerability scanner scans every subnet, Zabbix (a monitoring tool) monitors every device, and all servers need updates. So SERVERS gets a single pass rule:

| Action | Protocol | Source | Destination | Description |
| --- | --- | --- | --- | --- |
| Pass | Any | SERVERS subnets | Any | Allow Servers outbound |

![SERVERS outbound rule](images/34-fw-servers-rule.png)

### VOICE and DMZ: seven rules each
Both use the same layout as USERS: a DNS exception at the top, blocks for every internal network and the firewall, then a pass for everything else.

| # | Action | Protocol | Source | VOICE destination | DMZ destination |
| --- | --- | --- | --- | --- | --- |
| 1 | Pass | TCP/UDP | Own subnets | VOICE address, port 53 (DNS) | DMZ address, port 53 (DNS) |
| 2 | Block | Any | Own subnets | ADMIN subnets | ADMIN subnets |
| 3 | Block | Any | Own subnets | USERS subnets | USERS subnets |
| 4 | Block | Any | Own subnets | SERVERS subnets | SERVERS subnets |
| 5 | Block | Any | Own subnets | DMZ subnets | VOICE subnets |
| 6 | Block | Any | Own subnets | This Firewall (self) | This Firewall (self) |
| 7 | Pass | Any | Own subnets | Any | Any |

- **VOICE:** phones and FreePBX (the phone system server) need DNS and internet for updates, but they have no reason to reach other internal networks. Blocking them from the other internal networks keeps the phone network separate from PCs and servers.
- **DMZ:** the DMZ faces the internet and is the most likely place to be compromised first. Blocking it from every internal network stops **lateral movement**, where an attacker hops from a hacked machine to others.
- **Planned Phase 2 exception:** DMZ hosts will need to send logs to Wazuh (the security information and event management, or SIEM, server) on TCP 1514/1515. That pass rule will go above the block rules so it is matched first.

![VOICE firewall rules](images/35-fw-voice-rules.png)
![DMZ firewall rules](images/36-fw-dmz-rules.png)

**Lesson learned: check descriptions after copying a rule.** A rule copied from USERS to VOICE kept its old description, "Block Users to Admin". It was corrected. Descriptions show up in firewall logs, so a wrong one can mislead troubleshooting.

### DMZ test
Moved CL01 to VLAN50-DMZ. `ipconfig /release` showed "An address has not yet been associated with the network endpoint." This was harmless: the adapter had no lease yet after switching segments. `ipconfig /renew` got `10.10.50.100`.

| Test | Result | Rule shown |
| --- | --- | --- |
| `nslookup google.com` | Returned Google's IP addresses | 1 (DNS pass) |
| `https://www.google.com` in a browser | Loaded | 7 (allow the rest) |
| `ping 10.10.10.1` | 100% loss | 2 (block ADMIN) |
| `ping 10.10.20.1` (no screenshot) | 100% loss | 3 (block USERS) |

**Why the ping to `10.10.20.1` was stopped by "Block DMZ to Users":** `10.10.20.1` is one of the firewall's own addresses, but it is also inside the USERS subnet `10.10.20.0/24`. Rule 3 (destination USERS subnets) sits above rule 6 (destination This Firewall (self)), so it matches first.

![CL01 tests on VLAN50-DMZ](images/37-cl01-dmz-test.png)

CL01 was then returned to VLAN10-Admin and got `10.10.10.100` again.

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
- **Self-signed certificates:** a certificate the device generates itself. Browsers warn because no public authority vouches for it. That is fine when you know you are on your own isolated lab device, and not fine on a random website.
- **Default-credential hardening:** factory logins are public knowledge, so changing them is the first hardening step.
- **Recursive vs. forwarding DNS:** a recursive resolver starts at the root servers and follows the chain itself; a forwarding resolver hands the query to another DNS server (like `1.1.1.1`) and caches the answer.
- **NTP:** Network Time Protocol keeps clocks in sync. Logs depend on it, and Kerberos fails if clocks drift more than five minutes.
- **RFC1918 and bogons:** RFC 1918 reserves private address space. Bogons are ranges that should not appear on the public internet. Both WAN blocks are meant for a firewall that faces the real internet; they can break a lab WAN that sits on a private network behind NAT.
- **Interface assignment vs. configuration:** assignment maps a network port to a name (OPT1, USERS, and so on). Configuration is where that interface is enabled and given an IP address.
- **Saved vs. applied:** Save writes the change; Apply Changes puts it into effect. Until you apply, the running firewall still uses the old settings.
- **Upstream gateway and WAN-type interfaces:** setting an upstream gateway tells pfSense this interface has a next hop toward the internet, so it treats it as a WAN. Inside networks leave the gateway at None.
- **Default deny (implicit deny):** a firewall drops traffic that no rule allows. New pfSense interfaces start this way, which is why the USERS ping failed.
- **Anti-lockout rule:** pfSense automatically allows management access from the LAN (ADMIN) so you cannot lock yourself out of the web configurator.
- **Hidden DHCP rules:** pfSense adds allow rules for DHCP on an interface with a DHCP server, even when no other traffic is permitted. That is why the lease succeeded while the ping failed.
- **TTL as an OS hint:** Time To Live is a hop limit on a packet. Default starting values differ by OS (64 on FreeBSD and Linux, 128 on Windows), which is used in OS fingerprinting.
- **DHCP release and renew:** `ipconfig /release` drops the current lease; `/renew` requests a new one. Useful after moving a client to a different network.

## Next steps
- [x] Windows 11 admin workstation (CL01) on the Admin LAN
- [x] pfSense web setup wizard
- [x] Assign the remaining four VLAN interfaces
- [x] DHCP servers on USERS, SERVERS, VOICE, and DMZ (static `.2–.99`, pool above that)
- [x] Firewall rules for the USERS VLAN
- [x] Firewall rules for SERVERS, VOICE, and DMZ
- [ ] (Optional, later) Switch the DHCP backend from ISC DHCP to Kea
- [ ] Windows Server 2022 domain controller: AD DS, DNS, DHCP, Group Policy
- [ ] Phase 2 rule exceptions (Wazuh agents 1514/1515, DMZ web 80/443 only, narrow Users to DC01)
- [ ] Join CL01 to the domain
- [ ] Phase 2: WireGuard VPN, DMZ web server, Suricata IDS, Wazuh SIEM, Greenbone vulnerability scans
- [ ] Phase 3: FreePBX VoIP, Zabbix monitoring, disaster-recovery test
