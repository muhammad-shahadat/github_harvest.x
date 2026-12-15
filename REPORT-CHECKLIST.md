# Harvest.x Report Checklist

> Part of the project report in `docs/project-report/`. Main report: [PROJECT-REPORT.md](PROJECT-REPORT.md).

This file records what was produced, what was checked, what could not be checked, and what the owner must still do before submission. Status words are used strictly: **Done** means the item exists and was checked as described; **Unverified** means it was written from project files but not confirmed against the live system; **Open** means it needs the owner.

## 1. Deliverables

| # | File | Status | Notes |
|---|---|---|---|
| 1 | `PROJECT-REPORT.md` | Done | Preliminary pages, Chapters 1-12, References, Appendices A-M. |
| 2 | `DIAGRAMS.md` | Done | 17 Mermaid figures (3.1-3.17). |
| 3 | `AI-PROMPT-HISTORY.md` | Done | Registry P-01 to P-25; each prompt labelled ORIGINAL, RECONSTRUCTED or UNAVAILABLE. |
| 4 | `DATABASE-DOCUMENTATION.md` | Done | Built from a local replay of migrations 001-016. |
| 5 | `API-DOCUMENTATION.md` | Done | Function (RPC) documentation; the project has no REST server. |
| 6 | `SYSTEM-WORKFLOW.md` | Done | Workflows W-1 and W-2 and role flows. |
| 7 | `TESTING-DOCUMENTATION.md` | Done | Executed run: 12 suites, 334 passed, 0 failed (7 Dec 2026). |
| 8 | `REFERENCES.md` | Done | IEEE [1]-[23] and project sources [P1]-[P9]. Links and access dates not re-opened (see Section 5). |
| 9 | `REPORT-CHECKLIST.md` | Done | This file. |
| 10 | `SCREENSHOT-GUIDE.md` | Done | Existing screenshots and 36 required captures with instructions. |
| 11 | `PROJECT-REPORT.docx` | Done (generated) | Converted with pandoc; diagrams embedded as images. Open in Word, update styles, and add the title page layout required by the university. |
| 12 | `PROJECT-REPORT.pdf` | Done (generated) | Converted from the DOCX with LibreOffice (94 pages, Letter size). Page size is not A4; regenerate from Word if A4 is required. |

The Markdown files are the source of truth. The DOCX and PDF are copies and must be regenerated if the Markdown changes.

## 2. Chapter completion

| Chapter | Status |
|---|---|
| Preliminary pages (title, declaration, approval, acknowledgement, abstract, contents, list of figures, list of tables, abbreviations) | Done, with placeholders |
| 1 Introduction | Done |
| 2 Requirements and Analysis (42 FRs: 27 implemented, 9 partial, 6 planned) | Done |
| 3 System Design | Done |
| 4 Database Design | Done |
| 5 Implementation | Done |
| 6 Backend Implementation | Done |
| 7 Frontend Implementation | Done |
| 8 Testing and Validation | Done |
| 9 AI-Assisted Software Development | Done (prompts honestly labelled) |
| 10 Results and Discussion | Done |
| 11 Future Improvements | Done |
| 12 Conclusion | Done |
| References | Done |
| Appendices A-M | Done where content exists; Appendix C (SRS) not included because no separate SRS file exists |

## 3. Quality checks performed

| Check | Result |
|---|---|
| Mermaid syntax validation of all diagram blocks | 43 blocks checked, 0 failed |
| Diagram rendering to images (for DOCX/PDF) | 21 diagrams in PROJECT-REPORT rendered successfully |
| ER diagram source | Generated from foreign keys of the replayed migrations, not hand-drawn |
| Counts (tables, functions, enums, indexes, triggers) | Taken from a query on the local database built from migrations 001-016 |
| Test results | Taken from a fresh test run on 7 Dec 2026, not copied from older notes |
| FR status audit | Each of the 42 FRs compared with code and migrations |
| Claims checked against source | Several earlier wording errors found and corrected (for example `my_order` is `get_order`; staff promotion is a trigger plus `me()`) |
| Secret scan | No keys, passwords or tokens in the documents (re-run at the end; see Section 8) |
| Application source modified | No; only files under `docs/project-report/` were added |

