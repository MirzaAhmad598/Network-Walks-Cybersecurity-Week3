# Comparison and Security Analysis

## Comparison of the two approaches

| Aspect | W3-PM1 — JTR / Johnny | W3-PM2 — Networkwalks Tools |
|---|---|---|
| Environment | Windows application using JTR with Johnny GUI | Browser-based tools; no local installation required for the demonstrated workflow |
| Hash preparation | Hash extracted and saved in `hash1.txt` | Hash extracted with Networkwalks Hash Calculator and copied to Password Cracker |
| Recovery interface | Johnny graphical interface connected to JTR | Networkwalks Password Cracker web interface |
| Evidence | Configuration, extracted hash, text file, Johnny result and flag-capture screen | Hash Calculator, extracted hash, Password Cracker input and success result |
| Outcome shown | Johnny marks the PDF entry cracked; flag-capture image confirms lab completion | Password Cracker reports a successful match |

## Security analysis

The practical illustrates that a password present in a limited or common candidate list may be recovered during an authorized password-auditing exercise. Recovery depends on the password, hash format, candidate list, tool configuration and computing resources. The result does not represent the security of every password.

| Security observation | Potential impact | Recommended control |
|---|---|---|
| Short or commonly used passwords may be guessed from a candidate list | Unauthorized access may become easier if a similar password protects a real file or account | Use long, unique passphrases; avoid common words and predictable patterns |
| A protected file may expose an offline-verifiable hash if the file is obtained | Password guesses may be tested without repeated interaction with the original application | Use strong encryption and a high-entropy password; protect files and backups |
| Recovered passwords may be reused elsewhere | Password reuse can allow compromise to spread across services | Use a password manager and unique passwords |
| Hash files and recovered credentials are sensitive artifacts | Unprotected evidence may disclose confidential information | Store evidence securely and redact secrets in reports shared outside the class |

## Recommendations

- Use long, unique passwords or passphrases for protected documents and accounts.
- Avoid dictionary words, common password patterns, personal information and predictable substitutions.
- Never reuse a password across different accounts or files.
- Use a reputable password manager to generate and store unique credentials.
- Protect extracted hashes, wordlists and recovered passwords as sensitive information.
- Perform password-auditing exercises only on files and systems that you own or are explicitly authorized to test.
- For organizational systems, combine strong passwords with multi-factor authentication and appropriate access controls.
- Redact credentials and other sensitive values when sharing evidence unless disclosure is specifically required by the instructor.
