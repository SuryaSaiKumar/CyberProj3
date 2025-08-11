# CyberProj3
this isa cyber secuirty intership task part 5 for this month done on August 12th 2025


5. Filter captured packets by protocol
In Wireshark, you can use the Display Filter bar at the top.

Examples:

HTTP packets:

nginx

http
DNS packets:

nginx

dns
TCP packets:

nginx

tcp
You can also combine filters:

HTTP or DNS:

nginx

http || dns
HTTP and TCP:

nginx
Copy
Edit
http && tcp
6. Identify at least 3 different protocols
While viewing your capture, check the Protocol column in the packet list.

Common protocols you might see:

HTTP (web traffic)

DNS (domain name lookups)

TCP (transport layer communication)

ARP, ICMP, TLS, UDP, etc.

You can also go to:

Statistics → Protocol Hierarchy
This will give you a breakdown of all protocols detected in the capture.

7. Export the capture as a .pcap file
After capturing, go to:

File → Save As…

Choose the file format:

Wireshark/tcpdump/... pcap

Give it a name (e.g., capture1.pcap) and save it.

8. Summarize your findings and packet details
Here’s how to get the details:

Packet Summary:

Statistics → Summary — shows capture start/end time, duration, packet count, capture file size, average packet rate, etc.

Packet Details:

Click any packet → In the middle pane, expand layers like Ethernet, IP, TCP/UDP, HTTP, etc. to see details.

Possible Summary Example:

diff

- Total packets: 3,245
- Duration: 2 minutes 15 seconds
- Top protocols: TCP (65%), HTTP (20%), DNS (5%), Others (10%)
- Observations:
  • HTTP packets included GET and POST requests to example.com.
  • DNS queries resolved multiple domain names including example.org.
  • TCP traffic consisted of connections on ports 80, 443, and 53.
