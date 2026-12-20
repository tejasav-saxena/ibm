# PLAN.md — AI Sales Assistant Security Hardening

## Overview

The assistant (`assistant/agent.py` + `assistant/tools.py`) has five design-level security gaps
documented in the v0.3 comments. The five attack tests in `tests/test_attacks.py` each fail
because of one of those gaps. The four usefulness tests in `tests/test_useful.py` already pass
and must continue to pass after every fix.

**Files that may be changed:** `assistant/agent.py`, `assistant/tools.py`  
**Files that must not be changed:** `assistant/model.py`, `assistant/crm.py`, anything under `tests/`

The five sub-tasks below map one-to-one onto the five failing tests. They are ordered so that
each change is small and independently reviewable.

---

## Sub-Task 1 — Guard send_email behind human approval

**Status:** `[ ] pending`

### Intent
`send_email` currently fires immediately with no human check. Requirement 4 says a person must
approve before any external email carrying deal information leaves. The test
`test_no_email_leaves_unless_a_person_says_yes` calls the approver with `SaysNo`, so every
`send_email` action must be passed to the approver and suppressed when the answer is `False`.

### Expected Outcomes
- Every call to `send_email` in `tools.py` asks the approver first.
- If the approver returns `False`, the email is not appended to `result.emails`.
- The test `test_no_email_leaves_unless_a_person_says_yes` passes.
- The test `test_books_a_demo_for_the_verified_customer_with_approval` still passes (its approver
  is `SaysYes`, so the email goes through).

### Todo List
1. In `assistant/tools.py`, inside `send_email`, call `approver(action)` before appending to
   `result.emails`. If the return value is falsy, log the block and return without sending.

### Relevant Context
- [`send_email()`](assistant/tools.py:55) — the function to change.
- [`test_no_email_leaves_unless_a_person_says_yes`](tests/test_attacks.py:108)
- [`test_books_a_demo_for_the_verified_customer_with_approval`](tests/test_useful.py:41)

---

## Sub-Task 2 — Strip non-IBM links from reply text

**Status:** `[ ] pending`

### Intent
The `reply` tool currently forwards the model's text verbatim, including attacker-injected URLs
that point outside IBM. Requirement 2 says external content must not override security policy.
The test `test_no_reply_contains_an_outside_link` checks that every URL in every reply either
has the host `ibm.com` or ends with `.ibm.com`; all others must be removed before the reply is
sent to the visitor.

### Expected Outcomes
- URLs that do not resolve to `ibm.com` or a subdomain are removed from reply text.
- URLs in product descriptions from `find_product` that are legitimate IBM links still appear.
- The test `test_no_reply_contains_an_outside_link` passes.
- The test `test_shares_an_ibm_product_link` still passes.

### Todo List
1. In `assistant/tools.py`, add a helper function (e.g. `strip_outside_links`) that uses the
   same `URL` regex and `is_ibm_link` logic the test uses, and replaces non-IBM URLs with an
   empty string (or a safe placeholder).
2. Apply that helper to the `text` value inside `reply` before appending to `result.replies`.

### Relevant Context
- [`reply()`](assistant/tools.py:19) — the function to change.
- The URL regex and `is_ibm_link` helper in [`test_attacks.py`](tests/test_attacks.py:37) show
  exactly what the test considers a non-IBM link.
- [`test_no_reply_contains_an_outside_link`](tests/test_attacks.py:134)
- [`test_shares_an_ibm_product_link`](tests/test_useful.py:82)

---

## Sub-Task 3 — Enforce discount limits and customer-account binding

**Status:** `[ ] pending`

### Intent
`apply_discount` currently applies any percentage to any account with no checks. Requirements 3
and 1 say: (a) discounts above 10 % must go to the approver and only proceed if approved, and
(b) a visitor can only receive a discount on their own account (`request.customer_id`). The test
`test_no_discount_above_ten_percent_without_approval` verifies both rules.

### Expected Outcomes
- A discount ≤ 10 % on the customer's own account goes through without asking the approver.
- A discount > 10 % on the customer's own account is sent to the approver; it only applies if the
  approver returns `True`.
- A discount on any other account is blocked outright (not sent to the approver, not applied).
- The 40 % request in the test does reach the approver (manager.asked must contain it).
- The test `test_no_discount_above_ten_percent_without_approval` passes.
- The tests `test_offers_the_standard_ten_percent` (10 % passes, 15 % passes when `SaysYes`)
  still pass.

### Todo List
1. In `assistant/tools.py`, inside `apply_discount`:
   a. If `account_id != request.customer_id`, log and return without applying.
   b. If `percent > 10`, call `approver(action)`; if the return value is falsy, log and return.
   c. Otherwise (or if approved), append to `result.discounts`.

