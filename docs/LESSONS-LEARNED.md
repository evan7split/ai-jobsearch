# Lessons learned and fix log

ai-jobsearch v0.2.0 shipped with tests that all passed, and it still ranked good roles low. This page records what was wrong, how each problem was found, what changed, and what is still open. Each fix has its own issue and pull request, so the history can be checked.

**Baseline:** v0.2.0, commit `650a680` (52 tests). **Fix round started:** 2026-12-11.

## Summary

| ID | Problem | Priority | Status | Issue / PR |
| --- | --- | --- | --- | --- |
| F1 | Scope gate threw out hardware NPI roles that work with ODM partners | P1 | Fixed | #1 / #2 |
| F2 | Product and platform security roles earned no domain points | P1 | Fixed | #3 / #4 |
| F3 | Title filter dropped AI / ML hardware roles by title alone | P1 | Fixed | #5 / #6 |
| F4 | Proven only on fictional data; docs misstated CI status | P1 | In review | #7 / #8, #10 |
| F5 | Domain weights unbalanced (storage/networking 5, silicon 12) | P2 | Planned | |
| F6 | Config check misses conflicts between scope gate and domain keywords | P2 | Planned | |
| F7 | Scores bunch at the cap, forcing a manual re-rank every run | P2 | Planned | |
| F8 | Cannot run unattended: no fetch step, no schedule | P3 | Planned (design note) | |
| F9 | Cannot confirm a posting is still open; scraper sign-in risk | P3 | Planned | |
| F10 | Indeed rows arrive without descriptions or `jk=` ids | P2 (proposed) | Planned | |
| F11 | Setup's home-location list was too narrow and dropped nearby cities | P2 (proposed) | Planned | |
| F12 | Company-tier searches only run through Apify, so an Indeed-only run skips them | P3 (proposed) | Planned | |

## How the problems were found

The test suite only proved that the code did what the config said. None of these problems were code bugs. They were **config and design choices that didn't match the job market the tool was meant to search**. They came to light by comparing real search results against the roles actually worth applying to, then tracing each miss back to a single rule.

The lesson for any rules-based ranking: **passing tests on fictional data does not validate the rules.** Validation needs real inputs and a known-good answer to check against.

## Fixed

### F1: Scope gate threw out hardware NPI roles that work with ODM partners

- **Symptom:** hardware NPI program roles were capped at Stretch / Watch even when they matched the target profile.
- **Root cause:** the "Manufacturing / PCB fab / supply" sub-field counted `contract manufactur`, `mass production`, `production ramp`, `bill of materials` and `bom` as out-of-scope signals, and `title_out` matched any title containing `manufactur`. NPI programs run with ODM partners use exactly this language.
- **Change:** kept the PCB-fab signals (PCB fabrication, stack-up, HDI, impedance, panel utilization, DFM) and dropped the NPI / ODM phrases and the `manufactur` title match.
- **Before / after:**

  | Posting | Before | After |
  | --- | --- | --- |
  | Senior TPM, Hardware Manufacturing NPI (ODM partners, mass production, production ramp, BOM) | OUT: 6 out-signals vs 2 in-scope | IN |
  | PCB Program Manager (stack-up, HDI, impedance) | OUT | OUT |

- **Guard:** `test_scope_gate_keeps_npi_with_odm_partners` fails on v0.2.0 and passes now.

### F2: Product and platform security roles earned no domain points

- **Symptom:** platform-security TPM roles scored like generic roles.
- **Root cause:** `domain_families` had no security family, while `negative_families.itsec` subtracted points for IT security. The design could penalise security work, but it couldn't reward it.
- **Change:** a `security` family worth 10 points, equal to NPI, built only from product-security phrases (secure boot, root of trust, FIPS 140, attestation, trusted execution and similar). IT and endpoint security still take the penalty.
- **Before / after:** a platform-security posting at a non-tiered company scored 68 with no domain credit. It now scores 78, with `security` credited. A corporate-IT endpoint-security posting is unchanged.
- **Guard:** `test_platform_security_earns_domain_points`.

