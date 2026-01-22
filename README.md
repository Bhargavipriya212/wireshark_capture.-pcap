# wireshark_capture.-pcap

Wireshark is a software tool used to monitor the network traffic through a network interface. It is the most widely used network monitoring tool today. Wireshark is loved equally by system administrators, network engineers, network enthusiasts, network security professionals and black hat hackers. 

There are many reasons why Wireshark is so popular : 


It has a great GUI as well as a conventional CLI(T Shark).
It offers network monitoring on almost all types of network standards (ethernet, wlan, Bluetooth etc)
It is open-source with a large community of backers and developers.
All the necessary components for monitoring, analyzing and documenting the network traffic are present. It is free to use.

Wireshark installation: 

Windows :  

You can do a proper installation or run Wireshark as a portable app on your windows system. To download the installation executable or the portable app go to Wireshark Downloads
Run the executable and follow on-screen instructions to complete the installation.

On Linux: 


Install using your package manager. See the manual for your package manager for correct syntax. 


Most Debian Linux OS have apt(advanced packaging tool) package manager pre-installed. Similarly Fedora family of OS have "yum" package manager pre-installed. 

Wireshark installation in ubuntu/ Linux :


Open terminal in your system or press ALT + CTRL + T and run the below command:

sudo add-apt-repository ppa:wireshark-dev/stable


Update the repository:

sudo apt-get update

Install wire shark using the below command:

sudo apt-get install wireshark

To run the wire shark use the below command

sudo wireshark

You can opt for a security-based Linux OS that has Wireshark pre-installed, like Kali Linux.

The basic features of Wireshark are:

Packet Monitor: This segment visually shows the packets flowing inside the network. There are color codes for each type of packet. The packets are shown with the following information : 


1. Source address 
2. Destination address 
3. Packet type 
4. Hex dump of the packet 
5. Contents of the packet in text 
6. Source port(if applicable) 
7. Destination port(if applicable)

8. <img width="1919" height="1018" alt="Screenshot 2026-01-22 105313" src="https://github.com/user-attachments/assets/40dc116c-c3b9-45b1-b15d-fe78cf695e80" />

9. Export to a capture file: Wireshark lets you save the results as a capture file to continue working on them at later point of time. The supported formats are: 

pcapng (*.pcapng)
libpcap, tcpdump and various other tools using tcpdump’s capture format (*.pcap, *.cap, *.dmp)
Accellent 5Views (*.5vw)
HP-UX’s nettl (*.TRC0, *.TRC1)
Microsoft Network Monitor - NetMon (*.cap)
Network Associates Sniffer - DOS (*.cap, *.enc, *.trc, *fdc, *.syc)
Network Associates Sniffer - Windows (*.cap)
Network Instruments Observer version 9 (*.bfr)
Novell LANalyzer (*.tr1)
Oracle (previously Sun) snoop (*.snoop, *.cap)
Visual Networks Visual UpTime traffic (*.*).

9. Import from a capture file: This feature lets you import packets dump from a capture file to analyse further. There are many formats supported by Wireshark, some of them are:

pcapng

libpcap

Oracle snoop and atmsnoop

Finisar (previously Shomiti) Surveyor captures

Microsoft Network Monitor captures

Novell LANalyzer captures

AIX iptrace captures

Cinco Networks NetXray captures

Network Associates Windows-based Sniffer and Sniffer Pro captures

Network General/Network Associates DOS-based Sniffer (compressed or uncompressed) captures

AG Group/WildPackets/Savvius EtherPeek/TokenPeek/AiroPeek/EtherHelp/PacketGrabber captures

RADCOM’s WAN/LAN Analyzer captures

Network Instruments Observer version 9 captures

Lucent/Ascend router debug output

HP-UX’s nettl

Toshiba’s ISDN routers dump output

ISDN4BSD i4btrace utility

Traces from the EyeSDN USB S0

IPLog format from the Cisco Secure Intrusion Detection System

the output from VMS’s TCPIPtrace/TCPtrace/UCX$TRACE utilities

the text output from the DBS Etherwatch VMS utility

Visual Networks’ Visual UpTime traffic capture

the output from CoSine L2 debug

the output from Accellent’s 5Views LAN agents

Endace Measurement Systems’ ERF format captures

Linux Bluez Bluetooth stack hcidump -w traces

Catapult DCT2000 .out files

Gammu generated text output from Nokia DCT3 phones in Netmonitor mode

IBM Series (OS/400) Comm traces (ASCII & UNICODE)

Juniper Netscreen snoop captures

Symbian OS btsnoop captures

Tamosoft CommView captures

Textronix K12xx 32bit .rf5 format captures

Textronix K12 text file format captures

Apple PacketLogger captures

Captures from Aethra Telecommunications’ PC108 software


Export to a capture file: Wireshark lets you save the results as a capture file to continue working on them at later point of time. The supported formats are: 


pcapng (*.pcapng)

libpcap, tcpdump and various other tools using tcpdump’s capture format (*.pcap, *.cap, *.dmp)

Accellent 5Views (*.5vw)

HP-UX’s nettl (*.TRC0, *.TRC1)

Microsoft Network Monitor - NetMon (*.cap)

Network Associates Sniffer - DOS (*.cap, *.enc, *.trc, *fdc, *.syc)

Network Associates Sniffer - Windows (*.cap)

Network Instruments Observer version 9 (*.bfr)

Novell LANalyzer (*.tr1)

Oracle (previously Sun) snoop (*.snoop, *.cap)

Visual Networks Visual UpTime traffic (*.*).

As a beginner, you should focus only on familiarising yourself with the basics of Wireshark UI and other basics( the formats given here are for giving a glance, you don't have to do anything with them at this time).

With these basics done you can now start playing around with the tool. Launch Wireshark, select an interface( select one that is currently communicating, which can be verified by the zigzag pattern in front of the name of the interface) and click on the fin icon to start capturing packets. Save the result as a capture file and exit after you are done seeing the traffic. This concludes the fundamentals.

