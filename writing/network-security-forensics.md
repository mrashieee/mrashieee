# Network Security and Forensic Footprints

**A Comparative Analysis of Data Collection, Intrusion Visibility, and Traffic Behavior in Windows and Linux Systems**

**ALISS 2025/26 Seminar Series** · 11 pages · 19 slides

[Paper](pdfs/network-security-forensics-paper.pdf) · [Slides](pdfs/network-security-forensics-slides.pdf)

Student literature review for the ALISS 2025/26 seminar series. Not a peer-reviewed publication.

## Abstract

Windows and Linux leave different footprints on a network. This paper compares them through telemetry, background traffic, logging, intrusion visibility, and the forensic artifacts they leave behind.

## What it covers

- **Windows:** background telemetry, diagnostics, cloud services, event logs, registry artifacts, a larger attack surface, and more noise for investigators.
- **Linux:** open source design, minimal telemetry, syslog, auditd, journald, strong permissions, less background traffic, and clearer intrusion signals.
- **Forensics:** what each system records, how useful it is in an investigation, and where privacy concerns appear.
- **Research question:** how do the two systems differ in data collection, intrusion visibility, and traffic behavior?

## What stood out

- Windows collects a lot of diagnostic and personalization data, which creates both evidence and extra noise.
- Linux produces less background traffic, so anomalies are easier to spot.
- The design of the operating system shapes security and privacy more than any single tool.
- A mixed environment needs investigators who can read both Windows artifacts and Linux logs.

## Why I wrote it

I was curious why the same network looks different depending on the operating system. This was my first ALISS paper, written in my first year of BCA.

## References

The full reference list is in the PDF.

---

[Back to profile](https://github.com/mrashieee) · [Other paper](ai-on-edge.md)
