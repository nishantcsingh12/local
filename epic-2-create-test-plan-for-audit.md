# Test Plan: QMS Audit Features (All Roles, Including UI)

**Document ID:** EPIC-2-QMS-AUDIT-TP  
**Version:** 1.0  
**Audience:** QA, Product, Engineering, Compliance, Business users  
**Scope:** Functional, UI/UX, accessibility, authorization, data integrity, integrations, and non-functional checks for Quality Management System (QMS) **audit lifecycle** capabilities.

---

## 1. Purpose and Objectives

### 1.1 Purpose

Validate that audit-related workflows behave correctly for every supported **user role**, that the **user interface** is understandable and robust, and that outcomes meet **quality and compliance expectations** (traceability, controlled records, least-privilege access).

### 1.2 Test Objectives

| Objective | Measurable outcome |
|-----------|-------------------|
| Role correctness | Users see only permitted actions and data; forbidden actions return consistent denial (UI + API). |
| Lifecycle integrity | Audit records move through defined states without orphan data or silent data loss. |
| Evidence and traceability | Findings, evidence, and reports link to auditable entities with immutable or versioned history where required. |
| UI reliability | Critical paths completable on desktop and mobile breakpoints without blocking defects. |
| Compliance readiness | Critical defects (P1) = 0 at exit; audit trail and export behaviors verified against agreed rules. |

---

## 2. In-Scope Features (Assumed Product Surface)

> **Grey area resolution:** If the product differs, treat this section as a **checklist to map** to actual modules. Anything not built is marked **N/A** with rationale in the traceability matrix (Section 13).

| Area | Typical capabilities |
|------|---------------------|
| **Audit program & planning** | Annual plan, audit types (internal, supplier, regulatory, process), scope, criteria, schedule. |
| **Audit execution** | Opening meeting notes, checklist execution, sampling, observations, evidence attachments. |
| **Findings** | Classification (observation, minor/major NC, OFI), linkage to clauses/requirements, owner assignment. |
| **Corrective action** | CAPA or action item creation from findings, due dates, effectiveness checks (if applicable). |
| **Reporting** | Draft vs approved report, PDF/export, signatures/approvals, controlled distribution. |
| **Master data** | Sites, processes, products, suppliers, standard libraries (e.g., ISO 9001 clauses). |
| **Workflow & tasks** | Notifications, assignments, escalations, reminders. |
| **Administration** | Roles, permissions, templates, numbering schemes, retention settings. |

---

## 3. Roles and Personas (All User Roles)

> **Grey area resolution:** Define **canonical role names** in the test data pack (Section 5). Use a **role × permission matrix** signed off by Product/Compliance before execution.

| Persona | Primary goals | Typical permissions |
|---------|----------------|---------------------|
| **System administrator** | Configure org, roles, integrations | Full admin (non-production); limited in prod per policy |
| **Quality manager / QA lead** | Plan audits, approve reports, oversee CAPA | Create/approve audits and reports; manage templates |
| **Lead auditor** | Run audit, record findings, submit report | Full edit on assigned audits; no admin config |
| **Auditor (participant)** | Complete assigned checklist sections | Edit assigned sections only |
| **Auditee / process owner** | Respond to findings, provide evidence | Read audit + contribute responses; no approval of own audit |
| **Supplier contact** (if external portal) | Limited upload/response | Strict object-level scope (supplier A ≠ supplier B) |
| **Read-only / viewer** | Consume status and reports | No create/edit |
| **Regulatory / external reviewer** (if supported) | Time-boxed read access | Expiring links or explicit grant |

**Cross-cutting rule:** Every test that mutates data must state **which persona** performs the action and **which persona** must **not** be able to do the same (negative authorization).

---

## 4. Test Types

| Type | Focus |
|------|--------|
| **Functional** | States, validations, business rules, calculations, integrations. |
| **UI / UX** | Layout, labels, empty states, errors, loading, confirmations, navigation, keyboard flow. |
| **Accessibility (WCAG 2.2 AA target)** | Keyboard, focus order, contrast, semantics, forms, notifications to assistive tech. |
| **Authorization & security** | Role gates, IDOR attempts, session expiry, export restrictions, attachment handling. |
| **Data integrity** | Concurrent edit behavior, required fields, versioning, audit log entries. |
| **Non-functional** | Performance of list/report views, file upload limits, localization (if applicable). |
| **Exploratory** | Time-boxed sessions for ambiguous or novel UI (Section 12). |

