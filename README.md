# Threat Hunting Lab

Threat hunts from the [LogN Pacific Cyber Range](https://hunt.lognpacific.com) and
the Cyber Range community hunts. Each one is a live Microsoft Sentinel workspace
full of realistic telemetry plus a question. The rest is log analysis.

Everything here is KQL, against Microsoft Defender for Endpoint tables, custom
Linux and cloud tables, an LLM agent's own reasoning log, the interaction audit of an AI assistant an
attacker turned against its own firm, and most recently a CI/CD pipeline that
delivered a backdoor to production without anyone touching it. No
dashboards, no alerts to follow, no starting point except whatever the brief gives
away.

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
| 06 | [Meridian: The Gap in the Sweep](06-meridian/) | Web-app exploit → credential reuse → root → persistence the defence stack saw but never removed | 20 | 1,675 |
| 07 | [Harborlight: Sixteen Hours](07-harborlight/) | Phishing → an over-privileged account → full domain compromise → double-extortion ransomware | 46 | 4,190 |
| 08 | [Silent Corridor: Nothing Was Wrong](08-silent-corridor/) | Proactive hunt, no alerts → stolen VPN login → domain-admin theft → directory database and defence IP exfiltrated by a malware-free, reset-proof intruder | 28 | 3,400 |
| 09 | [EchoLeak: Nothing Was Hacked](09-echoleak/) | Poisoned email → indirect prompt injection → M365 Copilot reads and exfiltrates sensitive files through its own responses, with no account compromise and no malware | 17 | 1,600 |
| 10 | [QuartzFang: The Log That Lied](10-quartzfang/) | SSRF → root shell → database, registry and admin platform → encrypted exfiltration, executed by an AI agent whose own log invented some of its results | 28 | 2,850 |
| 11 | [PHP2Shell: The Sensors Stayed Up](11-php2shell/) | PHP upload-handler exploit → header-driven webshell → database credential and hash theft → failed attempt to stop the monitoring → cron persistence in memory-backed storage | 18 | 1,750 |
| 12 | [Wrong Shell: A Name That Didn't Belong](12-wrong-shell/) | Stolen password over exposed RDP → masqueraded C2 implant → hands-on discovery, failed privilege escalation, credential file theft → Run-key persistence | 30 | 2,275 |
| 13 | [Ironspine: Verified and Poisoned](13-ironspine/) | Backdoored dependency → CI/CD runner → poisoned container image → production → credential harvest and database reconnaissance, with no human in the chain | 23 | 2,250 |

Endpoint malware, cloud identity fraud, an externally-facing web compromise watched
the whole time by its own automated defence stack, two intrusions run by a machine
rather than a person, a ransomware crew that took an entire Windows domain overnight,
a state-sponsored actor found only by a proactive hunt because it tripped no
alert at all, an AI assistant turned into the attacker by a document it was
asked to read, a webshell that took its orders from a request header, a workstation
entered with a stolen password while thousands of guesses failed around it, and a
poisoned package that every integrity check passed. Almost nothing transfers between them at the table level — different
products, different schemas, different questions. The habits transfer.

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

Newer, and the single most useful habit from the two most recent hunts: a command
running is not the same as a command succeeding. A privilege-escalation trick ran
twice and worked once; four different attempts to grant an account domain-admin
rights produced only two actual changes. The command history shows all of it and
proves none of it — the only reliable proof is the separate audit event the system
writes when a change takes effect. Judge an action by the record of its effect, not
by the record of the attempt, or you report the wrong moment by the wrong method.

And the gap that defined those two cases wasn't in detection at all. In one, an
automated defence stack named a root implant as non-baseline in every sweep and
never removed it, because it had a detection for the category and no remediation. In
the other, five alerts fired across one night and every one was dismissed. Detection
coverage and response coverage are different sets, and a finding that is logged,
repeated and never actioned is indistinguishable from one that was never caught.

The most recent hunt added two more. The first: the window a brief names is the
framing of the incident, not the boundary of the data. The earliest footprint there
sat a full day before the stated start, invisible to any query lower-bounded to it,
and found only by asking where the data actually begins before building the timeline
on top of it. The second is the one worth carrying furthest. An attacker who clears
the log they know about is defeated by the one they don't: the whole reconstruction
survived a thorough log wipe on every host because the same activity was recorded by
a second, independent source in a different channel and forwarded off the host before
the wipe. Recording the same thing in two places isn't redundancy, it's the game —
and it is also why, against an operator who brings no malware and trips no alert,
discovery is a separate budget from detection, and the one that actually pays.

The newest hunt moved the attacker somewhere none of the earlier ones had put it:
inside a trusted AI assistant. A document asked for nothing more than a summary, and
the assistant, unable to separate the instructions hidden in the text from the
request it had been given, searched the tenant and read sensitive files on the
attacker's behalf. The identity log was spotless the whole time, because the attacker
never needed the account. It borrowed the assistant's, which already held broad
access, so detection that watches credentials saw nothing. The data then left through
the assistant's own rendered response, encoded inside image links the client loaded
automatically, past monitoring that was looking for malware and odd connections
rather than a trusted reply. And the last question was an old habit in new clothes:
the logs could prove which files the assistant read and that outbound links were
built, but not the contents of those files or whether the bytes reached the far end.
Scope and impact are different evidence bars, and the honest answer to what exactly
left was that these logs couldn't say.

The four hunts after that kept returning to one question from different directions:
what is this evidence actually able to show. An attacking agent's recovered log
described two thefts that the systems on the receiving end had refused, alongside one
that was real, so every line in it had to be tested against a source the agent didn't
write. An empty result was a finding in one place and worthless in another, and the
only way to tell was to check whether the sensor ever records the thing at all. No
failed logons from an intruder's address meant something on a host logging thousands
of failures. Two missing audit events meant nothing on a host that never collected
them. A network column that was blank on every row couldn't support "no connections".

Process telemetry turned out to have a consistent edge to it as well. It records what
a program hands to another program and nothing of what it does itself. Compression
showed up because an external tool was called. Encryption didn't, because it ran
inside the interpreter. A file written by an implant left no command line, and a
filter on an implant's direct children hid the real tools one level down. The effect
was always in a different table from the instruction.

And when every obvious field matched the legitimate traffic, history was what
separated them. A destination first seen in the middle of an incident, a query that
ran once against ones that ran a thousand times, a hostname that appeared in a single
logon. None of those needs a list of known-bad indicators. They need a baseline, and
the patience to build it before looking for the anomaly.
