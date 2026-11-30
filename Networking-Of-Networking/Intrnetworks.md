Here's a write-up in Markdown, ready for a README.md or .md file. GitHub renders the Mermaid diagrams automatically, so you can paste the code blocks as-is.

What Happens When You Type a Website into Your Phone and Press Go?

Part of my cybersecurity learning journey (Google Cybersecurity Certificate, Course 3: Networks and Network Security).

You open your browser, type example.com, and tap Go. A second later, the page appears. In that second, your phone, several networks, and at least one server exchange dozens of messages. This write-up walks through each step and points out where security matters. ![TCP Three-Way Handshake](./net2.JPG)

1. You type the URL and press Go

The phone's keyboard sends your input to the browser app. The browser decides whether it's a web address or a search query. A URL such as https://www.example.com/page has three main parts:

Part	Example	Meaning
Protocol	https	How to communicate (HTTPS means encrypted)
Domain	www.example.com	Which server to contact
Path	/page	Which resource to request
2. The browser checks its cache

Before touching the network, the browser checks whether it already has a saved copy of the page or knows the site's IP address. If so, it can skip some of the steps below. The browser also checks whether the site must use HTTPS (an HSTS list) and upgrades the connection if so.

3. The phone connects to the network

The phone sends data over Wi-Fi or cellular (4G/5G). Wi-Fi traffic goes to your router, and cellular traffic goes to a cell tower, then on to your internet service provider (ISP). Your phone has a private IP address, and the router or carrier uses NAT to translate it to a public one for the internet.

4. DNS turns the name into an IP address

Computers route traffic by IP address, not by name. The phone asks a DNS server to translate example.com into something like 93.184.216.34. ![DNS Networking Diagram](./net3.JPG)

🔐 Security note: DNS was designed without encryption. Attackers can attempt DNS spoofing/poisoning to send you to a fake site. Encrypted DNS (DoH/DoT) helps reduce this.

5. TCP three-way handshake

With the IP address in hand, the phone opens a reliable connection to the server on port 443 (HTTPS), or port 80 for plain HTTP.
![TCP Three-Way Handshake](./net4.JPG)  

