# Restaurant Network Infrastructure – Cisco Packet Tracer

A multi-router restaurant network designed and simulated in **Cisco Packet Tracer**. The project connects multiple LANs through Cisco routers and provides central network services, including DHCP, DNS, HTTP/HTTPS, email, and FTP.

**Project owner:** Amara Sesay  
**Project type:** Networking design, configuration, and simulation  
**Simulation platform:** Cisco Packet Tracer

> **Documentation source:** This README is based on the supplied Packet Tracer topology screenshot and the 30-page document containing the `show running-config` outputs for routers R1–R6, switch configurations for S1 and S2, and screenshots of the server services. Values below are recorded as shown in those materials. Items identified as issues are not silently corrected.

---

## 1. Project overview

The restaurant network is designed to connect staff workstations and network services across several departments or work areas. The topology uses:

- Six routers (R1–R6)
- Two documented access switches (S1 and S2)
- Multiple Ethernet LANs
- Serial router-to-router links
- A DHCP server
- A web server
- A combined DNS, email, and FTP server
- Static routing between remote LANs

The network uses IPv4 addressing. Client devices in remote LANs are configured to obtain their network settings from the central DHCP server using DHCP relay (`ip helper-address`).

## 2. Network objectives

1. Connect the restaurant's departments and work areas.
2. Allow devices on different LANs to communicate through routers.
3. Automatically assign client IP settings using DHCP.
4. Resolve the restaurant website name through DNS.
5. Host the restaurant website using HTTP and HTTPS.
6. Provide email communication for staff.
7. Provide FTP file-transfer service.
8. Practise router configuration, static routing, DHCP relay, and network troubleshooting.

## 3. Network topology

The supplied topology screenshot shows a multi-router network with several LAN segments and serial WAN connections. The configuration document identifies six routers, R1 through R6.

### Main network devices

| Device | Role recorded in the project |
|---|---|
| R1 | Router connecting LAN1 and LAN2; central connection to other router links |
| R2 | Router for LAN3 |
| R3 | Router for LAN4 |
| R4 | Router for LAN5 |
| R5 | Router for the LAN labelled LAN6 in the DHCP pool screenshot |
| R6 | Additional router configuration supplied; its recorded addresses overlap with R4/R5 and require verification |
| S1 | Access switch; default VLAN configuration |
| S2 | Access switch; default VLAN configuration |
| DHCP server | Central DHCP service |
| HTTP server | Restaurant website |
| DNS / Email / FTP server | Shared application-services server |

The topology screenshot also contains other LAN labels. The available router and DHCP documentation explicitly provides configurations for LAN1–LAN6. No verified configuration for LAN7 or LAN8 is included in the supplied router/server configuration document.

## 4. IPv4 addressing plan

### 4.1 LAN addressing recorded in the router and DHCP configurations

| LAN / pool | Network address | Subnet mask | Default gateway | DHCP start address | Maximum users |
|---|---|---|---|---|---:|
| LAN1 | `192.168.1.0` | `255.255.255.0` | `192.168.1.1` | `192.168.1.10` | 100 |
| LAN2 | `192.168.2.0` | `255.255.255.0` | `192.168.2.1` | `192.168.2.10` | 100 |
| LAN3 | `192.168.3.0` | `255.255.255.0` | `192.168.3.1` | `192.168.3.11` | 100 |
| LAN4 | `192.168.4.0` | `255.255.255.0` | `192.168.4.1` | `192.168.4.12` | 100 |
| LAN5 | `192.168.5.0` | `255.255.255.0` | `192.168.5.1` | `192.168.5.10` | 100 |
| LAN6 (as entered) | `192.167.6.0` | `255.255.255.0` | `192.167.6.1` | `192.167.6.10` | 50 |

**Important:** The LAN6 pool is entered as `192.167.6.0/24`, not `192.168.6.0/24`. The R1–R5 static routes also refer to `192.167.6.0`. This may be an addressing typo, but it must be checked in the `.pkt` file before changing it. The R6 configuration separately uses `192.168.5.1` on its LAN interface, which duplicates R4's LAN gateway.

### 4.2 Server addressing

| Server | IP address | Role |
|---|---:|---|
| DHCP server | `192.168.1.2` | DHCP address allocation |
| HTTP / HTTPS server | `192.168.1.3` | Restaurant website |
| DNS / Email / FTP server | `192.168.2.3` | DNS, email, and FTP services |

