
# Day 01 - Wireshark Network Traffic Investigation

## Objective
Capture and investigate network traffic to understand DNS,
TCP connection establishment, and TLS encrypted communication.

## Lab Environment
- Operating System: Windows 10/11
- Tool: Wireshark
- Capture driver: Npcap
- Network: Personal internet connection
- Test domain: example.com

## Skills Practiced
- Live packet capture
- DNS analysis
- TCP three-way handshake
- TLS traffic inspection
- Wireshark display filters

## Procedure
1. Selected the active network interface.
2. Started live packet capture.
3. Generated DNS and HTTPS traffic.
4. Filtered DNS packets.
5. Identified TCP handshake flags.
6. Examined TLS packets.
7. Saved the capture and evidence screenshots.

## Display Filters
```text
dns
tcp
tls
tcp.port == 443
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

## Observations
- DNS query:
- DNS response:
- TCP handshake:
- TLS handshake:
- Encrypted application traffic:

## Analysis
[Explain what you observed in your own capture.]

## Security Relevance
Packet analysis helps network defenders troubleshoot connectivity,
identify unusual communications, understand network behavior,
and investigate suspicious traffic.

## Lessons Learned
[Write 3-5 lessons from this lab.]

## Evidence
Screenshots of the capture interface, DNS, TCP, and TLS analysis.

## Disclaimer
This lab was performed on my own device and involved authorized
network traffic analysis for educational purposes.
