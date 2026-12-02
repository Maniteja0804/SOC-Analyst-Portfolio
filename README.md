SOC Analyst Portfolio | Cybersecurity

About Me

Aspiring IT Security / SOC Analyst interested in cybersecurity, security operations, Windows security monitoring, and threat detection.

This repository documents my hands-on cybersecurity learning, practical labs, investigation steps, and findings using Windows-based security tools.

Technical Skills

- Windows 10
- Windows Event Viewer
- Windows Security Logs
- Authentication Event Analysis
- PowerShell Fundamentals
- Security Monitoring
- Basic Threat Detection

Project 01: Windows Security Log Analysis – Login Detection

Tools: Windows 10, Windows Event Viewer

Objective: Analyse Windows authentication events to understand successful and failed login activities.

Activities performed:

- Navigated Windows Security audit logs.
- Filtered Event IDs 4624 and 4625.
- Analysed successful authentication events.
- Examined XML event details.
- Identified Logon Type 5 (Service Logon).

Status: practical execution completed.

Practical Results

- Navigated Windows Security audit logs.
- Filtered Event IDs 4624 and 4625.
- Analysed successful authentication events.
- Examined XML event details.
- Identified Logon Type 5 (Service Logon).
- Reviewed authentication event information for security analysis.

Evidence

The practical analysis was performed using Windows Event Viewer and Windows Security audit logs. Authentication events were reviewed using Event IDs 4624 and 4625, including examination of the event details and Logon Type information.

Key Learning

This exercise demonstrated how SOC analysts can use Windows Security event logs to monitor authentication activity and investigate successful and failed login events.

Project Status: Completed

Project 02: PowerShell Activity Monitoring

Tools: Windows PowerShell, Event Viewer

Objective: Understand how PowerShell script execution can be monitored through Windows event logs.

Planned activities:

- Enable PowerShell Script Block Logging.
- Generate harmless test commands.
- Analyse Event ID 4104.
- Understand PowerShell execution monitoring.

Status: Practical execution completed.

Practical Results :

- Verified that PowerShell Script Block Logging was enabled.
- Accessed `Microsoft-Windows-PowerShell/Operational` in Windows Event Viewer.
- Filtered the log for Event ID 4104.
- Confirmed that PowerShell script-block activity was recorded.
- Reviewed the recorded script-block information in the Event Viewer details pane.

 Evidence :

The practical execution was verified using Windows Event Viewer. Event ID 4104 entries were observed under the PowerShell Operational log, demonstrating that PowerShell script-block activity was being captured.

Key Learning :

This exercise demonstrated how SOC analysts can use PowerShell logging and Event ID 4104 to monitor and investigate PowerShell activity on a Windows system.

**Project Status: Completed**

Learning Goals

- Develop SOC L1 investigation skills.
- Understand authentication monitoring.
- Learn security event analysis.
- Practise identifying suspicious activity.


This repository documents my own practical learning and implementation, with acknowledgement of the original learning resource.

Disclaimer

For educational and defensive cybersecurity learning purposes only.