The DHCP pools specify `192.168.2.3` as the DNS server address.

### 4.3 Serial WAN addressing recorded in router configurations

The following addresses and masks are copied from the router configurations. The serial interfaces use `255.255.0.0` (`/16`) in the supplied configuration.

| Router | Serial interface | IP address | Subnet mask | Clock rate shown |
|---|---|---:|---:|---:|
| R1 | S0/1/0 | `13.2.2.1` | `255.255.0.0` | 2000000 |
| R1 | S0/1/1 | `12.1.1.1` | `255.255.0.0` | 2000000 |
| R2 | S0/1/0 | `12.1.1.2` | `255.255.0.0` | Not shown |
| R3 | S0/1/0 | `13.2.2.2` | `255.255.0.0` | Not shown |
| R3 | S0/1/1 | `14.3.3.1` | `255.255.0.0` | 2000000 |
| R4 | S0/1/0 | `14.3.3.2` | `255.255.0.0` | Not shown |
| R4 | S0/1/1 | `15.4.4.1` | `255.255.0.0` | 2000000 |
| R5 | S0/1/0 | `15.4.4.2` | `255.255.0.0` | Not shown |
| R5 | S0/1/1 | `16.5.5.1` | `255.255.0.0` | 2000000 |
| R6 | S0/1/0 | `15.4.4.2` | `255.255.0.0` | Not shown |
| R6 | S0/1/1 | `16.5.5.1` | `255.255.0.0` | Not shown |

**WAN verification required:** R5 and R6 have identical serial IP addresses in the supplied running configurations. This creates an IP-address conflict if those interfaces are on the same connected network. Also verify whether `/16` is intentional; point-to-point serial links are commonly assigned small subnets such as `/30`, but the actual project configuration shown here is `/16`. Do not change the masks without checking both ends of every serial link.

## 5. Router configuration

The routers use Cisco IOS 15.1 in the supplied outputs. Static routes are configured with `ip route`. The following sections preserve the recorded interface addresses and route statements.

### 5.1 Router R1

**LAN interfaces**

| Interface | IP address | Subnet mask | Function |
|---|---:|---:|---|
| G0/0 | `192.168.1.1` | `255.255.255.0` | LAN1 gateway |
| G0/1 | `192.168.2.1` | `255.255.255.0` | LAN2 gateway; DHCP relay to `192.168.1.2` |

**Serial interfaces**

- S0/1/0: `13.2.2.1 255.255.0.0`, clock rate `2000000`
- S0/1/1: `12.1.1.1 255.255.0.0`, clock rate `2000000`

**Recorded R1 configuration commands**

```cisco
hostname R1
service password-encryption

interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 duplex auto
 speed auto
 no shutdown
exit

interface GigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 192.168.1.2
 duplex auto
 speed auto
 no shutdown
exit

interface Serial0/1/0
 ip address 13.2.2.1 255.255.0.0
 clock rate 2000000
 no shutdown
exit

interface Serial0/1/1
 ip address 12.1.1.1 255.255.0.0
 clock rate 2000000
 no shutdown
exit

ip classless
ip route 192.168.3.0 255.255.255.0 12.1.1.2
ip route 192.168.4.0 255.255.255.0 13.2.2.2
ip route 192.168.5.0 255.255.255.0 13.2.2.2
ip route 192.167.6.0 255.255.255.0 13.2.2.2
```

### 5.2 Router R2

**Interfaces**

- G0/0: `192.168.3.1/24`; DHCP relay to `192.168.1.2`
- G0/1: no IP address; administratively shutdown
- S0/1/0: `12.1.1.2/16`
- S0/1/1: no IP address; administratively shutdown

**Recorded R2 configuration commands**

```cisco
hostname R2
service password-encryption

interface GigabitEthernet0/0
 ip address 192.168.3.1 255.255.255.0
 ip helper-address 192.168.1.2
 duplex auto
 speed auto
 no shutdown
exit

interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
exit

interface Serial0/1/0
 ip address 12.1.1.2 255.255.0.0
 no shutdown
exit

interface Serial0/1/1
 no ip address
 clock rate 2000000
 shutdown
exit

ip classless
ip route 192.168.1.0 255.255.255.0 12.1.1.1
ip route 192.168.2.0 255.255.255.0 12.1.1.1
ip route 192.167.6.0 255.255.255.0 12.1.1.1
```

