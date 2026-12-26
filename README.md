<p align="center">
  <img src="docs/banner.svg" alt="The Washer Case: a digital forensics investigation, from disk image to report" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Autopsy-4.20.0-F2B134?labelColor=14202E" alt="Autopsy 4.20.0">
  <img src="https://img.shields.io/badge/FTK-1.60-F2B134?labelColor=14202E" alt="FTK 1.60">
  <img src="https://img.shields.io/badge/evidence-Windows%20XP%20disk%20image-F2B134?labelColor=14202E" alt="Evidence: Windows XP disk image">
  <img src="https://img.shields.io/badge/course-AUC%20CSCE%204930-F2B134?labelColor=14202E" alt="Course: AUC CSCE 4930, Digital Forensics">
</p>

<p align="center">
  The disk of John Washer, a suspect in a counterfeit credit card case, examined with forensic tools.<br>
  This repository holds the investigation report, both tool reports and the exported evidence.
</p>

---

> [!NOTE]
> **This is coursework, not a real case.** It was the final project of Digital Forensics (CSCE 4930) at The American University in Cairo, summer 2023.

## How the case was worked

```mermaid
flowchart LR
    A[(Disk image<br>Washer.E01)] --> B[Autopsy 4.20.0<br>system, web and file traces]
    A --> C[FTK 1.60<br>e-mails and attachments]
    A --> E[Registry Explorer<br>Windows registry]
    B --> D[Investigation report]
    C --> D
    E --> D
```

## What the e-mails show

```mermaid
flowchart LR
    R[Rasco Badguy] -->|"1 Aug 2007<br>offers a card printer"| W[John Washer]
    W -->|"2 Aug 2007<br>sends a printing guide,<br>asks for printers"| D[David Thomas]
    W -->|"11 Jul 2007<br>rigged machines that<br>keep the cards"| M[Wes Mantooth]
    W -->|"11 Jul 2007<br>same e-mail"| S[Mr Smee]
```

## Findings

| | Finding | Where to see it |
|---|---|---|
| 💻 | The computer is `WASHER1`, Windows XP, registered to John Washer | Autopsy, Operating System Information |
| 🔎 | Searches for "credit card printer", "debit card printer" and "make debit card" | Autopsy, Web Search |
| 🔒 | Four password-protected files, one of them `How To Steal Credit Numbers.doc` | Autopsy, Encryption Detected |
| 💬 | AOL Instant Messenger is installed | Autopsy, Installed Programs |
| 🔌 | USB sticks and an iPod had been connected | Autopsy, USB Device Attached |
| 📎 | 15 bookmarked items: e-mails, their attachments and a card validation tool | FTK, Email |
| 👤 | A deleted user account named Elvis | Investigation report, section 5 |

The report concludes that John Washer took part in producing counterfeit credit cards, together with an associate called Rasco. It recommends decrypting the protected files, following the money and examining the suspects' phones.

## Documents

| Document | What is in it |
|---|---|
| [Investigation report](docs/investigation-report.pdf) | Method, evidence, findings, conclusion and recommendations, 13 pages |
| [Business case](docs/business-case.pdf) | Plan for a forensics lab: customers, equipment, software, security, procedures and standards, 20 pages |
| [Autopsy report](reports/autopsy) | Examiner: Mohammed Hesham. Open `report.html` |
| [FTK report](reports/ftk) | Examiner: Mohammed Riad. Open `index.htm` |

GitHub shows the source of the two tool reports, not the pages. To read them, download the repository and open them in a browser:

```bash
git clone https://github.com/Mh-001-commit/Forensic-Investigation-.git
```

> [!CAUTION]
> `reports/ftk/Export` holds files taken from the suspect's disk, among them Office documents and a Java program. Open them only in an isolated virtual machine.

<details>
<summary><b>Evidence integrity</b></summary>
<br>

The tool reports and the exported files are kept exactly as they were added in January 2024. Only their folders were renamed.

FTK recorded an MD5 and a SHA-1 hash for each of the 15 bookmarked items. The 12 exported files still match both. The other three are e-mail messages, which FTK exports as web pages of its own, so their hashes differ.

The disk image itself is not in this repository.

</details>

<details>
<summary><b>Repository layout</b></summary>
<br>

```
docs/
  investigation-report.pdf   The case, from method to recommendations
  business-case.pdf          Plan for a forensics lab
reports/
  autopsy/                   Autopsy 4.20.0, start with report.html
  ftk/                       FTK 1.60, start with index.htm
    Export/                    Files taken from the disk image
    CaseLog.txt                Log that FTK kept of the case
```

</details>

---

<p align="center"><sub>Supervised by Dr. Mohamed Sedky · The American University in Cairo · Summer 2023</sub></p>
