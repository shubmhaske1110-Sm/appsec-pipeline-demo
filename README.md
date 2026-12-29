# AppSec Pipeline Demo

Scans OWASP Juice Shop, a deliberately vulnerable app, on every push.

- **SAST:** Semgrep
- **SCA:** npm audit
- **CI/CD:** GitHub Actions

## Results (29 Dec 2026)
- SAST: 140 raw findings, before removing duplicates.
- SCA: 9 critical, 25 high, 16 moderate, 2 low.

## Findings I triaged
| File | Issue | Impact | Fix |
|---|---|---|---|
| routes/login.ts | SQL injection (CWE-89) | Attacker can log in without a password | Use a parameterised query |
| routes/search.ts | SQL injection (CWE-89) | Attacker can read other tables, such as user data | Use a parameterised query |
| routes/userProfile.ts | Code injection (CWE-95) | Attacker can run code on the server through the username | Remove eval() and treat the username as text |

## What I learned
- A scanner can report many issues, but not all of them are real or urgent. I had to check which ones matter.
- I would fix login.ts first because anyone on the internet can reach the login page.
- Semgrep finds problems in the app's own code. npm audit finds known problems in the libraries the app uses.
