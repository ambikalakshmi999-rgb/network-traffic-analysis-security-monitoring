# One lookup and one connection

[Open the sample capture](../captures/dns-and-tcp.pcap). These are constructed packets. All times are measured from the first frame; the capture lasts 44 ms.

| Frame | Time | Direction | Observation |
|---:|---:|---|---|
| 1 | 0 ms | 192.0.2.10 → 192.0.2.53 | UDP source port 53000 asks for an A record for `library.example`. |
| 2 | 12 ms | 192.0.2.53 → 192.0.2.10 | The reply has the same DNS transaction ID and returns 192.0.2.80. |
| 3 | 20 ms | 192.0.2.10 → 192.0.2.80 | The client opens TCP source port 49152 to destination port 443 with SYN. |
| 4 | 42 ms | 192.0.2.80 → 192.0.2.10 | The server replies with SYN and ACK. |
| 5 | 44 ms | 192.0.2.10 → 192.0.2.80 | The client acknowledges the server. There is no TCP payload. |

The DNS reply took **12 ms**. The server's first TCP reply followed the SYN by **22 ms**, and the final ACK followed **2 ms** later. With relative TCP sequence numbers enabled, the final ACK has sequence 1 and acknowledgement 1.

The client connected to the address returned by DNS. Port 443 suggests a common use for that connection, but these five frames contain no TLS handshake, HTTP request or page content. The trace ends at connection setup.
