# cybersecurity-portfolio
# Windows SOC Home Lab

## Objective
Build a beginner-friendly Security Operations Center (SOC) lab to monitor Windows endpoint activity and investigate authentication events.

## Tools Used
- Microsoft Sysmon
- Windows Event Viewer
- Windows PowerShell
- GitHub

## Lab Architecture
A Windows laptop configured with Sysmon and Windows Security auditing. Events are reviewed locally through Event Viewer.

## Activities
- Installed and verified Sysmon.
- Enabled logon auditing.
- Generated test process activity.
- Investigated process creation events.
- Performed a controlled failed-login test.
- Reviewed Windows Security Event ID 4625.

## Skills Demonstrated
- Endpoint monitoring
- Windows event log analysis
- Authentication investigation
- Security documentation
- Basic incident analysis

## Evidence
See the screenshots and investigation report in this repository.

## Lessons Learned
Executing the basic applications and reviewing the details of the logs worked. Getting the unsuccessful logon event Id to populate was challenging. 
Next I would investigate more events and try to get the log failure event to populate and see if I recognize any odd patterns.
