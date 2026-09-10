# Threat Hunting Lab

Write-ups from practice threat hunts on the [LogN Pacific Cyber Range](https://hunt.lognpacific.com)
— a CTF-style platform where each hunt drops you into a real Microsoft Sentinel
workspace with realistic telemetry and asks you to reconstruct an intrusion from
the logs.

Everything here is done in **KQL** against **Microsoft Sentinel** and **Microsoft
Defender for Endpoint** tables. No pre-built dashboards, no alerts to follow —
just the raw telemetry and a question.

This repository is a learning record. Each hunt gets four things:

1. **The brief** — what was given, what was in scope, what had to be found
2. **What happened** — the intrusion in plain English, no jargon
3. **How the flags were found** — the actual investigative process, including
   the wrong turns
4. **Takeaways** — what transfers to the next hunt, and to real work

---

## ⚠ No answers here, deliberately

These hunts are **live**, and the platform's rules of engagement say clearly:
*"Work independently. Do not share answers."*

So this repository contains **methodology, reasoning and queries — never flag
values.** If you are working through the same hunts, nothing here will spoil them
for you. If you are reading this to judge the work, the method is the point
anyway.

All hostnames, IP addresses and domains referenced are **simulated lab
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
instincts required are almost entirely different in each.

---

## What I actually learned

The most valuable output of these hunts wasn't the answers. It was a short list
of habits that keep proving correct:

**Expand a raw row before writing a query against an unfamiliar table.** A
`project` or `summarize` can only ask for fields you already know exist — on a new
table it is a filter on your own ignorance.

**"Query ran, zero results" is the most dangerous outcome in hunting.** An error
tells you that you are wrong. An empty result lets you believe nothing happened.
Twice this hid entire halves of a dataset behind a filter that looked perfectly
reasonable.

**Check the clock on every table.** `TimeGenerated` is ingestion time. The real
event time lives in a different column with a different name per product — and in
one workspace the two were 35 minutes apart while in another they matched to the
microsecond.

**Judge by parent and children, never by name.** The same binary is routine
maintenance in one instance and an intrusion in the next. Volume and privilege
decide nothing.

**Names lie, hashes don't.** A file that renames itself three times is one file.
Hunting by filename loses it at the first rename.

**Absence you verified is evidence. Absence you assumed is a mistake.** Proving
that legitimate activity was legitimate turned out to be a finding in two separate
hunts.

**Almost every wasted attempt came from adding a filter the question never asked
for.** Extra rigour is not free — it can be as wrong as too little.
