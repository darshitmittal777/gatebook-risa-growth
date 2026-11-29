# Gatebook | Delhi festival attendance plan

**Darshit Mittal · RISA Labs Growth APM · Challenge A**

My target is **2,480 distinct external visitors** at a two-day Delhi college festival, with a capacity-limited stretch of **2,700**. I would start with society captains and student-build clubs. My experience leading Suspension and Steering at IITK Motorsports gives me a concrete way to design the engineering showcase, assign hosts and plan around limited equipment and time. The activation is a proposal. No college, venue or motorsports team has committed to it.

## Open and test the product

Extract the submission ZIP and open **Gatebook.html** in a current desktop browser. The database, original workbook and language model are embedded in the file. No installation, account, API key or internet connection is required. The accompanying PDF contains exactly three slides. Use **Historical data → Download original workbook** to retrieve the unchanged source export.

**A two-minute reviewer walkthrough**

1. Open **Overview → Investigate with analyst**. The Delhi paid pilot has 27 registrations from 600 reached, or 4.5%, below its 5% stop floor. ₹4,200 of its ₹12,000 allocation has been spent. Ask **“Who owns it?”** The analyst retains the paid campaign as context.
2. Click **Review task**. Edit the owner or deadline and click **Confirm and create task**. Check **Tasks**. The suggestion becomes a record only after confirmation.
3. In **Campaigns**, edit the paid pilot. To simulate corrected booking data, change its registrations from 27 to 54. Leave reach at 600. Ask **“Diagnose paid social in the Delhi plan.”** The answer changes to 9% and crosses the 8% scale threshold. Paid's projected visitors rise from 34 to 68. The whole-event projection rises from 2,545 to 2,579. Refresh the browser to verify the saved figures and task.
4. In **Historical data**, compare 14 and 15 March 2025. The approved budget changes from ₹240,000 to ₹300,000. Ask **“Compare historical show rates for partnerships and paid social on 20 April 2025.”** The results are 85.6% and 50.0%. Ask **“How many visitors used both manual and scanner entry on 2025-04-20?”** The intersection is 75.
5. Ask **“Did rain cause paid registrants to stay home?”** Weather and attendance motives are absent from the workbook. A useful next experiment would assign comparable registrants different travel instructions and compare verified scans.

The seeded Delhi snapshot is 6 February 2027. The proposed festival dates are 20–21 February. These dates and all Delhi campaign observations are simulated. Edits persist in the same browser profile and file location. Each reviewer starts with their own copy of the scenario.

## What the source establishes

