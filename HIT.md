# Table of Contents
[INTRODUCTION](#introduction)	
1)	[INCIDENT RESOLUTION SL AND PROCESS TIMELINE](#1incident-resolution-sl-and-process-timeline)
2)	[PROBLEM DESCRIPTION](#2problem-description)
3)	[SOLUTION](#3solution)	

[BOT ARCHITECTURE AND WORKFLOW](#bot-architecture-and-workflow)

[IMPLEMENTATION PROCESS](#implementation-process)
	
	

# Introduction 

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
 
## BOT Architecture and Workflow

![Picture1](https://github.com/Poojaprasanna56/HIT/assets/144064951/14093f21-ebe6-4925-8279-398f7c8ac65e)
# 

## Implementation Process

The implementation of the High Impact Incident Assignment Bot followed a structured approach, including the following key steps:


| Process | Description                                                                                                                                                                                        |                                                                                                                                                                          |   |
|------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---
| 1.   | Brainstorming | Initially, we identified the specific requirements for automating the incident assignment process, including incident prioritization criteria and agent shift schedules.             |                                                                                                                                                                          |   
| 2.   | Bot Development | Our development team designed and built the bot, incorporating features such as incident prioritization, agent assignment, real-time notifications, and error handling mechanisms. |                                                                                                                                                                          |   
| 3.   | Integration | The bot was seamlessly integrated into Service now, allowing it to access incident data, agent availability, and communication channels.                                               |                                                                                                                                                                          |   
| 4.   | Training | Selected agents received specialized training to ensure they were proficient in handlin the issues and meeting the set expectations.                                                      |                                                                                                                                                                          |   
| 5.   | Testing and Quality Assurance | Rigorous testing and quality assurance procedures were conducted to validate the bots functionality, including error scenarios.                                      |                                                                                                                                                                          |   
| 6.   | Deployment | After successful testing, the bot was deployed into our production environment in the month of April.                                                                                   |                                                                                                                                                                          |   
| 7.   | Monitoring and Maintenance| Continuous monitoring and maintenance were established to address any issues, and a contingency plan was developed to handle bot failures.                              |                                                                                                                                                                          |   
                                                                                                                                                                                   

For more information related to this process, feel free to drop an email over [pooja.prasanna@dxc.com](mailto:pooja.prasanna@dxc.com)

Click here to view the video on this concept. 
<div align="left">
		<a href="https://www.youtube.com/watch?v=3ho5dc08U6I">
			<img src="https://www.youtube.com/watch?v=3ho5dc08U6I/0\.jpg" style+"width:100%;">
		</a>
</div>