# Network Configuration

## Network Settings

| Configuration | Value |
| --- | --- |
| Network name | LabNetwork |
| Network mode | NAT Network |
| Subnet | 192.168.50.0/24 |
| Server hostname | DC01 |
| Server IP address | 192.168.50.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.50.1 |
| DHCP | Disabled |
| DNS server (IPv4) | 127.0.0.1 |
| DNS server (IPv6) | ::1 |
| DNS suffix | corp.example.test |

## NAT Network

Changed from NAT to NAT Network so multiple virtual machines can communicate with each other over virtual subnet while still accessing the internet through the host machine


## Static IP Address

Gave a server a static IP address so other devices and users can always find it at the same address. This prevents broken connections, DNS problems and firewall lockouts.


## DHCP

Dynamic Host Configuration Protocol (DHCP) automatically assigns IP addresses and other network settings to devices when they join a network, reducing the need for manual configuration.
DHCP was disabled in the virtual network because IP addresses are assigned manually in this lab environment.


## Default Gateway

Configured the default gateway to allow the server to communicate with devices outside the local subnet.

## DNS Configuration

Domain Name Sytem (DNS) is used to translate domain names, for example domain.com, into numerical IP-addresses.

In this lab environment, DC01 also runs a DNS Server role as part of the Active Directory infrastructure. The server uses the loopback address (127.0.0.1) to communicate with its own DNS service.

Other devices in the lab network will use DC01's network IP address (192.168.50.10) as their DNS server to locate Active Directory services.
