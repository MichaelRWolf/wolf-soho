# [CLAUDE.md](CLAUDE.md)

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Directory Is

Document set for the AT&T billing dispute (account details and history in [README.md](README.md)). It is not a software project: there are no builds, test suites, or linters specific to this directory. The parent repo (`/Users/michael/repos/wolf-soho`) root [CLAUDE.md](CLAUDE.md) governs git hooks, shellcheck, and markdownlint for committed files.

## Files and Roles

- **[README.md](README.md)** - Source of truth for account facts, timeline, and next actions. Update it when facts change. TODO.md was merged into [PLAN_dispute.md](PLAN_dispute.md) and deleted 2026-11-07.
- **[PLAN_account_review.md](PLAN_account_review.md)** - Plan for the account review request: current bill, going-forward plan.
- **[WORK_LOG.md](WORK_LOG.md)** - Dated log of work sessions on the dispute.
- **[Formal AT&T Billing Dispute and Request for Account Review.md](<Formal AT&T Billing Dispute and Request for Account Review.md>)** - Formal dispute and account review letter, dated 2026-11-08.
- **[ATT-Notice-of-Dispute-form FINAL.pdf](<ATT-Notice-of-Dispute-form FINAL.pdf>)** - Notice of Dispute form.
- **[arbitration_red_herring_bullshit_waste_of_time.md](arbitration_red_herring_bullshit_waste_of_time.md)** - Discussion capture, 2026-11-07, on arbitration terms.
- **[collaboration_bullshit_2026-11-07.md](collaboration_bullshit_2026-11-07.md)** - Notes on the 2026-11-07 letter work.
- **[dispute_letter_final.md](dispute_letter_final.md)** - Letter to submit via att.com/dispute. Edit only after Wendy's review.
- **[dispute_letter_outline.md](dispute_letter_outline.md)** - Earlier outline the final letter was built from.
- **[PLAN_dispute.md](PLAN_dispute.md)** - Strategy, escalation path, and negotiation positions.
- **[billing_data.jsonl](billing_data.jsonl)** - One JSON object per bill (`month`, `total_due`, per-line `*_plan`/`*_base`/`*_total`, `notes`). Structured source for the summary table.
- **[billing_summary_table.md](billing_summary_table.md)** - Month-by-month table derived from [billing_data.jsonl](billing_data.jsonl).
- **[analysis_august_2026_bill.md](analysis_august_2026_bill.md)** - Line-item breakdown of the August 2026 bill.
- **[customer_profile_and_evidence.md](customer_profile_and_evidence.md)** - Evidence summary and customer usage profile.
- **[call_log_2026-10-13.md](call_log_2026-10-13.md)** - Call notes from Oct 13, 2026 (611 bot, John, Eliza, Danielle).

## Working Conventions

- When changing a number, update every file that cites it. Billing totals appear in [README.md](README.md), [billing_summary_table.md](billing_summary_table.md), [billing_data.jsonl](billing_data.jsonl), and the dispute letter. Check with `grep -rn "<old value>" .` before editing.
- Do not add a file that lacks a source document or a note on where its figures came from.
- Mark unverified claims as unverified. [README.md](README.md) flags the IMEA misclassification as hearsay from the Oct 8 call until AT&T records confirm it.
- Keep prose paragraphs as single long lines (no hard wraps). Tables and lists keep their line breaks.
- Use the same identifiers as existing docs; do not retype account or phone numbers from memory.
- This directory has no subdirectories. Bill PDFs live in [../ATTBill/](../ATTBill/) (`ATTBill_0230_YYYY-MM-DD.pdf`), not here. Keep new files flat in this directory unless a subdirectory is actually created.

## Known Inconsistencies

- [README.md](README.md) line 7 and [call_log_2026-10-13.md](call_log_2026-10-13.md) cite `DISPUTE_LETTER_OUTLINE.md`. The actual file is [dispute_letter_outline.md](dispute_letter_outline.md).
- The git index tracks several files in uppercase (`ANALYSIS_AUGUST_2026_BILL.md`, `BILLING_DATA.jsonl`, `BILLING_SUMMARY_TABLE.md`, `CALL_LOG_2026-10-13.md`, `CUSTOMER_PROFILE_AND_EVIDENCE.md`, `DISPUTE_LETTER_FINAL.md`, `DISPUTE_LETTER_OUTLINE.md`), but the files on disk are lowercase. Renaming them in git needs a `git mv` and is not done.
- `collaboration_bullshit_2026-11-07.md~` is an editor backup file on disk. It is not tracked.
- Estimated overcharge differs between documents: [README.md](README.md) says $750-1000+, [PLAN_dispute.md](PLAN_dispute.md) says $450-825 in one section and $2,000-2,500 in another. Reconcile before the letter cites a total.
- [dispute_letter_final.md](dispute_letter_final.md) header says "Submitted: 2026-10-13", but its status line says not yet submitted.
