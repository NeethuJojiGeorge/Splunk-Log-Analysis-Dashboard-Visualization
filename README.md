# Splunk-Log-Analysis-Dashboard-Visualization

## Objective
Analyze Windows Application logs using **Splunk Enterprise** through search commands and basic visualizations.

## Steps Performed

### 1. Uploading Data
- Exported logs from **Windows Event Viewer → Application Logs → Save All Events → appevents.csv**.
- In Splunk:
  - `Settings → Data Inputs → Files & Directories`
  - Added input and created **index = eventsapp**

---

Purpose                                          |  Command                                                             
-------------------------------------------------+----------------------------------------------------------------------
Retrieve all data from index                     |  index=eventsapp                                                     
Retrieve only error events from last 24 hours    |  index=eventsapp error earliest=-24h latest=now                      
View logs containing “info” entries              |  index=eventsapp sourcetype=csv info                                 
Sort events by time (descending)                 |  index=eventsapp error | sort -time                                  
Count events by source                           |  index=eventsapp | stats count by source                             
Calculate total log events and bytes processed   |  index=eventsapp | stats count sum(bytes) as TotalBytes by sourcetype
Count number of events by severity level         |  index=eventsapp | stats count by Level                              
Group related log events (2‑second correlation)  |  index=eventsapp | transaction maxpause=2s                           
Generate count of events per hour (line chart)   |  index=eventsapp sourcetype=csv | timechart span=1h count            

---

## 3. Visualizations Created
- **Pie Chart:** Count of events grouped by Level (Error, Warning, Info)
- **Column Chart:** Count of Errors by Level
- **Line Chart:** Hourly count of total events (`timechart span=1h count`)
- Added panels to **Dashboard: IR-Lab2 (Classic View)**

---

## 4. Summary
- Indexed and queried log data from Windows applications.
- Used Splunk commands to search, aggregate, and visualize events.
- Built a simple real-time dashboard (IR-Lab2) to display patterns in log frequency.

---
