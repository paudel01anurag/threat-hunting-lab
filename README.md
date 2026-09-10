# Threat Hunting Lab

My write-ups from practice threat hunts on the
[LogN Pacific Cyber Range](https://hunt.lognpacific.com) — a CTF-style platform
that drops me into a real Microsoft Sentinel workspace full of realistic telemetry
and asks me to reconstruct an intrusion from the logs.

I work entirely in **KQL** against **Microsoft Sentinel** and **Microsoft Defender
for Endpoint** tables. No pre-built dashboards, no alerts to follow — just the raw
telemetry and a question.

This repository is my learning record. For each hunt I write four things:

1. **The brief** — what I was given, what was in scope, what I had to find
2. **What happened** — the intrusion in plain English, no jargon
3. **How I found the flags** — my actual process, including the wrong turns
4. **Takeaways** — what carries into the next hunt, and into real work

---

## ⚠ No answers here, deliberately

These hunts are **live**, and the platform's rules of engagement are explicit:
*"Work independently. Do not share answers."*

So I have kept **methodology, reasoning and queries — and left out every flag
value.** Nothing here will spoil the hunts for anyone else working through them.
The method is the part worth writing down anyway.

All hostnames, addresses and domains I refer to are **simulated lab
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
instincts each one needs are almost entirely different.

---

## What I actually learned

The answers were never the valuable part. What I came away with is a short list of
habits that keep proving correct.

**Expand a raw row before writing a query against an unfamiliar table.** A
`project` or `summarize` can only ask for fields I already know exist — on a new
table, that makes it a filter on my own ignorance. Expanding one full row has
repeatedly given me half a dozen findings from a single question.

**"Query ran, zero results" is the most dangerous outcome I can get.** An error
tells me I am wrong. An empty result lets me believe nothing happened. Twice this
hid entire halves of a dataset behind a filter that looked perfectly reasonable,
and both times I only caught it by running the query *without* the filter and
comparing.

**Check the clock on every table.** `TimeGenerated` is ingestion time. The real
event time lives in a differently-named column per product — and in one workspace
the two were 35 minutes apart while in another they matched to the microsecond.

**Judge by parent and children, never by name.** The same binary was routine
maintenance in one instance and an intrusion in the next. Volume and privilege
decided nothing.

**Names lie, hashes do not.** A file that renames itself three times is still one
file. Hunting by filename loses it at the first rename; hunting by hash follows it
across file, process and network telemetry.

**Absence I verified is evidence. Absence I assumed is a mistake.** Proving that
legitimate activity really was legitimate turned out to be a finding in two
separate hunts — and in one of them, an assumed absence cost me hours.

**Almost every attempt I wasted came from adding a filter the question never asked
for.** Extra rigour is not free. It can be as wrong as too little.