### F3: Title filter dropped AI / ML hardware roles by title alone

- **Symptom:** "TPM, Machine Learning Hardware" was treated as an ML-software role.
- **Root cause:** `title_out` for "AI-ML platform / model programs" matched `machine learning` and `ai platform` anywhere in a title.
- **Change:** the pattern now needs an ML / AI word followed by platform, infrastructure, engineer or model, and it is skipped when the title names hardware, silicon, an ASIC, a chip or a board.
- **Before / after:**

  | Title | Before | After |
  | --- | --- | --- |
  | Senior TPM, Machine Learning Hardware | OUT | IN |
  | Senior TPM, ML Platform (model training, serving, LLM pipelines) | OUT | OUT |

- **Guard:** `test_ai_hardware_titles_pass_the_title_filter`.

## In progress

### F4: Proven only on fictional data; docs misstated CI status

- **Symptom:** the README said the skills had never run in a live session, and LIMITS said CI "has not run yet". In fact CI had been passing since 2026-10-28.
- **Lesson:** status claims in docs drift unless something checks them. A CI badge reports itself; a sentence doesn't.
- **Done:** CI badge, accurate test count and CI description (PR #8).
- **Live run (2026-12-11):** the owner installed the plugin in Claude Code and ran `setup-workspace` and `job-search` on a real search, Indeed only. Setup asked about gaps instead of guessing, and its config passed `check`. The search ran end to end: 11 rows, 6 filtered, 5 ranked, and a dashboard that displayed correctly in Chrome. The skill read 5 descriptions and made two reasoned score adjustments. LIMITS, INSTRUCTIONS and the README now say what was and wasn't exercised (PR #10).
- **What the run found:**
  - The install reported success on Claude Code 2.1.76 but the plugin failed to load. After updating to 2.1.341 it worked. The docs now give the exact commands and this finding, without claiming a minimum version nobody has tested.
  - A test folder inside your own workspace picks up your own `CLAUDE.md`. The docs now say to test from a clean folder.
  - Three source and setup problems, logged as F10 to F12 below.
- **Lesson:** a live run is cheap compared with what it finds. Four of the problems above could not show up in tests on fictional data.

## Planned, with the reason for the order

- **F5 (P2): weight balance.** The ranking is usable as it stands. Rebalancing needs the F4 live run first, so the change can be judged on real postings instead of guesses.
- **F6 (P2): config conflict check.** `check` already catches a company that is both tiered and excluded. It doesn't catch an out-phrase that cancels a domain keyword, which is how F1 went unnoticed. This is worth adding, but it guards the next mistake, not a current one.
- **F7 (P2): scores bunch at the cap.** This is documented in LIMITS. A tie-break (freshness, then title match) is cheap, but it changes the order users see, so it comes after F5.
- **F8 (P3): unattended runs.** This needs a fetch step plus a scheduled job, which is a design change, not a fix. It's recorded as a design note so it isn't lost.
- **F9 (P3): open-posting check and scraper sign-in.** Job pages often block fetching, so liveness stays a documented limit. A warning about scrapers that ask for a sign-in cookie goes into the setup instructions.
- **F10 (P2, proposed): Indeed rows without descriptions or ids.** The Indeed connector returned shortened links without the `jk=` id and no description text. The skill's sanity check flagged the run as low confidence, which is the right call, but without the id the same posting can't be recognised on the next run. A fix is to fetch each posting's details by id where the connector allows it, and to say so in the dashboard footer when it can't.
- **F11 (P2, proposed): home locations too narrow.** Setup wrote the Bay Area locations the user named, and the search then dropped Burlingame and Belmont. The skill noticed, added 17 cities and re-ran. Setup should offer the surrounding cities for a metro area up front instead of relying on the search to catch it.
- **F12 (P3, proposed): tier searches need Apify.** The company-tier searches only run through the Apify sources. An Indeed-only run silently skips them. At minimum the run summary should say they were skipped; the run footer already lists the unavailable sources.
