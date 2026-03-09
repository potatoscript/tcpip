# TCP/IP Hero Cheat Sheet

TCP/IP (Transmission Control Protocol/Internet Protocol) is the foundational set of rules that governs how data is sent and received over the internet and private networks. 

It ensures that different types of hardware and software can communicate seamlessly by standardizing the process into four distinct layers.

1. Basic Connectivity (The "Are you there?" Layer)

| Command | What it does | Why it's "Hero" |
|---|---|---|
| ping [IP or Domain] | Tests Layer 3 (Network) connectivity. | Identifies Latency (ms) and Packet Loss. |
| tracert [IP or Domain] | Shows every "hop" (router) between you and the server. | Finds exactly where a connection is breaking. |
| pathping [IP] | A mix of Ping and Tracert. | Runs for minutes to find intermittent network issues. |

2. Local Identity (The "Who am I?" Layer)

| Command | What it does | Why it's "Hero" |
|---|---|---|
| ipconfig /all | Shows your IP, Subnet, Gateway, and MAC address. | Confirms your DHCP and DNS servers are correct. |
| ipconfig /flushdns | Clears your computer's "phonebook" of saved IPs. | Fixes issues where a website moved to a new IP but your PC remembers the old one. |
| arp -a | Shows the IP-to-MAC address mapping table. | Confirms your PC can "see" other hardware on your local Wi-Fi/Ethernet. |

3. Active Connections (The "Who are we talking to?" Layer)

| Command | What it does | Why it's "Hero" |
|---|---|---|
| netstat -an | Lists all active connections (IPs and Ports). | Shows which Ports are open and waiting for connections. |
| netstat -ano | Adds the PID (Process ID) to the list. | Links a network connection to a specific program. |
| netstat -sp tcp | Shows statistics for the TCP protocol. | Shows how many Failed Connections or Resets have occurred. |

4. Process & Service Control (The "Hero" Surgery)

| Command | What it does | Why it's "Hero" |
|---|---|---|
| tasklist /fi "pid eq [PID]" | Finds the name of the program using that PID. | Identifies secret background apps using your bandwidth. |
| tasklist /svc | Shows which Windows Services are inside svchost.exe. | Essential for identifying things like DoSvc (Delivery Optimization). |
| net stop [ServiceName] | Gracefully stops a network service (e.g., net stop DoSvc). | The safest way to stop background network chatter. |
| taskkill /F /PID [PID] | Forces a process to close immediately. | The "Nuclear Option" when a program won't stop. |

5. Names & Addresses (The "DNS" Layer)

| Command | What it does | Why it's "Hero" |
|---|---|---|
| nslookup [Domain] | Queries your DNS server for an IP address. | Proves if a "Site Down" issue is actually a DNS issue. |
| getmac /v | Shows the physical MAC address of all network cards. | Used for Whitelisting devices on secure routers. |

------------------------------
Bonus: Wireshark Filters (The X-Ray)
Type these into the top bar of Wireshark to filter the noise:

* tcp.port == 5432: See all PostgreSQL traffic.
* tcp.flags.syn == 1: See only the initial "knocks" (Handshakes).
* tcp.analysis.retransmission: Shows only broken/lost packets (Network trouble).
* ip.addr == 192.168.0.18: Show only traffic involving that specific device.

---

To master TCP/IP, you must understand it as a "stack" of layers where each layer has a specific job to ensure your data gets from point A to point B correctly. [1, 2] 
1. The Beginner Level: The 4-Layer Model
Instead of one giant program, the internet uses the [TCP/IP Model](https://www.geeksforgeeks.org/computer-networks/tcp-ip-model/), which breaks communication into four functional stages: [3, 4, 5, 6, 7] 

* Application Layer: This is where you interact with the network. It uses protocols like HTTP for web browsing, SMTP for email, and DNS for looking up domain names.
* Transport Layer: Responsible for end-to-end communication. It decides how data is sent—either reliably via TCP or quickly via UDP.
* Internet Layer: Handles the addressing and routing. It uses IP addresses to ensure packets find the right destination across different networks.
* Network Access (Link) Layer: The "physical" part. It deals with hardware like Ethernet cables, Wi-Fi signals, and MAC addresses. [8, 9, 10, 11, 12] 

2. The Intermediate Level: TCP vs. UDP
At the Transport Layer, you must choose between two main protocols based on your needs: [8, 13] 

| Feature [14, 15, 16, 17, 18] | TCP (Transmission Control Protocol)[](https://www.avast.com/c-tcp-vs-udp-difference) | UDP (User Datagram Protocol) |
|---|---|---|
| Reliability | Guaranteed. Resends lost data. | Unreliable. "Fire-and-forget." |
| Connection | Connection-oriented (Handshake). | Connectionless. |
| Ordering | Delivers packets in original order. | Packets can arrive in any order. |
| Speed | Slower (due to overhead). | Very Fast (minimal overhead). |
| Use Cases | Web browsing, Email, File Transfer. | Online Gaming, Live Streaming, VoIP. |

The "Three-Way Handshake"
Before TCP sends a single byte of real data, it performs a 3-step ritual to ensure both sides are ready: [13, 19] 

   1. SYN: Client says "I want to synchronize."
   2. SYN-ACK: Server replies "I've received your request and am ready."
   3. ACK: Client says "Got it, let's start." [20, 21, 22, 23, 24] 

3. The Hero Level: Advanced Flow & Congestion Control
A "Hero" understands that the internet is often congested. TCP uses complex math to prevent crashes: [9, 25, 26] 

* Flow Control (Sliding Window): The receiver tells the sender, "I only have space for 500 bytes right now." This prevents the sender from overwhelming the receiver.
* Congestion Control: The sender monitors the network for packet loss. If it detects a "traffic jam," it uses algorithms like Slow Start (doubling speed until a limit is reached) and Congestion Avoidance (slowing down growth) to keep traffic moving.
* Error Correction: Every TCP packet has a Checksum. If the math doesn't add up on the receiving end, the packet is considered corrupted and is automatically discarded and re-requested. [11, 13, 25, 27, 28, 29] 

