---
name: sam-playbook
description: >-
  Build a free Software Asset Management (SAM) module on Semantius. Use for
  requests to build a SAM, software license, software contract or installed
  software system, in any wording. Typical entities: Software Products,
  Vendors, Licenses, License Assignments, Employees, Contracts, Renewals,
  Software Installations, Devices, Software Requests, Purchases, License
  Reconciliations, Usage Records. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
---

# SAM Playbook

Build a Software Asset Management (SAM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Software catalog. Entities: Software Products, Vendors. Enums: Software
  Category, Software Type.
- License tracking. Entities: Licenses. Enums: License Metric, License Type.
- License assignments. Entities: License Assignments, Employees, Licenses.
- Contract tracking. Entities: Contracts, Vendors. Enums: Contract Type.

**Common:**

- Renewals. Entities: Renewals, Contracts, Employees, Vendors.
- Software installations. Entities: Software Installations, Devices.
- Software requests. Entities: Software Requests, Employees.
- Purchases. Entities: Purchases, Licenses, Vendors.
- License reconciliation. Entities: License Reconciliations, Devices,
  License Assignments, Licenses, Software Installations. Enums: License
  Metric.
- Usage tracking. Entities: Usage Records, Employees.

**Also available:**

- Software expenses. Entities: Expenses, Vendors.
- License reclamation. Entities: License Reclamations, Employees, License
  Assignments, Licenses, Usage Records. Enums: Reclamation Reason.
- Software owners. Entities: Software Owners, Employees. Enums: Owner Role.
- Licenses assigned to devices. Entities: Devices, License Assignments,
  Licenses.
- Security reviews. Entities: Security Reviews, Software Products, Vendors.
  Enums: Data Classification, Review Type.
- Discovered software. Entities: Discovered Software, Software Products.
- License keys. Entities: License Keys, Devices, Licenses.
- Contract line items. Entities: Contract Line Items, Contracts.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Vendor contacts. Entities: Vendor Contacts, Vendors.
- Software budgets. Entities: Departments, Expenses, Software Budgets.
- Software versions. Entities: Software Versions.
- Multi-step request approval. Entities: Employees, Request Approvals,
  Software Requests.
- Standard software by role. Entities: Software Profile Items, Software
  Profiles.
- Cost allocation. Entities: Contracts, Cost Allocations, Departments.
- Software suites. Entities: Software Products, Suite Components.
- Vendor audits. Entities: Audit Findings, License Audits, Licenses,
  Vendors.
- Contract amendments. Entities: Contract Amendments, Contracts.
- Rationalization reviews. Entities: Rationalization Reviews.
- License allocations to departments. Entities: Departments, License
  Allocations, Licenses.
- Request approval rules. Entities: Employees, Request Approval Rules,
  Request Approvals, Software Requests.
- Savings opportunities. Entities: Savings Opportunities.
- Consumption tracking. Entities: Consumption Records, Contracts.
- Purchase line items. Entities: Purchase Line Items, Purchases.
- Compliance certificates. Entities: Compliance Certificates.
- Software exceptions. Entities: Departments, Employees, Software
  Exceptions.
- Software functions. Entities: Software Functions.
- Product use rights. Entities: Licenses, Product Use Rights.
- Software surveys. Entities: Employees, Software Surveys, Survey
  Responses.
- Cost allocation to cost centers. Entities: Contracts, Cost Allocations,
  Cost Centers.
- License positions. Entities: Devices, License Assignments, License
  Positions, License Reconciliations, Licenses, Software Installations.
- Multi-step approval rules. Entities: Approval Steps, Employees, Request
  Approval Rules, Request Approvals, Software Requests.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Hardware Asset Management (Departments, Devices, Employees, Vendors)
- Identity and access management (Employees)
- Procurement (Cost Centers, Departments, Vendors)
- Accounting (Cost Centers, Departments, Employees, Vendors)
- IT Service Management (Departments, Devices, Employees)
- Vendor risk management (Vendors)
- Human resources (Cost Centers, Departments, Employees)
- Endpoint Management (Devices)

Similar products: ManageEngine AssetExplorer, Torii, Zluri, EZO AssetSonar,
Freshservice, Snipe-IT, Zylo, Flexera One.

**Notes (modeling facts the build applies):**

- Software Product records whether it holds protected health or personal
  information, and Contract records whether it has the privacy terms this
  requires (HIPAA, CCPA).
- Software Product records its location, classification, end of support date
  and recovery time objective (New York financial cybersecurity rule).
- Contract records the capitalized and the expensed part of its cost (US
  GAAP).
- Contract records its renewal options and payment terms (GASB 96).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Employee directory sync (Departments, Employees): Bring employees and
  departments in from the HR system or company directory and keep them
  current.
- Device software scan (Devices, Software Installations): Read the
  software installed on each device, by an own agent or from the device
  management tool.
- Sign-in and usage sync (Usage Records): Read last use from the single
  sign-on system or the app itself.
- License and user import from apps (License Assignments, Licenses): Read
  purchased licenses and their holders from an app such as Microsoft 365.
- Software recognition from a catalog (Discovered Software, Software
  Products): Match raw names of found software to products with a maintained
  library from outside.
- Expense import from accounting (Expenses): Bring in software payments
  from the accounting, card or expense system.
- Application discovery from sign-ins (Discovered Software): Find
  applications in use from the single sign-on system and add those not yet
  on the list.
- Automatic license removal (License Assignments, License Reclamations):
  Remove a person's license in the subscription product when it is unused or
  the person leaves.
- End-of-support dates from a product library (Software Versions): Fill in
  release and end-of-support dates of versions from a maintained library.
- Automatic access after approval (License Assignments, Software
  Requests): Create the account or license in the vendor's system once a
  software request is approved.
- Contract data extraction from documents (Contracts): Read dates, prices
  and terms from an uploaded contract file.
- Software request exchange with the help desk (Software Requests): Take
  software requests from the help desk system and return their result.
- Price benchmarks (Contracts, Licenses): Compare the price paid with what
  other customers of the product pay.
- Remote software removal (Software Installations): Uninstall software
  that is not allowed from a computer through an agent.
- Renewal calendar feed (Contracts, Licenses): Publish renewal dates to an
  outside calendar that people subscribe to.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `sam` ("Software Asset Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Vendor contacts, Software budgets, Software versions, Multi-step request
   approval, Standard software by role and 18 more. Just ask if you want to
   see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Renewals, Software installations,
   Software requests, Purchases, License reconciliation, Usage tracking),
   and apply any feature choices already named in the request. Also
   available features (Software expenses, License reclamation, Software
   owners, Licenses assigned to devices, Security reviews, Discovered
   software, License keys, Contract line items) are included only when the
   request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Software Asset Management" with slug `sam`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write `sam-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
