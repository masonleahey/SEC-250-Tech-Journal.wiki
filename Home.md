# Welcome to the SEC-250-Tech-Journal wiki!
Here I will keep track of my Labs and Notes from SEC-250, Computer and Network Security.
Some of the materials here will likely be copied from my notes, online sources, textbooks, or other Champlain resources.


### Lab 1 - Securing the Campus

In this lab we created a plan to protect Champlain College and create a secure border between them and the outside world (think prepping for a zombie apocalypse).

We had multiple 'stages' where we had to increase security to prevent the given vulnerabilities. It was cool to view it this angle, and it's the same style of thinking you need to have when approaching online cybersecurity.

(Group File [Securing the Campus.docx](https://github.com/user-attachments/files/31801732/Securing.the.Campus.docx))


### Lab whatever - Nmap/Zenmap Scanning

**Summary**- scanned three hosts on the lab subnet using zenmap and captured the traffic in wireshark. We looked at what data is shown in these captures, and the potential vulnerabilities that would create. I determined that these network scans are extremely loud and send like a million packets

**Terms to Remember**- 

Nmap/Zenmap - network scanner and its GUI, used for finding and gathering information on hosts and determining the status of ports.

Port States - open (listening), closed (RST reply), filtered (firewall?)

SYN scan - half open scan, SYN -> SYN/ACK -> RST, handshake never happens

3 way handshake - SYN, SYN/ACK, ACK starts TCP connection

Netcat - tool used to open or connect to raw/open TCP/UDP ports

I/O graph- really cool graph which shows traffic over time in wireshark.

**Problems**-
couldn't get my netcat scan working at first, endd up using nc -lvnp 4444
wireshark filtering was weird at first but i got it to work, had to specify tcp.port == 4444 to view the relevant information because there was too many packets being sent in my capture.