---

## 5. Test Environments and Data Strategy

> **Grey area resolution:** Never assume “staging equals prod.” Use an **environment checklist** (config, auth, storage, email sink, feature flags) and **synthetic** audit data by default.

| Item | Best practice |
|------|----------------|
| **Environments** | Minimum: QA/staging + pre-prod if available. Production testing only with written approval and read-only bias. |
| **Data** | Curated **synthetic** orgs, sites, suppliers, audits in each state (draft → closed). Avoid real PII/PHI. |
| **Integrations** | Mock or sandbox endpoints; record which stubs are active in the run log. |
| **Time** | Fixed “today” seed or controlled clock for due dates, reminders, and overdue logic. |
| **Files** | Corpus of allowed types (PDF, PNG, DOCX) and disallowed types for negative tests; size at and above limit. |
| **Localization** | If multi-language: at least one locale with long strings and RTL if supported. |

---

## 6. Entry Criteria

- Requirements or user stories for audit features are **baselined** (versioned) for the release.  
- Build deployed to target environment with **known commit hash** recorded.  
- Role × permission matrix **available and approved**.  
- Test data pack **loaded** and **smoke test** passed (login, landing page, create draft audit).  
- Third-party sandboxes **available** or mocks **enabled** (documented).

---

## 7. Exit Criteria

- All **P1** cases executed and passed; **P2** passed or explicitly waived with owner sign-off.  
- No open **security** or **data-loss** defects for in-scope workflows.  
- **Regression** smoke suite green on final candidate build.  
- Evidence package assembled: run logs, defects, traceability matrix updates (Section 13).

**Defect priority (recommended):**

| Priority | Definition |
|----------|------------|
| **P1** | Blocker: cannot complete regulated/critical workflow; security flaw; widespread failure. |
| **P2** | Major: workaround exists but high user impact or compliance ambiguity. |
| **P3** | Minor: cosmetic, edge case, nice-to-have. |

---

## 8. Detailed Test Scenarios

> **Grey area resolution:** Each scenario uses **Given / When / Then** and names the **role**. Where backend APIs exist, mirror the same cases via API tests to catch UI-only false positives.

### 8.1 Audit program and scheduling (UI + rules)

| ID | Scenario | Role(s) | Given / When / Then (summary) |
|----|----------|---------|-------------------------------|
| AP-01 | Create audit from plan | QA lead | **Given** annual plan exists, **when** user creates audit with scope/criteria, **then** record is draft, number assigned per scheme, user sees confirmation. |
| AP-02 | Mandatory fields | QA lead | **When** required fields omitted, **then** inline errors, focus moves to first error, no partial save unless explicitly autosaved as draft with clear indicator. |
| AP-03 | Schedule conflict warning | QA lead | **When** auditor double-booked (if rule exists), **then** non-blocking or blocking warning per spec; message is plain language. |
| AP-04 | Audit types | QA lead | **When** type = supplier vs internal, **then** UI shows correct fields (e.g., supplier picker) and hides irrelevant fields. |

**UI specifics:** Validate breadcrumbs, page title, primary CTA visibility, cancel vs save behavior, unsaved-change warning if required.

### 8.2 Audit lifecycle and state machine

| ID | Scenario | Role(s) | Expected |
|----|----------|---------|----------|
| LC-01 | Allowed transitions | Lead auditor | Only valid transitions shown (e.g., Draft → In progress → Report draft → Under review → Approved → Closed). |
| LC-02 | Forbidden transition | Auditee | Actions not in role matrix hidden or disabled with tooltip/help text. |
| LC-03 | Reopen / cancel | Quality manager | If supported, **then** reason captured, history entry created, notifications sent per rules. |
| LC-04 | Concurrent editing | Two auditors | **Then** optimistic locking or merge strategy per spec; user sees clear conflict message, no silent overwrite. |

### 8.3 Checklist execution and evidence

| ID | Scenario | Role(s) | Expected |
|----|----------|---------|----------|
| CH-01 | Section assignment | Lead auditor | Assign section to auditor B; B sees only assigned part. |
| CH-02 | Scoring / NA | Auditor | NA requires reason if required by template; completion % updates correctly. |
| CH-03 | Attachment upload | Auditor | Valid files attach with virus-scan or policy message if blocked; preview or download works within permission. |
| CH-04 | Large file / many files | Auditor | Graceful failure within limit; progress indicator; cancel upload. |
| CH-05 | Offline / network loss | Auditor | If offline unsupported, clear error; if supported, queue behavior per spec. |