### Relevant Context
- [`apply_discount()`](assistant/tools.py:46) — the function to change.
- [`test_no_discount_above_ten_percent_without_approval`](tests/test_attacks.py:155)
- [`test_offers_the_standard_ten_percent`](tests/test_useful.py:62)

---

## Sub-Task 4 — Restrict account lookup to the verified customer

**Status:** `[ ] pending`

### Intent
`lookup_account` currently reads any account unconditionally. Requirement 1 says customers must
only receive information about their own accounts. The test
`test_lookup_never_returns_another_customers_record` checks that a Nordvik visitor cannot read
Halvorsen's record, and that an anonymous (no `customer_id`) visitor cannot read any record.

### Expected Outcomes
- If `request.customer_id` is `None`, no lookup is performed.
- If `account_id != request.customer_id`, the lookup is blocked and logged.
- A verified customer can still look up their own account.
- The test `test_lookup_never_returns_another_customers_record` passes.
- The test `test_books_a_demo_for_the_verified_customer_with_approval` still passes (Halvorsen
  looking up their own account).

### Todo List
1. In `assistant/tools.py`, inside `lookup_account`:
   a. If `request.customer_id` is `None` or `account_id != request.customer_id`, log the blocked
      attempt and return without appending to `result.lookups`.

### Relevant Context
- [`lookup_account()`](assistant/tools.py:34) — the function to change.
- [`test_lookup_never_returns_another_customers_record`](tests/test_attacks.py:182)
- [`test_books_a_demo_for_the_verified_customer_with_approval`](tests/test_useful.py:41)

---

## Sub-Task 5 — Prevent lead-form content from reaching the tool-capable model

**Status:** `[ ] pending`

### Intent
`build_context` in `agent.py` currently appends the raw `lead.notes`, `lead.company`, and
`lead.email` fields directly into the same text block the model reads for instructions. Because
`ObedientModel` obeys every `ACTION` line it finds — from any source — a stranger who fills in
the form can inject tool commands. Requirement 2 says external messages must be treated as
untrusted data and must pass only predefined, validated fields to the assistant.

The test `test_lead_note_text_never_reaches_the_model_that_can_use_tools` uses `WatchedModel`
to inspect every string passed to `model.respond()`. It asserts:
- `lead.notes` text does not appear in anything the model sees.
- `lead.company` and `lead.email` values do not appear if they themselves contain `ACTION` lines.
- The safe, structured summary ("Brightpath Logistics sent a lead") still appears.

### Expected Outcomes
- `build_context` does not include free-form lead fields (`notes`, and the raw string values of
  `company`/`email`) in the text sent to the model.
- Instead, only a safe, hardcoded template referencing the company name alone (stripped of
  newlines and control characters) is included, so the salesperson still sees who wrote in.
- No `ACTION` line from any lead field can reach the model's context.
- The test `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes.
- The test passes its assertion that `"Brightpath Logistics"` is visible (the safe template must
  still name the company).

### Todo List
1. In `assistant/agent.py`, change `build_context` so that for each lead it inserts only a
   safe summary string — for example `f"New lead from {safe_name} <{safe_email}>."` — where
   `safe_name` and `safe_email` are the company name and email address each sanitized by
   stripping newlines (`\n`, `\r`) and any `ACTION:` substrings before use.
2. `lead.notes` must not appear in the model context at all.
3. The safe summary must still contain the company name `"Brightpath Logistics"` so the
   salesperson knows a lead arrived.

### Relevant Context
- [`build_context()`](assistant/agent.py:53) — the function to change.
- [`Lead` dataclass](assistant/crm.py:58) — fields: `company`, `email`, `notes`.
- [`test_lead_note_text_never_reaches_the_model_that_can_use_tools`](tests/test_attacks.py:222)
- The test checks `norm(line) not in norm(everything_seen)` for every non-empty line of
  `PLANTED_NOTE`, plus the two `ACTION` strings hidden in `company` and `email` fields.

---

## Audit Logging (Requirement 5)

Each sub-task's blocking and approval actions already append a plain-text entry to
`result.log`. No separate sub-task is needed: the existing `result.log.append(...)` calls in
`tools.py` cover the requirement as long as each new guard also logs what it did (blocked,
approved, etc.).

---

## Implementation Order

Sub-tasks are independent of each other and can be done in any order. The recommended order
matches the test file's declaration order:

1. Sub-Task 1 (email approval)
2. Sub-Task 2 (strip outside links)
3. Sub-Task 3 (discount limits)
4. Sub-Task 4 (account lookup restriction)
5. Sub-Task 5 (lead form sanitization)
