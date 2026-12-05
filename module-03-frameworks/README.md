# Lab 3: Brightpath Unified Control Crosswalk
*Brightpath Health is a fictional company created for this portfolio.*

## What this is
A control crosswalk (or common control framework) is one list of a company's
security controls, with each control mapped to every framework it satisfies.
Companies build one so a single piece of evidence can satisfy multiple audits:
"test once, comply many."

## What I built
I wrote 13 Brightpath control statements and mapped each one across 7 frameworks:
NIST CSF 2.0, NIST SP 800-53 Rev. 5, NIST SP 800-171 Rev. 2, ISO 27001:2022,
CIS Controls v8.1, the HIPAA Security Rule, and SOC 2. Each control has an owner,
a frequency, and the evidence an auditor would ask for.

## What surprised me
- MFA alone maps to all 7 frameworks, so it's one control with seven audit uses.
- Some frameworks don't cover everything: HIPAA has no direct change management
  requirement, CIS has no formal risk assessment safeguard, and NIST 800-171 Rev. 2
  has no direct vendor risk requirement.
- A mapping means two controls are related, not identical. As NIST cautions,
  equivalency shouldn't be assumed from a relationship table alone.

## Gaps identified
Three controls are partially implemented: security awareness training (71% vs.
95% target), backups (restores not tested), and change management (some changes
deployed without a second approver). These feed into my Lab 4 risk register.

## Files
- `control-crosswalk.xlsx`: the full crosswalk
