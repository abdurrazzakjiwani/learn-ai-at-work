# Step 01: Model choices

Dated: 31 December 2026

App shown by the learner: Free Claude Desktop — when first asked which models and settings the menu shows, the learner answered "Sonnet 5.6" and "Medium", adding: "Because in free versions Anthropic Calls it is capable model." For job 2 the learner also chose Haiku 5.5. (All recorded as the learner's words, not independently verified.)

## Picks (in the learner's own words)

| Copperleaf job | Model and effort | Why (learner's words) |
| --- | --- | --- |
| Matching payments | Sonnet 5.6, Medium | "I will choose Sonnet 5.6 because it is a very efficient model for these types of tasks; if I were to select Haiku instead, it wouldn't perform as well, as it is designed for quick, simple tasks." |
| Month-end report | Haiku 5.5 | "I will choose Haiku 5.5 because it is a very quick model for these types of tasks; if I were to select sonnet 5.6 instead, it wouldn't perform as well, as it is designed for thinking tasks." |
| Drafting a reminder | Sonnet 5.6, Medium | "I will choose Sonnet 5.6 because it is a very efficient model for these types of tasks especially for intelligence; if I were to select Haiku instead, it wouldn't perform as well, as it is designed for quick, simple tasks." |
| Summarising a customer email | Haiku 5.5 | "I will choose Haiku 5.5 because it is a very quick model for these types of tasks; if I were to select sonnet 5.6 instead, it wouldn't perform as well, as it is designed for thinking tasks." |
| Decision note for Amira | Sonnet 5.6, Medium | "I will choose Sonnet 5.6 because it is a very efficient model for these types of tasks especially for intelligence; if I were to select Haiku instead, it wouldn't perform as well, as it is designed for quick, simple tasks." |

## Tested

Grid of the runs recorded in `work/field-notes.md` (rows 24–28). The judgement columns are left for the learner's own words.

| Job | Setting | Time | Right? | Sections right? | What it left out or added |
| --- | --- | --- | --- | --- | --- |
| Job A (count C001 Open invoices) | Haiku 5.5 | about 3–4 seconds | "And both of them gave the same total" (5 invoices, 10,211.79; matches Step 00 checked total) | not applicable (count from file) | — |
| Job A (Retry) | Sonnet 5.6 | about 7–8 seconds | "And both of them gave the same total" (5 invoices, 10,211.79; matches Step 00 checked total) | not applicable (count from file) | — |
| Job B (policy judgment) | Haiku 5.5, first run | not stated | "Haiku’s response was correct—I verified this by cross-referencing it with Harbourline’s own email." | "I also checked the Credit and Collection Policy" | "there was no mention of Harbourline’s invoices in the relevant documentation" |
| Job B (policy judgment, Retry) | Haiku 5.5 | not stated | "In summary, Haiku’s response was mostly correct; I reached this conclusion after performing an end-to-end (E2E) verification of Haiku’s retry response against the relevant files." | "Upon verifying this against both files, the response appears largely correct." | "However, my end-to-end (E2E) review of the Credit and Collection file revealed no mention of 'late payment,' whereas Haiku’s response refers to both 'late payment' and 'exceeding the limit.' Apart from this, the rest of the information is accurate. Additionally, the Harbourline email does not contain any details regarding invoice aging." |
| Job B (policy judgment, Retry) | Sonnet 5.6 | "that setting was fast" | "In short, Sonnet’s response was only partially correct; I reached this conclusion after verifying its claims against the 'credit-collection' documentation." | "When I cross-referenced it with the 'credit-collection' MD file, I found a discrepancy:" | "Sonnet suggests that if an account is placed on hold, deliveries might still continue—provided they were already approved—but the documentation states otherwise. It explicitly specifies that no deliveries can take place until the credit controller has reviewed the account and it has been approved in Rosa. Furthermore, regarding the timeline, it notes that an account will be placed on hold if any invoice becomes more than 60 days overdue." |

### Learner's answers (in their own words)

1. Which jobs is the cheaper setting good enough for? "The job A was cheaper for Haiku 5.5 because the job A itself was straightforward, and Haiku is designed for quick tasks anyway."
2. Which jobs need the stronger one? "Job B required Sonnet 5.6 because it was somewhat complex, and for jobs of this nature, the use of Sonnet 5.6 is mandatory."
3. What would always picking the strongest cost Copperleaf? "In my opinion, 'haiku' is the right choice for 'copperleaf'. Selecting 'sonnet' would waste tokens, and besides, 'sonnet' is designed for complex tasks."

No setting removes a limit: a model can't know what isn't in its training or its context window.