### 5.3 Router R3

**Interfaces**

- G0/0: `192.168.4.1/24`; DHCP relay to `192.168.1.2`
- G0/1: no IP address; administratively shutdown
- S0/1/0: `13.2.2.2/16`
- S0/1/1: `14.3.3.1/16`, clock rate `2000000`

**Recorded R3 configuration commands**

```cisco
hostname R3
service password-encryption

interface GigabitEthernet0/0
 ip address 192.168.4.1 255.255.255.0
 ip helper-address 192.168.1.2
 duplex auto
 speed auto
 no shutdown
exit

interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
exit

interface Serial0/1/0
 ip address 13.2.2.2 255.255.0.0
 no shutdown
exit

interface Serial0/1/1
 ip address 14.3.3.1 255.255.0.0
 clock rate 2000000
 no shutdown
exit

ip classless
ip route 192.168.1.0 255.255.255.0 13.2.2.1
ip route 192.168.2.0 255.255.255.0 13.2.2.1
ip route 192.168.3.0 255.255.255.0 13.2.2.1
ip route 192.168.5.0 255.255.255.0 14.3.3.2
ip route 192.167.6.0 255.255.255.0 14.3.3.2
```

### 5.4 Router R4

**Interfaces**

- G0/0: `192.168.5.1/24`; DHCP relay to `192.168.1.2`
- G0/1: no IP address; administratively shutdown
- S0/1/0: `14.3.3.2/16`
- S0/1/1: `15.4.4.1/16`, clock rate `2000000`

**Recorded R4 configuration commands**

```cisco
hostname R4
service password-encryption

interface GigabitEthernet0/0
 ip address 192.168.5.1 255.255.255.0
 ip helper-address 192.168.1.2
 duplex auto
 speed auto
 no shutdown
exit

interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
exit

interface Serial0/1/0
 ip address 14.3.3.2 255.255.0.0
 no shutdown
exit

interface Serial0/1/1
 ip address 15.4.4.1 255.255.0.0
 clock rate 2000000
 no shutdown
exit

ip classless
ip route 192.168.1.0 255.255.255.0 14.3.3.1
ip route 192.168.2.0 255.255.255.0 14.3.3.1
ip route 192.168.3.0 255.255.255.0 14.3.3.1
ip route 192.168.4.0 255.255.255.0 14.3.3.1
ip route 192.167.6.0 255.255.255.0 15.4.4.2
```

### 5.5 Router R5

**Interfaces**

- G0/0: `192.167.6.1/24`; DHCP relay to `192.168.1.2`
- G0/1: no IP address; administratively shutdown
- S0/1/0: `15.4.4.2/16`
- S0/1/1: `16.5.5.1/16`, clock rate `2000000`

**Recorded R5 configuration commands**

```cisco
hostname R5
service password-encryption

interface GigabitEthernet0/0
 ip address 192.167.6.1 255.255.255.0
 ip helper-address 192.168.1.2
 duplex auto
 speed auto
 no shutdown
exit

interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
exit

interface Serial0/1/0
 ip address 15.4.4.2 255.255.0.0
 no shutdown
exit

interface Serial0/1/1
 ip address 16.5.5.1 255.255.0.0
 clock rate 2000000
 no shutdown
exit

ip classless
ip route 192.168.1.0 255.255.255.0 15.4.4.1
ip route 192.168.2.0 255.255.255.0 15.4.4.1
ip route 192.168.3.0 255.255.255.0 15.4.4.1
ip route 192.168.4.0 255.255.255.0 15.4.4.1
ip route 192.168.5.0 255.255.255.0 15.4.4.1
```

### 5.6 Router R6

The supplied R6 running configuration contains the following addresses:

- G0/0: `192.168.5.1/24`; DHCP relay to `192.168.1.2`
- G0/1: no IP address; administratively shutdown
- S0/1/0: `15.4.4.2/16`
- S0/1/1: `16.5.5.1/16`

**Recorded R6 configuration commands**

