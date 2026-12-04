# number-check

An AI skill that checks every number in a draft (an email, memo, slide or post) against the source data before it goes out. It returns a verdict for each number and a corrected draft. Use it when a draft cites statistics, percentages, totals or growth rates and you have the table, file or report they came from.

Most number mistakes in drafts aren't typos. The figure is right, but it describes the wrong thing. "62% of developers" turns out to be 62% of the people who answered one optional question. A "12.7% overrun" divides the overspend by actual spending instead of by the budget. "Doubled" is true for one year and false for the next. This skill makes the AI check, for every number:
- where the number is in the source;
- what the number is a share of;
- whether the words around it claim more than the data shows.

## Example: a real input and the output the skill made from it

**Input.** A paragraph drafted for a client email, plus the published results it cites. The sources are the Stack Overflow Developer Survey 2026 published results, and a cross-tab computed from the public survey data file. The draft is the kind of paragraph that gets written from a quick read of the headline numbers.

> Stack Overflow's 2026 survey of 30,903 developers shows AI has won the workplace: 62% of developers are favorable toward AI tools, and nearly a third of developers (31%) now use AI for more than four hours a day. Only 24% of companies provide approved AI tools and guidance, while most leave AI use up to individuals. Heavy use drives satisfaction: 81% of developers who use AI 4+ hours a day are favorable, versus 47% of occasional users.

Sources given with it (the full text is in [tests/test1-survey-input.md](tests/test1-survey-input.md)):
- the attitude question, n = 14,428;
- the hours-per-day question, which was asked only of daily AI users, n = 10,926;
- the organization question, n = 13,167;
- the cross-tab of hours per day by attitude.

The survey file has 30,903 respondents, and every AI question was optional.

**Output.** This is ChatGPT (free plan, fresh temporary chat, no memory) following SKILL.md copied straight from this repo, verbatim. Only the table formatting was rebuilt for this page.

| # | Draft says | Source says (where) | Check (arithmetic or base) | Verdict |
|---|---|---|---|---|
| 1 | 30,903 developers | Source 1, survey file description: "30,903 respondents" | 30,903 is the total survey respondents, not necessarily the number answering AI questions. | OK |
| 2 | 62% of developers are favorable toward AI tools; AI has won the workplace | Source 1, attitude question, All Respondents, n = 14,428: "Very favorable 4,564 (31.6%)" and "Somewhat favorable 4,385 (30.4%)" | (4,564 + 4,385) / 14,428 = 62.0%. The figure represents respondents answering this optional question, not all developers. It does not establish that AI has won the workplace. | REWORD |
| 3 | Nearly a third of developers (31%) now use AI for more than four hours a day | Source 1, daily AI usage question, All Respondents, n = 10,926: "4+ hours/day 3,378 (30.9%)" | 3,378 / 10,926 = 30.9%. This is a share of respondents reporting daily AI use, not all developers. The source includes exactly four hours. | FIX |
| 4 | 24% of companies provide approved AI tools and guidance | Source 1, organizational AI usage question, All Respondents, n = 13,167: "My organization provides approved AI tools and guidance for how to use them 3,154 (24.0%)" | 3,154 / 13,167 = 24.0%. The denominator is respondents answering the question, not companies. | FIX |
| 5 | Most leave AI use up to individuals | Source 1, organizational AI usage question, All Respondents, n = 13,167: "AI use is mostly optional and left up to individuals 3,915 (29.7%)" | 3,915 / 13,167 = 29.7%. Most requires over 50%; 29.7% is the largest individual response category, not a majority. | FIX |
| 6 | Heavy use drives satisfaction | Source 2, analyst's cross-tab: favorable attitudes compared with daily AI usage categories. | The cross-tab shows an association between usage frequency and favorable attitudes, not evidence that usage causes satisfaction. | REWORD |
| 7 | 81% of developers who use AI 4+ hours a day are favorable | Source 2, cross-tab: "4+ hours/day: 81.3% favorable (n = 3,372)" | 81.3% rounds to 81%. The group comprises respondents answering both questions, not all developers using AI 4+ hours daily. | REWORD |
| 8 | 47% of occasional users are favorable | Source 2, cross-tab: "under 1 hour and not every day: 47.4% favorable (n = 756)" | 47.4% rounds to 47%. The source identifies a specific group using AI under one hour and not every day; occasional users is broader. | REWORD |

