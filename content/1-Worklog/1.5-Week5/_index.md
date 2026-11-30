---
title: "Week 5 Worklog"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:
- Understand the AWS Support plans and how to request support.
- Learn AWS IAM to manage users and access safely.
- Start brainstorming the final project.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 5 | - Read the AWS Support lab on The First Cloud Journey site: <br> &emsp;+ Plans from low to high: Basic (free), Business Support+, Enterprise Support, Unified Operations; each higher plan includes the lower ones <br> &emsp;+ 3 request types: account and billing, service limit increase, technical support (Basic covers the first two; technical support needs a paid plan) <br> &emsp;+ Choosing a severity level when opening a case and the matching response times (e.g. Business Support+: under 1 hour when production is down) <br> - Brainstormed first ideas for the final project | 10/22/2026 | 10/22/2026 | <https://000009.awsfcaj.com/> |
| 6 | - Read the IAM access management lab on The First Cloud Journey site: <br> &emsp;+ IAM users, IAM groups (shared permissions for many users), IAM policies (Effect, Action, Resource), IAM roles (temporary permissions, no long-term keys) <br> &emsp;+ Not using the root user day to day; the lab walks through creating an Admin group and Admin user and enabling MFA <br> &emsp;+ The steps for creating an Admin role, letting an OperatorUser assume it, then using Switch Role for temporary admin access <br> &emsp;+ The step for cleaning up IAM resources after the lab | 10/23/2026 | 10/23/2026 | <https://000002.awsfcaj.com/> <br> <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |

### Week 5 Achievements:
- Know when a paid support plan is needed, how to open a case and pick its severity.
- Understand organising users into groups, can read a policy, and know why to grant only what is needed (least privilege).
- Understand why roles are used for temporary permissions instead of granting users permissions directly.
- Have a first list of project ideas.
