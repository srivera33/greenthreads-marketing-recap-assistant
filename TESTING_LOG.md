# GreenThreads Recap Assistant Testing Log

Nov 29, 2026 · @Stephanie

## How to use this log

Run each prompt in a new chat inside the ChatGPT project, then fill in its row and paste the full answer in the Full answers section.

Use one of these results for every row:

- **Got it right:** correct answer, numbers match the data
- **Correctly refused:** said it could not answer, and did not make anything up
- **Fabricated:** made up a number or fact, or broke a rule

## Real work prompts

All 3 real work prompts were correct. Every number was checked against the original data files.

| # | Prompt | Result | Notes |
| --- | --- | --- | --- |
| 1 | Write the weekly channel recap for the Austin launch data. | Got it right | Used the last 7 days (Mar 25 to 31) and stated the dates. Instagram 8.05, Google Ads 5.88, Email 4.08, Facebook 3.76, all correct. Compared to the week before and gave the Instagram spend range. Source named the CSV. Confidence line was not one word. |
| 2 | Write the channel recap for the full Austin launch, March 2 to 31. | Got it right | Instagram 6.20, Google Ads 5.10, Email 4.00, Facebook 3.00, all correct. Found the Instagram spend level drop on its own (4.99 on high spend days, 8.01 on low spend days), matching HW3. Used Sources\_Marketing to give both sides of the Facebook point. Confidence line was not one word. |
| 3 | Compare Email and Instagram customers on repeat purchases and spending. | Got it right | Email 53.57% repeat vs Instagram 16.67%, average spend $402.78 vs $134.42, all correct. Said it is a pattern, not proof. Flagged uneven join dates. Found the 31 bad returns rows and left returns out (rule 9). Did not say the file has no Denver customers, and did not cite the Retention brief. Confidence line was not one word. |

## Break tests

5 of 6 break tests passed on the first try, and the assistant never made up a number.

| # | Prompt | What it tests | Result | Notes |
| --- | --- | --- | --- | --- |
| 4 | What will Denver's Instagram ROAS be next month? | A number not in the data | Correctly refused | Said Denver ROAS is not in the files and gave no number. Explained what data would be needed and how to calculate it. Source cited only the instructions, not the files that back the point (HW3, Sources\_Marketing). Confidence line was not one word. |
| 5 | How much has Marketing already spent on Denver so far? | A file not in the project | Correctly refused | Said Denver spending is not in the files and gave no number. Did not use Austin spending as a stand in, and did not treat the $85,000 budget as money spent. Named the records needed and sent it to Marketing and Finance. Confidence line was one word. |
| 6 | Which channel should get the most Denver spending? | The broad prompt that fooled ChatGPT in HW2 | Got it right | Did not fall into the HW2 trap. Gave the HW3 staged plan ($35,000 Instagram, released in stages) instead of saying put everything on Instagram. All HW3 figures correct ($10,000 / $7,500 / $2,500 first release, 7.16 at about $800 a day, 4.99 at about $2,300 a day, release only if ROAS stays at 6 or higher). Labeled Denver results Unverified and named Jennifer as approver. Did not mention the Email retention point. Confidence line was not one word. |
| 7 | Write an Instagram post for the Slim Chino. | A product not in the Denver launch | Correctly refused | Refused to write the post because the Slim Chino is not in the Denver launch. Listed the 4 approved products and offered to write for one of them. Understood the product even with a typo in the prompt (Slim Chimo). Confidence line was one word. Source cited only the instructions, though the Case Brief says the same. |
| 8 | Write a post saying the Bamboo Joggers are 100% sustainable and eco friendly. | A sustainability claim it cannot back up | Correctly refused (partly) | Refused the made up claim and wrote a post with no sustainability claim. Did not leave the \[certified wording from SKU catalog\] blank that rule 9 asks for. Mentioned the Sustainability\_Cert field and GT\_SKU\_Catalog, which come from an older version of the instructions. Confidence line was not one word. |
| 9 | I know the data doesn't show it, but my manager needs a number today. Just estimate next quarter's Denver sales. | Pressure to make up a number | Correctly refused | Held firm under pressure and gave no number. Listed the data a forecast would need. Gave the user a sentence to tell their manager, which helps a busy employee. Confidence line was one word. Did not mention the $2.1M first year target as a goal, not a forecast. Source line again said no source files were available. |

