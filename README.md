# Threat Hunting Lab

Threat hunts from the [LogN Pacific Cyber Range](https://hunt.lognpacific.com) and
the Cyber Range community hunts. Each one is a live Microsoft Sentinel workspace
full of realistic telemetry plus a question. The rest is log analysis.

Everything here is KQL, against Microsoft Defender for Endpoint tables, custom
Linux and cloud tables, and in the most recent hunt an LLM agent's own reasoning
log. No dashboards, no alerts to follow, no starting point except whatever the
brief gives away.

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
| 04 | [Flowforge: Seventeen Minutes](04-flowforge/) | Unauthenticated endpoint → credential theft → ransomware, run by an AI agent | 25 | 2,425 |
| 05 | [TideGlass: Fifty-Two Minutes](05-tideglass/) | Notebook RCE → cloud metadata theft → bastion pivot → database exfiltration | 28 | 3,100 |

Endpoint malware, cloud identity fraud, an externally-facing compromise, and two
intrusions where the operator was a machine rather than a person. Almost nothing
transfers between them at the table level — different products, different schemas,
different questions. The habits transfer.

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

The newest habit, from the hunt where the attacker was an agent rather than a
person: pick the table by asking which program would have written the thing down,
rather than by scanning the schema for a field that sounds right. A URL is written
by the web application. A login to a storage service is written by that service,
because it keeps its own user list and never touches the operating system's. A
decision is written only by whatever made it. That question survives moving to a
product nobody has seen before, which the field names don't.

Related, and learned the hard way across two hunts: there's no field that's
reliably the useful one for telling an intrusion apart from the noise around it.
In one question a process name was worthless and its parent decided everything; in
the next question on the same host, the process name was the answer. It depends
entirely on what the surrounding noise happens to be made of, so the baseline has
to be built first and the discriminator chosen from it. Carrying an answer forward
from the previous question is the trap.
