# Network Traffic Analysis with Wireshark

## Objective
The objective of this task is to capture live network traffic frames over a local Windows interface using Wireshark, isolate unencrypted web application logs via display layer filtering, and analyze HTTP structural payload fields for internship validation.

## Capture Configuration
* **Interception Utility:** Wireshark v4.6.6
* **Target Interface:** Ethernet 2
* **Target Diagnostic Domain:** `http://scanme.nmap.org` (IP: `45.33.32.156`)
* **Applied Layer Filter:** `http`

---

## Technical Packet Analysis

By applying the `http` packet filter, all background network noise (like UDP, ARP, and encrypted TLS data) was hidden, isolating the specific Hypertext Transfer Protocol transactions within `wireshark_capture.pcap`. Below is the forensic breakdown of the captured traffic sequence:

### 1. HTTP GET Request Frame
* **Command Verb:** `GET / HTTP/1.1`
* **Source IP:** *(Your Local Machine IP)*
* **Destination IP:** `45.33.32.156` (scanme.nmap.org)
* **Analysis:** The local machine issued a cleartext request frame to pull the root index file of the web server. Because standard HTTP lacks cryptographic handshaking, the structural request headers—such as the browser User-Agent strings, host destination details, language preferences, and connection status parameters—are exposed entirely in cleartext within the packet bytes.

### 2. HTTP 200 OK Response Frame
* **Status Code:** `HTTP/1.1 200 OK`
* **Analysis:** The target Apache server acknowledged a successful query transmission and delivered the raw page payload back to our interface. The underlying raw HTML layout markup, document headers, server software properties (`Apache/2.4.7`), and metadata code were fully captured and readable within the unencrypted TCP stream segment.

---

## Cybersecurity Vulnerability Assessment
The packet analysis confirms that data shifting through pure HTTP communication blocks completely lacks point-to-point authentication and encryption. 

If a threat actor establishes an active sniffing point (such as through public Wi-Fi eavesdropping) or executes an inline Man-in-the-Middle (MitM) positioning exploit on the local routing domain, they can entirely replicate, modify, and read user sessions, form submission inputs, or authorization cookies. This highlights why modern web infrastructure must mandate HTTPS/TLS layers.

## Final Deliverables Verification
The repository contains the following baseline requirements:
1. **`wireshark_capture.pcap`**: Raw packet history database showing the isolated traffic burst.
2. **`README.md`**: Architectural breakdown of the protocol insights.