8 numbers checked. OK: rows 1 FIX: rows 3, 4, 5 REWORD: rows 2, 6, 7, 8 UNSOURCED: none CAN'T CHECK: none

The most serious problem is the incorrect denominator: the draft repeatedly presents optional-question results as percentages of all developers or companies, when the underlying questions have substantially smaller respondent bases. It also incorrectly turns an association into a causal claim.

**Corrected draft**

> Stack Overflow's 2026 survey of 30,903 developers shows 62% of respondents who answered the optional AI attitude question are favorable toward AI tools. Nearly a third of respondents who use AI daily (30.9%) use AI for at least four hours a day. Only 24% of respondents who answered the organizational AI question say their organization provides approved AI tools and guidance, while the largest response group (29.7%) says AI use is mostly optional and left up to individuals. Heavy use is associated with greater favorable attitudes: 81% of respondents who use AI 4+ hours a day and answered both questions are favorable, versus 47% of respondents who use AI for under one hour and not every day and answered both questions.

What I'd still change by hand before sending:
- "survey of 30,903 developers" should say respondents. Row 1 let it through.
- "who use AI daily" should add "and answered the question".

Everything else can go out as written. Every percentage now says what it is a share of. "Most" is replaced by the real 29.7%, "drives" became "is associated with", and the unsupported "AI has won the workplace" is gone. This run is saved, with my review, in [tests/test1-run8-output.txt](tests/test1-run8-output.txt).

## Install

The skill is one file, [number-check/SKILL.md](number-check/SKILL.md), in the open skills format, so any tool that reads skills can use it.

- **Claude Code:** copy the `number-check` folder into `~/.claude/skills/` (for all your projects) or into `.claude/skills/` inside a project. Restart Claude Code if it's your first skill. Then ask it to check the numbers in a draft, or call it directly with `/number-check`.
- **Codex:** copy the `number-check` folder into `.agents/skills/` in your repository, or into `~/.agents/skills/` for all your projects. Older Codex versions use `~/.codex/skills/`. Call it with `$number-check`.
- **ChatGPT:** open Skills, choose Add (or Create), then Upload from your computer, and upload the `number-check` folder.
- **Any chat tool without skills:** paste the contents of SKILL.md, then write "Follow the skill file above exactly", then paste your draft and its sources. Every test run below was done this way, in a fresh chat with no memory.

Give it the draft and the sources together. It checks only against what you give it and never fills numbers in from memory, so a number with no source comes back as UNSOURCED.

## How it was tested

I ran the skill on three inputs, each in a fresh chat with no memory. I named the skill in every prompt, so the result came from the file and nothing else. After each run I changed the file itself, never just the answer. Every run is saved verbatim in [tests/](tests/), with my review and the change it led to. Earlier versions of the skill are kept there too (SKILL.v1.md to SKILL.v11.md).

The three inputs:
- **Test 1:** the survey paragraph above. Real published survey results.
- **Test 2:** a two-sentence council briefing on the Los Angeles Fire Department's 2024-25 overspend, checked against real City Controller budget data and two City Administrative Officer reports. The traps:
  - the overrun is real against the adopted budget, but against the final budget the department was under;
  - the "12.7%" divides by the wrong number;
  - the three overruns add to $263.4 million, not $263.5 million;
  - "doubled" holds for one year and not the next;
  - "driven by the wildfires" leaves out the main cause the report gives.
- **Test 3:** a founder's LinkedIn post for a fictional coffee company, checked against three CSV exports. It was written after the skill had already been through five versions, to see whether the skill generalises to problems it never names:
  - a "record" quarter that wasn't one;
  - churn that fell by 3 percentage points, not 3%;
  - an average order value that silently includes subscription revenue;
  - "most profitable" when only revenue is tracked.

