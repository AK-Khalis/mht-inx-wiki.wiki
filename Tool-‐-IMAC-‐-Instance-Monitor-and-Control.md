The tool reads incident reporting emails from SNS and allows reporting and alerts based on the incidents. It integrates with ZenDesk for alert and end of the day report generation. 

The tool can be accessed via url http://devcloud.mhtlighting.com/I-MAC/ . username is sadmin and password is sadmin.

It has the following functionality.

# Incidents Dashboard
<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/4d48445d-9bbd-45b1-b4d0-38ad39cca22d">

Displays incidents across the various contract ids by date. Has 2 sections.

## Incidents View
Displays one card per incident type with the total number of incidents for each. On clicking the card a detailed view of all the incidents that contributed to the total count is displayed in a popup view.

<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/868faa69-023e-4fa0-91fb-ab1563bade8b">

<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/7fca49ff-67e9-44c0-bd43-581d6e5aaf6d">

## Incidents Graph
Shows a bar chart of incidents across all contract ids for the last 7 days. The date range can be changed to display a different range. Also one can chart for a contract id as well as incident type.

<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/0b33d4e2-4b74-42f1-b5d5-89fd673a99e0">

User can click the bar to see all the incidents that contributed to the bar, in a region underneath the chart.

<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/78af85bf-9726-400e-a405-2bdbd3ff07ae">

# Alert Ticket
The system generates alerts for an incident type if the rate of incidents in a contract id for a day exceeds a defined threshold. These alerts are sent to ZenDesk and are displayed in this page.

<img width="429" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/1f995e1a-679d-4759-bb83-fcf7a2c724ba">


# Daily Report
At the end of each day, a report is generated for each contract id and incident type combination, and sent to zendesk, if incident count for the day is greater than 0.

<img width="412" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/54895afa-eeed-4193-a99d-26ec4a6f5da3">


# Process Monitoring
There are 3 types of background processing in this tool.
1. For parsing incident emails from SNS and populating DB with incidents.
2. For generating alerts into ZenDesk if rate of incident per hour for a given contractID exceeds a predefined threshold.
3. For generating an end of the day report into ZenDesk, if any incidents happened for a contract ID/Incident type combination.
4. For monitoring the above 3 processes and generating alerts into ZenDesk if the processes are not running as expected. If issue is not resolved, it resends alert into ZenDesk at 5, 10 and 15 min intervals before stopping for the day.

This page shows the various background processing and their last run time etc.

<img width="452" alt="image" src="https://github.com/AK-Khalis/mht-inx-wiki/assets/66630992/cc95b66b-d6d3-4817-8d29-8c180fd0d8bb">