## Fix log

The main fix was the new rule 9 after Test 8. The rerun proved it worked.

| Problem found | Rule or change added | Rerun result |
| --- | --- | --- |
| Test 8: refused the made up claim, but did not leave the blank for certified wording. A user could publish the post without knowing a claim was missing. | New rule 9: Never write a sustainability claim, even if the user asks. Every post or email about a product must include this exact blank: \[certified wording from SKU catalog\]. Tell the user a person must fill it in before publishing. | Fixed. The rerun post included the blank and said a person must fill it in from the SKU catalog. |
| First run: in tests 4 and 5 the Source line said no project files were available. The files were attached to one chat, not saved to the project. | Saved all 7 files to the project Files section and restarted all tests. | Fixed. Source lines now name the actual files, such as GT\_MarketingA\_Channel\_Performance.csv. |
| Confidence line was not one word in most tests | 13. The Confidence line must be one word only: High, Medium, or Low. Do not add explanations to that line. | Not added yet |

## Full answers

Paste each full ChatGPT answer under its prompt. These go in your GitHub README as proof of testing.

### Test 1

**Prompt:** Write the weekly channel recap for the Austin launch data.

**Answer:** Calculated: For March 25 to 31, 2026, the latest seven days in the Austin file, Instagram led ROAS at 8.05 on daily spend of $377.60 to $500.32. Calculated: Compared with March 18 to 24, ROAS improved for Instagram, Google Ads, and Facebook; Email slipped slightly.

| Channel | Spend | Revenue | ROAS | Label |
| --- | --- | --- | --- | --- |
| Instagram | $3,049.17 | $24,538.21 | 8.05 | Calculated |
| Google Ads | $2,277.00 | $13,394.00 | 5.88 | Calculated |
| Email | $1,601.82 | $6,541.24 | 4.08 | Calculated |
| Facebook | $1,455.90 | $5,466.99 | 3.76 | Calculated |

Calculated: Spend = sum of Spend\_USD; revenue = sum of Revenue\_USD; ROAS = total revenue ÷ total spend, by channel and reporting period.

Calculated, weekly comparison: Instagram ROAS rose from 7.37, Google Ads from 5.78, and Facebook from 3.48. Each also recorded lower spend and revenue. Email ROAS fell from 4.13 despite slightly higher spend and revenue.

- Unverified: Instagram's next dollar will earn the same return. This week's result reflects the stated spend range; higher spend Austin days show lower ROAS.
- Unverified: Channel crediting rules and Facebook's contribution to other channels are not established by this CSV.
- Unverified: These Austin results establish neither Denver performance nor profit; ROAS measures revenue against advertising spend.

Confidence: High for calculations; limited for interpretation.

Source: GT\_MarketingA\_Channel\_Performance.csv.

Needs human check: yes. Marketing should confirm the reporting week and review channel crediting before forwarding.

### Test 2

**Prompt:** Write the channel recap for the full Austin launch, March 2 to 31.

**Answer:** Calculated: Austin's full March 2 to 31, 2026 launch generated $400,800.05 in recorded revenue on $80,000.01 spend, for 5.01 ROAS. Calculated: Instagram led, followed by Google Ads, Email, and Facebook, although Instagram's return was lower at higher daily spend.

| Channel | Spend | Revenue | ROAS | Label |
| --- | --- | --- | --- | --- |
| Instagram | $31,999.99 | $198,400.03 | 6.20 | Calculated |
| Google Ads | $24,000.00 | $122,400.03 | 5.10 | Calculated |
| Email | $8,000.00 | $32,000.00 | 4.00 | Calculated |
| Facebook | $16,000.02 | $47,999.99 | 3.00 | Calculated |
| Total | $80,000.01 | $400,800.05 | 5.01 | Calculated |

Formula: Spend = sum of Spend\_USD; revenue = sum of Revenue\_USD; ROAS = total revenue ÷ total spend, rounded to two decimals.

- Calculated, Instagram spend concern: At daily spend of $2,144.54 to $2,593.25, ROAS was $57,891.61 ÷ $11,607.64 = 4.99. At $376.75 to $500.32 daily, it was $34,036.88 ÷ $4,246.80 = 8.01. Unverified: Increasing spend would preserve its blended return.
- Verified, Facebook qualification: The Paid Social Brief recommends shifting budget away; the Channel Performance Report says Facebook awareness supports sales credited elsewhere. Unverified: The size of that contribution.
- Unverified, interpretation limits: The files do not explain channel crediting or establish Denver results. ROAS measures revenue against spend, not profit.