| Run | Version | What went wrong | What I changed in the skill |
|---|---|---|---|
| Test 1, run 1 | v1 | Caught every wrong base, but the answer vanished halfway through the table. Marked "most" (29.7%) as REWORD. | Corrected draft moved up; one row per claim; short Check cells; a word like "most" that misses its threshold is a FIX. |
| Test 2, run 1 | v2 | Good arithmetic, but "driven by the wildfires" got no row. The adopted-vs-final point never reached the draft. "Doubled" was replaced with "has not doubled". It added an extra section. | Causes get their own row; name the base when a source offers two; replace a wrong claim with the source's figures, not a negation; nothing outside the set sections. |
| Test 1, run 2 | v3 | The answer vanished again at the same spot. That proved the cause: ChatGPT's display reads "<1 hour" as the start of an HTML tag and hides the rest. The summary counts didn't match the table. | Never type < or >; take the counts from the finished table. |
| Test 1, run 3 | v4 | Complete answer with matching counts. Still wrote "more than four hours" for "4+", plus an extra section and "Questions: None". | "4+" means at least 4; end after the table when there are no questions; no extra sections. |
| Test 2, run 2 | v5 | Base, causes and totals all right. It accepted "doubled since 2023-24" without checking the latest year (1.64x). It still added a closing note. | Check "since" claims against every later year; caveats go inside the table; keep the source's figure for a cause. |
| Test 3, run 1 | v6 | Generalised to percentage points on its own. But it called the $7.85 average UNSOURCED instead of computing it, the counts were wrong again, and it dropped a correct claim from the draft. | Compute a figure from its parts before calling it UNSOURCED, trying each plausible numerator; all five counts on one totals line; keep OK claims; narrow claims it can't check. |
| Test 3, run 2 | v7 | The average was now computed right. But the draft was written before the table, so it kept the false "record" claim, and the model then wrote a second draft. A division was off by a cent. | Root cause: the old order made the model state conclusions before checking them. The table now comes first, then totals, then the draft. Every division is checked by multiplying back. |
| Tests 3, 2, 1 | v8 | All three came back right, with totals that match the table and a single draft that agrees with every row. | None at this point; published to this repo. |
| Test 1, run 5 | v8, from this repo | The check the mission asks for: the published file in a fresh chat with the README input. The draft was the best yet, but the totals said 7 FIX and 2 REWORD while the table had 6 and 3. | The totals line lists the row numbers behind each count. |
| Test 1, run 6 | v9, from this repo | The answer vanished at row 8. The model quoted the source label "<1 hour" exactly, because one rule said to quote exactly and another said never to type <. | The quoting rule now carries the exception itself: "<1 hour" becomes "under 1 hour", and the angle-bracket rule beats exact quoting. |
| Test 1, run 7 | v10, from this repo | Complete answer, and the row lists were right, but the count next to the FIX list said 5 for a list of six rows. The model lists well and counts badly. | The totals line gives row numbers only, no counts, so it can't disagree with the table. Group sizes are mentioned only when they are too small. |
| Tests 1 and 3 | v11, from this repo | Both came back right: the row lists match the table, nothing was cut off, and every verdict matches mine. Test 1 is the example above. | None. This is the published version. |

Trigger test: a tool decides whether to load a skill from its name and description alone. In a fresh chat, I offered number-check alongside four other skills, including "proofread", the closest look-alike, plus six requests that never named a skill. It picked number-check for all three number-checking requests and for none of the other three. See [tests/trigger-test.txt](tests/trigger-test.txt).

## Limits

- It checks numbers against the sources you give it. It can't tell you whether a source itself is right.
- It reads tables and text. For a large spreadsheet, paste or attach the rows the draft relies on.
- Judgement calls stay with you. One example is whether "nearly a third" fairly describes 30.9%. The table shows its reasoning so you can decide.
