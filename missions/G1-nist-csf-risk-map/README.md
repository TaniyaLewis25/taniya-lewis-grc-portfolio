# G1 — Northstar SaaS Risk & Priority Map

**Quest:** G1 — GRC Scout  
**Status:** Complete  
**XP earned:** 100  
**Experience level:** Beginner  
**Framework:** NIST Cybersecurity Framework (CSF) 2.0

## Scenario and scope

Northstar is a fictional cloud software company that stores customer information and billing records. Employees, administrators, and a third-party support vendor have access to parts of its environment.

**Business priority:** Protect customer and company data.

This is a learning scenario. It contains no real company, customer, employee, or account information.

## Risk-scoring method

Likelihood and impact are each scored from 1 to 5. The exercise multiplies the two values to produce an inherent risk score. These bands are a custom learning rubric; NIST CSF 2.0 does not prescribe this formula or these thresholds.

| Score | Rating |
|---:|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–15 | High |
| 16–25 | Critical |

## Top risks

| Risk | Likelihood | Impact | Score | Rating |
|---|---:|---:|---:|---|
| A former employee retains access and uses it to view or take customer data | 4 | 4 | **16/25** | **Critical** |
| A support vendor is breached, exposing customer data | 3 | 4 | **12/25** | **High** |
| An attacker compromises an administrator account and accesses customer data | 2 | 5 | **10/25** | **High** |

## NIST CSF 2.0 priority map

| Function | Northstar priority |
|---|---|
| **Govern** | Assign owners for customer-data protection, vendor risk, and access reviews. Set expectations for timely access removal. |
| **Identify** | Inventory customer data, systems, vendor access, administrator accounts, and terminated-user accounts. |
| **Protect** | Remove former-employee access; require strong authentication for administrators and vendors; limit vendor access to what is needed. |
| **Detect** | Review access logs and alert on unusual vendor activity, administrator sign-ins, and large data exports. |
| **Respond** | Define who disables accounts, contacts the vendor, investigates exposure, and handles customer and regulator communications. |
| **Recover** | Confirm backups can restore clean data and services; record lessons learned and track remediation after an incident. |

## Recommended action order

1. **Critical — former-employee access:** Check for active former-employee accounts and revoke any remaining access.
2. **High — vendor compromise:** Verify the vendor’s access controls, authentication, incident-notification terms, and relevant assurance evidence.
3. **High — administrator takeover:** Strengthen administrator authentication and monitor privileged activity.

The initial concern order was vendor compromise, administrator takeover, then former-employee access. Applying the scoring rubric moved former-employee access to the top of the action list. This illustrates how assessment results can refine initial priorities.

## NIST CSF 2.0 references

- [NIST CSF 2.0 publication](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20)
- [NIST CSF 2.0 Quick-Start Guides](https://www.nist.gov/cyberframework/quick-start-guides)
