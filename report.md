# Email and PCAP Investigation Report

## 1. Objective
Inspect a provided SMTP packet capture in Wireshark and document email structure, sender/recipient metadata, and attachment metadata.

## 2. Scope and source
- Sample: `sample-imf.pcap` (extracted from `sample-imf.pcap.gz`)
- Tool: Wireshark 5.0.0
- Display filter: `smtp`
- Environment: Windows 11

This is a training sample. The subject and body indicate a test message; this report does not claim that it is a phishing email.

## 3. Observations

| Evidence field | Observed value |
|---|---|
| Protocol | SMTP |
| Client IP | `192.168.1.4` |
| Mail server IP | `217.12.11.66` |
| Server port | `587` |
| Sender display name | `WShark User` |
| Sender address | Redacted |
| Recipient address | Redacted |
| Subject | `Test message for capture` |
| MIME structure | `multipart/mixed` |
| Attachment filename | `words.txt` |
| Attachment media type | `text/plain` |
| Transfer encoding | `quoted-printable` |
| Disposition | `attachment` |
| Visible text | `Testing, testing 1 2 3` |

The packet list showed SMTP commands including `EHLO`, `AUTH`, `MAIL FROM`, `RCPT TO`, and `DATA`. An authentication exchange was present, but its values are intentionally excluded.

## 4. Analysis
- SMTP was used to submit the email.
- The email uses a multipart MIME structure, which can carry multiple message parts.
- `Content-Disposition: attachment` and `filename="words.txt"` identify a text attachment.
- A text attachment is not inherently malicious.
- The visible subject and body are consistent with a test message.
- The available evidence does not establish phishing, sender spoofing, malicious URLs, or malicious attachment behavior.

## 5. Limitations
- Sender and recipient addresses are masked.
- Independent SPF, DKIM, and DMARC checks are not documented here.
- No malicious URL or payload was confirmed.
- The attachment was not executed.
- The raw PCAP is withheld because the capture contains an SMTP authentication exchange.

## 6. Conclusion
The inspected capture contains a test SMTP email with a plain-text attachment named `words.txt`. Based on the evidence recorded, it should be classified as a benign-looking training sample with **insufficient evidence to label it phishing**.

## 7. Safety handling
Do not publish the original PCAP, decoded authentication values, or unredacted email addresses. Redact screenshots before committing them to a public repository.
