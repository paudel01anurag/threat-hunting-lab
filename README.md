# Threat Hunting Lab

Write-ups from practice threat hunts on the
[LogN Pacific Cyber Range](https://hunt.lognpacific.com) — a CTF-style platform
where each hunt provides a real Microsoft Sentinel workspace full of realistic
telemetry, and the intrusion has to be reconstructed from the logs alone.

All of it is done in **KQL** against **Microsoft Sentinel** and **Microsoft
Defender for Endpoint** tables. No pre-built dashboards, no alerts to follow —
just raw telemetry and a question.

Each hunt is documented in four parts:

1. **The brief** — what was given, what was in scope, what had to be found
2. **What happened** — the intrusion in plain English, no jargon
3. **How the flags were found** — the investigative process, including the wrong
   turns
4. **Takeaways** — what carries into the next hunt, and into real work

---

## ⚠ No answers here, deliberately

These hunts are **live**, and the platform's rules of engagement are explicit:
*"Work independently. Do not share answers."*

So these write-ups contain **methodology, reasoning and queries — and no flag
values.** Nothing here will spoil the hunts for anyone else working through them.
The method is the part worth recording anyway.

All hostnames, addresses and domains referred to are **simulated lab
infrastructure**, not real systems.

---

## The hunts

| # | Hunt | Scenario | Flags | Score |
|---|---|---|---|---|
| 01 | [EmberForge: Source Leak](01-emberforge-source-leak/) | Phishing → domain compromise → source code theft | 40 | 4,475 |
| 02 | [Scattered Invoice](02-scattered-invoice/) | MFA fatigue → business email compromise → wire fraud | 30 | 2,335 |
| 03 | [Signals Before the Noise](03-signals-before-the-noise/) | Exposed RDP → malware hidden inside a legitimate service | 28 | 2,490 |

Three deliberately different disciplines: **endpoint malware**, **cloud identity
fraud**, and **externally-facing compromise**. The tables, the techniques and the
instincts each one requires are almost entirely different.

---

## Recurring lessons

The answers were never the valuable part. What survived across all three hunts is
a short list of habits that keep proving correct.

**Expand a raw row before writing a query against an unfamiliar table.** A
`project` or `summarize` can only request fields already known to exist, which
makes it a filter on the analyst's own ignorance. Expanding one full row has
repeatedly produced half a dozen findings from a single question.

**"Query ran, zero results" is the most dangerous outcome in hunting.** An error
signals a mistake. An empty result looks like an answer. Twice this hid entire
halves of a dataset behind a filter that seemed perfectly reasonable, and both
times it was caught only by running the query *without* the filter and comparing.

**Check the clock on every table.** `TimeGenerated` is ingestion time. Real event
time lives in a differently-named column per product — and in one workspace the
two were 35 minutes apart while in another they matched to the microsecond.

**Judge by parent and children, never by name.** The same binary was routine
maintenance in one instance and an intrusion in the next. Volume and privilege
decide nothing.

**Names lie, hashes do not.** A file that renames itself three times is still one
file. Hunting by filename loses it at the first rename; hunting by hash follows it
across file, process and network telemetry.

**Verified absence is evidence. Assumed absence is a mistake.** Proving that
legitimate activity really was legitimate turned out to be a finding in two
separate hunts — and in one of them, an assumed absence cost hours.

**Almost every wasted attempt came from adding a filter the question never asked
for.** Extra rigour is not free. It can be as wrong as too little.
