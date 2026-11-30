# Official-source monitoring - 30 November 2026

Retrieval: 30 November UTC and Australia/Adelaide. Fresh main f4eec2644b7a9c400be140283af5c903a99835a5 and open [PR 16](https://github.com/kiiiiiingdom/Australian-firearms-licensing-backlog-tracker/pull/16) head 791660a34027e4121db6111766446ba46c7a5a17 were independently checked as dual deduplication baselines. Contribution guidance, evidence template, methodology, staffing definitions and current generator/check requirements were reviewed. Existing commits, rows and evidence are preserved.

## New original VIC processing table

The [original Victoria Police page](https://www.police.vic.gov.au/firearms-licensing) is explicitly updated 30 November. New licences are processing 28 July 2026 applications; renewals 04 September; online PTA 16 November; manual PTA 16 November; imports 18 November. Five stable series/date/source keys are absent from main and the pending PR. A unique minimal extract is saved before appending the five rows. Coinciding current PTA dates do not collapse the two channels; the national PTA comparator remains online.

Against the immediately preceding preserved 23 November snapshot, all five intervals cover seven real calendar days:

| Series | Prior date | Current date | Advance (days) | Current lag (days) | Speed ratio | Lag change (days) |
|---|---|---|---:|---:|---:|---:|
| New licence | 2026-07-20 | 2026-07-28 | 8 | 125 | 1.1429 | -1 |
| Renewal | 2026-08-28 | 2026-09-04 | 7 | 87 | 1.0000 | 0 |
| Online PTA | 2026-11-06 | 2026-11-16 | 10 | 14 | 1.4286 | -3 |
| Manual PTA | 2026-11-09 | 2026-11-16 | 7 | 14 | 1.0000 | 0 |
| Imports | 2026-11-06 | 2026-11-18 | 12 | 12 | 1.7143 | -5 |

These calculations concern the published indicative processing-date frontier, not completed volumes, oldest cases, individual waiting times, first-letter timing or staff efficiency. No interval-specific cause is given. The separate up-to-28-days PTA advisory is not relabelled a mean or guarantee, and complex/suitability cases can take longer. Official metric/update dates remain separate from retrieval; missing snapshots are not interpolated.

Totals become 211 observations + 28 staffing = 239 records across 22 existing hosts. All 206 earlier observations, 28 staffing rows and 113 tracked evidence files are preserved. The Victoria Police host count becomes 44. Existing pending/document-specific reuse review remains explicit; only necessary factual cells and original summaries are preserved, without whole pages/PDFs, images, signatures or private details.

## Other official monitoring and exclusions

SA original status remains updated 27 November: new 28 April, renewal 29 October, PTA 12 October, already in PR 16. QLD original ONLINE means remain as at 22 November, 19 weeks new and 26 days PTA, with the existing future WAO/online-verification outage on 8-9 December; no timezone, back-office shutdown or deadline extension is inferred. NSW monthly index still links September/August/July and its Registry pressure/TOLA statement is unchanged. NT firearms/weapons service/legal and future NFR context add no newly established quantitative point. WA licensing remains updated 13 November with the Cannington-office holiday notice; unrelated daily news does not date licensing statistics.

TAS NFR retains a September-only update and expected 2028 completion; the original bill record remains updated 19 November, with Council third reading on that date and blank assent/Act fields. ACT A2026-19 still distinguishes 9 November 2026 commencement of sections 1-2 from 9 November 2027 for the remainder; the Public Safety bill remains before the Assembly and Registry appointment guidance is unchanged. Register/footer refreshes are not statutory or statistical events.

The original SA disclosure index, QPS Weapons News, NSW Registry and QAO follow-up pages were checked alongside focused official police/government/parliament/audit workforce and reform searches across all eight jurisdictions. No further independently verified substantive point was established for this append. Search snippets, unanswered requests, third-party submissions, whole-agency workforce and programme/ICT finance are not converted into exact licensing-unit staff counts or performance rankings. This is not a claim of exhaustive government non-publication. Previously blocked SAPOL PDF, NSW question/budget, Council-PDF and robots leads were not retried or bypassed; SA 16 October and unrecovered intermediate snapshots stay excluded.

## Validation and publication scope

Both generators must regenerate every affected checked-in output; only actual changes are staged. Category comparisons, same-series history and eight-jurisdiction coverage remain separate, with freshness based on official dates. All required CSV/provenance, README/dashboard/history/site consistency, strict clean MkDocs, built-site and whitespace checks must pass before feature publication. The reviewed tree, commit and actual exact-head CI are recorded in the PR/private journal. No main/force push, automatic merge, source-file deletion/rename/move, rules/settings/licence change or Pages deployment.
