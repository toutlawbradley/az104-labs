# Project 1: Governance Landing Zone

**Exam domain:** AZ-104 Domain 1, Manage Azure Identities and Governance
**Status:** Complete (Phases 0-6 done; verified and published 2026-12-29)
**Last updated:** 2026-12-29

> Subscription ID, tenant ID, email, tenant domain and object IDs are not included; commands use `<placeholders>` or the `$sub` variable. Screenshots and raw CLI output must be redacted before they are added to the repo.
> All commands used are in the **Command reference**; a running **Lessons learned** list follows it.

## Business problem
A small healthcare org needs a governed Azure environment before any workloads land: separated prod and non-prod, least-privilege access, enforced tagging and region rules, cost alerts, and protection against accidental deletion.

## Environment
- Personal pay-as-you-go subscription ("Azure subscription 1"), single subscription, state Enabled
- Tools used: Azure Portal, Azure CLI (PowerShell in Cloud Shell)

## Deliverables at a glance
| Deliverable | Result |
|---|---|
| Management group hierarchy | `mg-lab` > `mg-lab-prod`, `mg-lab-nonprod` > subscription |
| Budget alert | `budget-sub-25usd-monthly`, $25/month, 5 notifications |
| Policy | 2 allowed-locations assignments + initiative `init-lab-tagging`, all at `mg-lab` |
| Custom RBAC role | `role-lab-helpdesk-vm-restart-start-stop`, tested with a real test user |
| Resource lock | `lock-lab-rg-cant-delete` (CanNotDelete) on `rg-lab-nonprod-eastus` |

## Evidence index
Sanitized command output (subscription ID, tenant ID, email, tenant domain and object IDs replaced with `<placeholders>`) is in the `evidence/` folder next to this README. Portal screenshots are embedded in the Phase 4 section.

| File | Proves |
|---|---|
| `evidence/01-management-groups.txt` | `mg-lab` with `mg-lab-prod` and `mg-lab-nonprod` beneath it, and the subscription under nonprod |
| `evidence/02-budget.txt` | `budget-sub-25usd-monthly`: $25, monthly, five notifications |
| `evidence/03-policy-assignments.txt` | Three assignments at `mg-lab`, all enforcement `Default`; none left at `mg-lab-nonprod`; the initiative has a managed identity |
| `evidence/04-policy-initiative.txt` | `init-lab-tagging` exists with 6 policies |
| `evidence/05-custom-role-and-rbac.txt` | The custom role (6 actions, 0 NotActions, 0 DataActions) and the only role assignment left at `mg-lab-nonprod` (Owner) |
| `evidence/06-resource-lock-tests.txt` | The lock tests: `CanNotDelete` blocks deletes, `ReadOnly` blocks writes, both locks had to be removed before the delete worked |
| `evidence/07-final-clean-state.txt` | Final state: one `CanNotDelete` lock, an empty resource group, no leftover role assignments, one resource group in the subscription |

## Phase 0: Budget alert (DONE)
**Design:** `budget-sub-25usd-monthly` at **subscription scope**. $25/month, monthly reset. Notifications: Actual at 50/80/100% and Forecasted at 100/105%, emailing the owner. Action Group intentionally empty for now.

**Naming convention:** `<type>-<scope>-<amount>-<period>`; for a resource-group budget: `budget-rg-<name>-<amount>-<period>`.

**Verification:** `az consumption budget list` shows amount 25.0, timeGrain Monthly, and all five notification conditions.

**Troubleshooting story:** First attempt was created from Cost Management + Billing, which defaulted to the *billing account* scope. `az consumption budget show` returned a 404 because the CLI only searches subscription and resource group scopes. Fix: deleted the billing-account budget and recreated at subscription scope.

**Lessons**
- Scope is part of a budget's identity; it can't be moved, only deleted and recreated.
- `az consumption budget create` has no notification arguments; use Portal or Bicep/ARM for alert thresholds.
- Budgets alert but don't stop spend. Chain to act on alerts: Budget -> Action Group (Azure Monitor) -> Automation runbook.
- Cost data lags up to ~24 hours. Budget end date defaults to 2 years out; alerts stop after it.

**Open lookups:** minimum usage history for forecasting; which account types support management group budgets.

## Phase 1: Management group hierarchy (DONE)
**Design**
```
Tenant Root Group
└── mg-lab
    ├── mg-lab-prod
    └── mg-lab-nonprod
        └── Azure subscription 1
```
**Naming convention:** `mg-<org>[-<environment>]`. Management group ID is set at creation and is permanent; display name is editable (to be confirmed on Learn).

**Decision:** The subscription sits in `mg-lab-nonprod` because this is a sandbox where mistakes are expected, and strict prod policies shouldn't apply to it.

**Commands:** see Command reference, section 2.

**Verification:** `az account management-group show --name mg-lab -e -r` lists both child groups, and the subscription appears under `mg-lab-nonprod`; `mg-lab-prod` has no children.

**Troubleshooting story:** `az account management-group list` is a flat list and doesn't show parentage. `show -e -r` revealed all three groups were created as siblings directly under the Tenant Root Group, because no parent was specified at creation. Fixed by re-parenting with `update --parent` (groups can be moved, no recreate needed).

**Lessons**
- New management groups default to a parent of the Tenant Root Group unless `--parent` is given.
- Verify hierarchy with `show --expand --recurse`, not `list`.
- A CLI sign-out/sign-in cleared an error seen when creating groups back to back (cause not confirmed; suspected stale token).
- Group creation worked without elevating access in this personal tenant.

## Phase 2: Resource groups and tags (DONE)
**Design:** `rg-lab-nonprod-eastus` in `eastus`, inside the subscription under `mg-lab-nonprod`. Naming pattern: `rg-<org>-<environment>-<region>`. Tags: `Environment=nonprod`, `Owner=Tyler`, `Purpose=lab`.

**Decision:** No prod resource group for now; create one when something needs it. The subscription already sits under the nonprod branch, so a "prod" group inside it would still inherit nonprod policy.

**Commands:** see Command reference, section 3.

**Verification:** `az group show -n rg-lab-nonprod-eastus` shows three separate tags and `provisioningState: Succeeded`. The Portal's Resource Manager | Tags blade lists exactly `Environment : nonprod`, `Owner : Tyler`, `Purpose : lab` for the subscription (useful as a typo check, since a misspelled tag would appear as its own entry).

**Troubleshooting stories**
- First region value was `eastus1`, which isn't a region name; corrected to `eastus` (check with `az account list-locations`).
- First tag attempt used `--set tags.Environment='{...}'`, copied from the help example. It succeeded without error but created ONE tag whose value was the whole JSON text. Only `az group show` revealed it. Lesson: no error doesn't mean correct; always read the result back.
- `az group update` has no remove argument; `--tags ''` clears tags and `--tags key=value ...` sets them.
- `az tag create` rejected `--resource-group`: `az tag` works by resource ID / subscription-level tag names, not by group name.

