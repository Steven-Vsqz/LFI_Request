# Arbitrary File Read on Checkpoint Security Gateway Investigation

## 1. Incident Overview
I received an alert triggered by a suspicious POST request targeting a Check Point Security Gateway. The alert type was Arbitrary File Read on Checkpoint Security Gateway (CVE-2024-24919). Severity was High. The goal was to investigate the alert, document findings, and determine whether the activity represented exploitation, reconnaissance, or a false positive.

## 2. Tools & Technologies Used
- [**VirusTotal**](https://www.virustotal.com/gui/home/upload)
- [**Whois Lookup**](https://whois.domaintools.com)
- [**AbuseIPDB**](https://www.abuseipdb.com)

## 3. Reviewing the Alert
- **Alert Type:** Arbitrary File Read on Checkpoint Security Gateway (CVE-2024-24919)  
- **Severity:** High  
- **Event Time:** June 6, 2024, 03:12 PM  
- **Source Address:** 203.160.68.12  
- **Destination IP Address:** 172.16.20.146  
- **Destination Hostname:** CP-Spark-Gateway-01  
- **HTTP Request Method:** POST  
- **Requested URL:** 172.16.20.146/clients/MyCRL  
- **Request (payload):** `aCSHELL/../../../../../../../../../../etc/passwd`  
- **Alert Trigger Reason:** Characteristics exploit pattern detected on request, indicative of exploitation of CVE-2024-24919.  
- **Device Action:** Allowed  
- **Initial Indicators of Compromise (IOCs):**
  - LFI-style payload targeting `/etc/passwd`
  - Source IP 203.160.68.12 flagged as malicious by VirusTotal
  - Additional related source IP 203.160.68.13 observed with network activity associated to the first IP

## 4. The Investigation
1. I reviewed the alert details in the SIEM to confirm timestamps, source and destination fields, and the raw HTTP request.  

<img width="1344" height="233" alt="vivaldi_AkbsQd9ouD" src="https://github.com/user-attachments/assets/0ef0e4f1-b514-47a3-b83f-837f5a222bd2" width="85%"/>

2. I researched CVE-2024-24919 to understand the vulnerability context. I confirmed the vulnerability can allow remote actors to read files on Check Point gateways when Mobile Access or Remote Access VPN blades are exposed. I noted that a security fix is available.  
3. I searched SIEM logs for additional requests from 203.160.68.12 and nearby time windows. I correlated related events and exported raw logs for preservation.  
4. I checked VirusTotal and other reputation feeds for 203.160.68.12. The IP was reported as malicious and tied to a domain associated with China Unicom. I documented the reputation findings as supporting evidence.  

<img width="1325" height="660" alt="vivaldi_qxrHhx9OPm" src="https://github.com/user-attachments/assets/a5e58e6d-c5c7-4b9c-b219-faf1c030af23" width="85%"/>
<br>
<img width="719" height="636" alt="vivaldi_J0gC6fUidv" src="https://github.com/user-attachments/assets/57980df4-953e-466a-bc97-e37164edfd25" width="85%"/>
<br>
<img width="784" height="511" alt="vivaldi_0vagmoGj66" src="https://github.com/user-attachments/assets/b7b16107-6534-44eb-b44d-2d604e056167" width="85%"/>

5. I inspected EDR telemetry on the destination host 172.16.20.146. I found that the POST request was allowed by the device and that multiple network connections had been made from 203.160.68.12 and 203.160.68.13 to the host.  

<img width="1155" height="542" alt="vivaldi_mqGtgduuM9" src="https://github.com/user-attachments/assets/9374dbfd-e9a0-48ff-8e94-b8a9e376b4b7" width="85%"/>

6. I searched internal logs for evidence of successful file reads or exfiltration. I looked for access to sensitive files, anomalous outbound transfers, and creation of suspicious processes. I did not find confirmed indicators of file exfiltration in the initial log set.  
7. I investigated 203.160.68.13. It did not have a clear malicious flag in VirusTotal but showed association with 203.160.68.12 in passive DNS and connection patterns. I treated it as related for containment purposes.  
8. Given the exploit-like payload, external malicious reputation, and multiple connection attempts, I contained the affected endpoint to prevent further inbound connections. I escalated the incident to senior analysts and requested a deeper forensic analysis.  
9. I documented all queries, artifacts, and timestamps. I recommended network-level blocking of the identified IPs and immediate patching guidance for CVE-2024-24919.

## 5. Findings Summary
- The alert captured a POST request with a path traversal payload: `aCSHELL/../../../../../../../../../../etc/passwd`.  
- The payload matches Local File Inclusion patterns consistent with CVE-2024-24919 exploitation.  
- Source IP 203.160.68.12 is flagged malicious by VirusTotal and associated with a China Unicom domain.  
- A second IP, 203.160.68.13, exhibited related network activity and is associated with the first IP.  
- The device action allowed the request. The EDR showed multiple connections from the suspicious IPs to the host.  
- No confirmed evidence of successful file exfiltration was found in the initial log review.  
- The endpoint was contained and the incident was escalated for forensic analysis and remediation.

### Analyst Report
The investigation determined that the event was a credible exploitation attempt targeting CVE-2024-24919. The POST request contained a clear directory traversal payload attempting to read `/etc/passwd`. The source IP 203.160.68.12 has malicious reputation. Multiple connections from 203.160.68.12 and 203.160.68.13 to the gateway increased the confidence that this was a targeted probe or exploitation attempt rather than benign traffic.

I contained the impacted endpoint to stop further interaction. I escalated the case to senior incident response and requested full forensic imaging and deeper log analysis.


<!-- To insert an image -->
<!-- ![Description](image-path.png) -->

<!-- To create a table -->
<!-- | Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Value 1  | Value 2  | Value 3  | -->

<!-- To create a code block -->
<!-- bash command or script here -->

<!-- To create a link -->
<!-- [Link Text](https://example.com) -->
