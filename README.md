# Project 3: Email and PCAP Investigation with Wireshark

## Overview
This beginner project documents an SMTP email investigation using Wireshark and the public `sample-imf.pcap.gz` training capture from the Wireshark Sample Captures collection.

**Important:** The inspected message appears to be a test message (`Test message for capture`). The observations do not establish that it is phishing or malicious. This project demonstrates packet inspection and evidence-based reporting, not confirmed phishing detection.

## Tools
- Wireshark 5.0.0
- Npcap 1.89
- Windows 11

## Key findings

| Item | Observation |
|---|---|
| Protocol | SMTP |
| Client/source IP | `192.168.1.4` |
| Mail-server IP | `217.12.11.66` |
| Destination port | `587` |
| Sender display name | `WShark User` |
| Sender address | Masked |
| Recipient address | Masked |
| Subject | `Test message for capture` |
| MIME type | `multipart/mixed` |
| Attachment | `words.txt` |
| Attachment content type | `text/plain` |
| Transfer encoding | `quoted-printable` |
| Content disposition | `attachment` |
| Visible message text | `Testing, testing 1 2 3` |

The capture also showed an SMTP authentication exchange. Authentication values are deliberately omitted.

## Workflow
1. Downloaded the sample capture from the Wireshark Sample Captures collection.
2. Extracted `sample-imf.pcap.gz` to `sample-imf.pcap`.
3. Opened the PCAP in Wireshark.
4. Applied the display filter `smtp`.
5. Inspected the SMTP conversation.
6. Examined the subject, sender/recipient fields, MIME headers, and attachment metadata.
7. Recorded findings while masking addresses and omitting authentication data.

## Security and privacy
- The original PCAP is **not included** because it contains an SMTP authentication exchange. Do not publish the raw capture or decoded authentication values.
- Sender and recipient addresses are masked.
- No attachment was executed and no URLs were visited.
- An attachment or `multipart/mixed` content alone does not prove maliciousness.

## Conclusion
The sample contains an SMTP test email with a plain-text attachment named `words.txt`. The available observations are insufficient to classify it as phishing. A real phishing investigation would also assess sender authenticity, full headers, URL destinations, attachment contents in a safe environment, and corroborating threat intelligence.

## Repository contents
- `README.md` — overview, workflow, findings, and safety notes
- `report.md` — concise investigation report
- `evidence/` — add redacted screenshots here

Add only redacted screenshots. Keep the original PCAP and sensitive decoded data out of GitHub.
