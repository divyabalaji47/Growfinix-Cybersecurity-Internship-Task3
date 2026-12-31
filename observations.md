\# Task 3: Traffic observations



Filter | What I saw | Possible risk

dns | Requests to find the IP address of a website name | Ordinary DNS can reveal which sites are visited

icmp | Ping requests and replies with example.com, 0% packet loss | Ping can show that a device is reachable

http | Web request and response in readable form | Others on the network path could read or change it

tls | Encrypted HTTPS traffic | Contents are protected, but IP addresses are still visible

SYN | Connection attempts, including my own nmap scan | Many ports tried quickly can indicate a scan

