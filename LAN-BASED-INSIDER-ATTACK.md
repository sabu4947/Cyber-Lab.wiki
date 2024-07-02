**TOOLS USED HERE**

**ETTERCAP**

**USAGE OF TOOL**

Ettercap is a comprehensive suite for man-in-the-middle attacks on local area networks. It supports active and passive dissection of many protocols and includes many features for network and host analysis.

![1](https://github.com/sabu4947/Cyber-Lab/assets/54542719/3846b4c1-e9e3-4f9d-8d93-7640ec1457dd)

**ARP Cache Poisoning**

ARP cache poisoning, also known as ARP spoofing, is a technique used to intercept and manipulate network traffic. This attack exploits the Address Resolution Protocol (ARP), which is responsible for mapping IP addresses to MAC (Media Access Control) addresses in a local network.

**PREVENTION**

Preventing ARP cache poisoning (ARP spoofing) involves implementing several security measures to protect your network from unauthorized manipulation of ARP tables. Here are some effective methods to prevent ARP spoofing attacks:

1. Use ARP Spoofing Detection Tools

Implementing tools that detect and alert you to ARP spoofing attempts can help you quickly identify and mitigate attacks. These tools monitor ARP traffic and detect anomalies such as multiple devices responding with the same MAC address for different IP addresses.

**PERFORMING THE ATTACK**

Performing an ARP cache poisoning (ARP spoofing) attack involves manipulating the Address Resolution Protocol (ARP) to associate a different MAC address with a target IP address on a local network.

![2](https://github.com/sabu4947/Cyber-Lab/assets/54542719/c46f38ac-621f-4074-81f4-65f70197387a)

now we have to find the victim gateway

![3](https://github.com/sabu4947/Cyber-Lab/assets/54542719/e6897738-c126-4bb1-917e-4553cb352e23)

The target is 10.0.2.3 and target gateway is 10.0.2.4

![4](https://github.com/sabu4947/Cyber-Lab/assets/54542719/848659bd-e7a9-44b1-a514-349488a70382)

Arp poisoning attack is performed.

**Perform Denial of Service (DoS) attacks using ARP Cache Poisoning attacks.**

The DoS (Denial of Service) attack plugin in ettercap is used to overload a target system or network with traffic in order to prevent the system or network from operating normally. This attack aims to prevent authorised users from accessing the target system or network. The way the DoS attack plugin in ettercap operates is by flooding the target with a lot of network traffic. Requests sent over the network, such as HTTP or DNS inquiries, might be considered genuine traffic.

As like the previous steps,

Scan for hosts

Add hosts as target (only the target ip & not the gateway ip)

Start arp poisoning the victim.

![5](https://github.com/sabu4947/Cyber-Lab/assets/54542719/585e8cb5-ce9f-455c-8231-e63596671fc0)

dos attack plugin

![6](https://github.com/sabu4947/Cyber-Lab/assets/54542719/a4a4db5d-e1a7-48a9-a4aa-15d19e4a602b)

![7](https://github.com/sabu4947/Cyber-Lab/assets/54542719/76e67884-bab6-49a4-afa0-d62685e7e745)

IN victim Machine.

The victim becomes slobble as soon as we enable the plugin since the target IP starts sending the victim more number of packets. Therefore, the victim's web searches just never stop loading.

![8](https://github.com/sabu4947/Cyber-Lab/assets/54542719/14893766-676b-42f1-84b8-3a36aece823b)














