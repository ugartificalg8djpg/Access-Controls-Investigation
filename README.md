<div align="center">

# Access Controls Investigation: Unauthorised Payroll Deposit

**An access control review of a suspicious payroll event at a small business, identifying the authorisation failures behind it and the controls that would have prevented it, completed as part of the Google Cybersecurity Professional Certificate**

![Access Control](https://img.shields.io/badge/Focus-Access_Control-A22846?style=for-the-badge&logo=springsecurity&logoColor=white)
![Least Privilege](https://img.shields.io/badge/Principle-Least_Privilege-1E90FF?style=for-the-badge&logo=letsencrypt&logoColor=white)
![IAM](https://img.shields.io/badge/Domain-Identity_%26_Access-E34F26?style=for-the-badge&logo=auth0&logoColor=white)
![Google](https://img.shields.io/badge/Google-Cybersecurity_Certificate-34A853?style=for-the-badge&logo=google&logoColor=white)

---

</div>

## The Incident

A small business found an unexpected deposit added to its payroll. The task was to review the event log, work out who was responsible and how they had the access to do it, then recommend controls to stop it happening again.

The business had made a decision early on to give **every user administrator access** across all departments, which meant anyone could change records far outside their role.

---

## Notes: Identifying the Threat

| Detail | Finding |
|---|---|
| **User** | Robert Taylor Jr, a contracted legal attorney |
| **Event** | Payroll event added |
| **Date and time** | 10 March 2023, 8:29:57 AM |
| **Account used** | `Legal\Administrator` |
| **Device** | `Up2-NoGud` |
| **IP address** | `152.207.255.255` |

---

## Issues: Authorisation Failures

| Issue | Why it matters |
|---|---|
| **Excessive privilege** | As a legal contractor, he had admin access to every department's information, including finance. His role only needed legal documents (reading and editing), not payroll. |
| **Account lifecycle** | As a contractor, his account should only have been active for the length of his contract. No expiry meant access could outlast the business relationship. |

---

## Recommendations

| Control | Type | What it does |
|---|---|---|
| **Least privilege** | Technical | Contractors, and every other user, get access only to the documents they need to perform their duties |
| **Account expiry for contractors** | Operational | Contractor accounts are set to expire automatically when the contract ends |
| **Separation of duties** | Managerial | Only the finance team can add payroll events |
| **Multi-factor authentication** | Technical | MFA is required on all administrator accounts |

---

## Skills Demonstrated

![Skill](https://img.shields.io/badge/Event_Log_Review-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Authorisation_Analysis-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Principle_of_Least_Privilege-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Separation_of_Duties-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Account_Lifecycle_Management-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Control_Recommendations-informational?style=flat-square)

---

## Full Worksheet

The completed worksheet is in this repository: [`Access_Controls_Worksheet.pdf`](./Access_Controls_Worksheet.pdf)

---

<div align="center">

Made with an event log, a payroll mystery and the principle of least privilege

</div>

---

<div align="center">

Part of my portfolio: **[ugartificalg8djpg.github.io](https://ugartificalg8djpg.github.io/)**

</div>
