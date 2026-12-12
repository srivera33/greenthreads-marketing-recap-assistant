# Stephanie Rivera | AI.205 Portfolio

**Bringing AI into a marketing team without losing track of the numbers.**

I'm Stephanie Rivera, and this is my portfolio for AI.205 (Fall 2026).

This repository holds my work as an AI consultant to **GreenThreads**, a sustainable apparel company opening its 13th store in Denver on October 12, 2026, with an $85,000 marketing budget and no new corporate hires. I worked on the **Marketing** function, from mapping how the team reports on its channels to building an assistant that does that report for them.

---

## The short version

> **Recommendation to the CEO and CFO:** open Denver, but release the marketing budget in stages. Instagram's $6.20 return looked like the best bet in Austin, yet on its biggest spend days it brought back only $4.99 per dollar.

![Instagram's return dropped on Austin's biggest spend days](instagram_return_by_spend.png)

AI made this chart. My part was knowing which number it had to show, catching the average that would have fooled us, and building checks so a person stays accountable for every figure.

---

## Start here

| Step | What it is | Open |
|---|---|---|
| **HW#5** | Two page executive brief for Marcus (CEO) and Jennifer (CFO). The whole quarter as one story. | [Short Executive brief](HW5_Executive_Brief.pdf) |
| **HW#1** | Functional Brief: how Marketing works today and where AI could help | [Functional Brief](HW1_Functional_Brief_Marketing.pdf) |
| **HW#2** | Document Intelligence: what five marketing documents agree and disagree on | [Document synthesis](HW2_Marketing_Document_Synthesis.pdf) |
| **HW#3** | Data Intelligence: cleaning 120 rows of Austin launch data and finding the number that misleads | [Recommendation](HW3_Executive_Recommendation.pdf) and [workbook](HW3_Analysis_Workbook.xlsx) |
| **HW#4** | The Weekly Channel Recap Assistant, its instructions, and its test log | [Write-up](HW4_Writeup.pdf), [instructions](INSTRUCTIONS.md) and [test log](TESTING_LOG.md) |
| Data | The case brief, source documents and the two Marketing data files | [Case brief](GT_Case_Brief_Fall2026.docx), [Marketing A](GT_MarketingA_Channel_Performance.csv), [Marketing B](GT_MarketingB_Customers.csv), [Sources](Sources_Marketing.docx) |

---

## How the quarter fits together

1. **The problem (HW#1).** Marketing builds its weekly channel recap by hand. Out of four AI opportunities we ranked, I built #2: the weekly channel recap from the Marketing A file.
2. **The documents (HW#2).** The draft Denver plan put 75% of paid social on Instagram. The documents themselves warned that returns soften as spend rises, and $4,800 of the plan had no explanation.
3. **The numbers (HW#3).** Instagram's 6.20 is a true month average, but its return fell at every step up in daily spend, from $8.01 to $4.99. Averaging the daily column instead would have shown 6.91, an even bigger overstatement.
4. **The assistant (HW#4).** A ChatGPT Edu project a marketer runs with one question. It labels every figure Verified, Calculated or Unverified, names its source, and never moves money.
5. **The brief (HW#5).** One recommendation, the limits we are not hiding, and what we still need from GreenThreads.

---

## What I learned about trusting AI

These came from testing, not theory:

* **A polished answer can be built on nothing.** In my first test round the assistant's files were not loaded. It still answered smoothly, and the only warning was one short line at the bottom. Now the reviewer checks the Source line before anything is sent.
* **Refusing is not the same as being safe.** Asked for a "100% sustainable" post, it dropped the false claim but left no gap for the certified wording, so an incomplete post could have gone out. A new rule fixed it, and the rerun passed.
* **The math has to be done the right way, not just done.** Total revenue divided by total spend gives 6.20. Averaging the daily column gives 6.91. Both come from the same file.

Results across 9 tests: 3 of 3 real tasks correct, 5 of 6 break tests passed on the first try, 0 invented numbers.

---

## Skills shown here

* Mapping a business workflow and choosing where AI fits
* Cleaning and validating data in Google Sheets, with a written log of every check
* Having AI calculate from the real file, then checking its results by hand
* Writing assistant instructions with guardrails, and testing them by trying to break them
* Turning analysis into a one page short recommendation a busy leader can act on
* Governance: deciding who sees the output, who owns each number, and where a person must approve

---

## Tools

ChatGPT Edu (custom project), Claude, Google Sheets, Python for verification, GitHub.

*Teammate on HW#1 and HW#3: Timothy O'Neal. GreenThreads is a fictional company from the AI.205 case; all data comes from the course case pack. No real customer data is included.*
