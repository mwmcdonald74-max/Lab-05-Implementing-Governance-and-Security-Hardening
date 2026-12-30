# Lab05 Diagram Image



# Lab 05 — Implementing Governance and Security Hardening

**RBAC · Azure Policy · Cost Management · NIST Cybersecurity Framework (CSF)**

| **Field**              | **Value**                                                                         |
| ---------------------- | --------------------------------------------------------------------------------- |
| **Document ID**        | LAB05-GOV-SEC                                                                     |
| **Title**              | Implementing Governance and Security Hardening in Azure                           |
| **Author**             | Mathew McDonald                                                                   |
| **Owner**              | Mathew McDonald                                                                   |
| **Target Environment** | Microsoft Azure (single subscription, sandbox) — Azure portal, Microsoft Entra ID |
| **Region**             | East US                                                                           |
| **Framework**          | NIST Cybersecurity Framework (CSF)                                                |
| **Difficulty**         | Beginner                                                                          |
| **Estimated Time**     | 60–75 minutes (plus 10–30 min Azure Policy propagation)                           |

---

## Table of Contents

1. [Overview and Goal](about:srcdoc#1-overview-and-goal)
2. [Architecture Diagram](about:srcdoc#2-architecture-diagram)
3. [Architecture Decision Records](about:srcdoc#3-architecture-decision-records)
4. [Key Lab Concepts](about:srcdoc#4-key-lab-concepts)
5. [Lab vs Production Delta](about:srcdoc#5-lab-vs-production-delta)
6. [Prerequisites Simplified](about:srcdoc#6-prerequisites-simplified)
7. [Phase Procedure Step by Step](about:srcdoc#7-phase-procedure-step-by-step)
    - [Phase 1 — Create the resource group](about:srcdoc#phase-1--create-the-resource-group)
    - [Phase 2 — Create the user and assign the Reader role](about:srcdoc#phase-2--create-the-user-and-assign-the-reader-role)
    - [Phase 3 — Test the role assignment](about:srcdoc#phase-3--test-the-role-assignment)
    - [Phase 4 — Assign the VM size policy](about:srcdoc#phase-4--assign-the-vm-size-policy)
    - [Phase 5 — Test the policy](about:srcdoc#phase-5--test-the-policy)
    - [Phase 6 — Create the budget and alerts](about:srcdoc#phase-6--create-the-budget-and-alerts)
1. [Verification and Validation](about:srcdoc#8-verification-and-validation)
2. [Teardown](about:srcdoc#9-teardown)
3. [Troubleshooting](about:srcdoc#10-troubleshooting)
4. [Lessons Learned](about:srcdoc#11-lessons-learned)
5. [References](about:srcdoc#12-references)

---

## 1. Overview and Goal

Cloud governance is the set of rules, roles, and guardrails that answers three questions:

1. **Who is allowed to do what?** → Role-Based Access Control (RBAC)
2. **What configurations are we allowed to deploy?** → Azure Policy
3. **How much are we allowed to spend — and who finds out when we get close?** → Cost Management budgets

**Goal:** In one contained resource group, you will:

- Restrict a Junior Developer to **view-only** access (Reader role).
- Enforce a **Deny** policy that blocks expensive VM sizes for everyone — including the Owner.
- Configure a **$50 monthly budget** with Actual and Forecasted email alerts.
- **Prove** every control works with a negative and a positive test.

### NIST CSF mapping

| **NIST Function** | **Where it appears in this lab**                                                                         |
| ----------------- | -------------------------------------------------------------------------------------------------------- |
| **Identify**      | Create the Junior Developer identity in Microsoft Entra ID before granting any access.                   |
| **Protect**       | Reader role assignment (RBAC) and the VM size policy (Azure Policy).                                     |
| **Detect**        | Budget alerts — cost spikes can signal misconfiguration, a forgotten resource, or a compromised account. |
| **Respond**       | Receiving the budget alert email and investigating.                                                      |
| **Recover**       | Teardown — returning the environment to a known clean state.                                             |

> **Why:** NIST alignment is continuous. Every resource you deploy, access you grant, and policy you create either strengthens or weakens your posture.

---

## 2. Architecture Diagram

### Control / data flow

| **#** | **Actor**        | **Action**                                                | **Target**                | **Result**                                            |
| ----- | ---------------- | --------------------------------------------------------- | ------------------------- | ----------------------------------------------------- |
| ①     | Admin (Owner)    | Create user                                               | Microsoft Entra ID        | `Junior Developer` identity exists (zero permissions) |
| ②     | Admin            | Assign **Reader** role                                    | `rg-lab05-gov-<yourname>` | Junior Developer can view the RG only                 |
| ③     | Junior Developer | Sign in (incognito), try to create a Storage Account      | Resource group            | View ✔ / Create ✖ `AuthorizationFailed`               |
| ④     | Admin            | Assign `Restrict-VM-Sizes` (Deny)                         | Resource group            | Only `Standard_B1s` / `Standard_B1ms` allowed         |
| ⑤     | Admin            | Validate a `Standard_D2s_v3` VM, then a `Standard_B1s` VM | Resource group            | D2s_v3 ✖ *Policy check failed* / B1s ✔ passes         |
| ⑥     | Admin            | Create `Monthly-Lab-Budget` ($50)                         | Resource group            | Email at 80% Actual and 100% Forecasted               |

> **Why:** All three controls attach at one scope — the lab resource group — so nothing else in the subscription is affected.

---

## 3. Architecture Decision Records

### ADR-001 — Scope every control to one resource group

- **Context:** Role assignments, policy assignments, and budgets each apply at a scope. A mistake at subscription scope affects every workload in the subscription.
- **Decision:** Create `rg-lab05-gov-<yourname>` and attach all three controls at that scope.
- **Trade-offs:** The blast radius is one empty resource group. The controls do not protect the rest of the subscription; an admin can still deploy any VM size in another resource group. Production assigns controls at management group or subscription scope.

### ADR-002 — Use the built-in Reader role for the Junior Developer

- **Context:** Azure is deny-by-default; a new Entra ID user has zero permissions. The Junior Developer needs to observe the environment but must not change it.
- **Decision:** Assign the built-in **Reader** role at the resource group scope (not Contributor, not Owner).
- **Trade-offs:** Enforces least privilege with no custom-role authoring. Reader is broad read access within scope; it may expose settings a viewer doesn't need. Enterprises typically use custom roles and Privileged Identity Management (PIM) for just-in-time elevation.

### ADR-003 — Use the built-in "Allowed virtual machine size SKUs" policy with Deny

- **Context:** RBAC controls *who*; it does not stop a trusted Contributor/Owner from deploying a `Standard_D32s_v3` by mistake.
- **Decision:** Assign the built-in definition as `Restrict-VM-Sizes`, allowing only `Standard_B1s` and `Standard_B1ms`, with effect **Deny**.
- **Trade-offs:** Blocks violations at validation time — before any resource or cost exists — and applies even to Owners. Deny can block legitimate work; production typically starts in **Audit** to measure impact, then moves to Deny, and manages exemptions.

### ADR-004 — Budget with Actual 80% + Forecasted 100% email alerts

- **Context:** Cost spikes are both a financial and a security signal. A budget does **not** stop spend.
- **Decision:** Create `Monthly-Lab-Budget` at 50perbillingmonthwithtwoalerts:8040) and 100% Forecasted; email recipient only.
- **Trade-offs:** Actual = ground truth; Forecasted = early warning. Email requires a human to respond. Production adds Action Groups (SMS, webhook, Logic App, Azure Function) for automated response and distribution lists instead of one inbox.

### ADR-005 — Use an incognito window to test as the Junior Developer

- **Context:** Controls that aren't tested can't be trusted; testing requires signing in as a second identity.
- **Decision:** Sign in as the Junior Developer in an Incognito/Private window while the Admin session stays open.
- **Trade-offs:** Fast, zero-tooling verification. Manual and non-repeatable; production validates access with automated tests and access reviews.

---

## 4. Key Lab Concepts

### Role-Based Access Control (RBAC)

RBAC bundles permissions into named **roles** and assigns them to identities at a **scope**.

| **Role**         | **Can do**                                          | **Who it's for**                        |
| ---------------- | --------------------------------------------------- | --------------------------------------- |
| **Owner**        | Everything, including granting access               | Very few trusted people                 |
| **Contributor**  | Create/modify/delete resources; cannot grant access | Engineers who build                     |
| **Reader**       | View only — no create/modify/delete                 | The Junior Developer in this lab        |
| **Custom roles** | Exactly the permissions you define                  | Enterprise standard (out of scope here) |

> **Why:** Principle of least privilege — give the minimum access needed and nothing more.

### Azure Policy

RBAC controls **who** can act; Policy controls **what configurations** are allowed.

| **Concept**    | **Meaning**                                                                  |
| -------------- | ---------------------------------------------------------------------------- |
| **Definition** | The rule (e.g., "Only allow these VM sizes"). Hundreds are built-in.         |
| **Assignment** | Applying a definition to a scope. Unassigned definitions do nothing.         |
| **Scope**      | Management group, subscription, or resource group. Here: the lab RG.         |
| **Effect**     | `Deny` blocks; `Audit` logs; `Append` adds settings. This lab uses **Deny**. |
| **Evaluation** | At deployment time. New assignments take **10–30 min** to propagate.         |

> **Why:** A Deny policy blocks even the account that created it — governance can't be bypassed by elevating your own permissions.

### Cost Management and Budgets

> **Note:** A budget does **NOT** stop spending, delete resources, or turn anything off. It only sends alerts.

| **Concept**          | **Meaning**                                                                |
| -------------------- | -------------------------------------------------------------------------- |
| **Budget**           | Spending limit for a scope over a period.                                  |
| **Reset period**     | Billing month — resets on the 1st.                                         |
| **Actual alert**     | Fires when spend already crossed the threshold (80% of 50=40).             |
| **Forecasted alert** | Fires when the current rate projects exceeding the budget by period end.   |
| **Action Group**     | Optional: SMS, webhook, Logic App, Azure Function. Email only in this lab. |
| **Cost analysis**    | Breakdown view used to investigate after an alert (out of scope).          |

### How the three controls work together

| **Scenario**                                           | **Control that catches it**                                        |
| ------------------------------------------------------ | ------------------------------------------------------------------ |
| Junior developer tries to delete a production database | **RBAC** — Reader can't write; `AuthorizationFailed`               |
| Engineer tries to deploy a 32-core VM                  | **Policy** — Deny at validation, before cost is incurred           |
| Load balancer left running over a weekend              | **Budget** — 80% Actual email alert                                |
| Compromised account spins up crypto-mining VMs         | **Policy** blocks large sizes; **Budget** fires on the spend spike |

---

## 5. Lab vs Production Delta

| **Area**          | **Lab (this SOP)**                          | **Production standard**                                                                                                              |
| ----------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Scope**         | One resource group                          | Management group / subscription hierarchy (Azure Landing Zones)                                                                      |
| **Provisioning**  | Manual Azure portal clicks                  | Infrastructure as Code (Terraform / Bicep) in Git                                                                                    |
| **Deployment**    | Ad hoc                                      | CI/CD pipelines (GitHub Actions) with plan/approve/apply and policy-as-code                                                          |
| **Identity**      | Cloud-only test user, password set by admin | Entra ID groups (assign roles to groups, not users), PIM just-in-time access, Conditional Access, enforced MFA                       |
| **Roles**         | Built-in Reader                             | Custom least-privilege roles + periodic access reviews                                                                               |
| **Policy**        | Single assignment, Deny immediately         | Policy initiatives (e.g., NIST SP 800-53 / Azure Security Benchmark), Audit-first rollout, managed exemptions, compliance dashboards |
| **Cost**          | $50 budget, one email recipient             | Per-team/project budgets, tagging (CostCenter), Action Groups → automation, Cost Analysis reviews                                    |
| **Observability** | Manual portal checks                        | Azure Monitor, Activity Log → Log Analytics, Microsoft Defender for Cloud, alerting to on-call                                       |
| **Availability**  | Single region (East US)                     | Governance applied consistently across all regions/subscriptions                                                                     |
| **Teardown**      | Delete RG + user                            | Lifecycle managed by IaC (`terraform destroy`) and change control                                                                    |

---

## 6. Prerequisites Simplified

### Access and RBAC

| **Requirement**    | **Detail**                                                                                                                                      |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Azure subscription | Active; verify with `az account show` or by viewing it at portal.azure.com                                                                      |
| Subscription role  | **Owner** (needed to create role assignments and policy assignments) — or User Access Administrator + Resource Policy Contributor + Contributor |
| Cost Management    | **Cost Management Contributor** or **Owner** to create budgets                                                                                  |
| Entra ID           | Permission to create users (e.g., **User Administrator**)                                                                                       |

### Tools and access

| **Requirement**      | **Detail**                                                    |
| -------------------- | ------------------------------------------------------------- |
| Browser              | Azure portal + an **Incognito/Private** window                |
| Azure CLI (optional) | Any current Azure CLI 2.x, only for `az account show`         |
| Phone                | For MFA setup on the Junior Developer's first sign-in         |
| Learning             | Completed Week 5 video modules                                |
| Patience             | Azure Policy takes 10–30 min to propagate — normal, not a bug |

```bash
# Optional: confirm you are signed in to the right subscription
az login
az account show --output table
```

### Naming convention

Replace `<yourname>` with your first name, lowercase, no spaces.

| **Variable**           | **Value**                                            |
| ---------------------- | ---------------------------------------------------- |
| Resource Group         | `rg-lab05-gov-<yourname>`                            |
| Test User UPN          | `junior-dev-<yourname>@<yourtenant>.onmicrosoft.com` |
| Test User display name | `Junior Developer`                                   |
| Policy Assignment Name | `Restrict-VM-Sizes`                                  |
| Budget Name            | `Monthly-Lab-Budget`                                 |
| Budget Amount          | `$50`                                                |
| Region                 | `East US`                                            |

---

## 7. Phase Procedure Step by Step

### Phase 1 — Create the resource group

> **Why:** The resource group is the container and the scope for every control in this lab (ADR-001).

1. Sign in to **portal.azure.com** with your main admin account.
2. In the top search bar, type **Resource Groups** and select it.
3. Click **+ Create**.
4. **Subscription:** confirm your subscription is selected.
5. **Resource group name:** `rg-lab05-gov-<yourname>`
6. **Region:** `East US`
7. Click **Review + create**, then **Create**.

✅ **Checkpoint:** `rg-lab05-gov-<yourname>` appears in Resource Groups.

---

### Phase 2 — Create the user and assign the Reader role

#### Step 1 — Create the user in Microsoft Entra ID (NIST Identify)

1. In the search bar, type **Microsoft Entra ID** and select it.
2. In the left menu, click **Users**.
3. Click **+ New user** → **Create new user**.
4. **User principal name:** `junior-dev-<yourname>` (Azure appends `@<yourtenant>.onmicrosoft.com`).
5. **Display name:** `Junior Developer`
6. **Password:** uncheck **Auto-generate password** and type a password you will remember (needed in Phase 3).
7. Click **Review + create**, then **Create**.

> **Why:** The UPN is the sign-in username. The user exists only in your tenant and starts with **zero** permissions (deny by default).

#### Step 2 — Assign the Reader role at resource group scope (NIST Protect)

1. Go to **Resource Groups** → `rg-lab05-gov-<yourname>`.
2. In the left menu, click **Access control (IAM)**.
3. Click **+ Add** → **Add role assignment**.
4. **Role** tab: search for **Reader**, select it, click **Next**.
5. **Members** tab: click **+ Select members**, search **Junior Developer**, select it, click **Select**.
6. Click **Review + assign**, then **Review + assign** again to confirm.

✅ **Checkpoint:** IAM → **Role assignments** lists *Junior Developer — Reader*.

---

### Phase 3 — Test the role assignment

> **Why:** Governance controls mean nothing until verified (ADR-005).

1. Open a new **Incognito/Private** browser window.
2. Go to **portal.azure.com**.
3. Sign in as `junior-dev-<yourname>@<yourtenant>.onmicrosoft.com` with the Phase 2 password.
4. Complete any MFA setup or welcome screens.
5. Go to **Resource Groups** — you should see **only** `rg-lab05-gov-<yourname>`.
6. Open `rg-lab05-gov-<yourname>`.
7. Click **+ Create**.
8. Search **Storage Account** and click **Create**.
9. Enter any name and click **Review + create**.

**Expected result:** Validation failure / red banner — *"You do not have permission to perform this action"* or **`AuthorizationFailed`**. This is correct.

1. Close the Incognito window and return to your Admin window.

---

### Phase 4 — Assign the VM size policy

> **Why:** RBAC controls people; Policy controls configurations — for everyone, including Owners (ADR-003).

#### Step 1 — Create the policy assignment

1. In the search bar, type **Policy** and open the **Policy** service.
2. In the left menu under **Authoring**, click **Assignments**.
3. Click **Assign policy**.

**Basics tab**

1. **Scope:** click **…** → select your **Subscription** → select `rg-lab05-gov-<yourname>` as the Resource Group → **Select**.
2. **Policy definition:** click **…** → search `Allowed virtual machine size SKUs` → select it → **Add**.
3. **Assignment name:** `Restrict-VM-Sizes`
4. Click **Next** to the **Parameters** tab.

**Parameters tab**

1. Uncheck **Only show parameters that need input or review**.
2. **Allowed Size SKUs:** open the dropdown and select `Standard_B1s` and `Standard_B1ms`.
3. Click **Review + create**, then **Create**.

> **Note:** Propagation takes **10–30 minutes**. If Phase 5 does not block the VM, wait 15 minutes and retry.

#### Step 2 — Understand what you built

| **Component**          | **Meaning**                                                                     |
| ---------------------- | ------------------------------------------------------------------------------- |
| Policy definition      | Microsoft-built rule: only approved VM sizes allowed                            |
| Policy assignment      | Activates the rule at your resource group scope                                 |
| Allowed SKUs parameter | `Standard_B1s`, `Standard_B1ms` — cheapest general-purpose sizes, fit for a lab |

---

### Phase 5 — Test the policy

**Negative test (should be blocked)**

1. Go to `rg-lab05-gov-<yourname>`.
2. Click **+ Create** → search **Virtual Machine** → **Create**.
3. **Basics:** VM name `vm-policy-test`; image **Ubuntu Server**.
4. **Size:** click **See all sizes** → select `Standard_D2s_v3` (not on the allowed list).
5. Click **Review + create**.

**Expected result:** Red **"Validation failed"** banner. Expand it to see **"Policy check failed"** naming `Restrict-VM-Sizes`.

**Positive test (should pass)**

1. Change **Size** to `Standard_B1s`.
2. Click **Review + create**.

**Expected result:** Validation passes. **Do not** click Create — passing validation proves the policy works in both directions.

---

### Phase 6 — Create the budget and alerts

> **Why:** A budget is a smoke detector — it detects, it doesn't extinguish (ADR-004).

#### Step 1 — Create the budget

1. Go to `rg-lab05-gov-<yourname>`.
2. In the left menu, under **Cost Management**, click **Budgets** (or type "Budgets" in the left-menu search box).
3. Click **+ Add**.

**Create budget tab**

1. **Name:** `Monthly-Lab-Budget`
2. **Reset period:** `Billing month`
3. **Creation date:** today (auto-filled)
4. **Expiration date:** one year from today
5. **Budget amount:** `50`
6. Click **Next** to **Alert conditions**.

#### Step 2 — Configure alert thresholds

| **Alert**                           | **Type**     | **% of budget** | **Fires when**                                    |
| ----------------------------------- | ------------ | --------------- | ------------------------------------------------- |
| 1 — Early warning                   | `Actual`     | `80`            | $40 actually spent this month                     |
| 2 — Click **+ Add alert condition** | `Forecasted` | `100`           | Spend is projected to exceed $50 before month end |

#### Step 3 — Set up email notification

1. **Alert recipients:** `<your-email-address>`
2. **Language:** English (or preferred)
3. Click **Create**.

| **The budget DOES**                 | **The budget does NOT**          |
| ----------------------------------- | -------------------------------- |
| Watch spend against $50 for this RG | Stop, pause, or delete resources |
| Email at $40 actual (80%)           | Reduce resource size or count    |
| Email when forecast exceeds $50     | Prevent new resources            |
| Reset on the 1st of each month      | Override configured resources    |
| Keep an audit trail of alerts       | Take any action without you      |

---

## 8. Verification and Validation

| **#** | **Acceptance criterion**     | **Where to check (Azure portal)**                                   | **Expected output**                                          |
| ----- | ---------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------ |
| 1     | Test user exists             | Microsoft Entra ID → Users                                          | `junior-dev-<yourname>` listed                               |
| 2     | Reader role assigned         | `rg-lab05-gov-<yourname>` → Access control (IAM) → Role assignments | Junior Developer — **Reader**                                |
| 3     | Permission denied confirmed  | Incognito session as Junior Developer                               | Storage Account create → `AuthorizationFailed`               |
| 4     | Policy assigned              | Policy → Assignments                                                | `Restrict-VM-Sizes`, scope = your RG                         |
| 5     | Policy blocks violations     | VM create with `Standard_D2s_v3`                                    | *Validation failed — Policy check failed: Restrict-VM-Sizes* |
| 6     | Policy allows approved sizes | VM create with `Standard_B1s`                                       | Validation passed                                            |
| 7     | Budget created               | RG → Budgets                                                        | `Monthly-Lab-Budget`, $50                                    |
| 8     | Both thresholds set          | Budget → Alert conditions                                           | 80% Actual, 100% Forecasted                                  |
| 9     | Email recipient set          | Budget → Alert recipients                                           | Your email address                                           |

---

## 9. Teardown

> **Why:** NIST Recover — return the environment to a known clean state and eliminate spend and unused identities.

1. **Delete the resource group:** `rg-lab05-gov-<yourname>` → **Overview** → **Delete resource group** → type the name to confirm. This removes everything inside, including the RG-scoped policy assignment and budget.
2. **Delete the test user:** Microsoft Entra ID → **Users** → search `junior-dev-<yourname>` → open the user → **Delete** → confirm.
3. **Verify:**
    - Resource Groups — `rg-lab05-gov-<yourname>` is **not** listed.
    - Entra ID → Users — `junior-dev-<yourname>` is **not** listed.

> **Note:** Unused identities left in Entra ID add to your attack surface. Confirm cleanup before ending the session.

---

## 10. Troubleshooting

| **Symptom**                                        | **Root cause**                                                                  | **Resolution**                                                                                                                          |
| -------------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Junior Developer can still create resources        | Role assigned at the wrong scope (e.g., subscription) or a higher role assigned | RG → Access control (IAM) → Role assignments. Confirm Reader is here; if not, add it at the RG level and remove any broader assignment. |
| Policy not blocking the VM (D2s_v3 passes)         | Assignment still propagating (10–30 min)                                        | Wait 15 min and retry. After 30 min, confirm `Restrict-VM-Sizes` in Policy → Assignments with your RG as scope.                         |
| Can't find **Budgets** in the RG menu              | Not shown for all subscription types                                            | Search **Cost Management + Billing** → Budgets, or scroll/click **More** in the RG left menu.                                           |
| Incognito sign-in prompts for an authenticator app | Entra ID requires MFA setup on first sign-in                                    | Complete MFA setup with your phone — expected NIST Protect behavior.                                                                    |
| "Allowed virtual machine size SKUs" not found      | Search term slightly off / definition renamed                                   | Search `virtual machine size` and pick the definition mentioning allowed sizes or SKUs.                                                 |
| Budget creation fails with a permissions error     | Account lacks Cost Management write permission                                  | Subscriptions → your subscription → Access control (IAM): confirm **Cost Management Contributor** or **Owner**; otherwise request it.   |

---

## 11. Lessons Learned

- **Deny by default:** A new Entra ID user has zero permissions — access must be explicitly granted.
- **Scope is everything:** The same role or policy has a very different blast radius at RG vs subscription scope. Always check where an assignment lives.
- **Policy beats Owner:** A Deny policy blocks even the account that created it — governance can't be bypassed by elevating permissions.
- **Policy isn't instant:** 10–30 minutes of propagation is normal; test after waiting, not immediately.
- **Budgets don't stop spend:** They are alerting tools. Automated response requires Action Groups.
- **Actual vs Forecasted:** Actual = ground truth after the fact; Forecasted = advance warning. Use both.
- **Cost anomalies are security signals:** An unexpected spike may indicate a compromised account.
- **Test both directions:** Prove the control blocks the violation **and** allows the approved configuration.
- **Clean up identities, not just resources:** Orphaned users increase attack surface.

### Interview talking points

- **RBAC:** "How I enforce least privilege — a Reader who tries to delete a database is blocked before anything is touched."
- **Policy vs RBAC:** "RBAC is about identity; Policy is about configuration. Even an Owner is blocked by Deny."
- **NIST CSF:** "Entra user = Identify; RBAC and Policy = Protect; budget alerts = Detect; acting on the alert = Respond; teardown = Recover."
- **Budgets:** "A budget is the smoke detector — you still call the fire department."

### Production readiness — what I would do differently

- **IaC:** Define the RG, role assignment, policy assignment, and budget in **Terraform** (`azurerm_resource_group`, `azurerm_role_assignment`, `azurerm_resource_group_policy_assignment`, `azurerm_consumption_budget_resource_group`) or **Bicep**.
- **CI/CD:** Run `terraform plan` on pull requests and `apply` on approval via **GitHub Actions** with OIDC federated credentials (no stored secrets).
- **Security hardening:** Assign roles to **groups**, use **PIM** for just-in-time elevation, enforce **Conditional Access/MFA**, and adopt **custom roles**.
- **Governance at scale:** Use **management groups**, policy **initiatives** (e.g., NIST SP 800-53 Rev. 5), Audit-first rollouts, and exemptions with expiry.
- **Observability:** Stream the Activity Log to **Log Analytics**, enable **Microsoft Defender for Cloud**, and alert on role/policy changes.
- **Automated response:** Wire budget alerts to **Action Groups** (Teams/on-call, ticketing, Azure Functions).

---

## 12. References

- [Azure RBAC overview](https://learn.microsoft.com/azure/role-based-access-control/overview)
- [Assign Azure roles using the Azure portal](https://learn.microsoft.com/azure/role-based-access-control/role-assignments-portal)
- [Azure built-in roles](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles)
- [Azure Policy overview](https://learn.microsoft.com/azure/governance/policy/overview)
- [Azure Policy effects](https://learn.microsoft.com/azure/governance/policy/concepts/effects)
- [Create and manage budgets](https://learn.microsoft.com/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
- [Add or delete users — Microsoft Entra ID](https://learn.microsoft.com/entra/fundamentals/how-to-create-delete-users)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- Source SOP: *Lab 05 — Implementing Governance and Security Hardening* (Jhante Charles)

---

*Author & Owner: Mathew McDonald*