**Lessons (source: Learn, "Use tags to organize your Azure resources")**
- Tags don't inherit from a resource group to its resources by default.
- A resource group belongs to exactly one subscription.
- Tag names are case-insensitive for operations (casing is preserved and shows in cost reports); tag values are case-sensitive.
- Limits: 50 name-value pairs per resource/resource group/subscription; name up to 512 characters, value up to 256; some characters banned in names; some services support only 15 tags.
- Deleting a resource group deletes everything in it (useful cleanup unit for Project 2).
- Tags are metadata, not security; never store secrets in them.

## Phase 3: Azure Policy (DONE)
**Concepts:** Policy checks what resources may look like (RBAC controls who may act). Definition (the rule), initiative (bundle, "policy set" in the CLI), assignment (rule applied at a scope). Effects: Audit, Deny, Modify, Disabled (plus Append, DeployIfNotExists). Assignments at a scope apply to everything beneath it; `notScopes` exclusions can be added later. Multiple assignments are cumulative (all apply).

**Final state at `mg-lab`** (3 assignments, all enforcement `Default`):
| Assignment | What it does |
|---|---|
| Allowed locations | Deny resources outside `eastus` |
| Allowed locations for resource groups | Deny resource groups outside `eastus` |
| `init-lab-tagging` (initiative, SystemAssigned identity, Contributor at `mg-lab`) | 3x Require a tag on resource groups (Environment, Owner, Purpose) + 3x Inherit a tag from the resource group |

### 3a. Tag rules as six separate assignments (first version; REPLACED by 3c)
Six assignments at `mg-lab-nonprod`, one per tag name per rule: "Require a tag on resource groups" (Deny) and "Inherit a tag from the resource group if missing" (Modify), each for Environment, Owner, Purpose. They worked, but were hard to tell apart (near-identical display names, hex assignment names) and sat at the nonprod test scope. Kept here for the evidence and troubleshooting stories.

**Evidence**
- `az group create` with no tags is blocked: `RequestDisallowedByPolicy`, effect `deny`, showing the failed condition `tags[<name>] Exists = false`.
- A typo'd tag name (`Puporse`) is blocked because the Purpose rule sees no `Purpose` tag: names must be spelled correctly even though casing doesn't matter.
- A group created with all three tags succeeds, regardless of value (the rule checks existence only).
- Inherit: a VNet created with no `--tags` in `rg-lab-nonprod-eastus` came back already carrying the group's three tags (Modify at creation).
- The Portal create-resource-group form pre-flags required tags before submit.

**Troubleshooting story: the Owner rule did not block.** A group created with no tags listed only the Environment and Purpose assignments. Listing assignments with the query in Command reference 5 showed the Owner Require assignment (and the Environment Inherit assignment) had enforcement mode `Enroll`, while the working ones showed `Default`. After changing it, the Owner assignment appeared in the error. Lesson: compare look-alike objects property by property.

**What `Enroll` means (Learn, "Azure Policy assignment structure"):** the policy effect is enforced only for resources or scopes enrolled in the assignment; until then it behaves like `DoNotEnforce`. `Default` enforces for everything in scope and is the standard choice.

### 3b. Allowed locations (assigned at `mg-lab`) (DONE)
**Design:** two built-in definitions, both effect Deny, parameter `listOfAllowedLocations` = `eastus`:
- **Allowed locations** (`e56962a6-4747-49cd-b67b-bf8b01975c4c`): restricts where *resources* can be created. Excludes resource groups, `Microsoft.AzureActiveDirectory/b2cDirectories`, and resources in the `global` region.
- **Allowed locations for resource groups** (`e765b5de-1225-4ba3-bd56-1ac6695af988`): restricts where *resource groups* can be created.
- Both are needed: a resource group's location is only where its metadata lives, and resources inside it can be in other regions. The resource-group rule must be assigned at subscription scope or higher, because a new group is created outside any existing group.
- Chosen scope `mg-lab` covers prod and non-prod. Only `eastus` is allowed for now; add regions when a lab needs them.

**Tests:** RG in `centralus` blocked by "Allowed locations for resource groups" (`location centralus NotIn ["eastus"]`); VNet in `westus` blocked by "Allowed locations"; RG in `eastus` with tags succeeded and was deleted.

**Troubleshooting stories**
- The CLI assignment attempt failed with `PolicyDefinitionNotFound` and a Python traceback, even though the definition GUID matched Learn's built-in list (so the ID was correct; likely a CLI lookup quirk). Also needed: parameter name `listOfAllowedLocations` (not `allowedLocations`), and PowerShell JSON quoting was fiddly. Fell back to the Portal. Lesson: read the first error line, ignore the traceback; timebox CLI fights.
- A placeholder in a template (`az group delete -n <name>`) was pasted literally and PowerShell rejected the `<`.

### 3c. Tag rules as one initiative `init-lab-tagging` (assigned at `mg-lab`) (DONE)
**Decision:** bundle the six tag rules into one initiative and assign it once at `mg-lab`. Why: one assignment instead of six, and adding a fourth tag later (for example `CostCenter`) means editing one initiative. It also covers the syllabus requirement for an initiative assigned at scope.

**Design**
- Initiative location: **`mg-lab`**. The location is where the definition is *stored*; it can be assigned only at that scope or below, so it had to be `mg-lab` or higher to assign at `mg-lab`. (Concept explained with a building-floors analogy; to re-check later.)
- Name `init-lab-tagging`, category `Tags`, description: enforces the three required tags on resource groups and inheriting them onto resources.
- Six rules, each built-in rule added three times (each needs a different `tagName`): the Reference IDs `_1`, `_2`, `_3` map to **Environment, Owner, Purpose** for both rules.
- The two location rules were deliberately left out (already assigned separately at `mg-lab`; including them would double-assign and the name would be misleading).
- Assignment: scope `mg-lab`, enforcement `Default`, **system-assigned managed identity (East US)** with **Contributor** at `mg-lab`. The Modify (Inherit) rules need an identity and a role to write tags; the Portal forces the identity (the checkbox is greyed out) and creates the role assignment from the roles the policy definition declares.

**Trade-off to note:** Contributor at `mg-lab` is broad for a rule that only edits tags. Acceptable for a lab; in production use a user-assigned identity with a narrower role.

