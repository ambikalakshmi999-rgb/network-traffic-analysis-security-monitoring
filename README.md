# Network traffic analysis notebook

How much of a page visit can you actually see in a short trace? The [five-frame capture](captures/dns-and-tcp.pcap) contains one DNS lookup and the opening of a TCP connection. It was assembled for this exercise using example addresses and `library.example`.

## Follow the five frames

Open the file in Wireshark. Each filter below goes in the **display filter** bar.

| Question | Filter | What to inspect |
|---|---|---|
| What name did the client look up? | `dns` | Compare the question in frame 1 with the answer in frame 2. |
| Did the answer match the next destination? | `ip.addr == 192.0.2.80` | Compare the DNS answer with the destination of frame 3. |
| Which side acknowledged first? | `tcp.stream eq 0` | Follow the flags and relative sequence numbers in frames 3–5. |

The [worked notes](reports/traffic-analysis-report.md) show the frame numbers and timing. The capture ends before either side sends application data.

## Read it from a terminal

With TShark installed, this command prints the frame numbers, relative timestamps and protocol summaries for the same file:

```sh
tshark -r captures/dns-and-tcp.pcap -n -t r
```

For a separate capture of traffic you are authorized to record, use the [capture checklist](scripts/capture-checklist.txt). Raw personal captures stay out of version control under the existing ignore rules.
