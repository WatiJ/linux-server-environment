# Network Services on Ubuntu Server (Virtual Lab)

Documentation of a virtual lab where I built and tested five network services on an Ubuntu Server 26.04.1 LTS VM in VirtualBox, with an Xubuntu client on a private network.

## Full report
[Read the report (PDF)](Network-Services-Report.pdf)

## Services

| Service | Software | What I did |
|---|---|---|
| Web | Apache | Set up a virtual host serving my own page |
| DHCP | ISC DHCP | Assigned addresses on 192.168.50.0/24 and observed the DORA exchange in the logs |
| Mail | Sendmail | Sent mail from the client to a local user over SMTP and confirmed delivery |
| Proxy | Squid | Configured caching and site filtering, and verified both in the access log |
| DNS | BIND9 | Primary server for `lab.test` with forward and reverse zones, plus caching with forwarders |

## Lab environment
- **Server:** Ubuntu Server 26.04.1 LTS, 1 CPU, 1 GB RAM, 12 GB disk (NAT adapter plus internal network)
- **Client:** Xubuntu 26.04 LTS (minimal), internal network only
- **Host:** Windows laptop with 8 GB RAM, running VirtualBox
- **Network:** private internal network 192.168.50.0/24

## What the report covers
For each service: installation, configuration, testing from the client with evidence (command output and screenshots), a problems-and-solutions table, and scope and limitations.

## What I learned
- Test configuration before applying it (`apache2ctl configtest`, `dhcpd -t`, `squid -k parse`, `named-checkconf`).
- Logs are the real proof that a service works, not just a page loading in a browser.
- The services depend on each other: DHCP hands out the DNS server, DNS points mail to Sendmail, and Squid relies on the server's internet connection.
