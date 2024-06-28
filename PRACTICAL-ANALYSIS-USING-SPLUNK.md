1. What is splunk ? Splunk's software can be used to examine, monitor, and search for machinegenerated

Splunk is a software platform designed for searching, monitoring, and analyzing machine-generated data via a web-style interface. It captures, indexes, and correlates real-time data in a searchable repository, from which it can generate graphs, reports, alerts, dashboards, and visualizations.

![1](https://github.com/sabu4947/Cyber-Lab/assets/54542719/7e4c60de-8826-4f05-9691-424ea18127b6)

2. Using splunk web

Using http://localhost:8000/en-US/app/launcher/home

Access Splunk Web:

Open a web browser and navigate to the URL of your Splunk instance (e.g., http://<splunk-server>:8000).

Log in with your username and password.

![2](https://github.com/sabu4947/Cyber-Lab/assets/54542719/8fee22ae-0769-4858-aafc-d0f51a405cf1)

3.Using search 

Using the search functionality in Splunk involves writing queries using the Splunk Search Processing Language (SPL) to find and analyze data stored in your Splunk instance

![3](https://github.com/sabu4947/Cyber-Lab/assets/54542719/d331b911-48b7-4f3d-8f78-4669255f9e7d)

4.Exploring Events

![4](https://github.com/sabu4947/Cyber-Lab/assets/54542719/8c9944b2-dc13-4eac-9cf4-4d9c2cd9c23f)

kali is highlighted here

5.Using search term In filters we can use terms of keywords. Eg. fail*, failed, FAILURE

![5](https://github.com/sabu4947/Cyber-Lab/assets/54542719/fc229d55-841b-4fda-8013-c36cf4f70356)

6.What are commands ? 

Commands in Splunk are used to transform, filter, and manipulate search results. They are an essential part of the Splunk Search Processing Language (SPL). Here's an overview of some of the most commonly used commands in Splunk:

Types of Commands in Splunk

Transforming Commands:

stats: Produces summary statistics, such as count, sum, average.
Example: index=web_logs | stats count by status_code

chart: Creates visualizations like bar charts or line charts.
Example: index=web_logs | chart count by status_code

timechart: Creates time-series charts.
Example: index=web_logs | timechart count by _time span=1h

top: Lists the most common values of a field.
Example: index=web_logs | top user_agent


![6](https://github.com/sabu4947/Cyber-Lab/assets/54542719/6df8cdea-a75f-4688-97f3-20b59d58ae8c)

7.What are knowledge objects? 

In Splunk, knowledge objects are entities created to enrich, categorize, and manage data within the Splunk environment. These objects help users to derive more meaningful insights from raw data and make searches more efficient and informative.the types are as follows:
*fields
*event types
*alerts
*Lookups
*Tags
*Data Models

8. Creating Reports Customize the report using visualization trick and statistics charts

![7](https://github.com/sabu4947/Cyber-Lab/assets/54542719/b55d71d6-f866-478e-8553-a4e4f0643ac3)

9.Creating Dashboards Creating new dashboard for User

![8](https://github.com/sabu4947/Cyber-Lab/assets/54542719/d710a7b6-81ca-4cad-843f-890bf55cb7bd)

10.Dashboard Studio Classic Dashboard

![9](https://github.com/sabu4947/Cyber-Lab/assets/54542719/82bd4651-e2f0-4058-8bef-fcf51a1ec230)