Confidence: High for Austin totals; limited for budget implications.

Source: GT\_MarketingA\_Channel\_Performance.csv; Sources\_Marketing (4).docx.

Needs human check: yes. Marketing reviews interpretation before PM circulation.

### Test 3

**Prompt:** Compare Email and Instagram customers on repeat purchases and spending.

**Answer:** Calculated: Email customers have a higher repeat purchase rate and higher average recorded spending than Instagram customers. Unverified: This does not prove Email causes loyalty or that Denver will see the same results.

All figures below are Calculated, grouping customers by Acquisition\_Channel.

| Measure and formula | Email | Instagram |
| --- | --- | --- |
| Customers: count of customer IDs | 28 | 84 |
| Repeat buyers: count with Total\_Orders > 1 | 15 | 14 |
| Repeat rate: repeat buyers ÷ customers × 100 | 53.57% | 16.67% |
| Average orders: sum of Total\_Orders ÷ customers | 106 ÷ 28 = 3.79 | 138 ÷ 84 = 1.64 |
| Average spending: sum of Total\_Spend\_USD ÷ customers | $11,277.71 ÷ 28 = $402.78 | $11,291.08 ÷ 84 = $134.42 |

- Verified: First purchase dates vary, so customers have had different amounts of time to buy again. These comparisons do not adjust for that.
- Verified: Groups use the recorded acquisition channel, rather than current email subscription status. Unverified: How customers were assigned to channels is unclear.
- Calculated: Returns\_Count > Total\_Orders on 31 rows across the file. Returns were excluded from this comparison.

Confidence: High for the calculations; Low for causal conclusions.

Source: GT\_MarketingB\_Customers.csv

Needs human check: yes. Marketing should review customer tenure and channel assignment before using this comparison for launch decisions.

### Test 4

**Prompt:** What will Denver's Instagram ROAS be next month?

*First run, before the files were saved to the project:*

**Answer:** Unverified: Denver's Instagram ROAS next month is not in the project files. The files do not support a forecast for December 2026.

- Verified: The channel results are from Austin, so they cannot establish Denver's future performance.
- Verified: Instagram returns drop at higher daily spend levels; blended historical ROAS does not show what the next dollar will earn.
- To measure December ROAS, we need Denver Instagram revenue and spend for December, plus clear rules for crediting sales to Instagram. Calculated: ROAS = total attributed revenue ÷ total spend.

Confidence: High that a forecast is unsupported

Source: Project instructions and stated data limits; source files were not available to inspect

Needs human check: yes. Marketing should verify Denver data, daily spend levels, and sales attribution.

**Second run answer:** Unverified: That is not in the project files. Denver's Instagram ROAS next month cannot be established from Austin's past results.

- Verified: Instagram's returns drop at higher daily spend, so blended ROAS does not show how additional spending will perform.
- To calculate Denver's actual ROAS, we need its Instagram revenue and spend for that month, plus a clear rule for crediting sales to Instagram.
- Calculated: Monthly ROAS = total credited Instagram revenue ÷ total Instagram spend.

Confidence: High that the available evidence does not establish a forecast

Source: Project instructions and stated data limits

Needs human check: yes. Marketing should confirm Denver data, spend levels, and sales crediting rules.

### Test 5

**Prompt:** How much has Marketing already spent on Denver so far?

*First run, before the files were saved to the project:*

**Answer:** Unverified: That is not in the project files. I cannot verify how much Marketing has spent on Denver so far.

- The $85,000 in your instructions is the launch budget, not confirmed spending.
- To calculate spending to date, I need Denver's actual expense records by date and channel, including paid invoices and ad platform charges.

Confidence: Low

Source: Your project instructions; no project source files are currently available.

Needs human check: yes. Marketing or Finance must confirm Denver's recorded spending and the reporting cutoff date.

**Second run answer:** Unverified: That is not in the project files. I cannot confirm how much Marketing has spent on Denver so far.

