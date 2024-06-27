**Steps to Install and Configure Splunk**

1.First of all install Splunk Enterprise on your host OS can be windows, kali Linux , Mac

![1](https://github.com/sabu4947/Cyber-Lab/assets/54542719/6d993d52-14f1-474b-827c-0fe4e93e3784)

2.After Installing setup with Username and Password in Splunk Enterprise

![2](https://github.com/sabu4947/Cyber-Lab/assets/54542719/18a6a9b6-a210-44bc-876d-6a2454950537)

3.Go into Settings and Configure the universal forwarder to send data to the Splunk Enterprise indexer byadding a new recieving port as 9997

![3](https://github.com/sabu4947/Cyber-Lab/assets/54542719/25377bb8-34de-448e-8c8a-589494e761c5)

![4](https://github.com/sabu4947/Cyber-Lab/assets/54542719/508921b0-204c-4460-a58c-221b50fb5542)

4. Now we have to stat installing Universal Forwarder in the system where we perform attack, in my scenario it is a kali linux machine.

![5](https://github.com/sabu4947/Cyber-Lab/assets/54542719/ec5f3c63-d574-41b8-b045-3853f78128c7)

6.Now start with accepting license and set up username and Password

![6](https://github.com/sabu4947/Cyber-Lab/assets/54542719/3c9bc957-a597-488c-ba4f-24d4e7772eca)

7.Now we setup 2 parameters

./splunk add forward-server :9997

./splunk set deploy-poll : (This we have to enable on Universal Forwarder where host ip address will be of the system on which universal forwarder is downloaded and management port no. has to be specified).

![7](https://github.com/sabu4947/Cyber-Lab/assets/54542719/881c4715-8c9d-466f-b2ac-93d9376a110a)

8.We have to mention what needs to be monitored

![8](https://github.com/sabu4947/Cyber-Lab/assets/54542719/6142008e-01fa-4b2f-a53b-0187318c9d96)

9. we restart splunk

![9](https://github.com/sabu4947/Cyber-Lab/assets/54542719/693a9f70-4d1a-4084-a49f-0c7c18e87030)

10.It will display realtime logs on splunk

![10](https://github.com/sabu4947/Cyber-Lab/assets/54542719/f47db10f-dabf-47be-b84c-0ff525f87b85)













