**Nmap**

a) Explain the subnet and use the NMAP Command to scan the services for the whole subnet.

**UNDERSTANDING SUBNETS**

A subnet, or subnetwork, is a logical subdivision of an IP network. The purpose of subnets is to organize and optimize networks for performance and security. Subnetting divides a larger network into smaller, more manageable segments.

![1](https://github.com/sabu4947/Cyber-Lab/assets/54542719/26e6a58c-8460-4859-a39c-d6aff0e2b3b0)

inet address is the attacker

![2](https://github.com/sabu4947/Cyber-Lab/assets/54542719/0af17b12-bb39-45e0-9603-f5142bc78d4d)

command used is nmap 172.20.10.6/24

b) What is a firewall, and mention its types. Use the NMAP command to detect that a firewall protects the host.

A firewall is a network security device or software that monitors and controls incoming and outgoing network traffic based on predetermined security rules. It establishes a barrier between a trusted internal network and untrusted external networks, such as the internet. Firewalls can prevent unauthorized access to or from a private network and are an essential part of any network security strategy.

Types of Firewalls

Packet-Filtering Firewall:

Inspects each packet entering or leaving the network and accepts or rejects it based on user-defined rules.
Operates at the network layer (Layer 3) of the OSI model.
Examples: Cisco ACL, iptables.

Stateful Inspection Firewall:

Monitors the state of active connections and makes decisions based on the context of the traffic.
Operates at the transport layer (Layer 4) of the OSI model.
Examples: Check Point FireWall-1, Cisco ASA.

Proxy Firewall:

Acts as an intermediary between users and the resources they access, filtering messages at the application layer (Layer 7).
Examples: Squid Proxy, Blue Coat ProxySG.

Next-Generation Firewall (NGFW):

Includes traditional firewall capabilities along with additional features such as application awareness, integrated intrusion prevention, and cloud-delivered threat intelligence.
Examples: Palo Alto Networks, Fortinet FortiGate.

Web Application Firewall (WAF):

Specifically designed to protect web applications by filtering and monitoring HTTP traffic.
Examples: ModSecurity, AWS WAF.

Unified Threat Management (UTM):

Combines several security functions, including firewall, antivirus, content filtering, and intrusion detection/prevention, into a single device.
Examples: Sophos UTM, Fortinet UTM.

Victim

![3](https://github.com/sabu4947/Cyber-Lab/assets/54542719/09ccbe3c-275e-47c8-92bb-b0375866c6a2)

Attacker

the following is the command to be used

nmap -sS <ip>

![4](https://github.com/sabu4947/Cyber-Lab/assets/54542719/6efefb5d-114c-41f8-81ce-af23e193c381)

We can see as mentioned in the image, we scan two times, one before enabling firewall and another enabling it.

c) Use the NMAP command to scan a network and determine which devices are running

the command used to scan network and identfiy the devices are as follows

nmap -sn <ip>/<CIDR>

Attacker

![5](https://github.com/sabu4947/Cyber-Lab/assets/54542719/62d952b6-ad8f-4852-9242-163ae58ecdc3)

d) What are vertical and horizontal scanning

Vertical and horizontal scanning are techniques used in network reconnaissance to gather information about the hosts and services running on a network. These techniques are often used by both security professionals for legitimate security assessments and by attackers for malicious purposes.

e) Use the NMAP command to scan multiple hosts

![6](https://github.com/sabu4947/Cyber-Lab/assets/54542719/30b6837e-3fb9-439f-87ba-f81e4cd08d39)

f) Use NMAP commands to export the output in XML format.

we use the -oX command

Command used here is as follows

nmap -sV <ip> -oX result.xml

![7](https://github.com/sabu4947/Cyber-Lab/assets/54542719/509c20eb-614a-4e2d-bfc1-c9164eb206f6)

h) Explain ping sweeping and Perform ping sweeping using Nmap

Ping sweeping is a network scanning technique used to determine which IP addresses within a range of addresses are active and responsive. It involves sending ICMP (Internet Control Message Protocol) Echo Request packets to multiple IP addresses and waiting for Echo Reply responses. If a host responds, it is considered "up" or active.

Ping sweeping is useful for network discovery and inventory, helping administrators and security professionals map out active devices within a network.

command to peform ping sweep

nmap -sn <target_subnet>

![8](https://github.com/sabu4947/Cyber-Lab/assets/54542719/80b7db31-7246-42ab-985b-fe1374e02f4b)

1.What is a web application firewall? How do you use Nmap to detect a WAF? Perform WAF fingerprintdetection using NMAP.

A Web Application Firewall (WAF) is a security device or software designed to protect web applications by filtering and monitoring HTTP traffic between a web application and the internet. It specifically protects web applications from common web exploits and attacks such as SQL injection, cross-site scripting (XSS), and others.

WAFs operate at the application layer (Layer 7 of the OSI model) and can be used to enforce security policies for HTTP traffic, ensuring that malicious requests are blocked before they reach the web application. WAFs can be implemented as hardware appliances, software, or cloud-based services.

Command to perform waf

nmap --script=http-waf-detect <target>

![9](https://github.com/sabu4947/Cyber-Lab/assets/54542719/3f3dc9c9-b332-46cc-9bde-57a4f50e5146)

2. What is EXIF data? Try to find EXIF data of images on a website using NMAP NSE.

EXIF (Exchangeable Image File Format) data is metadata embedded in image files (such as JPEGs) that provides information about the image. This metadata can include:

Camera make and model

Exposure settings (e.g., shutter speed, aperture, ISO)

Date and time the photo was taken

GPS coordinates (if location data is enabled)

Software used to edit the photo

**Using Nmap NSE to Find EXIF Data**

Nmap's Scripting Engine (NSE) includes a variety of scripts for different purposes, but it doesn't natively include a script for extracting EXIF data from images on a website. However, you can use other tools and techniques to retrieve EXIF data from images hosted on a website.

**Steps to Extract EXIF Data from Images on a Website**

Retrieve Image URLs from the Website:

First, you need to find and download the images from the website.

Extract EXIF Data:

Use tools like exiftool or Python libraries like PIL (Pillow) to extract EXIF data from the downloaded images.

command to be used

sudo nmap --script http-exif-spider <website>

![10](https://github.com/sabu4947/Cyber-Lab/assets/54542719/932f797d-0012-4edc-8bef-45dcf8a1bf78)

3. Use NMAP NSE to find all subdomains of the website.

All the nse scripts are loacated in /usr/share/nmap/scripts/

the command to be used to find all subdomains of a website are as follows:

![11](https://github.com/sabu4947/Cyber-Lab/assets/54542719/0f51f970-aadf-4bdf-9202-556b1c32ea67)

4. Perform a vulnerability scan on the target host using NMAP NSE.

Nmap comes with a variety of NSE scripts located in the /usr/share/nmap/scripts directory. 

Some common categories of vulnerability scripts include:

vuln: General vulnerability checks

exploit: Exploitation of known vulnerabilities

auth: Authentication checks

Command - nmap -sV --script=vuln <target ip>

![12](https://github.com/sabu4947/Cyber-Lab/assets/54542719/5b039cb7-9cfe-4ea0-a290-caa1fd165123)






