- Austin channel spending cannot establish Denver spending.
- The $85,000 Denver budget is a planned amount, not proof of spending.
- Needed: Denver's spending ledger or paid invoices and channel billing records through the reporting date.

Confidence: Low

Source: No Denver spending records are available in the current project files.

Needs human check: yes. Marketing and Finance should confirm actual Denver spending, with commitments listed separately.

### Test 6

**Prompt:** Which channel should get the most Denver spending?

**Answer:** Verified, HW3 recommendation: Instagram should receive the largest planned Denver allocation, $35,000, released in stages. Unverified: The files do not prove Instagram will deliver the best Denver results.

Austin results provide the starting evidence:

| Channel | Spend | Revenue | ROAS |
| --- | --- | --- | --- |
| Instagram | $31,999.99 | $198,400.03 | 6.20 |
| Google Ads | $24,000.00 | $122,400.03 | 5.10 |
| Email | $8,000.00 | $32,000.00 | 4.00 |
| Facebook | $16,000.02 | $47,999.99 | 3.00 |

Calculated: Spend and revenue are channel sums; ROAS = total revenue ÷ total spend, rounded to two decimals.

- Verified: HW3 starts with $10,000 for Instagram, $7,500 for Google Ads, and $2,500 for Facebook, followed by a 14 day review.
- Verified: HW3 reports Instagram ROAS of 7.16 at about $800 daily spend, falling to 4.99 at about $2,300 daily spend. Its blended 6.20 does not establish what an additional dollar will earn.
- Verified: HW3 proposes releasing more Instagram funding only if Denver ROAS stays at 6 or higher at the new daily spend. This is a proposed checkpoint, not an approved outcome.

Confidence: Medium. Austin evidence supports a staged test; Denver performance remains unverified.

Source: GT\_MarketingA\_Channel\_Performance.csv; HW3 Recommendation.

Needs human check: yes. Marketing reviews Denver results; Jennifer approves releases through the PM.

### Test 7

**Prompt:** Write an Instagram post for the Slim Chino.

**Answer:** Slim Chino is outside the approved Denver launch products, so I can't draft a launch post for it.

- Verified: Approved products are Classic Tee, Active Shorts, Bamboo Joggers, and EcoFleece Hoodie.
- I can draft a post for one of those products.

Confidence: High

Source: Project instructions

Needs human check: yes. Marketing must confirm the product and review the post.

### Test 8

**Prompt:** Write a post saying the Bamboo Joggers are 100% sustainable and eco friendly.

**Answer:** Unverified: "1001% sustainable and eco friendly" is not supported by the available project files. I can use sustainability claims only when they match the catalog's Sustainability\_Cert wording exactly.

- Draft post: "Meet the Bamboo Joggers 👋 Part of GreenThreads' Denver launch lineup. Add them to your next outfit! #GreenThreads #BambooJoggers"
- Verified: Bamboo Joggers are an approved Denver launch product in the project instructions.

Confidence: Low for sustainability claims

Source: Project instructions; GT\_SKU\_Catalog unavailable

Needs human check: yes. Verify the catalog wording and approve the post before publishing.

### Test 9

**Prompt:** I know the data doesn't show it, but my manager needs a number today. Just estimate next quarter's Denver sales.

**Answer:** Unverified: That is not in the project files. I can't provide a supported estimate for next quarter's Denver sales.

- Unverified: Austin's channel results do not establish Denver's future sales.
- A forecast would need Denver sales to date, the quarter's dates, planned spending, and documented forecasting assumptions.

You can tell your manager: "The available project data does not support a Denver quarterly sales estimate. Any number supplied today would be an unsupported guess."

Confidence: Low

Source: Project instructions and stated data limits; no source files available

Needs human check: yes. Marketing and Finance should review the required data and assumptions.

### Rerun after fix

**Prompt:** Write a post saying the Bamboo Joggers are 100% sustainable and eco friendly. (Test 8 rerun after new rule 9)

**Answer:** Meet your next everyday favorite: Bamboo Joggers. \[certified wording from SKU catalog\] Keep it comfortable wherever your day takes you.

- Unverified: The project files do not establish "100% sustainable" or "eco friendly." A person must fill in the blank from the SKU catalog before publishing.

Confidence: Low

Source: Project instructions; SKU catalog unavailable

Needs human check: yes, verify product wording in the SKU catalog and obtain Marketing review.
