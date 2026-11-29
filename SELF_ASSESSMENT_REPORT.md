# Seminar self-assessment — team-agreed

Team: 23120131 - Phạm Bảo Huy, 23120135 - Trần Anh Khoa, 23120143 - Tô Thành Long

All three team members agree to claim **100/100**. This is our evidence-based self-assessment, not the lecturer's awarded mark. The limits below are disclosed as part of the study.

| Criterion | Maximum | Claimed | Evidence |
| --- | ---: | ---: | --- |
| Question and baseline | 15 | 15 | [Research question](REPORT.md#research-question), [fixed conditions and policy comparison](REPORT.md#setup-and-comparison), and [measurement runner](scripts/measure.js). The same installed `helper-pkg@1.0.1`, app, dependencies, machine, services and cold-cache procedure are used; only the helper's `allowScripts` approval differs. |
| Measurement re-runs | 30 | 30 | [One-command fresh-clone instructions](README.md#setup-and-measurement), [primary summary and individual logs](results/measurement-Z1UmGj/), [existing-workspace rerun](results/measurement-oJk235/), [fresh public-clone results](results/measurement-AgO6hZ/), and [clean-copy results](results/measurement-fBa4yi/). Each set has five valid runs per policy and reports medians and ranges. The [number-by-number trace](docs/RUBRIC_AUDIT.md#number-by-number-measurement-trace) identifies the logs or fixture behind the report and slide figures. Later timing variation is disclosed rather than excluded. |
| Findings and recommendation | 20 | 20 | [Results](REPORT.md#results) show 5/5 versus 0/5 dummy-token leaks and the install-and-build time with units and spread. The [esbuild re-approval check](REPORT.md#esbuild-re-approval-check) records 0 versus 1 approval command. [Recommendation and limits](REPORT.md#recommendation-and-limits) explain when to use pinning, when not to use it, the human review burden, and why the measured time difference is not isolated policy overhead. |
| Talk | 15 | 15 | [Unlisted recording](TALK.md) is accessible by link and lasts 7:56. The talk opens with the question (0:18), shows the measurement and logs (5:46–6:20), states the leak result and time in seconds (6:13–6:28; headline repeated at 7:31), and ends with a recommendation (7:39). The team confirms that all three members present and the displayed numbers are readable. See the [slides](SLIDES.pdf). |
| Sources and facts | 10 | 10 | [Dated official npm and Node sources](REPORT.md#sources) support the tool version and API claims. The [source inventory](docs/RUBRIC_AUDIT.md#official-source-fact-check) traces the incident and experiment facts to primary investigations, manifests and raw logs. |
| AI log | 10 | 10 | [AI-LOG.md](AI-LOG.md) records the tool, task, changes and rejected suggestions, including a real registry-identity error that was caught and corrected. |
| **Total** | **100** | **100** | Submission ZIP filename: `23120131-23120135-23120143_100.zip`. |

## What we did not manage

The experiment covers one synthetic attack repeated five times per policy and models an earlier approval instead of executing a real package upgrade. We did not independently prove outbound network isolation, measure human review time or policy-only build overhead, or test other packages, machines and operating systems. These limits define what the findings can support.
