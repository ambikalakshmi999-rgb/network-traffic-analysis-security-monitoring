# Network Traffic Analysis & Security Monitoring

Practical Wireshark project for analyzing authorized lab traffic, TCP/IP, DNS, HTTP/HTTPS metadata, endpoints and ports.

## Lab exercises
1. Capture your own browser/DNS traffic.
2. Inspect TCP three-way handshakes.
3. Identify source/destination IPs and ports.
4. Analyze DNS queries/responses.
5. Apply Wireshark display filters.
6. Document observations and security findings.

## Useful filters
```text
dns
tcp
http
tcp.port == 80
tcp.port == 443
ip.addr == YOUR-LAB-IP
ip.src == YOUR-LAB-IP
ip.dst == YOUR-LAB-IP
```

HTTPS payloads are normally encrypted; analyze metadata such as addresses, ports, TLS handshakes and timing.

Only capture traffic you own or are explicitly authorized to analyze.
