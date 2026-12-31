# Task 3: Network Security and Traffic Analysis

## Objective
Capture and analyse network traffic to understand common protocols and identify possible security concerns.

## Tools
Ubuntu on WSL, tshark, Wireshark, ping, curl, nmap, AI assistant

## Basic concepts
| Term | Meaning |
|---|---|
| IP address | Identifies a device on a network |
| Port | Identifies a service on a device |
| DNS | Finds the IP address for a website name |
| ICMP | Carries network messages such as ping |
| HTTP | Web traffic that is not encrypted |
| HTTPS / TLS | Encrypted web traffic |
| NTP | Synchronises the system clock |
| ARP | Finds the hardware address for a local IP address |

## Steps
1. Started a 40-second capture with tshark.
2. Generated traffic using ping, curl (HTTP and HTTPS) and an nmap scan of 127.0.0.1.
3. Opened the capture in Wireshark.
4. Applied filters and recorded observations.

## Filters used
| Filter | Purpose |
|---|---|
| `dns` | Name lookups |
| `icmp` | Ping requests and replies |
| `http` | Readable web traffic |
| `tls` | Encrypted traffic |
| `tcp.flags.syn==1 && tcp.flags.ack==0` | New connection attempts |

## Results
- The capture contained 2083 packets.
- Ping to example.com received 4 of 4 replies with 0% packet loss.
- NTP and ARP traffic was also visible.
- HTTP traffic can be read, while HTTPS contents are encrypted.
- Many connection attempts came from my own nmap scan of my local system.

## Security recommendations
- Use HTTPS instead of HTTP.
- Keep the firewall enabled and close unneeded ports.
- Investigate unexpected connection attempts.
- Do not share capture files, as they can contain private information.

## What I learned
I learned to capture traffic, use Wireshark filters, recognise common protocols and understand why encryption matters.
