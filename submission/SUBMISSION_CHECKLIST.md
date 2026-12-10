# HarborHome final submission checklist

**Upload the actual [HarborHome_Analysis.xlsx](HarborHome_Analysis.xlsx) as a separate Tenx attachment.** The lead tutor confirmed that the grader could not open embedded links. Submit the native Google Doc report and attach this XLSX separately. The report names the attachment and includes worked examples. A Google Sheets link may supplement it for human reviewers.

## Official requirements and package locations

| Official requirement | Where it is satisfied or what remains |
| --- | --- |
| One Google Doc with Tasks 1–6 in order | [HarborHome_Delivery_Challenge.docx](HarborHome_Delivery_Challenge.docx) has all six tasks in order. Convert it to a single native Google Doc. |
| Task 1 business model and performance | Task 1 explains value for both marketplace sides and who pays whom, shows three measured value drivers, and presents service and marketplace contribution before and after advertising. The workbook contains the weighted-price and contribution formulas. Summary rows 9–17 reconcile all nine metrics to the marketplace figures. Journey totals L2:L5 shows observed provider acceptance. The report separates the proposed first-provider diagnostic. |
| Both annotated journey maps and walkthrough notes with customer IDs | Task 2 embeds the initial assumptions and revised evidence-based journey, including provider acceptance and unsuccessful paths. Walkthroughs use `U02`, `U03` and `U04`. |
| Task 3 stage losses and friction | Task 3 shows four-week stage totals, completion rates, all 24 transitions with previous and next counts and loss rates, three evidence-based friction points and the largest-loss explanation. The workbook calculates counts and rates using the preceding stage. Friction value rows 2–4 quantify all three friction points under the common illustrative recovery assumption. |
| Task 4 prioritization and scenarios | Task 4 ranks three opportunities, models low, base and high scenarios for the top two, and recommends one discovery opportunity. The comparison addresses cleaning, and a worked example traces the scenario formulas. Compatibility inputs and Recovery sensitivity separate timing overlap, conditional fit and recovery, with a zero-capacity stress test. Financial estimates use capacity constraints and potential gross contribution. |
| Five prioritized client questions | Task 5 contains the five questions and their known evidence. The internal QFT practice is omitted. |
| One-page Opportunity Brief with key questions | Task 5 contains the brief under the seven required headings, with provisional retain, switch, recalculate and pause rules. Check that it remains one page after Google Docs conversion. |
| Verified AI critique and decision | Task 6 records the prompt, findings, sources, verification and decisions. |
| Written two-minute pitch | Task 6 ends with the leadership pitch. |
| Word counts shown for limited sections | All seven applicable counts are shown in the document and listed below. |
| Separate workbook attachment with formulas for Tasks 1, 3 and 4 | [HarborHome_Analysis.xlsx](HarborHome_Analysis.xlsx) contains 741 formulas across 13 sheets, including the financial reconciliations, reported acceptance metrics and the revised scenario model. Upload this native XLSX directly alongside the report. |
| Evidence and assumptions labeled | Workbook IDs, source ranges, reported cases, assumptions and scenario limitations are identified in the tasks and maps. |
| Privacy | The submission uses simulated evidence IDs. Share only the final report and the calculation workbook. Keep original challenge materials, personal information, private recordings and confidential client materials out of the submission. |
| Anyone-can-view access and submission on Tenx | If using a Google Doc or Sheet, set Viewer access for anyone with the link and test it. For the corrected resubmission, attach the actual XLSX separately on Tenx. |

## Word counts

| Section | Words | Limit |
| --- | ---: | ---: |
| Task 1 business model | 127 | 180, plus the value-driver table |
| Task 2 journey revision explanation | 117 | 150 |
| Task 3 largest-loss explanation | 107 | 120 |
| Task 4 recommendation | 143 | 150 |
| Task 5 Opportunity Brief | 300 | 350, one page |
| Task 6 decision explanation | 122 | 150 |
| Task 6 written two-minute pitch | 240 | 250 |

## Final checks and optional Google conversion