**Verification**
- `az policy set-definition list --management-group mg-lab ...` showed `init-lab-tagging` with 6 policies (every other row was a built-in).
- `az policy set-definition show ... --query "policyDefinitions[].{ref:policyDefinitionReferenceId, tag:parameters.tagName.value}"` showed all six rows with the correct tag name per reference ID.
- `az policy assignment list --scope .../mg-lab` showed three assignments, all `Default`, the initiative with `SystemAssigned`.
- `az role assignment list --scope .../mg-lab --query "[?principalType=='ServicePrincipal']..."` showed Contributor for the identity at `mg-lab`.

**Cutover (retiring the six old assignments)**
1. With old and new both active, an untagged RG create listed 3 old assignments (`mg-lab-nonprod`) plus 3 `init-lab-tagging` entries: proof of overlap and that the initiative fires.
2. Deleted the three old **Inherit** assignments first, waited, then created a VNet with no `--tags`: it came back with Environment=nonprod, Owner=Tyler, Purpose=lab, so the initiative's Inherit rule works on its own. VNet deleted; list confirmed empty.
3. Deleted the three old **Require** assignments, then re-ran the tests; the errors now name only `init-lab-tagging` (Require rules `_1`, `_2`, `_3`):
   - Untagged RG: blocked by all three rules (Environment, Owner, Purpose).
   - Typo `Puporse`: blocked by only the Purpose rule (`_3`), since Environment and Owner were present.
   - All three tags spelled correctly: created successfully; deleted; `az group list -o table` showed only `rg-lab-nonprod-eastus`.

**Troubleshooting stories**
- **Remediation tab warning.** The Portal's Assign-initiative Remediation tab showed "This policy does not support remediation tasks" even with the initiative selected on Basics (cause not determined; not needed since there were no existing resources to fix). Remediation tasks live under **Policy > Remediation**. The managed identity settings are on their own **Managed identity** tab in this Portal version, not on Remediation.
- **Initiative not visible in the Portal list.** Rather than guess at filters, checked with `az policy set-definition list` (the CLI calls initiatives "set definitions"); it existed with 6 policies.
- **Orphaned role assignments.** After deleting the three old Inherit assignments, `az role assignment list` at `mg-lab-nonprod` showed three extra **Contributor** rows with an empty principal and type `ServicePrincipal`, next to the real **Owner** row. They were left behind by the deleted assignments' system-assigned identities (deleting a policy assignment deletes its identity, but not the role assignments it was granted). Identified them by their type and empty principal and by matching the count (three), listed their IDs with a `--query` that included `id`, deleted each with `az role assignment delete --ids <full id>`, and re-listed: only Owner remained. The live identity's Contributor at `mg-lab` was deliberately left alone.

**Open question (answered):** if policies are assigned at both a parent and a child management group, do resources get both? Yes: assignments are cumulative, and a Deny from any one blocks. Proved in the cutover when old and new rules both appeared in one error.

## Phase 4: Custom RBAC role (DONE 2026-12-28)
**Business problem:** a Tier 3 help desk needs to troubleshoot VMs (see them, see whether they are running, restart, stop, start) without being able to create or delete anything.