RISA's workbook describes **CampusFest 2025**, a fictional two-day event on 12–13 April. Its records span 15 January through 20 April. It provides no city or evidence of a Delhi venue. The new Delhi plan borrows channel benchmarks from this history. Delhi University's Culture Council describes inter-college competitions in music, dance, theatre, literature and fine arts, and the university identifies an established North Campus college cluster. That gives a concrete route to potential captains. Partnership access and audience sizes still require validation. [RISA attendee workbook](https://docs.google.com/spreadsheets/d/1o7JKPu3AWkhlblF4i4qf7BEH5YTgW0O0/edit) · [DU Culture Council](https://culturecouncil.du.ac.in/) · [DU North Campus](https://www.du.ac.in/?page=north-campus)

At the final source cutoff there were **3,625 identified external people, 2,800 registered external people and 2,050 distinct verified external visitors**. Of these visitors, 1,925 had registered and 125 were unattributed visitors without registrations. Registered show rate was **1,925 ÷ 2,800 = 68.75%**. Total attendance missed the revised goal of 2,200 by 150. Net posted spend was ₹274,000 against a revised ₹300,000 budget. The 666,297 summed reported reach includes repeated exposures.

| Historical channel | External registrations | Verified visitors | Registered show rate | Net spend | Spend per verified visitor |
|---|---:|---:|---:|---:|---:|
| Campus Ambassadors | 520 | 390 | 75.0% | ₹42,000 | ₹108 |
| Paid Social | 680 | 340 | 50.0% | ₹93,000 | ₹274 |
| Creator Partners | 350 | 175 | 50.0% | ₹59,000 | ₹337 |
| College Partnerships | 450 | 385 | 85.6% | ₹31,000 | ₹81 |
| Student Referrals | 350 | 275 | 78.6% | ₹19,000 | ₹69 |
| Organic Search | 250 | 195 | 78.0% | ₹14,000 | ₹72 |
| Community Groups | 200 | 165 | 82.5% | ₹16,000 | ₹97 |
| Unattributed | 0 | 125 | Undefined | No assigned spend | Unknown |

Registered people across all person types total 2,840. The latest registration statuses across those records are 2,540 confirmed, 183 cancelled, 88 waitlisted and 29 interested. An event-wide status count and an external-only person count answer different questions.

### Counting rules

- Join people, registrations and check-ins on stable IDs. Deduplicate exact repeated activity, history and event IDs. The import contains 483 daily marketing rows (481 distinct), 5,911 status rows (5,907 distinct) and 3,390 check-in rows (3,370 distinct). Keep the original workbook unchanged for inspection.
- Include source rows effective by the selected date at 23:59:59 IST. Use the latest eligible target and latest status per registration. Opening an April view does not leak April attendance into a March date.
- Count one verified external visitor per distinct external person with at least one **admitted + verified** check-in. Both manual and scanner records qualify. A person admitted on both days counts once. The final union is 1,885 scanner visitors + 240 manual visitors − 75 common visitors = 2,050.
- Attribute people, registrations and visitors to the first campaign on the person record. Use the marketing row's campaign for spend. People with no campaign stay in an unattributed bucket. Querying interactions by campaign uses the action's campaign context. The historical rate describes association. It does not establish how many people a campaign caused to attend.

## Delhi forecast and constraints

The plan covers six weeks. The modeled audience is students and other potential external guests reachable through permissioned lists, partner rosters, invitations or geographically limited placements. Host students, staff and return scans are excluded. Before launch, obtain consent and reconcile salted contact IDs across lists in first-touch order. Match ad-attributed leads to this list. Platform-only reach cannot establish a deduplicated exposed audience, so paid reach remains an estimate until validated.

| Cohort | Addressable pool assumption | Net reach | Registration assumption | Show assumption | Base visits |
|---|---|---:|---:|---:|---:|
| Owned listings and opt-ins | 12,000 net contacts from festival lists and discovery | 8,000 | 20% = 1,600 | 75% | 1,200 |
| Society teams | 20 societies × 200 addressable members | 2,800 | 25% = 700 | 80% | 560 |
| Engineering demo slots | 24 student-build or technical clubs × 150 | 2,400 | 20% = 480 | 75% | 360 |
| Bring a teammate | Up to 3,000 eligible peer contacts | 2,000 | 15% = 300 | 80% | 240 |
| Paid pilot | 2,500 local prospects after exclusions | 1,500 | 8% = 120 | 50% | 60 |
| Arrival reminders | 1,200 existing registrants receive treatment, with a separate holdout | Already reached | Already registered | +5 percentage points | +60 |

**Base** = 1,200 + 560 + 360 + 240 + 60 + 60 = **2,480**. Net acquisition reach is 16,700. Registrations total 3,200. The estimate is 21.0% above the historical 2,050. The 1,200 owned-channel visits form the counterfactual baseline. The five new bets add 1,280 modeled visits. Their true incremental contribution must be estimated against holdouts. Referral invitations depend on earlier registrations and a sufficient set of eligible referrers. Issue one code per referrer, charge an acquisition once, and count a reminder effect only above the recipient's baseline probability of attendance.

**Stretch** holds owned and paid results at 1,200 and 60. Society reach grows to 3,200 × 25% booking × 85% attendance = 680. Demo reach becomes 3,000 × 20% × 75% = 450. Referral reach becomes 2,400 × 15% × 80% = 288. Better reminders add 1,200 × 8 percentage points = 96. This gives 18,100 net reach, 3,480 bookings and **2,774** expected arrivals before capacity. The 2,700-place limit trims 74. Stretch needs more participating captains and a second staffed demo shift. The ₹26,000 reserve funds those expansions only if their pilots clear the relevant thresholds.

**Capacity and budget.** Assume 1,350 unique first-entry places each day, after reserving space for staff and returning visitors. The venue and safety team must verify both occupancy and entry throughput before tickets go out. A reservation request is an expression of demand. Issue timed, confirmed passes only up to each day's usable capacity, release expired reservations to a waitlist, and reuse one visitor ID across days. Unused places on one day cannot absorb arrivals on the other without rebooking. Total planned spend is ₹214,000, or **₹86.29 per base visitor**, inside a ₹240,000 ceiling. The budget covers campaign execution. Venue rental and festival production sit outside it.

**Sensitivity.** A five-percentage-point decline in show rate across 3,200 registrations removes 160 visitors before a change in reminder lift, taking the base to 2,320. Losing half the proposed society reach removes 280 base visitors. Confirm named captains and usable rosters before committing to extra paid reach.

## Prioritization and evidence

Rank by expected net verified visitors under the budget and staffing constraints. Break ties with cost per incremental visitor and confidence in the channel analogue. Acquire two large, distinct cohorts first. A historically cheap referral channel still depends on enough existing registrants to issue invites. Reminders and paid each contribute 60 in the base. Reminders cost half as much. The paid pilot preserves an option for late seat gaps. Broad creator promotion is excluded because the historical creator channel cost ₹337 per observed visitor and shares audiences with paid social.

For the two largest bets, the historical analogues are college partnerships and campus ambassadors. The base partnership show rate of 80% discounts the historical 85.6%. Demo attendance uses the historical ambassador rate of 75%. Referral and paid assumptions are anchored to their own show rates. Historical reported reach is an anonymous platform sum. Delhi reach-to-registration rates, pilot sample sizes, transfer factors and costs are explicit hypotheses.

Each acquisition pilot uses its first 200 net contacts as a minimum operating sample. Track registrations per net person reached by cohort and check the holdout difference in scans when the event occurs. Stagger matched societies and randomize technical-club invites or referral eligibility where practicable. At a stop signal, freeze new spend or invitations, preserve the comparison cohort and investigate the booking path. Rising conversions can reflect a different audience mix. Record cohort composition before releasing the next tranche.

The reminder trial randomizes within acquisition source. A +6.25 percentage-point confirmation difference times an assumed 0.8 confirmation-to-arrival transfer gives +5 points, or 60 additional visits across 1,200 treated. Keep at least 100 recipients per pilot arm. At zero or negative lift, stop the extra message. Between zero and +6.25 points, change the copy. Keep the control group untouched after rollout and measure unique verified admissions by original assignment. In the simulated pilot, 84/120 treatment vs 75/120 control yields +7.5 points. Its approximate 95% interval is about −4.4 to +19.4 points. That warrants a monitored expansion and a larger sample before claiming success.

## How the working forecast responds

For each acquisition campaign, forecast final registrations as current registrations + remaining net reach × observed booking rate, rounded to a person. With no observed reach, use its planned booking rate. A paused campaign keeps existing registrations and assumes no further reach. Multiply projected registrations by the campaign's show assumption and round. Recorded arrivals are a lower bound. The reminder forecast applies the positive pilot difference × 0.8 to the planned treatment pool, limited by available bookings excluding control. The final projection caps summed demand at available first-entry capacity. Reminder recipients' verified visits always belong to their acquisition sources.

At the opening snapshot, 8,070 people reached, 1,583 bookings, zero gate visits and ₹99,900 spent project **2,545** visitors. The forecast can exceed the 2,480 base while paid social still fails its pilot. A decision flag is advice. The forecast uses the saved campaign status until an owner actually pauses it. Logged edits preserve the before-and-after forecast.

## Implementation, verification and limits

- **Product.** A self-contained HTML/CSS/JavaScript app with browser-local persistence. SQLite compiled via sql.js handles history. A bundled, quantized Model2Vec encoder maps language to analytical intents and retrieves definitions from an index built from the selected workbook. Campaign/date parsing and follow-up context select the records. The calculator recomputes every number from current state or SQL. The shared pretrained encoder is reused, and the field index is built from this workbook. No fine-tuning or hosted chat API is claimed. The original export can be downloaded inside the app. [sql.js](https://github.com/sql-js/sql.js) · [Model2Vec potion-base-2M](https://huggingface.co/minishlab/potion-base-2M)
- **Analyst coverage.** Supports date cutoffs, campaign comparisons, weighted rates, status counts, scanner/manual overlap, spend, goals, budgets, forecasts, pilot recommendations, tasks, last edits and field definitions. Supply **SQL: SELECT …** for a custom read-only calculation across the original source fields. The historical data page lists tables and columns. SQL mode covers the full workbook, so include an explicit date predicate when needed. A dashboard edit changes the current simulation only.
- **Tools and reuse.** Codex assisted with research, implementation, copy and testing. Python with openpyxl read the supplied export. SQLite performed reconciliation. ReportLab generated the PDF. Poppler rendered the pages for visual checks. A Chromium browser and Playwright tested the local file. The product has no paid runtime dependency or per-question API cost. Library notices are embedded in the HTML.
- **Verification.** The historical people counts, attendance intersection, unit costs, budget version change and forecast arithmetic were checked against the workbook. Browser tests covered creating a confirmed analyst task, editing a booking count, a change from Stop to Scale, saving and reloading, cutoff filtering and a question the data cannot answer. Final PDF page count and layout were checked separately.
- **Limits.** The offline semantic analyst supports a bounded range of questions and can misunderstand ambiguous wording. Responses display scope and cutoff so reviewers can catch a mismatch. The simulation uses aggregate counts, assumes sufficiently distinct audiences and extrapolates pilot performance to uncontacted people. It cannot prove channel incrementality, diagnose motives or guarantee capacity at a particular hour. The file has single-browser storage, with no shared multi-user backend. Private browsing or clearing site data can remove edits.

