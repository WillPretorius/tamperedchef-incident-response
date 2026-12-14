# tamperedchef incident-response
Real world malware investigation and incident response case study involving the detection, investigation and removal of the TamperedChef Trojan on a Windows 11 endpoint
# TamperedChef Malware Investigation

## Project overview

On 14 December 2026 I carried out a malware investigation on a Windows 11 computer after Microsoft Defender detected two suspicious executable files associated with the TamperedChef Trojan.

The aim of this investigation was to identify the threat, establish whether there was any evidence of malware execution, check for additional threats and improve the security of the computer.

## Investigation

During the investigation I carried out the following:

- Malware identification and threat classification
- PowerShell investigation
- Identification of potential indicators of compromise
- Startup and scheduled task analysis
- Windows Event Viewer analysis
- Microsoft Defender log analysis
- Malware removal and verification
- Endpoint and browser security improvements

## Tools used

- Microsoft Defender
- Windows PowerShell
- Windows Event Viewer
- Windows Security
- Google Chrome

## Results

Both detected malicious files were successfully removed. The full system scan, offline scan and final quick scan reported zero additional threats.

Although the results were reassuring, the investigation could not conclusively establish whether the files had ever been executed before detection.

## Investigation report

[View the full investigation report](Malware_Investigation_Report_Final.pdf)

The report contains screenshots, technical findings, potential security consequences and the limitations of the investigation.

## What I learnt

This investigation gave me practical experience in responding to a real cybersecurity incident and helped me understand the importance of collecting evidence, investigating security alerts and verifying results rather than making assumptions.

I am currently studying Cyber Security and Forensics at Edinburgh College and intend to develop my knowledge further through malware analysis, digital forensics and incident response projects.

All personal information has been redacted and no malicious executables are included in this repository.