**Design decisions**
- **One custom role, for Tier 3 only.** A single role can't give different people different permissions, so tiers are separate roles. Tier 1 and Tier 2 would use the built-in **Reader** (not built). Custom role only where no built-in fits.
- **Role name:** `role-lab-helpdesk-vm-restart-start-stop` (pattern `role-<org>-<team>-<what it allows>`).
- **Actions (6):** `virtualMachines/read` (VM configuration), `virtualMachines/instanceView/read` (power state; plain `read` doesn't show it), `deallocate/action`, `restart/action`, `start/action`, and `Microsoft.Resources/subscriptions/resourceGroups/read` (needed to see the resource group at all).
- **`powerOff` left out on purpose:** it stops the VM but keeps the compute allocated and still billed; `deallocate` releases compute and stops compute charges. The Portal's Stop button deallocates.
- **`NotActions` empty:** `NotActions` is a carve-out from wildcards, not a deny. Without a wildcard in `Actions` it does nothing, so there is nothing to subtract.
- **`DataActions` empty:** data-plane operations (for example VM login) are separate from control-plane operations. Empty means no login rights.
- **`AssignableScopes` = the resource group only:** the role can't be assigned anywhere else.
- **Assigned to a group, not a person:** `grp-lab-helpdesk-t3` (security group). Add or remove people from the group instead of editing assignments.

**Role definition (`role-lab-helpdesk.json`)**
```json
{
  "Name": "role-lab-helpdesk-vm-restart-start-stop",
  "Description": "Allows Tier III help desk staff to read, start, restart, and stop (deallocate) VMs for troubleshooting.",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/instanceView/read",
    "Microsoft.Compute/virtualMachines/deallocate/action",
    "Microsoft.Compute/virtualMachines/restart/action",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Resources/subscriptions/resourceGroups/read"
  ],
  "NotActions": [],
  "DataActions": [],
  "AssignableScopes": [
    "/subscriptions/<subscription-id>/resourceGroups/rg-lab-nonprod-eastus"
  ]
}
```
The file was built in PowerShell with a `$sub` variable (`$sub = az account show --query id -o tsv`) so the real subscription ID was never typed or pasted. See Command reference sections 9-11.

**Verification of the build:** the JSON was checked with `ConvertFrom-Json` before creating; after creating, `az role definition list --custom-role-only true` showed one row with 6 actions, 0 NotActions, 0 DataActions. The group, test user, membership and role assignment were each read back (`az ad group show`, `az ad group member list`, `az role assignment list`).

**Test VM story (quota, capacity, provider registration)**
The test needed a VM, and getting one took four attempts. Each failure was a different layer:
1. `Standard_B1s` -> `SkuNotAvailable` (capacity restriction for this subscription in `eastus`). The region can't change because the allowed-locations policy permits only `eastus`.
2. `Standard_B2ats_v2` -> `QuotaExceeded` (`standardBasv2Family` limit 0). Different problem: quota, not capacity.
3. `az vm list-usage` returned nothing and the Portal's Usage + quotas page said "nothing to display". Root cause: the `Microsoft.Compute` resource provider was **NotRegistered** in the subscription. After `az provider register --namespace Microsoft.Compute --wait`, the usage list returned 254 rows. Findings: Total Regional vCPUs limit 10; many families at 10, some at 0.
4. `Standard_DS1_v2` -> `SkuNotAvailable` again (capacity). Fix: list sizes with no restrictions (`az vm list-skus ... --query '[?length(restrictions)==`0`].name'`), match one to a family with quota (`Standard_D2s_v4` -> `standardDSv4Family`, limit 10), and create with that. It succeeded: Ubuntu 22.04, no public IP, no NSG rule.
Two CLI quirks: `az vm list-skus --size <exact name>` returned empty even for valid sizes (a prefix such as `Standard_D2` worked); table output often drops columns.

**Test results (signed in as the test user, private browser window)**
| # | Action | Prediction | Result | Why |
|---|---|---|---|---|
| 1 | Read VM overview and power state | Works | Works | `virtualMachines/read` + `instanceView/read` |
| 2 | Restart | Works | Worked | `restart/action` |
| 3 | Stop (deallocate) | Works | Worked | `deallocate/action` |
| 4 | Start | Works | Worked | `start/action` |
| 7 | Connect to / log in to the VM | Blocked | Blocked, but by a different denial | `AuthorizationFailed` on `Microsoft.Network/networkInterfaces/read`: the Connect and Network pages read the NIC, which is outside `Microsoft.Compute`. The VM also had no public IP and no NSG attached, so nothing could connect anyway. `DataActions` (login) is empty too. |
| 5 | Delete the VM | Blocked | Blocked | No `delete` action in the JSON; Azure denies whatever isn't granted |
| 6 | Create a storage account | Blocked | Blocked, but by registration | The error was "Microsoft.Storage not registered ... you don't have permissions to register a resource provider". Registration happens at subscription scope, so the RG-scoped user can't do it. A create would also fail on `storageAccounts/write` (not granted). |

**Evidence (screenshots, signed in as the test user; IDs, IP address and tenant details redacted)**

Test 1: the VM is visible and running, and carries the three tags the initiative inherited from the resource group.

![VM overview as the test user](evidence/evidence-test1-vm-overview.png)

Test 5: deleting the VM is denied. The error names the missing action, `Microsoft.Compute/virtualMachines/delete`.

![Delete VM denied](evidence/evidence-test5-delete-vm-denied.png)

Test 6: creating a storage account is blocked because `Microsoft.Storage` is not registered and the test user can't register providers (registration needs subscription scope).

![Storage account provider error](evidence/evidence-test6-storage-basics-provider-error.png)
![Storage account validation failed](evidence/evidence-test6-storage-validation-failed.png)

Test 7: the Connect page can't read the network interface, so the role needs `Microsoft.Network/networkInterfaces/read` for troubleshooting.

![Connect blade denied](evidence/evidence-test7-connect-blade-denied.png)

**Findings**
- Least privilege works both ways: the role grants exactly the VM power actions and also hides networking details (the user saw limited VM info).
- **Design decision:** the role *should* gain `Microsoft.Network/networkInterfaces/read` so Tier 3 staff can see a VM's network configuration while diagnosing. It is read-only, so it doesn't weaken the "can't create or delete" goal. The role JSON has **not been updated yet** (update with `az role definition update` as a follow-up; consider whether more network read actions are needed).
- A test user at the resource group scope sees no subscription on the Portal home page; reach the VM through search or the Resource groups blade.

**Cleanup (all verified)**
Deleted: the VM (by the Owner, after the tests), then the NIC, disk, NSG and VNet one at a time; the role assignment (first, so no orphan is left); the test user; the group. Kept: the custom role definition (free, and a Project 1 deliverable) and the resource group (Phase 5 needs it). Final checks: `az resource list -g rg-lab-nonprod-eastus` empty, no role assignments in the RG, one custom role listed.

**Lessons**
- Quota and capacity are different failures (`QuotaExceeded` vs `SkuNotAvailable`), and a VM must fit both the regional vCPU limit and its family limit.
- An unregistered resource provider can make the Portal and CLI look empty rather than showing an error.
- `NotActions` is not a deny, and control-plane and data-plane permissions are separate.
- Assign roles to groups; remove the assignment before deleting the group, or it is left orphaned.
- Test with a real second identity; the denial you get may not be the one you predicted, and the error text names the missing action.
- Anything pasted into chat stays in chat; use variables (`$sub`) and have the user type secrets only into the shell.

**Still to do for this topic:** re-test RBAC additivity (earlier quiz miss) and Azure RBAC roles vs Entra directory roles. ("What does RBAC control that Policy doesn't?" was answered in Phase 5.)

## Phase 5: Resource locks (DONE 2026-12-29)
**Goal:** protect `rg-lab-nonprod-eastus` from accidental deletion. A lock is a third guardrail next to RBAC (who may act) and Policy (what a resource may look like): it blocks certain actions for **everyone**, including Owners, until the lock is removed.

**Design**
- Two lock levels in the CLI: `CanNotDelete` (blocks deletes) and `ReadOnly` (blocks creates, edits and deletes; reads still work). The Portal labels them slightly differently ("Delete" and "Read-only"; confirm on Learn).
- Locks **inherit**: a lock on the resource group applies to every resource inside it, including ones created later.
- When locks stack, the **most restrictive** one applies.
- Names: `lock-lab-rg-cant-delete` and `lock-lab-rg-read-only` (pattern `lock-<org>-<scope>-<what it does>`).
- **Final state:** `CanNotDelete` stays on the group. `ReadOnly` was removed after testing because it would block every create and edit in the group (all new builds), and, per Learn's list of lock side effects (to verify), it can stop a VM from being started or restarted, which would defeat the Phase 4 help desk role.

**Predictions vs results**
| Action (lock on the RG) | CanNotDelete | ReadOnly |
|---|---|---|
| Delete the resource group | Blocked | Blocked |
| Create a VNet inside it | Works (verified) | Blocked (verified, `ScopeLocked ... write operation`) |
| Change a tag on the group | Works | Blocked (verified, `ScopeLocked ... write operation`) |
| Delete a VNet inside it | Blocked (verified, `ScopeLocked ... delete operation`) | Blocked |
| Owner removes the lock | Works | Works |

The first prediction on the VNet delete was wrong: it assumed an Owner could delete through the lock. A lock applies to everyone; an Owner can only *remove* the lock first.

**Findings**
- The error code is `ScopeLocked`. It names the locked **scope** (the resource group), not the lock itself, so find the lock with `az lock list -g <group>`. The wording says "delete operation" or "write operation", which tells you which lock level fired.
- The inherited lock blocks the delete one level down, at the VNet, proving inheritance.
- With both locks present, the VNet delete stayed blocked after `ReadOnly` was removed, because `CanNotDelete` also blocks deletes. Both locks had to go before the delete succeeded.
- **Who can remove a lock:** removing it needs `Microsoft.Authorization/locks/delete`. Owner and User Access Administrator have it; Contributor does not (verify on Learn). A Contributor trying to remove a lock is blocked by **RBAC**, not by the lock itself. A lock never guards itself.
- The VNet created while the lock existed automatically carried the group's three tags, so the policy initiative's Inherit rules still work under a `CanNotDelete` lock.

**Troubleshooting stories**
- `az lock update` run without `-n` and `-g` can't identify the lock; the lock name and resource group are always needed.
- A test command used `--set tags.Environment="Production"` to try a ReadOnly write. If the lock had failed it would have changed a real tag (and `--set` is the form that caused the Phase 2 bad-tag problem). Use a harmless throwaway tag for lock tests.
- A lock on the shared group means anything created there for a lab can't be deleted until the lock is removed. Plan to give each later project its own resource group so it can be deleted as a unit.

**Lessons**
- RBAC = who, Policy = what it looks like, Locks = whether it can be changed or deleted at all; RBAC also decides who may manage the locks.
- `CanNotDelete` blocks only deletes; `ReadOnly` blocks creates, edits and deletes; neither blocks reads.
- Locks apply to the management plane (verify on Learn), so they don't block data-plane operations in the same way.
- Test destructive guardrails with a disposable resource, never the thing you are protecting.

## Phase 6: Verify and publish (DONE)
**Verification sweep:** one command per deliverable, all passed on 2026-12-29: management group tree (`mg-lab` > `mg-lab-prod`, `mg-lab-nonprod` > subscription), budget ($25 monthly, five notifications), exactly three policy assignments at `mg-lab` (all enforcement `Default`) and none left at `mg-lab-nonprod`, the `init-lab-tagging` initiative with 6 policies, the custom role (6 actions, 0 NotActions, 0 DataActions), the `CanNotDelete` lock on the resource group, and an empty resource group with no leftover role assignments. The output of each is in `evidence/` (see the Evidence index above).

**Sanitizing before publishing:** subscription ID, tenant ID, email, tenant domain and object IDs were replaced with `<placeholders>` in the text evidence, and covered with solid black boxes in the screenshots (blur can sometimes be reversed). The staged files were searched for fragments of those values before the first commit. Git commits use a GitHub no-reply email address, because commit emails are public.

**Publishing:** one repository (`az104-labs`) with a folder per project, a root README that indexes them, and a root `.gitignore` for Terraform state, keys and `.env` files. The role definition is saved as `role-lab-helpdesk.json` in this folder (with a `<subscription-id>` placeholder).

**Git lessons from the first push:** the order is `init` (or `clone`) > `add` > `commit` > `push`; a remote can't be added before the repo exists; `README.MD` and `README.md` are different names to git, so the wrong case staged nothing and made an empty commit; run `git status` before every commit; `git grep --cached` searches exactly what is staged.

---

# Command reference

Commands used in this project, in the order they appeared. Run in Azure CLI (PowerShell). **Status key:** *used* = you ran it (exact flags may differ slightly from what is shown, since some are rebuilt from help text and outputs); *failed* = did not work, kept for the lesson. Replace anything in `<angle brackets>` including the brackets themselves.

## 1. Account and budget (Phase 0)
```powershell
# Which subscription and tenant am I in? (used)
az account show

# List budgets visible at the subscription scope (used; this is how the 25.0 / Monthly / 5 notifications were verified)
az consumption budget list

# Help for budget create (used; note it has no notification arguments)
az consumption budget create -h

# Show one budget (failed with 404 for the billing-account budget: the CLI only looks at subscription and resource group scopes)
az consumption budget show --budget-name <budget-name>

# Delete the wrong-scope budget (used; the billing-account budget was deleted in the Portal, flags here are the general form)
az consumption budget delete --budget-name <budget-name>
```
The final budget `budget-sub-25usd-monthly` (with its Actual 50/80/100 and Forecasted 100/105 alerts) was created in the **Portal**, because the CLI can't set notifications.

## 2. Management groups (Phase 1)
```powershell
# Create the three groups (used; with no --parent they all land under Tenant Root Group)
az account management-group create --name mg-lab
az account management-group create --name mg-lab-prod
az account management-group create --name mg-lab-nonprod

# Flat list: shows the groups but NOT who is whose parent (used; this hid the sibling problem)
az account management-group list

# Re-parent the children under mg-lab (used)
az account management-group update --name mg-lab-prod --parent mg-lab
az account management-group update --name mg-lab-nonprod --parent mg-lab

# Put the subscription in the nonprod group (used)
az account management-group subscription add --name mg-lab-nonprod --subscription "Azure subscription 1"

# Verify the tree: -e = expand children, -r = recurse (used; this is the check that shows real parentage)
az account management-group show --name mg-lab -e -r
az account management-group show --name mg-lab-nonprod -e -r
```
Exam note: `--parent` on create avoids the re-parent step. Verify with `show -e -r`, never `list`.

## 3. Resource groups and tags (Phase 2)
```powershell
# Find valid region names (use this when a region like "eastus1" is rejected)
az account list-locations -o table

# Create the resource group (used)
az group create -l eastus -n "rg-lab-nonprod-eastus"

# WRONG: this created ONE tag whose value was the whole JSON text. It produced no error. (failed)
az group update -n "rg-lab-nonprod-eastus" --set tags.Environment='{"Environment":"nonprod"}'

# Clear all tags, then set the three correctly (used; --tags '' clears, key=value pairs set)
az group update -n "rg-lab-nonprod-eastus" --tags ''
az group update -n "rg-lab-nonprod-eastus" --tags Environment=nonprod Owner=Tyler Purpose=lab

# Read it back: always verify (used)
az group show -n "rg-lab-nonprod-eastus"

# See all resource groups (used for cleanup checks; should show only rg-lab-nonprod-eastus)
az group list -o table

# az tag create rejected --resource-group; az tag works on resource IDs / subscription-level tag names (failed)
```

## 4. Policy tests: creating things the rules should block or allow (Phase 3)
```powershell
# Untagged group: should be BLOCKED by the three Require-tag rules (used; rg-test-notags)
az group create -n rg-test-notags -l eastus

# Missing one tag: should be blocked by that tag's rule (used; rg-test-tags without Purpose)
az group create -n rg-test-tags -l eastus --tags Environment=nonprod Owner=Tyler

# Typo'd tag name Puporse: BLOCKED, Purpose is still "missing" (used; rg-test-typo)
az group create -n rg-test-typo -l eastus --tags Environment=nonprod Owner=Tyler Puporse=lab

# All three tags: should SUCCEED, any value accepted (used)
az group create -n rg-test-tags -l eastus --tags Environment=nonprod Owner=Tyler Purpose=lab

# Clean up a test group; the CLI asks "y/n" (used). Replace <group-name> with the real name, no brackets.
az group delete -n <group-name>

# Inherit test: create a VNet with NO --tags and see if it picks up the group's tags (used; it did)
az network vnet create -g rg-lab-nonprod-eastus -n MyVnet

# Read the tags back instead of scrolling the long create output (used)
az network vnet show -g rg-lab-nonprod-eastus -n MyVnet --query tags -o json

# Read VNets back to confirm they exist or are gone (used; note: az network vnet, not "az vnet")
az network vnet list -g rg-lab-nonprod-eastus -o table

# Delete the test VNet (used; a typo in the group/vnet name silently does nothing, so list again afterwards)
az network vnet delete -g rg-lab-nonprod-eastus -n MyVnet

# Location tests at mg-lab (used)
az group create -n MyTestRG -l centralus --tags Environment=nonprod Owner=Tyler Purpose=test   # BLOCKED by Allowed locations for resource groups
az network vnet create -g rg-lab-nonprod-eastus -n MyVnet -l westus                            # BLOCKED by Allowed locations
az group create -n MyTestRG -l eastus --tags Environment=nonprod Owner=Tyler Purpose=test      # SUCCEEDS
az group delete -n MyTestRG
```

## 5. Policy assignments: inspecting them
```powershell
# List assignments at a scope with the properties that matter (used; this is what exposed enforcementMode "Enroll")
az policy assignment list --scope /providers/Microsoft.Management/managementGroups/mg-lab --query "[].{name:name, display:displayName, enforcement:enforcementMode, params:parameters}" -o json

# Same idea, adding the identity type; shows which assignment has a managed identity (used)
az policy assignment list --scope /providers/Microsoft.Management/managementGroups/mg-lab --query "[].{name:name, display:displayName, enforcement:enforcementMode, identity:identity.type}" -o table

# Same, for the nonprod group (used to list the six old assignments before retiring them, and again to confirm they were gone)
az policy assignment list --scope /providers/Microsoft.Management/managementGroups/mg-lab-nonprod --query "[].{name:name, display:displayName, params:parameters}" -o json
az policy assignment list --scope /providers/Microsoft.Management/managementGroups/mg-lab-nonprod --query "[].{name:name, display:displayName}" -o table
```
Look for `enforcement: Default`. `Enroll` and `DoNotEnforce` mean the rule does not block everything.

## 6. Policy assignment create (failed in CLI; done in the Portal)
```powershell
# Attempted for "Allowed locations" (failed with PolicyDefinitionNotFound plus a Python traceback, even though the GUID e56962a6-4747-49cd-b67b-bf8b01975c4c is correct)
az policy assignment create --name <assignment-name> --display-name "Allowed locations" --scope /providers/Microsoft.Management/managementGroups/mg-lab --policy "/providers/Microsoft.Authorization/policyDefinitions/e56962a6-4747-49cd-b67b-bf8b01975c4c" --params '{"listOfAllowedLocations":{"value":["eastus"]}}'
```
Lessons: the parameter is `listOfAllowedLocations` (not `allowedLocations`); PowerShell JSON quoting is fiddly; read the first error line, not the traceback. Both assignments were created in the Portal at `mg-lab`.

## 7. Quick patterns to remember
| Goal | Pattern |
|---|---|
| Scope string for a management group | `/providers/Microsoft.Management/managementGroups/<id>` |
| Scope string for a subscription | `/subscriptions/<subscription-id>` |
| Scope string for a resource group | `/subscriptions/<subscription-id>/resourceGroups/<name>` |
| Keep the subscription ID out of pasted text | `$sub = az account show --query id -o tsv`, then use `$sub` |
| Verify a change | `show` or `list` after every create, update, or delete |
| Tag a group | `--tags k1=v1 k2=v2` (space separated, no JSON) |
| Clear tags | `--tags ''` |
| Initiative in the CLI | called a "policy set definition": `az policy set-definition ...` |
| Delete a role assignment | `az role assignment delete --ids <full id>` (get the id from a list with `id` in `--query`) |
| VM size name -> quota family | `Standard_D2s_v4` -> `standardDSv4Family` (letters after the number plus the version; the number drops out) |
| Find what is locking a scope | `az lock list -g <resource-group> -o table` |

## 8. Initiative (policy set), its identity, and cleanup (Phase 3c)
The initiative itself and its assignment were created in the **Portal** (Policy > Authoring > Definitions > + Initiative definition, then Assignments > Assign initiative). The CLI was used to verify and to clean up.
```powershell
# List initiatives visible from mg-lab: mostly built-ins; the custom one is at the bottom (used)
az policy set-definition list --management-group mg-lab --query "[].{name:name, display:displayName, policies:length(policyDefinitions)}" -o table

# Show which tag each rule in the initiative uses (used; confirms the Reference ID -> tag mapping)
# --name takes the initiative's NAME (a hex string, shown in the Name column of the list above), NOT its display name "init-lab-tagging".
# Replace <initiative-name> with that hex string; pasting the placeholder literally gives a PowerShell ParserError, and the display name gives PolicySetDefinitionNotFound.
az policy set-definition show --management-group mg-lab --name <initiative-name> --query "policyDefinitions[].{ref:policyDefinitionReferenceId, tag:parameters.tagName.value}" -o table

# Did the initiative's managed identity get its role? Expect Contributor at mg-lab (used)
az role assignment list --scope /providers/Microsoft.Management/managementGroups/mg-lab --query "[?principalType=='ServicePrincipal'].{role:roleDefinitionName, scope:scope}" -o table

# Retire an old assignment (used for the six tag assignments at mg-lab-nonprod; silent on success, so list afterwards)
az policy assignment delete --name <assignment-name> --scope /providers/Microsoft.Management/managementGroups/mg-lab-nonprod

# Look for orphaned role assignments (used; shows who holds which role at a scope)
az role assignment list --scope /providers/Microsoft.Management/managementGroups/mg-lab-nonprod -o table

# Same, with the IDs and principal type needed to delete safely (used; orphans had type ServicePrincipal and an empty principal)
az role assignment list --scope /providers/Microsoft.Management/managementGroups/mg-lab-nonprod --query "[].{role:roleDefinitionName, type:principalType, principal:principalName, id:id}" -o json

# Delete one orphaned role assignment by its full ID (used 3 times; NEVER on the Owner row, and not on the live identity's Contributor at mg-lab)
az role assignment delete --ids <full-role-assignment-id>
```

## 9. Custom role: build and verify (Phase 4)
```powershell
# Put the subscription ID in a variable so it never has to be typed or pasted (used)
$sub = az account show --query id -o tsv

# Write the role JSON; the here-string (@" ... "@) expands $sub inside AssignableScopes (used; full JSON is in the Phase 4 section)
@"
{ ...role definition JSON, with "/subscriptions/$sub/resourceGroups/rg-lab-nonprod-eastus" in AssignableScopes... }
"@ | Set-Content ./role-lab-helpdesk.json

# Check the JSON parses and the actions look right BEFORE creating (used; a syntax error shows here)
Get-Content ./role-lab-helpdesk.json | ConvertFrom-Json | Select-Object Name, Actions

# See one action's line in the file (used as a check)
Get-Content ./role-lab-helpdesk.json | Select-String "restart"

# Create the custom role from the file (used; flags rebuilt from the general form)
az role definition create --role-definition ./role-lab-helpdesk.json

# Verify: expect 1 row, 6 actions, 0 NotActions, 0 DataActions (used)
az role definition list --custom-role-only true --query "[].{name:roleName, actions:length(permissions[0].actions), notActions:length(permissions[0].notActions), dataActions:length(permissions[0].dataActions)}" -o table
```

## 10. Group, test user, assignment (Phase 4)
```powershell
# Security group; mail nickname is required even for security groups, no spaces (used)
az ad group create --display-name grp-lab-helpdesk-t3 --mail-nickname grp-lab-helpdesk-t3

# Read it back: expect securityEnabled true, mailEnabled false (used)
az ad group show --group grp-lab-helpdesk-t3

# Find the tenant's verified domain: the UPN domain must be one of these (used; contoso.com and a bare onmicrosoft.com both FAILED with "domain portion invalid")
az rest --method get --url "https://graph.microsoft.com/v1.0/domains" --query "value[].id" -o tsv

# Create the throwaway test user (used; type the password only into the shell, never into chat)
az ad user create --display-name "Test Helpdesk T3" --user-principal-name "testhelpdeskt3@<tenant-domain>" --password "<password>"

# Read the user back by object ID (used; avoids typing the UPN; accountEnabled isn't returned by default, so blank does NOT mean disabled)
az ad user show --id <user-object-id>

# Add the user to the group, then list members to verify (used)
az ad group member add --group grp-lab-helpdesk-t3 --member-id <user-object-id>
az ad group member list --group grp-lab-helpdesk-t3 --query "[].displayName" -o tsv

# Assign the custom role to the GROUP at the resource group (used; failed first with "usage error: --assignee STRING | --assignee-object-id GUID", then with a typo --assigne-object-id)
az role assignment create --role "role-lab-helpdesk-vm-restart-start-stop" --assignee-object-id <group-object-id> --assignee-principal-type Group --resource-group rg-lab-nonprod-eastus

# Verify: expect ONE row, the custom role, type Group (used)
az role assignment list --assignee <group-object-id> --resource-group rg-lab-nonprod-eastus --query "[].{role:roleDefinitionName, type:principalType}" -o table

# Reset the test user's password (used; no command can SHOW a password, only reset it)
az ad user update --id <user-object-id> --password "<new-password>" --force-change-password-next-sign-in false
```
Placeholder trap hit again: `<your-upn>` pasted literally gave a PowerShell ParserError. Replace the whole thing, brackets included, or use the object ID.

## 11. Test VM, quota, providers, and cleanup (Phase 4)
```powershell
# First attempts that FAILED (kept for the lesson)
az vm create -n vm-lab-test -g rg-lab-nonprod-eastus --image Ubuntu2204 --size Standard_B1s --admin-username azureuser --generate-ssh-keys --public-ip-address "" --nsg-rule NONE        # SkuNotAvailable (capacity)
az vm create -n vm-lab-test -g rg-lab-nonprod-eastus --image Ubuntu2204 --size Standard_B2ats_v2 --admin-username azureuser --generate-ssh-keys --public-ip-address "" --nsg-rule NONE  # QuotaExceeded (family limit 0)
az vm create -n vm-lab-test -g rg-lab-nonprod-eastus --image Ubuntu2204 --size Standard_DS1_v2 --admin-username azureuser --generate-ssh-keys --public-ip-address "" --nsg-rule NONE    # SkuNotAvailable (capacity)

# Quota report was EMPTY until the provider was registered (used)
az vm list-usage -l eastus -o table
az provider show -n Microsoft.Compute --query registrationState -o tsv     # NotRegistered
az provider register --namespace Microsoft.Compute --wait                   # fixes it; list-usage then returned 254 rows
az vm list-usage -l eastus --query "[?contains(name.value, 'DSv4')]" -o table   # read rows by name: contains() also matched other families

# Which sizes are open to this subscription? (used; --size works as a prefix, exact names returned empty)
az vm list-skus -l eastus --resource-type virtualMachines --size Standard_D2 --query '[?length(restrictions)==`0`].name' -o tsv

# The create that worked: the size is both unrestricted and in a family with quota (used)
az vm create -n vm-lab-test -g rg-lab-nonprod-eastus --image Ubuntu2204 --size Standard_D2s_v4 --admin-username azureuser --generate-ssh-keys --public-ip-address "" --nsg-rule NONE

# Cleanup list: everything the create built (used)
az resource list -g rg-lab-nonprod-eastus -o table

# Who deleted the VM? (used; the caller column shows an email, so check it locally and don't paste it)
az monitor activity-log list -g rg-lab-nonprod-eastus --offset 3h --query "[?contains(operationName.value,'virtualMachines/delete')].{who:caller, status:status.value, time:eventTimestamp}" -o table

# Delete in order, one at a time, listing after each (used). VM first (done by the Owner), then:
az vm delete -n vm-lab-test -g rg-lab-nonprod-eastus                      # asks to confirm; leave --yes off
az network nic delete -n vm-lab-testVMNic -g rg-lab-nonprod-eastus        # NIC before NSG/VNet
az disk delete -n <disk-name-from-the-list> -g rg-lab-nonprod-eastus      # disks keep billing if left behind
az network nsg delete -n vm-lab-testNSG -g rg-lab-nonprod-eastus
az network vnet delete -n vm-lab-testVNET -g rg-lab-nonprod-eastus

# Identity cleanup: ASSIGNMENT FIRST so no orphan is left (used)
az role assignment delete --assignee <group-object-id> --role "role-lab-helpdesk-vm-restart-start-stop" --resource-group rg-lab-nonprod-eastus
az ad user delete --id <user-object-id>
az ad group delete --group <group-object-id>

# Final verification (used): RG empty, no role assignments, custom role definition still there
az resource list -g rg-lab-nonprod-eastus -o table
az role assignment list --resource-group rg-lab-nonprod-eastus --query "[].{role:roleDefinitionName, type:principalType}" -o table
az role definition list --custom-role-only true --query "[].roleName" -o tsv
```
The VM create printed `AttributeError` / `RuntimeError` traceback lines after the real error; ignore them and read the `Code:` and `Message:` lines.

## 12. Resource locks (Phase 5)
```powershell
# Create the CanNotDelete lock on the resource group (used; -n name, -g group, -t type)
az lock create -n "lock-lab-rg-cant-delete" -g "rg-lab-nonprod-eastus" -t CanNotDelete

# Add the note afterwards (used). FAILED first when -n and -g were left out: update needs to know WHICH lock.
az lock update -n "lock-lab-rg-cant-delete" -g "rg-lab-nonprod-eastus" --notes "<why this lock exists>" -t CanNotDelete

# List locks on a group: the first thing to run when an operation fails with ScopeLocked (used)
az lock list -g "rg-lab-nonprod-eastus" -o table

# Test resource for the lock tests: created fine with the lock in place (used)
az network vnet create -g "rg-lab-nonprod-eastus" -n "vnet-lab-rg-nonprod-eastus" --address-prefix 10.0.0.0/16 --subnet-name "snet-lab-rg-nonprod-eastus" --subnet-prefixes 10.0.0.0/24

# Delete the VNet while CanNotDelete is in place: BLOCKED with ScopeLocked "delete operation" (used)
az network vnet delete -g "rg-lab-nonprod-eastus" -n "vnet-lab-rg-nonprod-eastus"

# Second lock at ReadOnly (used; same create command as above with -t ReadOnly and its own name)
az lock create -n "lock-lab-rg-read-only" -g "rg-lab-nonprod-eastus" -t ReadOnly --notes "<why this lock exists>"

# With ReadOnly in place, both writes are BLOCKED with ScopeLocked "write operation" (used)
az network vnet create -g "rg-lab-nonprod-eastus" -n "vnet-lab-nonprod-eastus" --address-prefix 10.0.0.0/16 --subnet-name "snet-lab-nonprod-eastus" --subnet-prefixes 10.0.0.0/24
az group update -n "rg-lab-nonprod-eastus" --set tags.<tag-name>="<value>"      # use a throwaway tag for this test, never a real one

# Remove a lock (used). Run once per lock and list after each. The VNet delete still failed after ReadOnly was removed, because CanNotDelete was still there.
az lock delete -n "lock-lab-rg-read-only" -g "rg-lab-nonprod-eastus"
az lock delete -n "lock-lab-rg-cant-delete" -g "rg-lab-nonprod-eastus"

# With both locks gone the delete succeeds; confirm with a list (used)
az network vnet delete -g "rg-lab-nonprod-eastus" -n "vnet-lab-rg-nonprod-eastus"
az network vnet list -g "rg-lab-nonprod-eastus" -o table

# Re-create the lock that stays, then add its note (used; final state is CanNotDelete only)
az lock create -n "lock-lab-rg-cant-delete" -g "rg-lab-nonprod-eastus" -t CanNotDelete
az lock update -n "lock-lab-rg-cant-delete" -g "rg-lab-nonprod-eastus" --notes "<why this lock exists>" -t CanNotDelete
```

---

# Lessons learned (Project 1 so far)

## Azure concepts
- **Scope is identity, and hierarchy decides everything.** Budgets can't be moved between scopes; management groups default under the Tenant Root unless `--parent` is given; a policy at a scope applies to everything below it.
- **Policy vs RBAC vs locks.** RBAC limits who may act; Policy limits what may exist and how it is configured; locks limit whether something can be changed or deleted at all, for everyone. Policy assignments are cumulative, so a Deny at any level blocks.
- **Definition vs initiative vs assignment.** The rule, the bundle, and the rule applied at a scope. An initiative's location (where it is stored) limits where it can be assigned (at that scope or below).
- **Enforcement mode matters.** `Default` enforces; `Enroll` and `DoNotEnforce` can make a correct-looking assignment do nothing.
- **Modify needs an identity and a role.** Inherit-a-tag (Modify) needs a managed identity with a role (Contributor) to write tags; Deny rules need neither. Deleting a policy assignment deletes its identity but may leave role assignments behind.
- **Resource group location is metadata.** Resources can be elsewhere, so you need both Allowed-locations rules, and the resource-group one has to be assigned at subscription scope or higher.
- **Tags** don't inherit by default; names are case-insensitive but must be spelled right, values are case-sensitive; the Require rule checks only that a tag exists.
- **Custom roles:** `Actions` grant, `NotActions` carve out of wildcards (it is NOT a deny), `DataActions` are the data plane (for example VM login), `AssignableScopes` limit where the role can be assigned. Operation names are `Provider/resourceType/action`. Power state needs `instanceView/read`; seeing a resource group needs `Microsoft.Resources/subscriptions/resourceGroups/read`.
- **VM power:** `deallocate` stops compute billing; `powerOff` does not. The Portal Stop button deallocates.
- **One role can't give different people different permissions.** Use separate roles per tier, assigned to groups. Use a built-in role (Reader) when it fits.
- **Quota vs capacity:** `QuotaExceeded` is your subscription's limit (regional total and per-VM-family); `SkuNotAvailable` is Azure withholding that size in that region. A VM must fit both limits.
- **Resource provider registration** is per subscription and happens at subscription scope. An unregistered provider can make quota pages look empty (`Microsoft.Compute`) or block creation for a limited user (`Microsoft.Storage`).
- **Locks:** `CanNotDelete` blocks deletes; `ReadOnly` blocks creates, edits and deletes (reads still work). They inherit downward, apply to everyone including Owners, and the most restrictive one wins. The `ScopeLocked` error names the locked scope, not the lock. Removing a lock is itself an RBAC action (`Microsoft.Authorization/locks/delete`: Owner and User Access Administrator yes, Contributor no; verify on Learn).
- **Passwords are never retrievable:** Entra stores only a hash. You can reset a password, never read one.
- **Entra UPN domain** must be a verified domain of the tenant; `contoso.com` in examples is only a placeholder.

## Working method
- **Read it back.** Silent success isn't proof: a bad tag created with no error, a delete with a typo did nothing, assignment delete prints nothing. Always `show` or `list` afterwards.
- **Compare look-alikes property by property.** The `Enroll` bug hid among six near-identical assignments.
- **Isolate one change at a time.** Delete old Inherit rules first, test, then Require rules, so each test proves one thing. In the lock test, removing one of two locks and re-running the delete showed that each lock blocks on its own.
- **List, then delete.** For anything destructive, list exactly what will go, delete one at a time, verify, then re-test. Delete role assignments before the identities they point at.
- **Read the first error line, not the traceback.** Timebox CLI fights; the Portal is fine when the CLI fights back.
- **Use your own earlier commands as templates,** and never paste `<placeholders>` literally.
- **Keep secrets and IDs out of chat:** use `$sub`; type passwords only into the shell; redact subscription ID, tenant ID, email, tenant domain, and object IDs in anything published.
- **Predict before testing,** write down which rule decides each result, then compare. The mismatches (Phase 4 tests 6 and 7, and the first lock prediction) are where the learning is.
- **Test guardrails on a disposable resource,** with a harmless change, never on the thing you are protecting.
- **Clean up test resources** and confirm with `az group list` / `az resource list`; a running VM and an orphaned disk both bill.