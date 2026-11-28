# Technical Red Flag Cheat Sheet

| Area | Good answer | Red flag | Follow-up question to ask |
|---|---|---|---|
| MFA | Enforced for all users, phishing-resistant for admins | "Optional" or SMS only | Is MFA enforced or just available? |
| SSO | SAML/OIDC supported on our plan | Local passwords only | Can we enforce SSO and disable local login? |
| Encryption at rest | AES-256, customer-managed keys option | "We use encryption" with no detail | What algorithm and who manages keys? |
| Encryption in transit | TLS 1.2+ | TLS 1.0/1.1 | Provide SSL Labs or config evidence |
| EDR | Deployed on 100% of endpoints and servers | Antivirus only | What % coverage, and who monitors alerts 24/7? |
| Logging | Centralized SIEM, 1 year retention | No central logging | How long are logs retained and who reviews? |
| patching | Critical patches within 14 days, monthly cycle for the rest, tracked to completion | "We patch when we can," or no defined timelines | What's your patch SLA by severity, and how do you track exceptions? |
| backups | Encrypted, immutable/offsite copies, restores tested at least quarterly, defined RPO/RTO | Backups never tested, or kept in the same environment as production | When was your last restore test, and what are your RPO and RTO for PHI systems? |
| pen testing | Independent third-party test at least yearly and after major changes, findings remediated and retested | Internal testing only, or no test in the last 12 months | Can we see the executive summary and proof that critical findings were retested? |
| incident response | Documented IR plan tested yearly, notifies the customer within 24–72 hours (well inside HIPAA's 60-day breach limit) | No written plan, or "we'll notify you as required by law" | What's your contractual notification window, and when did you last run a tabletop exercise? |
| subprocessors | Published subprocessor list, BAAs flowed down to every one that touches PHI, advance notice of changes | Won't disclose subprocessors, or no BAAs with them | Do all subprocessors handling PHI have BAAs, and how much notice do we get before you add one? |
| data location | PHI stored and processed only in the US (or regions defined in the contract), including backups and support access | "Data may be stored globally," or offshore support staff can see PHI | Where is PHI stored, backed up, and accessed from, including by support staff? |
| offboarding | Data returned in a usable format and securely deleted within 30–90 days, with a certificate of destruction | No deletion timeline, or data kept "indefinitely" in backups | What's your deletion timeline after termination, and do you provide a certificate of destruction? |
| vulnerability SLAs | Critical fixed in 7–15 days, High in 30, Medium in 90, with internal and external scanning at least monthly | No severity-based timelines, or scanning only once a year | Can you show your remediation SLAs and current open critical/high count? |
| AI training on customer data | Customer data/PHI never used to train models (stated in the contract), any AI features are opt-in, AI vendors under a BAA | Vague "we may use data to improve our services" wording, or no answer on AI use | Is our data used to train any models, yours or third parties', and is that stated in the contract? |