## 4. Checks NOT performed

- The live Supabase project could not be read during this work (a permission error on the MCP connection). The live schema is documented as last verified on 2 Dec 2026 and as matching the local replay by function-body hash at that time.
- No test of the live site, Realtime, Storage or e-mail delivery was run for this report.
- The security advisor was not re-run for this report.
- No performance, load, penetration or automated UI tests exist, and none were run.
- Postman was not used in this project; no Postman results exist or are claimed.
- Reference URLs were not re-opened and access dates were not refreshed.

## 5. Missing information and placeholders

Fill these before submission. Each appears in the report as a bracketed placeholder.

| Item | Where |
|---|---|
| Course title and code | Title page, declaration, approval |
| Department and university | Title page, declaration, approval, acknowledgement |
| Supervisor name and designation | Title page, approval, acknowledgement |
| Submission date | Title page |
| Section or batch | Title page (not in the proposal) |
| Student names and IDs | Copied from the proposal file; the owner must confirm them |
| Signatures and dates | Declaration and approval pages |
| Personal acknowledgements | Acknowledgement page |
| Member responsibilities | The proposal lists modules per member; the repository does not show who wrote which part, so the report does not claim it |

## 6. Technical inconsistencies discovered

These are listed in full in Appendix L of the report.

1. `HANDOFF.md` section 5 is out of date.
2. `README.md` still says "121 tests" and "10 districts"; the executed run is 334 tests and the data holds 64 districts.
3. `FRS.md` section 2 still shows the old stack table.
4. The proposal says PERN, mobile OTP, Postman and 40 FRs; the project uses Supabase-only, e-mail/Google sign-in, no Postman and 42 FRs.
5. FR-1 (version 2) wording differs from the e-mail login that was built.
6. FR-19 and FR-20 describe the order flow differently from the cart plus one-order-per-farmer design.
7. FR-27 and FR-28 describe outside transporters; the project uses HarvestX's own vehicles.
8. FR-5 public browsing differs slightly from the built behaviour.
9. Platform fee and discount are 0 in the current data.
10. Two GitHub Pages workflow files exist while publishing is done from the branch.
11. The outcome of DECISIONS #31 is not recorded.

## 7. Items requiring manual verification

- Google sign-in provider enabled in Supabase Auth.
- Sign-up e-mail delivery (custom SMTP was deferred by the owner).
- Realtime chat and Storage uploads on the live project.
- Re-run the Supabase security advisor and re-read the live schema.
- Backups and recovery settings on the free plan.
- Phone-width (390 px) checks, which DECISIONS row 29 records as incomplete for admin pages.
- Bangla text review by a Bangla reader.
- Which of the two Pages workflows is the real deploy path.
- Screenshots listed in `SCREENSHOT-GUIDE.md` (taken with demo data, no personal data).
- Demo data removal before final handover, only after the owner confirms.
- Reference links and access dates.

## 8. Remaining work before submission

1. Replace every placeholder in Section 5.
2. Take the screenshots in `SCREENSHOT-GUIDE.md` and insert them where the report points.
3. Review the AI prompt history and mark any prompt the owner can supply verbatim.
4. Confirm the team table and responsibilities with all four members.
5. Open each reference and update its access date.
6. Decide on page size and university format; regenerate the DOCX and PDF if needed.
7. Optionally fix the inconsistencies in Section 6 in the project's own files (not done here, because this task only adds documentation).
8. Read the whole report once for tone and for any statement that does not match the live system.

## 9. Final QA record

| Check | Result |
|---|---|
| Internal links between the documents | Re-checked after this file was added |
| Git status | Only `docs/project-report/` added; no tracked file changed |
| Nothing committed or pushed | Correct; the owner decides |
