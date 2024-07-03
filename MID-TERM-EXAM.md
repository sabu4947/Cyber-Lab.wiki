1.Use the arpspoof tool to perform the following attacks [10 Marks] Use ARP packets to perform the DNS spoofing attack. Whatever the website the user types, it should navigate to http://testphp.vulnweb.com/login.php as a part of the attack.
Use ICMP Packets to perform only DDOS attacks over the victim.

**DNS Spoofing**

DNS spoofing in Ettercap involves intercepting DNS requests and sending false responses to redirect users to malicious sites. Here’s how you can set up DNS spoofing in Ettercap:

**Steps to Perform DNS Spoofing with Ettercap**

Open Ettercap:

Open a terminal and run sudo ettercap -G to start the Ettercap GUI.

Set Up Network Interface:

Select the network interface (e.g., eth0, wlan0) you want to use for the attack.

Scan for Hosts:

Click on the "Hosts" menu and then "Scan for hosts" to identify potential targets on the network.

Add Targets:

After scanning, go to the "Hosts List" to see the discovered hosts.
Select the target machine and add it to the target list. You can add multiple targets if needed.

Configure DNS Spoofing:

Open the Ettercap filter editor from the "Filters" menu.

Write a DNS spoofing filter. Here is an example filter:

plaintext
Copy code
if (ip.proto == UDP && udp.dst == 53) {
    if (search(DATA.data, "www.targetsite.com")) {
        msg("DNS request for www.targetsite.com\n");
        replace("www.targetsite.com", "www.spoofedsite.com");
        msg("Spoofing www.targetsite.com to www.spoofedsite.com\n");
        checksum(TCP);
    }
}
Save the filter with a .ecf extension (e.g., dnsspoof.ecf).

Compile the filter by running etterfilter dnsspoof.ecf -o dnsspoof.ef in the terminal.

Load the Filter in Ettercap:

In Ettercap, go to "Filters" > "Load a filter" and select the compiled filter file (e.g., dnsspoof.ef).

Start the Attack:

Enable the Unified Sniffing mode by clicking on "Sniff" > "Unified sniffing".

Select the network interface you are using.

Enable DNS spoofing from the "Plugins" menu by selecting "Manage the plugins" and then activating the dns_spoof plugin.

Finally, start the MITM attack by clicking on "Mitm" > "ARP poisoning", select "Sniff remote connections", and click "OK".

Now we search for the lists of hosts

![1](https://github.com/sabu4947/Cyber-Lab/assets/54542719/369b4e69-d521-44f5-b3f6-865202c57982)

Added the victim and gateway to target 2 and 1.


![2](https://github.com/sabu4947/Cyber-Lab/assets/54542719/8ad14b3d-d39e-4a25-b90a-ab59849f4f12)

Open plugins, started dns spoofing and also arp poisoning

![3](https://github.com/sabu4947/Cyber-Lab/assets/54542719/d5f08b42-7da3-4420-9317-09eec2575b1e)

ICMP

![4](https://github.com/sabu4947/Cyber-Lab/assets/54542719/c6041634-89a4-49f2-ae75-1a21098c06f1)

pinging from victim

![5](https://github.com/sabu4947/Cyber-Lab/assets/54542719/775ec619-8074-4a57-baba-45f16645b66f)

Now we use wireshark to find the packets

![6](https://github.com/sabu4947/Cyber-Lab/assets/54542719/b01394b5-6e81-4753-b64e-876b70373b90)

Icmp Redirection done

![7](https://github.com/sabu4947/Cyber-Lab/assets/54542719/5ea14cd8-33b3-456c-a361-7622d92ffa53)

Applying dos attack


2.Use Splunk to answer the following questions: Capture these above attacks using Splunk in an active or passive method. (10 Marks)
Identify and Analyse the Indicator of Compromise for the attack. (5 Marks)
Explore and create an Alert for similar attacks in the Future. (5 Marks)

![8](https://github.com/sabu4947/Cyber-Lab/assets/54542719/be35ccfe-76ca-41d5-bbb2-4786d1e8ea22)

3.Use the given PCAP file to analyse and answer the following questions: Decrypt the traffic by cracking the password using appropriate tools and techniques. It is a must to mention briefly your method of cracking the password in the documentation. [HINT: password length – 16, Capital letter – 2, numerals – 6, It is a repetition of the same word as [CyberCyber].[6 Marks]
Analyse the decrypted traffic using tools to identify the malicious/suspicious activity recorded in the WLAN. [4 Marks]

Wordlist is generating

![9](https://github.com/sabu4947/Cyber-Lab/assets/54542719/b88c7223-18c0-44be-b1f6-d3133ddb5812)

Creating it in to 16 bytes

![10](https://github.com/sabu4947/Cyber-Lab/assets/54542719/0605f9f4-7d9b-4135-b780-0ac38ca7be16)

![11](https://github.com/sabu4947/Cyber-Lab/assets/54542719/ae6e577b-982a-4116-a9c2-4de6d23ef3cc)