1. Upload the DOCX to Drive and open it with Google Docs. Save it as a native Google Doc. In Pages mode, check table wrapping, repeated headings, page numbers and page breaks. Confirm the Opportunity Brief starts and ends on the same page. Confirm both maps are embedded and both logos remain visible on page one and in the running header. [Google Drive upload help](https://support.google.com/drive/answer/2424368)
2. If using a Google Sheets copy for human reviewers, upload the XLSX, open it in Google Sheets, and use **File → Save as Google Sheets**. Open the converted Sheet. Confirm all 13 tabs are present and that the source tables, numeric inputs, rates and scenario assumptions survived conversion. [Google’s Excel-to-Sheets guide](https://support.google.com/docs/answer/9331167)
3. Check formulas in the formula bar. The package has 741 formulas using ordinary cell/range references, arithmetic, `IF`, `MIN`, `SUM` and `SUMIF`. The static compatibility review identified no unsupported functions or external workbook links. Verify import behavior, especially formulas referencing tab names with spaces. Check for `#REF!`, `#VALUE!`, `#NAME?`, `#DIV/0!` and `#ERROR!` across calculated tabs. [Google Sheets function list](https://support.google.com/docs/table/25273/)
4. Spot-check the displayed results and underlying formulas below. A formula cell should still display an expression beginning with `=` in the formula bar. A cell can display a correct cached number while losing its formula.
5. If you add a Google Sheets link for human reviewers, open it from the report to verify access. Keep the separate native XLSX attachment for grading.

| Check | Expected result |
| --- | --- |
| `Weekly!E2` and `Summary!D2` | Formula for completed jobs × weekly price yields CAD 6,120.00. Formula for pooled payments ÷ paid jobs yields CAD 182.64 for plumbing. |
| `Summary!B5`, `E5`, `I5`, `J5` | 629 paid jobs, CAD 17,033.40 platform revenue, and CAD 13,888.40 and CAD 9,708.40 contribution before and after ads. |
| `Summary!D9:D17` | All nine service-to-marketplace reconciliation differences are zero. |
| `Journey totals!H5:K5` | 629 paid jobs, 40.45% completion, 629 Task 1 completions and zero reconciliation difference. |
| `Journey totals!L2:L5` | 86.63% plumbing, 81.32% electrical, 91.23% cleaning, 87.86% marketplace. |
| `Friction value!O2:O4` | CAD 409.72, 162.63 and 92.14 potential four-week gross contribution uplift at 15% illustrative recovery. |
| `Opportunity scenarios!K2:K7` | Serviceable caps of 6.00, 15.60, 24.00 plumbing and 2.60, 6.76, 10.40 electrical. |
| `Recovery sensitivity!B30:B33` | 5.83 paid plumbing jobs; 5.95% recovery, 24.31% timing overlap at 75% fit, and 28.05% fit at 65% timing, conditional on the electrical base and current unit economics. |
| `Stage losses!D4:G4` | Plumbing quote-to-time counts of 371 and 222, loss of 149 and loss rate of 40.16%. |
| `Opportunity scenarios!L2:L7` | Capped paid jobs of 4.90, 14.70 and 24.00 for plumbing, then 1.47, 4.41 and 10.29 for electrical. |
| `Opportunity scenarios!Q2:Q7` | CAD 136.57, 409.72 and 668.99 for plumbing, then CAD 54.21, 162.63 and 379.47 for electrical. |

## Sharing and Tenx

- For a linked Google Doc or optional Google Sheet, select **Share → General access → Anyone with the link → Viewer**. Verify viewer access in a private browser window signed out of Google. [Google Drive sharing help](https://support.google.com/drive/answer/7166529)
- Open the Week 1 Delivery Challenge resubmission in Tenx and include the native Google Doc report with anyone-with-the-link Viewer access.
- **Upload `HarborHome_Analysis.xlsx` using the separate Tenx attachment control.** Verify the exact workbook filename is listed as an attachment. The grader needs the actual XLSX file.
- Submit manually and confirm Tenx records the resubmission with the workbook attached.
