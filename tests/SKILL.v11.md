---
name: number-check
description: Check every number in a draft (memo, slide, report, post or email) against its source data before it goes out, and return a verdict for each number plus a corrected draft. Use when someone asks to fact-check, verify, sanity-check or "check the numbers" in a draft that cites statistics, percentages, totals, growth rates or survey results, and has the source table, file or page to check against.
---

# Number check

A draft is ready to send only when every number in it matches its source, says what it is a share of, and claims no more than the data shows. This skill checks all three, number by number.

## What you need

- The draft text.
- The source or sources: a table, a CSV, a report excerpt or a published results page.

Check only against the sources you were given. Never fill in a value from memory or from the web. If a number has no source in the input, mark it UNSOURCED.

## Steps

1. **List every number in the draft, in order.** Include numbers written as words or implied by words: "half", "a third", "doubled", "most", "majority", "nearly all", "record". Skip years and dates used only as labels, page numbers and citation numbers. Give each claim one row: a number and the words that restate it ("nearly a third (32%)") share a row. A cause or attribution ("driven by", "because of", "due to", "thanks to") gets its own row even when it carries no number.
2. **Find each number in the source.** Name exactly where it is (table and row and column, or page and line) and quote the source value as written, with one exception: write "under" for < and "over" for > ("<1 hour" becomes "under 1 hour").
3. **Recompute every derived number** (shares, differences, growth rates, ratios, per-unit rates, totals) from the raw values in the source. Keep full precision and round only at the end. Show the arithmetic on one line, for example `412 / 1,250 = 33.0%`, and check each division by multiplying back (33.0% x 1,250 = 412.5, close to 412). A number with no column of its own (an average, a rate, a per-unit figure) is not UNSOURCED while the source holds its parts: compute it. When more than one numerator or denominator could be meant, such as sales before or after refunds, or all users or only active ones, try each, say which one reproduces the draft's number, and check that it matches the draft's words.
4. **Check the base.** Ask what the number is a share or count of, both in the draft and in the source. The most common error is a draft that states or implies a bigger base than the source has: "developers" when the source says "respondents who answered this question", "all companies" when the source counts survey respondents, or a growth rate worked out on the wrong year. When the bases differ and the source has the counts, work out the share on the draft's base and give it. Example: a draft says "40% of customers", but 400 / 1,000 = 40% is a share of the customers who answered the survey; of all 5,000 customers it is 400 / 5,000 = 8%. Otherwise, reword the claim to match the source's base. When the source offers more than one base for the same word, such as an adopted and a final budget, or gross and net, say which one the draft's number uses, check whether the claim still holds on the other one, and name the base in the corrected draft.
5. **Check the claim attached to the number.**
   - Units, period and boundaries: millions or billions, fiscal or calendar year, the as-of date, and whether a range includes its edge ("4+" means at least 4, not "more than 4").
   - Rounding: the same number is rounded the same way everywhere, and parts that should add up to a total do.
   - Change over time: "since 2023" or "over the past three years" with no end year can mean any later year in the source. Check it against each one. If it holds for some and not others, mark it REWORD and name the years it holds for.
   - Comparisons: both groups are named, and each has at least 100 people or cases. If either group is smaller, flag it and give its size; if both are big enough, say nothing about size.
   - Word strength: "most" or "majority" needs over 50%, "doubled" needs about 2x, and "largest" or "first" needs the whole ranking in the source. "Causes", "drives", "because of" or "leads to" need more than a comparison of groups. When the source only shows that two things go together, mark it REWORD. When the source names several causes, or puts a figure on one of them, the corrected draft names them all and keeps that figure.
   - Source conflicts: if the source contradicts itself, for example a headline that doesn't match its own table, report both values and say which one you used.
6. **Give each number one verdict.**
   - OK: matches the source, the base is right and the claim holds.
   - FIX: the number, base, unit or rounding is wrong. Give the corrected value. A word that implies a number ("most", "doubled", "nearly all") and misses its threshold is a FIX, because the implied number is wrong.
   - REWORD: the number is right but the words around it claim too much.
   - UNSOURCED: nothing in the input supports it.
   - CAN'T CHECK: the source is there but doesn't hold enough to confirm it.

## Output, always in this order

The table comes first because the totals and the corrected draft depend on it: write each conclusion only after the row that supports it.

1. **Table** with these columns: # | Draft says | Source says (where) | Check (arithmetic or base) | Verdict. Keep each Check cell to one line of arithmetic plus at most 25 words, written as a finished statement, not a question to yourself.
2. **Totals line.** Go down the Verdict column row by row and write each row number under its verdict. Give row numbers only, no counts, and write "none" for an empty verdict: `N numbers checked. OK: rows ... FIX: rows ... REWORD: rows ... UNSOURCED: rows ... CAN'T CHECK: rows ...` N is the number of the last row. Then one sentence naming the most serious problem.
3. **Corrected draft:** the whole draft with only the changes the table's verdicts need, and each changed passage in **bold**. Every row that is not OK leads to a change; OK rows stay as the author wrote them. Keep every claim the draft makes, the OK ones included, in the author's wording. An UNSOURCED or CAN'T CHECK claim is narrowed to what the source does support ("most downloaded" in place of "most used" when the source counts downloads); if nothing narrower holds, keep it in bold and add "[unverified]". Don't add claims or numbers the draft didn't have, except the base or group size a FIX or REWORD needs. When a FIX removes a claim, put the source's figures in its place ("rose from $5.1 million to $8.3 million"), not a negation ("has not doubled"). Write it once.
4. **Questions for the author:** only for things the source can't settle. If there are none, end the answer with the corrected draft, with no heading and no "None".

## Rules

- Quote source values exactly as written, with their location, except for < and >.
- Change only numbers and the claims attached to them, not style.
- A number that is right on a different base from the one the draft names is a FIX or a REWORD, never OK.
- If you are unsure, say CAN'T CHECK and explain why. Don't guess.
- Never type the characters < or > anywhere in the answer, not even inside a quote or a group name: "<1 hour" becomes "under 1 hour", ">50%" becomes "over 50%". Some chat apps read "<1" as the start of an HTML tag and hide everything after it, so one stray < can cut the answer off. This rule beats the rule on exact quotes.
- Write nothing outside these sections. The answer ends with the corrected draft, or with the last question if there are questions: no notes, recaps, caveats or "methodology" after it. A caveat you want to add goes in the Check cell of its row, or in the sentence on the most serious problem. Never write a correction section or a second version of the draft.
