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

8.
