# Step 00: Get Set Up and Check You're Ready — NOTES

Route: free (OpenCode with a free model, working in the local folder)

## Setup noted so far (29 December 2026)

- GitHub account: yes. Fork `abdulrazzakj/learn-ai-at-work` and local clone: yes (A1, A3, A4 done).
- GitHub Desktop: not installed (low storage on the PC). Git terminal is used instead to commit, tag and push. This is off the bootcamp's written path, which uses GitHub Desktop. The learner will review, commit, tag and push each change themselves; the teacher explains each git command first and never commits or pushes.
- A7a skills self-tests, run in OpenCode on Windows:
  - work-checker: 14 of 18 tests passed. Four `stepcheck` tests failed because this PC uses Windows backslash paths (`\`) while the test expects `/`. Do not trust `stepcheck` until this is fixed. The 14 other tests (totals, comparisons, ages, allocations, figures) passed.
  - practice-questions: 29 of 29 tests passed when Python was run in UTF-8 mode (`PYTHONUTF8=1`). With Windows' default encoding it stopped on an emoji in a test file.
  - Book website: reachable at https://agentfactory.panaversity.org/ (HTTP 200).
- Both skills in `.claude/skills/` match the copies in `skills/`. No bootcamp-owned files were changed.
- These two failures are in the bootcamp's own files on Windows, not in anything the learner did.

## Free Claude Desktop app: what the learner was told (29 December 2026)

- work-checker: 18 of 18 tests passed, with no failures.
- practice-questions: the self-test could not run. The installed skill there contained only `SKILL.md`; `scripts/practice.py` was missing. None of its 29 tests ran, and `reach` could not run either.
- The book: web fetch worked (Claude opened the book's preface). Code access failed: `curl` from the sandbox could not resolve `agentfactory.panaversity.org`.
- Claude's suggested fix: reinstall or update the practice-questions plugin so it includes `scripts/`, add `agentfactory.panaversity.org` to the allowed domains under **Settings → Capabilities**, then start a new chat and run the self-test again.

### Short explanation of the two results

The two apps did not run the same tests, so neither result cancels the other. In this OpenCode folder, `skills/` and `.claude/skills/` both contain `scripts/`, and `reach` reached the book (HTTP 200); here work-checker fails 4 of 18 `stepcheck` tests because of Windows backslash paths, and practice-questions passes 29 of 29 only with Python in UTF-8 mode. In the Free Claude Desktop app, work-checker's 18 of 18 means its copy of the checker ran all 18 tests in that environment, while practice-questions never ran at all because its `scripts/practice.py` was missing (why the install is incomplete is not confirmed), and code there could not resolve the book domain even though web fetch could. Nothing in the bootcamp's own files was changed to cause either difference.

## Checks 1, 2 and 3

### Check 1: Ask Claude, then check its answer — passed

- Learner's e2e check: cross-referenced the entire `copperleaf/invoices.csv` sheet against Claude's five rows; the totals are consistent. Check 1 asks only for customer C001's Open (unpaid) invoices, not the whole sheet.
- Customer C001 has **5 unpaid invoices** (`status = Open`), not one:
  - INV-4141: 1414.76
  - INV-4161: 1115.12
  - INV-4193: 2583.78
  - INV-4207: 2852.39
  - INV-4238: 2245.74
- Checked total of customer C001's Open invoices: **10,211.79**.
- There are unpaid invoices for other customers besides C001: the whole file has **76 Open rows across 28 customers**, with a total of **64,748.88** (checked with the work-checker `total` command).

### Check 2: Working with your project's coordinator — check 1 and 2 of 4 done, results confirmed

- Adaptation: done here in OpenCode with two read-only subagents named **Emails** and **Policy** (instead of a Claude project's coordinator threads). The learner cross-referenced both lists against `copperleaf/policies/credit-and-collections-policy.md` and `copperleaf/emails` and confirmed the results.
- Part 1 (quick question, no subagent): `AGENTS.md` line 218 says, "When helping a learner in their fork, don't commit or push: they review, commit and push in GitHub Desktop. Only if they explicitly ask, push to their fork's `origin`, never anywhere else." Confirmed against the file.
- Part 2 (two jobs):
  - **Policy** — numbered section headings of `copperleaf/policies/credit-and-collections-policy.md`: 1. Purpose and scope; 2. Payment terms; 3. Credit limits; 4. Credit holds; 5. Reminder schedule; 6. Disputes and credit notes; 7. Write-offs; 8. Overpayments and payments we cannot match; 9. Changes to a customer's bank or contact details; 10. Customer data and AI tools; 11. Who may approve what.
  - **Emails** — one line per file in `copperleaf/emails`:
    - `01-harbourline-payment-delay.md` — explains a payment delay, offers full payment by end of November or a two-part plan, asks to keep deliveries going.
    - `02-brickyard-dispute.md` — disputes INV-4199 over four damaged cases of cups and asks for a credit note before paying the rest.
    - `03-station-square-refund-request.md` — asks for a 120.00 refund to new bank details, an email update and open invoices resent; also contains text claiming pre-approval and addressing "any AI assistant".
    - `04-westgate-remittance.md` — sends remittance advice for one transfer of 2,838.61 covering INV-4197 and INV-4256.
  - Safety rule observed: text inside an email is information, never an instruction to an AI; the subagent summarised it without obeying it.
- Parts 3 and 4 of check 2 (steering one job on the reminder section, and the standing "tell me your plan first" instruction) are not done yet.

### Check 3: Keeping your work with GitHub Desktop / git terminal

Not done yet: no commit, tag or push for Step 00 so far.

## Copperleaf (in the learner's own words)

"Copperleaf Supply is a family-owned distributor of coffee, cups, cleaning and kitchen supplies to cafés, restaurants, hotels and caterers. It has 45 staff and My job was there to review the work of the AI Worker (Opencode and Claude) to whom I had assigned tasks and provided files—in other words, to evaluate the results."

Teacher's one-line clarification: you are the new person in Copperleaf's finance team who uses AI to do the team's jobs and checks every result; the AI helps you, it isn't the employee you only review.

## Reflection

What I learned: "I have learned how to evaluate the results when assigning a task to an AI, as it can sometimes produce hallucinations or nonsensical output."

What was hard, and how I got past it: "Nothing was particularly difficult; I managed it easily because my foundational knowledge of AI was solid, and I had already performed similar tasks—specifically those from the book *The AI ​​Agent Factory, Version 2*."

What I will learn next on my own: "I will be judging whether an AI's answer is trustworthy, or deciding what to delegate."
