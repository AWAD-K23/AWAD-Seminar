# Seminar rubric evidence audit

Audit date: 2026-11-29. PASS means the cited evidence establishes the stated item; FAIL means the item is currently unmet; UNVERIFIED means the evidence is incomplete or depends on a later human or lecturer action. These statuses do not assign marks. The [current Classroom assignment](https://classroom.google.com/c/ODg2MTU1OTQ4NDc0/a/ODk4OTA4NDI0NTUx/details) and its [attached rubric](https://drive.google.com/file/d/1F3DQ0tjuXOuzCmrQ4Z9iqS05n7h_M62j/view) are authoritative; `RUBRIC.md` is a historical copy.

## Course source coverage

| Source | Coverage |
| --- | --- |
| Current Classroom seminar assignment, course `886155948474`, assignment `898908424551` | Read; required artifacts, deadlines, talk conditions, and administrative penalties checked. [Assignment](https://classroom.google.com/c/ODg2MTU1OTQ4NDc0/a/ODk4OTA4NDI0NTUx/details). |
| Current attached seminar brief and rubric, Drive file `1F3DQ0tjuXOuzCmrQ4Z9iqS05n7h_M62j` | Read; six criteria and submission requirements transcribed into this audit. [Brief/rubric](https://drive.google.com/file/d/1F3DQ0tjuXOuzCmrQ4Z9iqS05n7h_M62j/view). |
| Classroom announcements through 2026-11-26 | Read; latest schedule corrections checked. Current submission due date is 2026-12-30 22:00 ICT; live-vote cutoff is a separate earlier date. |
| Team topic registration spreadsheet, `1PE-Y-SbEwu7D15L3LdB2D8x0SSqZ2oAnlkMwsInF2i4` | Read; the registered question still names 25 packages and multiple attack types, unlike the completed one-helper experiment. [Registration sheet](https://docs.google.com/spreadsheets/d/1PE-Y-SbEwu7D15L3LdB2D8x0SSqZ2oAnlkMwsInF2i4/edit). |
| Local course slide exports, Sessions 6–8 | Read for security, quality-gate, and packaging context. They do not define this seminar's scoring; no more specific prior seminar lesson was found. |
| Local historical `docs/RUBRIC.md` and `docs/SELECTED_TOPIC.md` | Present and read as project history; current Classroom sources take precedence. |

## Rubric criteria

| Requirement | Status | Evidence or remaining check |
| --- | --- | --- |
| One question, change, metrics and units | PASS | [Report: research question](../REPORT.md#research-question) names the policies, leak count, milliseconds and approval-command count. |
| Baseline and change differ in one thing; fixed conditions stated | PASS | [Report: setup](../REPORT.md#setup-and-comparison); [runner](../scripts/measure.js) creates the same test dependency and changes the helper approval. |
| Fresh clone, documented steps, one measurement command | PASS | [README](../README.md#setup-and-measurement); [fresh-clone logs](../results/measurement-AgO6hZ/summary.json). A team member reports a successful clone and run; that separate run's logs were not supplied for this audit. |
| Reproduction compared with reported spread | PASS for saved clone evidence | Both saved fresh-clone medians are within the primary ranges, and each set's individual values are disclosed within its own reported spread. Some later-set endpoints extend outside the primary ranges; this is timing variation, not a confirmed violation because the rubric does not require an entire later min–max range to fit inside the primary range. No run was excluded or any range widened. A future lecturer run has not occurred. |
| At least five runs, medians and spread | PASS | The [primary summary](../results/measurement-Z1UmGj/summary.json) and ten individual run files: five valid runs per policy with median, minimum and maximum. |
| Every reported report and slide measurement traceable | PASS | The [measurement inventory](#number-by-number-measurement-trace) maps every reported benchmark number to individual logs, fixture definitions or explicit arithmetic. The current PDF has 17 pages (cover plus 16 content slides). |
| Change, size, cost, when not to use, limitations | PASS | [Results](../REPORT.md#results), [re-approval check](../REPORT.md#esbuild-re-approval-check), and [recommendation and limits](../REPORT.md#recommendation-and-limits) distinguish the scenario time from policy overhead and disclose the modeled upgrade. |
| Recording accessible and within eight minutes | PASS | [Talk link](../TALK.md) opened in YouTube and shows a 7:56 duration, within the eight-minute limit. Timestamped captions were checked; access was not blocked by sign-in. |
| All three members present | PASS (team-confirmed) | The team confirms all 3/3 members present and contribute. This is a team attestation; speaker identity was not independently confirmed frame by frame. |
| Talk opens with question, shows measurement or log, states headline with unit and spread, ends with recommendation | PASS (caption and team evidence) | Timestamped captions show the question at 0:18, command/log at 5:46–6:20, result at 6:13–6:28 and 7:31, and recommendation at 7:39. The team confirms the displayed figures are readable. Full frame-by-frame review was not performed. |
| Slide numbers readable | PASS | The exported 17-page PDF was rendered as a contact sheet and the updated policy-code slide inspected at full size. The team also confirms figures shown in the recording are readable. |
| Tool version/date/status/API facts | PASS for checked npm and Node claims | [Official-source inventory](#official-source-fact-check) covers the submission-facing report and slides. The report now cites the official Node.js release; the Keyv statement is supported by Socket's incident investigation. Automated-runner port labels and other presentation corrections are tracked below. |
| AI tool, task, changed/rejected entries and caught error | PASS | [AI-LOG.md](../AI-LOG.md), especially install-script policies: the registry identity mismatch was noticed and corrected. |

## Measurement trace and timing investigation

Each set has five valid runs per policy, five name-only leaks, no pinned leaks, successful builds, and re-approval records showing 0 versus 1 command and successful pre-approval builds. The 27 dependency paths and versions in each set's first baseline lockfile match across all four sets; each set's summary also reports matching dependencies across its ten runs. Values below were recomputed from the individual `*-run-*.json` files, not inferred from summaries. Times are milliseconds; ranges are each set's observed minimum–maximum, not pooled or widened.

| Set | Name-only median (range) | Pinned median (range) | Evidence |
| --- | --- | --- | --- |
| Primary | 8312.48 (7493.17–13168.78) | 5295.59 (5157.32–5946.79) | [Z1UmGj](../results/measurement-Z1UmGj/) |
| Existing-workspace rerun | 9951.40 (8983.53–14051.08) | 6976.20 (6696.84–8078.00) | [oJk235](../results/measurement-oJk235/) |
| Fresh public clone | 7753.24 (7537.33–8258.35) | 5396.30 (4904.10–5985.05) | [AgO6hZ](../results/measurement-AgO6hZ/) |
| Clean-copy setup check | 8614.08 (7676.88–10550.29) | 5745.24 (5259.52–7790.92) | [fBa4yi](../results/measurement-fBa4yi/) |

The report's primary, rerun, fresh-clone and clean-copy values match these records. The slide values match the primary, rerun and fresh-clone medians, ranges, leak counts and rounded differences; 3016.89, 2335.85 and 7221.99 ms round to 3017, 2336 and 7222 ms. The 2000 ms fixture delay is defined in the fixture, not estimated from elapsed measurements. Re-approval counts and build outcomes match the separate raw records.

### Number-by-number measurement trace

PDF page numbers below refer to the current export: physical pages include the cover, and the duplicated reproduction slide has been removed. Experiment figures in the report refer to the primary, rerun, clone and clean-copy rows above; individual files are named `baseline-run-1.json` through `baseline-run-5.json`, and likewise for `pinned`.

| Report / PDF figure | Value and source |
| --- | --- |
| Five runs per policy; five baseline leaks and zero pinned | Every set's ten individual files: `valid`, `secretsLeaked`, install/build status; the primary is [Z1UmGj](../results/measurement-Z1UmGj/). |
| PDF p. 12: 100% vs 0% leaks; 0% vs 100% blocked | Five out of five and zero out of five from the primary files; lifecycle messages show baseline helper execution and pinned helper blocking. Percentages are the corresponding counts divided by five, not independent attack types. |
| PDF p. 13: primary median 8312.48/5295.59, minimum 7493.17/5157.32, maximum 13168.78/5946.79 ms | Median/minimum/maximum recalculated from the ten primary `durationMs` entries; rounded slide labels are 8312/5296, 7493/5157 and 13169/5947 ms. |
| PDF p. 13: differences approximately 3017, 2336, 7222 ms | Arithmetic from the respective medians, minima and maxima above: 3016.89, 2335.85, 7221.99 ms, rounded. The min/max differences are differences of extremes, not paired-run differences. |
| PDF p. 14: rerun median 9951.40/6976.20; clone median 7753.24/5396.30 ms; 5/5 vs 0/5 leaks | [oJk235](../results/measurement-oJk235/) and [AgO6hZ](../results/measurement-AgO6hZ/) individual logs. The report additionally gives their exact min/max in the table above. |
| Report: clean-copy median 8614.08/5745.24 and ranges 7676.88–10550.29/5259.52–7790.92 ms; 5/5 vs 0/5 leaks | [fBa4yi](../results/measurement-fBa4yi/) individual logs; clean-copy setup result, not the primary result. |
| PDF p. 17 and report: 0 vs 1 approval commands; pre-approval builds succeed | Each set's `reapproval-baseline.json` and `reapproval-pinned.json`: `approvalCommands`, process exit codes, and saved pinned policy. The pinned after-approval build also exits 0. |
| PDF pp. 9 and 13: 2 seconds / 2000 ms | [Fixture](../mock-registry/fixtures/helper-pkg-1.0.1/simulate-leak.js) contains two 1000 ms waits. This is a configured delay, not a measured elapsed-time result. |
| PDF pp. 7–11: helper 1.0.0/1.0.1, esbuild 0.28.2, Node 26.12.1 and npm 12.2.2; local test sequence | Manifests, [runner](../scripts/measure.js), and version/lockfile/install fields in the individual logs. The policy-code example now shows the exact helper version; the local-service diagram is annotated that automated ports are dynamic and fixed labels refer to manual mode. |

The other visible numbers in the PDF are incident dates/counts, package or release versions, IDs, page numbering and the historical proposed package count; these are not benchmark results. They are handled as source, manifest or historical facts, rather than fabricated measurement logs.

### Official-source fact check

Checked 2026-11-29 against the submission-facing report and PDF. Local manifests and raw logs substantiate what was actually installed and executed; official documentation substantiates how the external tools work.

| Fact | Source and result |
| --- | --- |
| npm 12.0.0 release date and default dependency-script blocking | [npm 12.0.0 release notes](https://github.com/npm/cli/releases/tag/v12.0.0): 2026-07-08 and opt-in dependency lifecycle scripts. |
| npm 12.2.2 existence, approve/list commands, exact-version and name-only approvals | [npm 12.2.2 release](https://github.com/npm/cli/releases/tag/v12.2.2) and [version-specific install-scripts documentation](https://github.com/npm/cli/blob/v12.2.2/docs/lib/content/commands/npm-install-scripts.md). |
| Node 26.12.1 exists; this was the recorded runtime | [Node release](https://nodejs.org/en/blog/release/v26.12.1/) and the saved run fields. |
| TanStack 2026-05-11, 84 malicious versions, 42 packages, prepare hook and credential collection | [TanStack's postmortem](https://tanstack.com/blog/npm-supply-chain-compromise-postmortem). |
| Axios 2026-03-31 and plain-crypto-js 4.2.1 RAT | [Axios maintainer's postmortem](https://github.com/axios/axios/issues/10636); [JFrog's original analysis](https://research.jfrog.com/post/axios-compromise/) describes the postinstall hook. |
| Red Hat/Miasma 2026-06-01, preinstall and index.js | [Wiz's incident investigation](https://threats.wiz.io/all-incidents/miasma-supply-chain-compromise-in-redhat-npm-packages), the original investigator's analysis. |
| Keyv / Cacheable 2026-08-04, preinstall and credential collection | [Socket's original investigation](https://socket.dev/blog/popular-npm-packages-in-the-keyv-and-cacheable-namespaces-compromised-in-active-supply-chain). The investigation describes compromised packages being republished into other packages; the slide wording about spread into downstream packages is supported. The name “ChainDrop” is used by other incident analyses, not by this Socket citation. |
| React/Vite, esbuild, sharp and husky versions and the helper policy used in the experiment | [Sample manifest](../sample-app/package.json), registry source lockfile and actual per-run lockfiles; the locally created helper is an experiment fixture rather than an external package claim. |

The investigators' incident reports are primary research sources, rather than official documentation of npm itself. Their incident dates are separate from the rubric's tool-version/API claims. Historical proposal documents contain superseded commands and assumptions; the submission README and report identify them as historical rather than evidence of the implemented workload.

The rerun's pinned range is entirely above the primary pinned range; the fresh-clone pinned range extends below and above it. The saved summaries agree on Node v26.12.1, npm 12.2.2, Windows and x64. They do not record host load, background processes or resource contention. Therefore the cause is unknown; no run has been excluded and no range has been combined. The grading rubric says a grading run that disagrees beyond the reported spread is scored as observed by the lecturer.

## Submission and human gates

| Requirement | Status | Evidence or remaining check |
| --- | --- | --- |
| Public repository | PASS | GitHub identifies `AWAD-K23/AWAD-Seminar` as public. This audit and the self-assessment update are on the remote PR branch `docs/seminar-rubric-evidence`. |
| Report first-line repository link | PASS | [REPORT.md](../REPORT.md) first line. |
| Report at most three pages | UNVERIFIED after final source citation | The prior version rendered as two A4 pages in Arial 9.5 pt with 14 mm margins. The current report is 1,256 words and adds one short Node.js source sentence; a final re-render could not be completed because headless Edge was denied access in this environment. Verify the current print/PDF output before packaging. |
| README, scripts, raw results, report, slides, talk link and AI log present | PASS | Files exist in this working tree; [README](../README.md) identifies the paths. Recording accessibility is a separate check above. |
| Self-assessment has all six marks, evidence and total | PASS (team-agreed self-assessment) | [Self-assessment](../SELF_ASSESSMENT_REPORT.md) records all six team-agreed marks, criterion evidence and the 100/100 total. The stated ZIP filename follows the agreed total; lecturer-awarded marks are not claimed. |
| ZIP includes `.git`, required artifacts and agreed total in name | UNVERIFIED | No final submission ZIP was found in the repository during this audit. It may exist elsewhere. |
| Topic registered before submission | PASS with scope mismatch to reconcile | The current registration spreadsheet has the team's topic row. It still describes a 25-package build and multiple simulated attacks; the completed study tests one helper package and one attack pattern. Update the registered question or record the narrowed scope before turn-in. |
| Classroom submission and optional vote post | UNVERIFIED | Submission/post status was not checked. The final deadline is December 30 at 22:00 ICT; the November 29 at 22:00 ICT submission-and-post cutoff applies to the live vote. |
| Red-team issue filed by applicable deadline | UNVERIFIED | Pairing and issue depend on the submission round; failing to file costs 10 points under the current rubric. |

## Known presentation correction

The native deck and local PDF were corrected: the question now asks about full scenario time and approval-command count; exact helper version `1.0.1` is shown; the local-service diagram explains that automated ports are dynamic and fixed labels describe manual mode; a duplicate reproduction slide was removed; and page numbering was synchronized. The Keyv propagation wording is supported by its cited investigation, correcting an earlier audit error. The recording was opened and its 7:56 duration and timestamped captions were checked. The team confirms all three members presented and that figures are readable. Speaker identity and frame-by-frame legibility were not independently verified. The recording predates the latest PDF export; compare the final packaged PDF with the recording before submission if the slides changed.
