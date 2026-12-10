# Splunk Apache Dashboard Lab

![Four-panel Splunk dashboard showing Apache web traffic](screenshots/03-apache-traffic-dashboard.png)

I built a four-panel dashboard in Splunk Enterprise to analyze 3,086 Apache
access events on a single Ubuntu VM. The dashboard shows which user agents and
URI paths appeared most often, when request volume spiked, and where Splunk
could approximately geolocate distinct client IP addresses.

## Findings

- `Mozilla/5.0 (Hydra)` appeared in **2,891 of 3,086 requests (93.68%)**.
- `/login.php` was the most requested path.
- Five-second time buckets revealed a sharp spike around **6:48:45–6:48:50 PM
  on July 17, 2024**, in the time zone displayed by Splunk.
- The map counts **distinct client IPs**. Repeated requests from the same IP
  contribute a single IP to the map.

[View the map close-up](screenshots/04-client-ips-by-city.png)

## Reproduce the dashboard

1. Install Splunk Enterprise on Ubuntu. I used **Splunk Enterprise 10.6.2.5**
   on **Ubuntu 24.04 LTS** in VirtualBox.
2. Obtain `access.log` from the SIEM log analysis lesson in TCM Security's
   SOC 101 course. In Splunk Web, use **Settings → Add Data → Upload**.
3. Select the `access_combined` source type, create an Events index named
   `apache_lab`, and submit the import.
4. In **Search & Reporting**, set the time range to **All time**. Run
   `index=apache_lab sourcetype=access_combined | stats count` and confirm
   the course dataset returns **3,086 events**.
5. Create a **Dashboard Studio** dashboard with a **Grid** layout. Open its
   Source editor, paste the [dashboard definition](dashboard/apache-web-traffic.json),
   and save. Use **All time** to display the historical events.

The [SPL searches](searches/) are also available individually for testing
in **Search & Reporting**.

## Course credit

Inspired by [TCM Security's Security Operations (SOC) 101 course](https://tcm-sec.com/academy/security-operations-soc-101/).
The Apache access log is available through the course materials.