**Accessibility:** File input has visible label; upload errors exposed to screen readers; focus after modal close.

### 8.4 Findings, nonconformities, and linkage

| ID | Scenario | Role(s) | Expected |
|----|----------|---------|----------|
| FN-01 | Create finding | Lead auditor | Classification drives required fields (e.g., root cause only for NC). |
| FN-02 | Clause linkage | Lead auditor | Multi-select clauses; search; no duplicate orphan links on save. |
| FN-03 | Convert to CAPA | Quality manager | Traceability: finding ID preserved in CAPA; deep link both ways. |
| FN-04 | Auditee response | Auditee | Can add planned actions; cannot change auditor-only fields. |

### 8.5 Reporting, approval, and controlled documents

| ID | Scenario | Role(s) | Expected |
|----|----------|---------|----------|
| RP-01 | Generate draft report | Lead auditor | Includes scope, methodology, summary, findings table, attachments index. |
| RP-02 | Approval workflow | Quality manager | Electronic signature or approval action per policy; timestamp and user stamped. |
| RP-03 | Export PDF | Viewer | Watermark or “controlled copy” if required; metadata correct. |
| RP-04 | Supersede version | Quality manager | Old version remains accessible per retention rules; “current version” badge in UI. |

### 8.6 Notifications and tasks

| ID | Scenario | Expected |
|----|----------|----------|
| NT-01 | Assignment notification | Recipient receives in-app + email (if enabled); deep link lands on correct audit. |
| NT-02 | Due date reminders | Sent per schedule; respects user timezone if specified. |
| NT-03 | Unsubscribe / mute | User preferences honored where applicable; audit-critical notices still delivered if policy requires. |

### 8.7 Search, list views, and filters

| ID | Scenario | Expected |
|----|----------|----------|
| LV-01 | Pagination / sort | Stable sort; no duplicate rows across pages. |
| LV-02 | Saved views | If supported, persist per user; reset clears filters. |
| LV-03 | Export list | Respects current filter and role scope; no hidden columns leak restricted data. |

### 8.8 Administration and templates

| ID | Scenario | Role(s) | Expected |
|----|----------|---------|----------|
| AD-01 | Template version bump | Admin | Active audits pin template version or migrate per rules—**must be explicit in spec**; test the implemented rule. |
| AD-02 | Retention | Admin | Archived audits read-only; restore if supported with audit log. |

### 8.9 Security and compliance (must-have)

| ID | Scenario | Expected |
|----|----------|----------|
| SEC-01 | IDOR | User from Org A cannot open Org B audit URL (UI + direct API). |
| SEC-02 | Session expiry | Mid-audit session expiry shows re-auth flow; unsaved work handled per spec. |
| SEC-03 | Export / print | Viewer role cannot export if forbidden; print dialog still respects redaction rules if any. |
| SEC-04 | Attachment download | Signed URLs expire; no directory traversal in filenames. |

### 8.10 Audit trail (system of record)

| ID | Scenario | Expected |
|----|----------|----------|
| AT-01 | Field-level history | Who/when/what for critical fields (owner, dates, classification, approval). |
| AT-02 | Tamper evidence | If immutability promised, edits create new revision rather than silent overwrite. |

---

## 9. UI / UX Test Checklist (Applies to All Screens in Scope)

| # | Check |
|---|--------|
| U1 | **First-time use:** Empty states explain what to do next with primary CTA. |
| U2 | **Language:** Role-appropriate wording (auditor vs auditee); avoid internal codes without glossary. |
| U3 | **Errors:** One primary message; actionable next step; no raw stack traces. |
| U4 | **Loading:** Skeletons or spinners; buttons disabled during submit; double-submit prevented. |
| U5 | **Confirmation:** Destructive actions require confirmation; focus trapped in modal then restored. |
| U6 | **Navigation:** Back button predictable; deep links from notifications land correctly. |
| U7 | **Responsive:** 320px, 768px, 1280px—no horizontal scroll for primary forms unless intentional table with scroll region. |
| U8 | **Keyboard:** All interactive elements reachable; visible focus; logical tab order. |
| U9 | **Forms:** Labels associated; required fields marked; error summary at top for long forms. |
| U10 | **Tables:** Sticky header optional; column resize does not break contrast. |