```cisco
hostname R6
service password-encryption

interface GigabitEthernet0/0
 ip address 192.168.5.1 255.255.255.0
 ip helper-address 192.168.1.2
 duplex auto
 speed auto
 no shutdown
exit

interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
exit

interface Serial0/1/0
 ip address 15.4.4.2 255.255.0.0
 no shutdown
exit

interface Serial0/1/1
 ip address 16.5.5.1 255.255.0.0
 no shutdown
exit

ip classless
ip route 192.168.1.0 255.255.255.0 14.3.3.1
ip route 192.168.2.0 255.255.255.0 14.3.3.1
ip route 192.168.3.0 255.255.255.0 14.3.3.1
ip route 192.168.4.0 255.255.255.0 14.3.3.1
```

**R6 needs review:** G0/0 duplicates R4's `192.168.5.1`, and both serial addresses duplicate R5's serial addresses. The listed next hop `14.3.3.1` is also not directly connected according to R6's displayed interface addresses. Verify the intended R6 topology and correct its addressing and routes before relying on it.

## 6. DHCP server configuration

The DHCP server is shown with IP address `192.168.1.2`. DHCP service is enabled in the supplied screenshot.

### DHCP pools

| Pool name | Default gateway | DNS server | Start IP address | Subnet mask | Maximum users |
|---|---:|---:|---:|---:|---:|
| `LAN1_POOL` | `192.168.1.1` | `192.168.2.3` | `192.168.1.10` | `255.255.255.0` | 100 |
| `LAN2_POOL` | `192.168.2.1` | `192.168.2.3` | `192.168.2.10` | `255.255.255.0` | 100 |
| `LAN3_POOL` | `192.168.3.1` | `192.168.2.3` | `192.168.3.11` | `255.255.255.0` | 100 |
| `LAN4_POOL` | `192.168.4.1` | `192.168.2.3` | `192.168.4.12` | `255.255.255.0` | 100 |
| `LAN5_POOL` | `192.168.5.1` | `192.168.2.3` | `192.168.5.10` | `255.255.255.0` | 100 |
| `LAN6_P` | `192.167.6.1` | `192.168.2.3` | `192.167.6.10` | `255.255.255.0` | 50 |

The screenshot also shows a default `serverPool` entry with zero values. It is not a usable client pool as displayed.

### DHCP relay configuration

The router configurations show the following relay settings:

```cisco
ip helper-address 192.168.1.2
```

This command is configured on the LAN-facing interfaces of R1 G0/1, R2 G0/0, R3 G0/0, R4 G0/0, R5 G0/0, and R6 G0/0. R1 G0/0 does not show a helper address; it is on the same LAN as the DHCP server.

A DHCP client broadcasts a request on its local LAN. The router's `ip helper-address` forwards that request to the central DHCP server on another network.

**Pool coverage note:** The supplied DHCP screenshot shows pools for LAN1 through LAN6 only. No DHCP pool for LAN7 or LAN8 is visible in the provided evidence.

## 7. DNS configuration

The DNS service is enabled on the combined DNS, email, and FTP server.

The supplied DNS screenshot shows this A record:

| DNS name | Record type | IPv4 address |
|---|---|---:|
| `unimak.com` | A Record | `192.168.1.3` |

This record maps the name `unimak.com` to the HTTP/HTTPS server at `192.168.1.3`.

The DHCP pools distribute `192.168.2.3` as the DNS server address to clients.

## 8. HTTP and HTTPS web server

The web server is identified as `192.168.1.3`.

The supplied service screenshot shows:

- HTTP: **On**
- HTTPS: **On**

The HTTP server file manager displays these website files:

```text
about.html
contact.html
events.html
faq.html
gallery.html
index.html
menu.html
reservations.html
specials.html
```

### Web access tests

From a client PC, open **Desktop > Web Browser** and test:

```text
http://192.168.1.3
https://192.168.1.3
http://unimak.com
```

The domain-name test depends on the client receiving the correct DNS server address and the DNS A record being available.

## 9. Email service

The combined server screenshot shows the following email settings:

| Setting | Recorded value |
|---|---|
| Email domain | `gmail.com` |
| SMTP service | ON |
| POP3 service | ON |
| User accounts shown | Admin, Hr, Amara, Kito |

The screenshot shows account names but the passwords are intentionally not reproduced in this public README.

