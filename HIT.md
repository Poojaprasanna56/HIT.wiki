**# Introduction**

## 1)Incident Resolution SL and Process Timeline
The resolution Service Level (SL) for critical incidents is set at 16 hours. The service desk is required to initiate action on the incident and direct it to the appropriate channels within 2 hours from the time of incident creation. 
This process encompasses the following steps: 
a) Assigning the incident to the respective engineers. 
b) Conducting an in-depth analysis of the issue by the designated engineer. 
c) Performing Level 1 troubleshooting procedures. 
d) Routing the incident to the correct team for further attention.

## 2)Problem Description
The allocation of high-impact incidents to agents relied on manual assignment by Subject Matter Experts (SMEs), leading to difficulties in timely distribution and achieving Service Level Key Performance Indicator (SL KPI) targets. Additionally, agents were not prioritizing P3 tickets as required.

## 3)Solution
To streamline incident management, we've implemented an Automation bot that operates at 10-minute intervals. This bot handles the prioritization and assignment of incidents to available agents within their respective shifts.
To ensure the bot operates on a 10-minute schedule without interruption, an email is automatically dispatched if the incident queue is found to be empty, with a notification stating "CSV table is devoid of data." This mechanism guarantees seamless workflow continuity.
Upon assignment, the bot sends a personalized notification to the designated agent via the Teams channel. The agent is then expected to initiate contact with the user within the next 20 minutes and proceed with troubleshooting.
In the event that the bot encounters an error and fails to run, it triggers an exception email. Recognizing the criticality of assignment time, we have devised a contingency plan. Upon sending the email, the shift's Subject Matter Expert (SME) will promptly notify the developer to address the issue. In the interim, incidents will be manually assigned until the bot's functionality is restored.
Furthermore, we have provided specialized training to selected agents and established clear expectations to enhance the efficiency of incident resolution and escalation processes.
 

