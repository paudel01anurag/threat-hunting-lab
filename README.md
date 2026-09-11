# Threat Hunting Lab

Practice threat hunts from the [LogN Pacific Cyber Range](https://hunt.lognpacific.com).
Each one is a live Microsoft Sentinel workspace full of realistic telemetry plus a
question. The rest is log analysis.

Everything here is KQL against Sentinel and Microsoft Defender for Endpoint tables.
No dashboards, no alerts to follow, no starting point except whatever the brief
gives away.

Each hunt gets written up in four parts: the brief, what actually happened in plain
English, how the flags were found, and what was worth keeping.

---

## No answers here

The hunts are still live and the rules say not to share answers, so these are
write-ups of method rather than solutions. Nothing here will spoil a hunt for
anyone working through it.

Hostnames, addresses and domains mentioned are simulated lab infrastructure.

---

## The hunts

| # | Hunt | Scenario | Flags | Score |
|---|---|---|---|---|
| 01 | [EmberForge: Source Leak](01-emberforge-source-leak/) | Phishing → domain compromise → source code theft | 40 | 4,475 |
| 02 | [Scattered Invoice](02-scattered-invoice/) | MFA fatigue → business email compromise → wire fraud | 30 | 2,335 |
| 03 | [Signals Before the Noise](03-signals-before-the-noise/) | Exposed RDP → malware hidden inside a legitimate service | 28 | 2,490 |

Endpoint malware, cloud identity fraud, and an externally-facing compromise. Almost
nothing transfers between them at the table level — different products, different
schemas, different questions. The habits transfer.

---

## What kept proving useful

A `project` or `summarize` can only ask for fields you'd have to already know
about, which on an unfamiliar table makes it a filter on your own blind spots.
Expanding one raw row and reading everything in it has been worth more than any
clever query — in one case it answered the flag and turned up six other findings
sitting in columns nobody had thought to look at.

The most dangerous result in hunting isn't an error, it's zero rows. An error says
the query is wrong. An empty table looks like an answer. That happened twice across
these hunts, both times hiding roughly half the relevant data behind a filter that
seemed perfectly sensible, and both times it was caught the same way: run it again
without the filter and see what changes.

Clocks are a recurring trap. `TimeGenerated` is ingestion time. The real event time
sits in a differently-named column depending on which product wrote the row, and
those two were 35 minutes apart in one workspace and identical to the microsecond
in another. Worth checking per table rather than assuming.

Names are unreliable in general. The same binary was routine maintenance one minute
and an intrusion five minutes later — the parent process and the child processes
decided it, not the filename. A file that renames itself three times is still one
file, and its hash follows it through every rename and across the file, process and
network tables.

Absence counts as evidence, but only the kind that's been checked. Proving that
legitimate activity really was legitimate turned out to be a genuine finding in two
hunts. Assuming something was absent without looking cost hours in a third.

And the one that comes up most often: nearly every wasted attempt came from adding
a filter the question never asked for. Extra rigour isn't free.
