# [Kimai](https://www.kimai.org) regression-test report: measured run, method and limits

**Bottom line.** A fleet of 6 Claude Code instances (Sonnet 5.5), equipped with the
qa-signoff Pro skills package, wrote 55 passing Playwright specs from Kimai's 350-test-case QA
backlog in a 1.8-hour run, after 91 minutes of preparation. Against a Playwright agency, that is
8.2× faster and 6–11× cheaper for those 55 test cases ([section 2](#2-measured-run-55-landed-test-cases)).

For the whole backlog the estimate is 4.4× faster and 3.3× cheaper:
43 hours and €2,155, with human prompting, review and unblocking included, against 191 hours, or
24 working days, and €5,100–9,300. Most of the 43 hours is human work: 32 hours to unblock the
17% of test cases the agents cannot finish. The 55 specs pass on all 98 tracked runs.

> <br>
> ✅ Test results in this report were obtained with the
> <a href="https://go.ivanrublev.com/get-qa-signoff-pro-gh-rp">QA Signoff Pro</a> skills package.
> <br><br>

| Question | Answer | Evidence |
|---|---|---|
| How fast? | Measured, 55 landed test cases: 3.7 hours against 30.0 hours by hand. Estimate, all 350: 43.3 hours (42.2–44.4) against 191 hours by hand | [section 2](#2-measured-run-55-landed-test-cases), [section 3](#3-estimate-speed-for-350-test-cases) |
| Do the tests pass? | All 98 tracked test cases pass (55 distinct test cases, 43 run on two projects, 12 on one). Two of them pass partially: the HTTPS-only TC-SEC-004 check is skipped because the environment runs over HTTP | [execution report](qa-signoff-pro/2026-10-05T16-08-45P0200/test-execution-report-2026-10-05T16-08-45P0200.md) |
| What does it cost? | Measured, 55 landed test cases: €134 against €800–1,460 for an agency or €1,641 of QA engineer time. Estimate, all 350: about €2,155 against €10,400 of human time | [section 2](#2-measured-run-55-landed-test-cases), [section 4](#4-estimate-cost-for-350-test-cases) |

---

## 1. What was built

Suite snapshot, 5 October 2026: 350 test cases (`test-cases/TC-*.md`), each mapped to one
Playwright spec. 55 landed, 11 blocked, 284 open. The landed specs hold 55 files, 3,145 lines and 70
`test()` blocks, which is 57 lines per test case. Roles: super admin, regular user and no-login.
Each runs on Desktop Chrome and iPhone 13, so six Playwright projects.

Regression tracking: the `/run-qa-tests` skill from the
[QA Signoff Pro](https://go.ivanrublev.com/get-qa-signoff-pro-gh-rp) package runs the suite and writes one
row per test case and project into [`tracking.csv`](qa-signoff-pro/tracking.csv) (pass,
PASS_PARTIAL, fail, flaky). It flags test cases whose criteria hash changed (needs
re-automation), orphaned or missing specs, and regressions (failed after passing).

The run took 6.1 minutes in total (~2.7 s per test block): 134 test blocks passed.
A test file holds one or more test blocks.

The skill writes the execution report with the quality gates, plus log files in text and JSON
formats.

The full output list:

- [`tracking.csv`](qa-signoff-pro/tracking.csv)
- [`2026-10-05T16-08-45P0200/test-execution-report-2026-10-05T16-08-45P0200.md`](qa-signoff-pro/2026-10-05T16-08-45P0200/test-execution-report-2026-10-05T16-08-45P0200.md)
- [`2026-10-05T16-08-45P0200/pw-full-2026-10-05T16-08-45P0200.log`](qa-signoff-pro/2026-10-05T16-08-45P0200/pw-full-2026-10-05T16-08-45P0200.log)
- [`2026-10-05T16-08-45P0200/results-2026-10-05T16-08-45P0200.json`](qa-signoff-pro/2026-10-05T16-08-45P0200/results-2026-10-05T16-08-45P0200.json)

| Latest full run, 2026-10-05 16:08, 98 tracked test cases (distinct test case × project) | Value |
|---|---|
| Pass rate gate (≥80%) | Passed, 100.0% |
| Re-automation, orphan, missing, misplaced, regression gates | Passed, all 0 |
| Passed | 98 (96 pass, 2 PASS_PARTIAL) |
| Failed | 0 |
| Flaky | 0 |
| Skipped, tracked as PASS_PARTIAL | 2 test blocks (environment runs over HTTP) |

## 2. Measured run: 55 landed test cases

The run of 4 October 2026 processed 66 of the 350 test cases: 55 landed as passing specs and 11
blocked. The other 284 were not attempted. Sections 3 and 4 extrapolate this run to the whole backlog.

| | Agent fleet, Kaizero | QA Engineer (Bons rate) | Playwright agency (Poland) |
|---|---|---|---|
| Hours | 3.7 h: 1.85 h preparation, 1.81 h run | 30.0 h | 30.0 h |
| Cost | €134: €116 tokens, €18 prompting | €1,641 | €800–1,460 |
| **Fleet speed-up** | | **8.2×** | **8.2×** |
| **Fleet cost advantage** | | **12×** | **6–11×** |

**Fleet hours.** Preparation took 91 min of agent time and 20 min of human prompting and review
(1.85 h). The run took 108.5 min (1.81 h). Preparation covers all 350 test cases and is charged
in full to these 55.

**Fleet cost.** The run day cost at most $73.24 in tokens, which includes any other session that
day, and preparation cost $57.58. Together $130.82, or €116 at 1.1269 dollars per euro. The tokens
include the attempts on the 11 blocked test cases. Prompting is 20 min at €54.71/h (€18).

**By hand.** 0.55 h per test case (Bons rate, see the method in section 3), so 30.0 h for 55
test cases, or €1,641 at €54.71/h. The agency column takes the same 30.0 h at $30 to $55 per
hour (€26.60 to €48.80), as in section 4.

**Scope.** The figures count what the agents did alone. Human work on the blocked test cases is
not included, which is why the ratios are higher than the 4.4× and 3.3× of sections 3 and 4.
Those include the estimated human unblocking for the whole backlog. Run time, preparation time
and tokens are measured. The by-hand column is a model, because no human wrote these tests.

## 3. Estimate: speed for 350 test cases

| | Agent fleet, Kaizero | QA Engineer (Bons rate) |
|---|---|---|
| Preparation: spec, test cases, review, fixes | 1h 31m agents, 20 min human prompting and review | not counted |
| Unblocking 17% of test cases (about 58), human | 31.8 h | – |
| Writing tests for 350 test cases | 9.6 h (8.5–10.8), up to 6 agents in parallel | 190.9 h |
| **Total elapsed** | **43.3 h (42.2–44.4)** | **190.9 h, 24 working days** |
| **Fleet speed-up** | | **4.3–4.5×** |

**Preparation, measured.** Crawl and QA spec 10 min (6M tokens, $2.17). 212 then 350 test cases
from the spec 8 min (2M, $1.57). Review against the spec and the app code 1 h (160M, $42.29). Fixes
from the review 13 min (38M, $11.55). Total 91 min, 206M tokens, $57.58. A human adds 20 min of
prompting and output assessment on top; manual fixing is not counted.

**Fleet run, measured.** 4 October 2026, 10:07–11:55 (108.5 min), 73 Claude Code sessions, peak 6 concurrent agents,
average 4.9. 66 of 350 test cases processed: 55 landed, 11 blocked. Wall-clock time 1.64 min per
test case. Agent time 8.1 min per test case, median 6.2 min for the session that did the
work.

**Estimate for the backlog.** Resample the 66 measured test cases 20,000 times, draw 284, sum.
The remaining 284 test cases take a mean 7.78 h (95% CI 6.74–8.96 h). With the 1.81 h observed,
the whole backlog takes 9.59 h (95% CI 8.54–10.77 h). About 17% of test cases (11 of 66) block
and need a human.

**Unblocking, estimated.** 11 of 66 is 16.7%, and 16.7% of 350 is about 58 test cases. A human
who takes over a blocked test case writes its test, which costs the QA engineer rate of 0.55 h
per test case (190.9 h for 350 test cases). That is 31.8 h, added to the fleet total. The
agents could not finish these test cases, so they are probably harder than average and 31.8 h is
a lower bound.

**How the human figures are built.**

- **QA Engineer (Bons rate).** Bons et al. measured 6 hours to create 11 replayable Selenium IDE
  scripts for a web app in an industrial case [[1]](#ref-1). That is 0.55 h per script, 190.9 h for
  350.

### Parallel against sequential, measured

The 73 sessions add up to 533 minutes (8.9 h) of agent
time, from the first and last timestamp of each session log. The fleet finished them in 108.5
minutes of wall-clock time, 4.9× faster than the same sessions run one after another. That matches
the average of 4.9 agents at once. Per test case: 8.1 min sequential against 1.64 min parallel.
For 350 test cases: about 47 h sequential against 9.6 h parallel. The sequential figure assumes
each session takes as long alone as it took in the fleet.

## 4. Estimate: cost for 350 test cases

| | Agent fleet | QA Engineer (Germany) | Playwright agency (Poland) | Crowd testing agency (Germany) |
|---|---|---|---|---|
| Hours | 43.3 elapsed | 190.9 (Bons rate) | 190.9 | 116.7 tester-hours, elapsed not published |
| Cost at median €54.71/h | €2,155 (€396 tokens, €18 prompting, €1,741 unblocking) | €10,445 | €5,100–9,300 | €14,350–19,250 |
| Cost range, 10th–90th percentile | | €8,090–13,491 | | |
| Fleet cost advantage at median | | 4.8× | 2.4–4.3× | 6.7–8.9× |

**Agents.** ccusage [[2]](#ref-2) priced the fleet run day at $73.24 for 183.4M tokens, which
includes the fleet run and any other session that day. That is an upper bound of $1.11 per test
case. For 350 test cases: $388. With $57.58 of preparation: $446, or €396 at the ECB rate of
1.1269 dollars per euro on 6 October 2026 [[3]](#ref-3).

**Humans.** €54.71 per hour: the German P5 Specialist median salary of €99,800 [[4]](#ref-4) over a
COCOMO II staff-year of 1,824 hours (12 person-months at 152 hours) [[5]](#ref-5). The 10th and 90th
percentiles, €77,300 and €128,900, give €42.38 and €70.67 per hour. The salary excludes employer
social contributions, so the human costs are a lower bound.

**Playwright agency, Poland.** Eastern European agencies charge $30 to $55 per hour for Playwright
work [[6]](#ref-6), which is €26.60 to €48.80 at 1.1269 dollars per euro. The column applies the
Bons rate of 190.9 hours. The hourly band is a vendor blog figure, not a quote.

**RapidUsertests.** A Berlin crowd-testing provider [[7]](#ref-7). A 20-minute unmoderated test
costs €55 per tester, or €41 per tester with a credit pack. It charges per 20-minute slot, so a
shorter test case still costs a full slot. The column assumes one tester and one 20-minute test
per test case: 350 × €41 = €14,350 to 350 × €55 = €19,250, and 116.7 tester-hours. The prices
are for usability tests, so the column is an assumption, not a quote for regression testing.

The fleet cost includes 20 minutes of human prompting and output review at €54.71/h (€18) and 31.8
hours of human work on blocked test cases (€1,741). It excludes manual fixing of agent-written
tests.

## 5. Limits

- The 66 measured test cases were P0-heavy. The remaining 284 hold fewer journey-level test
  cases (3.5% against 9%), so the estimate holds only if the mix stays similar.
- The human rates come from one study of a different technology, Selenium IDE (Bons), not
  Playwright. It did not measure review or maintenance of the tests.
- No human wrote tests for the test cases in this backlog. The QA Engineer column is a model
  estimate, not measurements. The fleet column is measurements plus a bootstrap.
- The 55-test-case figures in section 2 count the agents alone and leave out the 11 blocked
  test cases. The by-hand column is a model.
- All 98 tracked test cases pass, but 2 pass only partially. 295 test
  cases have no spec yet (284 open, 11 blocked), so the pass rate covers 55 of 350 test
  cases.

## References

1. <a id="ref-1"></a>Bons et al., "Scripted and scriptless GUI testing for web applications: An
   industrial case", Information and Software Technology 158 (2023) 107172.
   <https://www.sciencedirect.com/science/article/pii/S0950584923000265>, open copy
   <https://zenodo.org/records/20763905>. 6 h for 11 scripts (iterations of 2 h and 4 h). Read from
   the full text, section 4.1.
2. <a id="ref-2"></a>ccusage 20.0.26. <https://github.com/ryoppippi/ccusage>. Token counts and cost
   from the Claude Code session logs.
3. <a id="ref-3"></a>European Central Bank, "Euro foreign exchange reference rates", 6 October
   2026. <https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html>.
4. <a id="ref-4"></a>Ravio, "Compensation explorer", Germany, level P5 Specialist, percentiles 10th
   €77,300, 25th €87,300, 50th €99,800, 75th €114,100, 90th €128,900.
   <https://app.ravio.com/explore/compensation>. Checked 5 October 2026. The page needs a login.
5. <a id="ref-5"></a>Barry Boehm et al., *COCOMO II Model Definition Manual*, version 2.1, 2000, §3:
   152 hours per person-month.
   <https://www.rose-hulman.edu/class/csse/csse372/201410/Homework/CII_modelman2000.pdf>.
6. <a id="ref-6"></a>DeviQA, "How much does Playwright test automation actually cost? In-house vs.
   outsourced".
   <https://www.deviqa.com/blog/how-much-does-playwright-test-automation-actually-cost-in-house-vs-outsourced-full-breakdown/>.
   Eastern European agencies at $30 to $55 per hour. Vendor blog, not a quote.
7. <a id="ref-7"></a>RapidUsertests, "Pricing". <https://rapidusertests.com/en/pricing/>. 20-minute
   unmoderated test from €55 per tester, from €41 per tester with credits.

---

7 October 2026, Ivan Rublev https://ivanrublev.com
