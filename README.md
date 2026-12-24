# Loan application agent

A Microsoft Copilot Studio agent that automates collecting the information and documents required for a loan application.

Published by [Spoon Consulting Ltd](https://www.spoonconsulting.com) on Microsoft Marketplace.

[Support](http://support.md) · [Privacy policy](https://spoonconsulting.com/privacy-policy)

> It installs as a managed solution into your own Microsoft environment. Nothing runs on external infrastructure and no data leaves your tenant.

---

## What it does

The Loan Application Agent automates the intake, document collection, validation, and pre-assessment of loan applications created in the CRM/Dataverse. After a sales rep creates a loan application record, the agent requests missing information and documents by email, tracks customer replies, and updates the CRM checklist. Once the file is complete and valid, it triggers risk scoring and routes the application to the appropriate team—keeping final credit decisions with human reviewers.

| Capability | Detail |
| :---- | :---- |
| Automated email intake & tracking | Monitors incoming CRM emails, identifies the sender and processes client replies automatically |
| Document classification & registration | Uses AI to classify attached supporting documents (e.g., ID/passport, payslips, bank statements), registers them in Dataverse, and updates the application checklist |
| Missing information & document chasing | Detects incomplete applications and automatically emails the applicant to request missing details or required documents until the application is complete |
| Automated risk scoring | Evaluates applicant profiles based on client-defined criteria to assign a score and risk classification |
| Intelligent routing & human-in-the-loop | Routes complete, pre-assessed applications to the appropriate team based on risk level, keeping final credit approval decisions with human reviewers |
| CRM audit trail | Logs all customer emails, checklist updates, calculated scores, and risk classifications directly in Dataverse |

Who uses it

| Role | What they do |
| :---- | :---- |
| Loan officers | Creates loan application records in CRM; tracks automated document collection and checklist progress |
| Head of loan officers / Managers | Reviews verified documents and makes final credit decisions |

---

## Before you start

| Requirement | Details |
| :---- | :---- |
| Licences | Power Apps ( per user / premium) / Dynamics 365 licence \+ Copilot Studio capacity / credits \+ AI Builder credits |
| Capacity | 500 MB Dataverse database, 1 GB file storage, Copilot Credits available |
| Environment | Dataverse enabled, Dynamics 365 apps enabled |
| Connectors | Microsoft Dataverse, AI Builder, Content Conversion, all in the same DLP policy group |
| Your role | System Administrator on the target environment |
| Also useful | A sandbox environment for testing before production rollout |

Licensing and consumption. You purchase your own Microsoft licences and capacity. Agent usage consumes Copilot Credits, which Microsoft bills to you directly. Set a consumption limit in the Power Platform admin centre before you go live.

**Time required:** about 15 minutes to install, 60 minutes to configure.

---

## Install

1. **Open the listing.** Sign in to Microsoft Marketplace and open the Loan Application Triage & Document Chaser listing.  
2. **Accept terms.** Select **Get it now** and accept the licence terms and privacy statement.  
3. **Select the environment.** Choose your target environment — a sandbox first if you have one — and select **Install**.  
4. **Track progress.** Monitor installation in the Power Platform admin centre under **Environments → \[your environment\] → Dynamics 365 apps**.

Install takes about 15 minutes. When it finishes, confirm the managed solution appears under **Solutions**, and the agent appears in **Copilot Studio**.

> Install into a sandbox first if you can. Don't import the solution manually from an exported file — that isn't a supported path.

---

## Configure

The solution does nothing until these four steps are completed, in order.

### 1\. Create connections

In Power Apps, go to **Connections → \+ New connection** and create one per connector:

- Microsoft Dataverse  
- AI Builder  
- Content Conversion

Use a **dedicated service account**, not a personal login, for the connections, so the agent inherits only the permissions you intend.

### 2\. Map connection references

Open **Solutions → SC\_LoanApplicationAgent → Connection references** and point each reference at the connection you just created.

> An unmapped reference causes its cloud flow to fail silently. Verify every item.

### 3\. Assign security roles

| Role | Give it to |
| :---- | :---- |
| `Loan Application Agent - User` | Loan officers |
| `Loan Application Agent - Service Account` | Dedicated service account / Head of loan Officers / Managers |

Don't edit these roles directly; future solution updates overwrite them. To customize permissions, copy a role and edit the copy.

### 4\. Turn on the flows and publish the agent

Turn on each cloud flow in this order:

1. Trigger \- On Creation of Loan application  
2. SPN Loan Trigger \- OnUpdate of Application Status  
3. SPN Loan Trigger \- On creation of email  
4. Loan \- Create & Retrieve Document checklist  
5. Loan \- Create and send email  
6. Update contact info & Create loan application checklist  
7. Loan app \- Classify & register attachment  
8. Calculate score from scoring model

Then go to Copilot Studio and publish the agent.

### Data readiness

Before launch, populate the Dataverse tables:

| Table | Contents |
| :---- | :---- |
| `contacts` | Applicant full name,valid email address, Customer number. |
| `spn_loanchecklists` | Required documents by loan type (e.g., Passport/ID, payslips, bank statements) used to generate checklists |
| `spn_scoringmodel` | Create scoring models for each loan type. One scoring model can have many criteria. |
| `spn_scoringcriteria` | Scoring criteria for DTI, employment status, and credit exposure. This is used to add points to the final score. |
| `spn_riskclassifications` | Risk classification levels (Low, Medium, High, Critical), minimum and maximum score thresholds |

Populate spn\_scoringmodel, spn\_scoringcriteria, and spn\_riskclassifications before testing so the scoring flow can evaluate applications accurately.

---

## Approvals and limits

Read this before you publish the agent. Everything the agent executes in your environment runs under the configured credentials and counts as your organisation's action. Decide where human sign-off is required.

| Action | Default | Reversible |
| :---- | :---- | :---- |
| Read Dataverse records (Loan Application, Contact, Loan Applications Checklist, Scoring Model) | On | n/a |
| Create or update Dataverse records (Loan Applications, Loan Applications Checklist, Contact)&nbsp; | On | Yes, via audit history |
| Send email outside your organisation | On | No |

Human decisions stay human. The agent never approves or rejects loan applications autonomously. Managers approve or reject standard loan applications in CRM.

Require human approval for anything that commits money, creates a contractual obligation, contacts someone outside your organisation, changes permissions, feeds a regulated decision, or can't be undone. Where the agent affects a decision with legal effect on a person, human review is not optional under data protection law.

**Keep the service account minimal.** The agent can access exactly what the service account can access.

**To stop the agent:** turn off the **Loan Trigger \-** **On creation of email** and **Trigger \- On Creation of Loan application** flows to pause backend activity. Unpublishing the agent in Copilot Studio removes it from users immediately. Keep these instructions where your operations team can find them.

---

## Test, then go live

Test in a sandbox with realistic data before releasing to real users.

| Test | Expected result |
| :---- | :---- |
| Create a loan application record | The agent automatically updates the application status to **"Application received"** and emails the customer to request the required information and documents.&nbsp; |
| Customer replies with all requested information and documents&nbsp; | The agent triggers automatically, updates the contact record with the received details, and marks all documents as received in the application checklist.&nbsp; |
| Customer replies with only part of the requested information and documents&nbsp; | The agent triggers automatically, updates the contact record, marks the provided documents as received, and sends a follow-up email requesting missing items. |

Have someone qualified verify a sample of at least 20 agent outputs against the Dataverse source data and policy documents, and agree on an acceptable error rate before reviewing the results.

Agent output is probabilistic: the same prompt can yield different phrasing, and an incorrect answer can sound confident. Treat output as a draft to verify, not a finished Manager decision — and never as legal, financial or other professional advice.

Roll out to a small pilot group first, and review agent actions and flow runs daily for the first two weeks.

---

## Security and governance

| Area | How it is handled |
| :---- | :---- |
| Authentication and access | Microsoft Entra ID authentication; Role-Based Access Control (RBAC) enforced via Dataverse security roles |
| Data privacy and isolation | Customer and loan application data stay in your own Dataverse environment |
| Connector policy | Designed for Microsoft-approved connectors only : Dataverse, AI Builder, Content Conversion |
| Auditability | Full traceability via Dataverse audit history, Power Automate run logs, and Copilot Studio agent activities |

&nbsp;

---

## Updating and removing

**Updates** are published through Microsoft Marketplace. You decide when to install them.

**To uninstall:**

1. Unpublish the agent in Copilot Studio  
2. Turn off all cloud flows  
3. **Export any Dataverse data you want to keep** — removing the managed solution deletes its tables  
4. Remove any custom dependencies  
5. Uninstall from the Power Platform admin centre

Connections, the service account remain for you to clean up.

---

## Troubleshooting

| Symptom | Likely cause and fix |
| :---- | :---- |
| Agent does nothing | A cloud flow is turned off, or a connection reference is unmapped |
| Flow fails on authentication | The connection owner's password changed or the token expired — re-authenticate the connection |
| Flow fails on permissions | The service account can't reach the Dataverse tables |
| Email trigger doesn't fire | Email not linked to an active contact/application record, or trigger flow is turned off |
| An action ran without approval | Approval not configured, or that action isn’t covered |
| Consumption higher than expected | schedule frequency, retries, data volume |

Still stuck? See [Support](http://support.md).

---

## Glossary

| Term | Meaning |
| :---- | :---- |
| Loan Application Checklist | The Dataverse table tracking all required customer information and documents for a given loan type, along with their receipt and validation status. |
| Risk Score & Classification | An automated score and risk level calculated from customer attributes using your Dataverse scoring rules to support credit underwriting. |
| RBAC | Role-based access control: Loan officers see only their own data; managers see their own and their direct reports' |

---

## Version history

| Version | Date | Notes |
| :---- | :---- | :---- |
| 1.0.0.1 | December 2026 | Initial release |

---

Use of this solution is governed by the Managed Solution Licence Agreement supplied with the Marketplace offer.