To test email, configure a Packet Tracer email client with an account created on the server. Use the server's actual IP address and the configured email domain.

## 10. FTP service

The FTP service is shown as **ON**.

The supplied FTP screenshot shows these accounts:

| Username | Permission displayed |
|---|---|
| `cisco` | RWDNL |
| `Admin` | RWDNL |
| `HR` | RWL |
| `Sales` | RWL |

The screenshot includes passwords. They are deliberately omitted from this public documentation. Some displayed passwords are weak/default-style credentials; change them before sharing the Packet Tracer project publicly.

The permission letters shown in Packet Tracer represent file operations such as read, write, delete, rename, and list. Verify the exact permission selections in the FTP service window if you need to document each operation individually.

## 11. Switch configuration

The supplied document contains configurations for two switches, S1 and S2.

### S1

```cisco
hostname S1
spanning-tree mode pvst
spanning-tree extend system-id

interface Vlan1
 no ip address
 shutdown
```

### S2

```cisco
hostname Switch
spanning-tree mode pvst
spanning-tree extend system-id

interface Vlan1
 no ip address
 shutdown
```

Both switch outputs show the default VLAN database:

- VLAN 1: `default`, active
- VLANs 1002–1005: default legacy VLAN entries

The switch outputs do not show any additional user-created VLANs, access-port assignments, or trunk configuration. Therefore, this README does not claim that VLAN segmentation is configured.

Useful switch verification commands:

```cisco
show running-config
show vlan brief
show interfaces status
show interfaces trunk
```

## 12. Router security and management settings

The router outputs show:

- `service password-encryption`
- An enable secret configured
- Console line password authentication
- VTY line password authentication
- A Message of the Day (MOTD) banner

The MOTD banner identifies the network as a restaurant network and states that only authorised users are allowed.

**Security note:** Password hashes and line-password values from the supplied configuration are not included in this README. Cisco Type 7 line-password encryption is reversible and should not be treated as strong protection. For a real deployment, use stronger authentication, SSH rather than Telnet, secure secret handling, and unique credentials. Do not publish actual passwords or password hashes in a public repository.

## 13. Static routing

The six router configurations use static routes. No dynamic routing protocol configuration is shown in the supplied running configurations.

Examples of the static route command format:

```cisco
ip route <DESTINATION-NETWORK> <SUBNET-MASK> <NEXT-HOP-IP>
```

For example, R1 contains:

```cisco
ip route 192.168.3.0 255.255.255.0 12.1.1.2
```

This tells R1 to forward traffic for `192.168.3.0/24` to next-hop address `12.1.1.2`.

Check the routing table on each router:

```cisco
show ip route
```

## 14. Network testing and verification

Complete these tests after checking the addressing conflicts described in Section 15.

### 14.1 Check a PC's IP configuration

On a client PC:

1. Open **Desktop**.
2. Select **IP Configuration**.
3. Select **DHCP**.
4. Confirm that the PC receives an IP address, subnet mask, default gateway, and DNS server.

Alternatively, use:

```text
ipconfig
```

### 14.2 Test the default gateway

From a client PC, ping its own LAN gateway. Example for LAN1:

```text
ping 192.168.1.1
```

### 14.3 Test the central servers

```text
ping 192.168.1.2
ping 192.168.1.3
ping 192.168.2.3
```

### 14.4 Test communication between LANs

Ping a client in another LAN. Successful replies help confirm that the router interfaces and static routes are working.

### 14.5 Test DNS and website access

Use the client web browser:

```text
http://unimak.com
```

If the IP address works but the domain name does not, check the client's DNS setting and the DNS A record.

### 14.6 Test email and FTP

Use the Packet Tracer email and FTP client applications with the test accounts configured on the server. Do not use or publish real personal credentials.

### 14.7 Useful Cisco IOS commands

```cisco
show ip interface brief
show ip route
show running-config
show interfaces
show controllers serial 0/1/0
```

## 15. Configuration issues to verify

The supplied configurations contain inconsistencies. These are documented here so they can be checked and corrected in Packet Tracer.

