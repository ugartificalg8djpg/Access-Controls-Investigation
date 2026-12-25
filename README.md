<div align="center">

# User Access Investigation: Unauthorised Payroll Change

**Working out how an unexpected payroll deposit was made at a small business, who had the access to do it, and the account changes that would have stopped it, completed as part of the Google Cybersecurity Professional Certificate**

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
| **Date and time** | `10/03/2023`, 8:29:57 AM |
| **Account used** | `Legal\Administrator` |
| **Device** | `Up2-NoGud` |
| **IP address** | `152.207.255.255` |

### Evidence from the exercise files

The investigation compared two sources: the **event log** for the payroll change and the company's **employee directory**.

**Event log** (`AdsmEmployeeService`, Event ID 1227)

```
Date: 10/03/2023   Time: 8:29:57 AM
User: Legal\Administrator   Computer: Up2-NoGud
IP: 152.207.255.255
Description: Payroll event added. FAUX_BANK
```

**Employee directory match**

| Name | Role | IP address | Status | Authorisation | Last access | Start date | End date |
|---|---|---|---|---|---|---|---|
| Robert Taylor Jr. | Legal attorney | `152.207.255.255` | Contractor | Admin | 8:29:57 am | 9/4/2019 | **12/27/2019** |

The IP address and the last access time in the directory both match the event log exactly, which ties the payroll change to Robert Taylor Jr's account. The directory also shows:

- His contract **ended on 12/27/2019**, but his account was still active and used years later
- **All 10 users** in the directory have **Admin** authorisation, whatever their role or contract type
- Other leavers (seasonal and part-time staff with end dates in 2020) still show Admin access in the directory

---

## Issues: Authorisation Failures

| Issue | Why it matters |
|---|---|
| **Excessive privilege** | As a legal contractor, he had admin access to every department's information, including finance. His role only needed legal documents (reading and editing), not payroll. |
| **Account lifecycle** | As a contractor, his account should only have been active for the length of his contract. His contract ended in December 2019, yet his account was still used for the payroll change. |

---

## Recommendations

| Control | Type | What it does |
|---|---|---|
| **Least privilege** | Technical | Contractors, and every other user, get access only to the documents they need to perform their duties |
| **Account expiry for contractors** | Operational | Contractor accounts are set to expire automatically when the contract ends |
| **Separation of duties** | Managerial | Only the finance team can add payroll events |
| **Multi-factor authentication** | Technical | MFA is required on all administrator accounts |

---

## How This Relates to IT Support

Setting up starters, closing leaver accounts and handing out the right level of access are everyday support jobs. This case shows what happens when a leaver's account stays open and everyone has admin rights.

---

## Skills Demonstrated

![Skill](https://img.shields.io/badge/Event_Log_Review-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Log_%26_Directory_Correlation-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Authorisation_Analysis-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Principle_of_Least_Privilege-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Separation_of_Duties-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Account_Lifecycle_Management-informational?style=flat-square)
![Skill](https://img.shields.io/badge/Control_Recommendations-informational?style=flat-square)

---

## Files

| File | What it is |
|---|---|
| [`Access_Controls_Worksheet.pdf`](./Access_Controls_Worksheet.pdf) | My completed access controls worksheet: notes, issues and recommendations |
| [`Accounting_Exercise.xlsx`](./Accounting_Exercise.xlsx) | The exercise data: event log and employee directory |
| [`Accounting_Exercise.pdf`](./Accounting_Exercise.pdf) | The same exercise data as a PDF for quick viewing |

---

<div align="center">

Made with an event log, a payroll mystery and the principle of least privilege

</div>

---

<div align="center">

Part of my portfolio: **[ugartificalg8djpg.github.io](https://ugartificalg8djpg.github.io/)**

</div>
