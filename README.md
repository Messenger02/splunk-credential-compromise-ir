# splunk-credential-compromise-ir
## Project Overview
In a simulated Security Operations Center (SOC) investigation, I analyzed a compromised credential incident using Splunk and endpoint. The goal was to triage suspicious off hours activity, verify the scope of the compromise using Splunk, and outline a response using an incident response (IR) playbook.
- Tools used: Splunk
- Frameworks: CERT SG IR Playbook (adapted from NIST)
- Skills: Log Aggregation and Correlation, Event ID Analysis, Threat Hunting, Incident Triage

## Scenario & Hypothesis
Initial alert: There was a suspicious off hours activity detected on a Windows workstation.

Hypothesis: I believed an employee clicked a malicious link, resulting in a remote access trojan installation. I expected to find evidence of credential harvesting, lateral movement, and command and control communication. 

## Investigation and Threat Hunting
Using Splunk to query the provided dataset (Windows Vault Web Credentials), I traced the threat actor's activity timeline.

### Key findings
1. Unauthorized Access (T1078 - Valid Accounts):
  - A user, pgustavo, successfully authenticated at 3AM, which is what caught my attention.
  - I also discovered a suspicious secondary account named wardog operating on the same workstation.
2. Credential Access (T1003 - OS Credential Dumping):
  - Event ID 5382: Logged when the actor read stored vault credentials, indicating a deliberate attempt to harvest Windows Web Credentials.
3. Defense Evasion (T1562.001 - Impair Defense)
  - Event ID 12 (Registered Object Creation/Deletion): The threat actor utilized powershell to manipulate the registery and disable security certificates.
  - Event ID 1102 (Audit Logs Cleared): This key finding ensured strongest indicator of malicous intent. The attacker wiped the Windows Security audit logs to cover their tracks and complicating forensic investigations.
  
## Incident Response Lifecycle (Playbook Execution)
1. Identification and Triage
   - The combination of off hour activity, credential dumping, and defensive evasion confirmed that there was a true positive incident, and not an IT configuration. 
2. Containment
   - Immediate Action: Isolate the affected workstation from the corporate network to prevent lateral movement
   - Account Actions: Force password resets for pgustavo, terminate active services, and immediately disable the account, wardog. 
3. Eradication and Recovery
   - Eradication: Preserve a forensic image of the affected machine for deeper analysis, then wipe and rebuild the workstation from a known clean image.
   - Recovery: Re-enable pgustavo account with strict Multi-Factor authentication enforcement. Monitor the account for 14 days for returning anomalous behavior.
## Analysis and Conclusion
While the initial hypothesis suspected a RAT with external C2 communication and lateral movement, the available log telemetry definitely proved web credentials access and defense evasion. Without explicit network traffic logs (PCAP) showing outbound connections to malicious IPs, or subsequent authentication logs on other servers, lateral movement could not be confirmed on this dataset.
### Recommended Security Controls (Remediation)
To prevent this from happening again, here are the following preventative measures I would recommend to the infrastructure team. 
1. PowerShell Execution Policies: Restrict PowerShell Execution for standard users and implement constrained Language Model to prevent unauthorized script execution.
2. Alerting Rules: Create high-priority SIEM alerts for Event ID 1102, audit logs cleared, and Event ID 5382, vault credential read, for non admin accounts.
3. Identity Access Management: Implement conditional access policies blocking logins from unusual geolocations or strictly outside of normal business hours without MFA verification

This project was completed as part of the CodePath CYB102 Intermediate Cybersecurity Program. 