| No. | Issue found | Why it matters | Recommended verification |
|---:|---|---|---|
| 1 | R5 G0/0 uses `192.167.6.1`, and DHCP pool `LAN6_P` uses `192.167.6.x` | This differs from the likely intended `192.168.6.x` LAN numbering | Confirm the intended LAN6 subnet and update the router, DHCP pool, and routes consistently if it is a typo |
| 2 | Static routes on R1, R2, R3, and R4 refer to `192.167.6.0` | Other LANs use `192.168.x.0`; the typo may prevent expected routing | Confirm the intended destination network |
| 3 | R4 G0/0 and R6 G0/0 both use `192.168.5.1/24` | Duplicate gateway IP addresses cause an address conflict if both are active in the same LAN | Confirm whether R6 should serve a different LAN |
| 4 | R5 and R6 both use `15.4.4.2/16` on S0/1/0 | Duplicate serial IP addresses can prevent correct WAN communication | Assign unique addresses according to the intended point-to-point link |
| 5 | R5 and R6 both use `16.5.5.1/16` on S0/1/1 | Another duplicate serial IP address | Verify the intended R5–R6 serial addressing |
| 6 | R6 routes use next hop `14.3.3.1`, but this address is not shown on an R6 interface | The next hop may not be reachable as a directly connected neighbour | Verify R6's actual topology and routing design |
| 7 | Serial interfaces use `/16` masks | This is unusually broad for point-to-point serial links and may create unintended subnet membership | Verify the intended subnet masks at both ends of every serial link |
| 8 | DHCP pools are shown for LAN1–LAN6 only | LAN7 and LAN8 clients may not receive DHCP settings if those LANs exist in the final topology | Confirm whether LAN7/LAN8 are active and need DHCP pools |
| 9 | R6 G0/0 is configured with the same address as R4 G0/0 | This also means the DHCP relay interface may be incorrectly assigned | Confirm the intended LAN and gateway for R6 |

**Do not apply corrections blindly.** First inspect the physical/logical links and intended LAN numbering in the Packet Tracer file. Then update both ends of each link and the corresponding routes and DHCP pools.

## 16. Suggested GitHub repository structure

```text
RESTAURANT-NETWORK-INFRASTRUCTURE/
│
├── README.md
│
├── topology/
│   └── restaurant-network-topology.png
│
├── packet-tracer/
│   └── restaurant-network.pkt
│
└── documentation/
    ├── ip-addressing-table.md
    ├── router-configurations.md
    ├── server-configurations.md
    └── switch-configurations.md
```

Recommended repository contents:

- `README.md`: project overview and technical documentation.
- `topology/`: a clear screenshot of the final Packet Tracer topology.
- `packet-tracer/`: the `.pkt` simulation file.
- `documentation/`: detailed configuration notes and addressing tables.

Before uploading, remove passwords and any private information from screenshots and configuration files.

## 17. Skills demonstrated

This project demonstrates practical experience with:

- Cisco Packet Tracer network design
- IPv4 addressing and subnet masks
- LAN and WAN connectivity
- Cisco router interface configuration
- Static routing
- DHCP server configuration
- DHCP relay using `ip helper-address`
- DNS configuration and A records
- HTTP and HTTPS server services
- Email services using SMTP and POP3
- FTP service configuration
- Switch configuration and VLAN inspection
- Network troubleshooting using ping and Cisco IOS commands

## 18. Final project checklist

- [ ] Confirm all router interface IP addresses.
- [ ] Resolve duplicate IP addresses on R4, R5, and R6.
- [ ] Confirm whether LAN6 uses `192.167.6.0/24` or `192.168.6.0/24`.
- [ ] Verify all serial WAN subnet masks and endpoint addresses.
- [ ] Confirm static routes and next-hop reachability.
- [ ] Test DHCP on every required LAN.
- [ ] Confirm the DNS record `unimak.com` resolves to `192.168.1.3`.
- [ ] Test HTTP and HTTPS access.
- [ ] Test email sending and receiving.
- [ ] Test FTP access with non-default credentials.
- [ ] Confirm switch port and VLAN requirements.
- [ ] Save the final Packet Tracer project.
- [ ] Add the topology screenshot and `.pkt` file to GitHub.

---

**Project:** Restaurant Network Infrastructure  
**Author:** Amara Sesay  
**Tool:** Cisco Packet Tracer  
**Routing method:** Static routing  
**Addressing:** IPv4  
**Documentation:** Based on the supplied project configuration records
