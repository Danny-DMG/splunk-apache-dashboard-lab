# Splunk Apache Dashboard Lab

I built a four-panel dashboard in Splunk Enterprise to analyze 3,086 Apache
access events on a single Ubuntu VM. I used SPL to identify the most common
user agents and request paths, track changes in request volume, and map the
approximate locations of distinct client IP addresses.

![Apache Web Traffic dashboard with a user-agent table, URI pie chart, request timeline, and client IP map](screenshots/03-apache-traffic-dashboard.png)

[View the client IP map close-up](screenshots/04-client-ips-by-city.png)

## Findings

- **Top user agent:** The string `Mozilla/5.0 (Hydra)` appeared in
  **2,891 of 3,086 requests (93.68%)**.
- **Most requested path:** `/login.php` dominated the five most requested URI
  paths shown in the pie chart.
- **Traffic spike:** Five-second buckets showed the sharpest burst around
  **6:48:45–6:48:50 p.m. on July 17, 2024**, in the time zone displayed by Splunk.
- **Client IP distribution:** The world map groups distinct client IPs by
  approximate location. Repeated requests from a single IP count once on the map.

## Reproduce the lab

I used **Splunk Enterprise 10.6.2.5** on **Ubuntu 24.04 LTS** in VirtualBox.

1. In the SOC 101 course materials, locate `04_SIEM/01_Log_Analysis/access.log`.
2. In Splunk Web, choose **Settings → Add Data → Upload** and select `access.log`.
   Set the source type to `access_combined` and send the events to a new Events
   index named `apache_lab`.
3. In **Search & Reporting**, set the time range to **All time** and run
   `index=apache_lab sourcetype=access_combined | stats count`. The course file
   should return **3,086 events**.
4. Create a **Dashboard Studio** dashboard using the **Grid** layout. Open the
   **Source** editor, paste the [dashboard definition](dashboard/apache-web-traffic.json),
   and save. Set **Global Time Range** to **All time** to display the historical
   events.

The [individual SPL searches](searches/) can also be run directly in
**Search & Reporting**.

## Course credit

This lab was inspired by [TCM Security’s Security Operations (SOC) 101 course](https://tcm-sec.com/academy/security-operations-soc-101/).
The Apache access log is available through the course materials.