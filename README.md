# Networkwalks Cybersecurity Internship — Week 3

## Password Security & Password Recovery

This repository documents the Week 3 practical activities completed as part of the Networkwalks Cybersecurity & Ethical Hacking program.

The work covers two controlled password-auditing exercises using the supplied password-protected practice PDF:

- **W3-PM1 — John the Ripper (JTR) / Johnny:** PDF-compatible hash extraction, saving the extracted hash in a text file, and running the password-auditing exercise through Johnny.
- **W3-PM2 — Networkwalks Tools:** Extracting a PDF-compatible hash with the Networkwalks Hash Calculator and submitting it to the Networkwalks Password Cracker.

## Repository contents

```text
Network-Walks-Cybersecurity-Week3/
├── README.md
├── project/
│   ├── methodology.md
│   ├── activities-and-results.md
│   ├── tools-and-technologies.md
│   └── comparison-and-security-analysis.md
├── screenshots/
│   └── .gitkeep
└── Week-3-Password-Security-Report.pdf
```

## Screenshot evidence

Add the practical screenshots to `screenshots/` using these filenames:

| No. | Filename | Evidence |
|---:|---|---|
| 01 | `01-johnny-configuration.png` | Johnny detects the configured John the Ripper executable and version |
| 02 | `02-jtr-pdf-hash-extraction.png` | PDF-compatible hash extraction for the supplied practice file |
| 03 | `03-jtr-hash-saved-to-hash1.png` | Extracted hash saved in `hash1.txt` |
| 04 | `04-johnny-password-recovery-result.png` | Johnny displays the practice PDF entry as cracked |
| 05 | `05-jtr-lab-completion-flag.png` | Lab completion / flag-capture screen |
| 06 | `06-networkwalks-hash-calculator.png` | Networkwalks Hash Calculator interface |
| 07 | `07-networkwalks-pdf-hash-extraction.png` | Encrypted PDF identified and hash extracted |
| 08 | `08-networkwalks-password-cracker-input.png` | Extracted hash entered with the built-in candidate list selected |
| 09 | `09-networkwalks-password-recovery-result.png` | Password Cracker reports a successful match |

Use relative image links in future documentation, for example:
`![Johnny configuration](screenshots/01-johnny-configuration.png)`

## Scope and authorization

All activities described in this repository were limited to the supplied practice PDF and the educational lab environment. These procedures must only be performed on files and systems that you own or are explicitly authorized to test.

## Security and publication note

The supplied report contains screenshots showing a recovered practice-file password and extracted hash. **Do not publish those values in a public repository.** Before pushing the report or screenshots, redact the recovered password, hash values, and any other sensitive training artifacts. Keep the unredacted original in private storage.

The source report also contains a Week 02 label in its final project-information section and an author attribution that differs from the student name in the report details. Review or correct these inconsistencies in the PDF before public release.

## Report

The supplied Week 3 report is included as `Week-3-Password-Security-Report.pdf` for reference. Review the publication note above before making this repository public.