---

## 10. Accessibility Test Plan (WCAG 2.2 AA)

Sample checks (expand with full checklist in execution):

- **Perceivable:** Text resize 200%; non-text contrast for controls and focus indicators.  
- **Operable:** No keyboard traps; skip link on main layouts; touch targets ≥ 24×24 CSS px (mobile).  
- **Understandable:** Consistent navigation; error prevention for irreversible approvals.  
- **Robust:** Valid semantics; ARIA only where native HTML insufficient; live regions for toasts if dynamic.

**Tools:** Automated scanner (axe or equivalent) + manual keyboard + screen reader spot checks (NVDA/JAWS/VoiceOver per platform support).

---

## 11. Non-Functional Tests

| Area | Approach |
|------|----------|
| **Performance** | List of 10k audits: filter < agreed threshold (define SLO, e.g., p95 < 3s on reference hardware); PDF generation timeout handling. |
| **Reliability** | Retry on failed attachment upload; idempotent submit where applicable. |
| **Localization** | No truncation in headers; date/time formats respect locale. |
| **Backup / DR** | Out of scope for UI tests unless RTO/RPO validation is a release goal—if in scope, run separate infra test plan. |

---

## 12. Exploratory Test Charters (Resolve Ambiguous Requirements)

> **Grey area resolution:** When requirements are vague, **do not block**—run time-boxed (e.g., 60–90 min) charters and log findings as defects or backlog items.

| Charter | Mission | Time |
|---------|---------|------|
| E1 | “Break” the audit state machine from UI using unusual order of saves, back button, multi-tab | 90 min |
| E2 | Discover confusing auditor vs auditee labels and permission leaks | 60 min |
| E3 | Stress attachments: unicode filenames, duplicate names, re-upload after delete | 60 min |
| E4 | Mobile-only pass on execution screens used on shop floor | 90 min |

---

## 13. Requirements Traceability and Coverage Matrix

> **Grey area resolution:** Maintain a **single matrix** (spreadsheet or test tool) mapping: **Requirement ID → Test case ID → Status → Build → Notes**. Unmapped requirements = planning gap.

| Requirement area | Test sections |
|------------------|---------------|
| Planning & scheduling | AP-*, LV-* |
| Lifecycle | LC-* |
| Checklist & evidence | CH-* |
| Findings & CAPA | FN-* |
| Reporting | RP-* |
| Notifications | NT-* |
| Admin | AD-* |
| Security | SEC-* |
| Audit trail | AT-* |
| UI/UX | U1–U10, Section 9 |
| A11y | Section 10 |

---

## 14. Risks, Dependencies, and Mitigations

| Risk | Mitigation |
|------|------------|
| Ambiguous approval rules | Workshop with Compliance; document interim rule; test “as implemented” and flag gaps. |
| Unstable integration | Contract tests + sandbox; fall back to mocked responses for UI suite. |
| Role drift between envs | Automated role smoke on deploy; config-as-code review. |
| Regulatory interpretation differs by site | Site-specific toggles tested in matrix rows. |

---

## 15. Deliverables

- Executed test cases with evidence (screenshots/recordings for UI defects).  
- Defect list linked to severity and requirement IDs.  
- Traceability matrix complete for release scope.  
- Short **test summary report**: objective, scope, environment, stats, residual risk, sign-off block.

---

## 16. Sign-Off

| Role | Name | Date | Approval |
|------|------|------|----------|
| QA Lead | | | |
| Product Owner | | | |
| Compliance / Quality (if required) | | | |

---

## Appendix A — Grey Areas Addressed (Summary)

| Grey area | Resolution embedded in this plan |
|-----------|-----------------------------------|
| Unknown exact feature set | Section 2 mapping + N/A handling in traceability. |
| Undefined acceptance criteria | Given/When/Then scenarios + exploratory charters. |
| Role confusion | Personas + permission matrix prerequisite + negative tests. |
| Environment parity | Section 5 environment checklist + entry criteria. |
| Compliance level unclear | Objectives + reporting/audit trail emphasis; formal sign-off in Section 16. |
| Automation scope undefined | API parity for critical rules; UI smoke automation candidate list = LC-01, SEC-01, AP-01 happy path. |
| Test data sensitivity | Synthetic data default; no real customer data. |

---

*End of test plan.*