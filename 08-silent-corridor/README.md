# Hunt 08 — Silent Corridor: Nothing Was Wrong

**28 flags · 3,400 points**

No alarm had sounded. No antivirus had flagged a file, no analyst had opened a
ticket. By every automated measure a defence contractor's network was healthy. The
only reason anyone looked was a confidential intelligence advisory warning that a
state-sponsored group was quietly working through the sector — and that previous
victims had learned of it only when the intelligence services told them.

---

## The brief

| | |
|---|---|
| Organisation | A Tier-2 defence contractor, engineering segment, remote staff on an SSL VPN |
| Estate | Three Windows hosts: an engineering workstation, a file server, a domain controller |
| Telemetry | One unified Sentinel table holding endpoint process, file, registry, network and logon events plus VPN authentication, with each row's original source preserved in a column |
| Trigger | None. A proactive, hypothesis-driven hunt from the advisory alone — no alerts, no indicators of compromise |
| Window | Roughly two weeks |
| Based on | Public reporting on state-sponsored intrusions against aerospace and defence contractors, characterised by long dwell times, remote-access entry, living-off-the-land tradecraft, and intellectual-property theft |

Three constraints in the brief shaped the whole hunt. The attacker deployed no
malware and used only built-in tools, so there was nothing to *find* — only
legitimate activity to notice was wrong. The timestamps mattered: one column was
ingestion time and another was the real event time, and the data began several days
before the window the brief named, so the earliest footprint sat outside a naive
filter. And the single table was really several sources stacked together, each
populating a different subset of columns, so the first question for every flag was
which source would have recorded the thing being looked for.

---

## What happened

The hunt started where the advisory said it would: remote access. Among the handful
of staff who used the VPN, one engineer's account did not behave like a person.
Where colleagues each connected from a single home address during working hours,
this account signed in from four different places — the employee's genuine home
connection plus three non-residential or anonymising addresses, one of them a Tor
exit node — and always in the small hours, when the real employee was asleep. The
very first of those sign-ins failed, succeeded two and a half hours later, and
returned every few nights for a fortnight. The account was legitimate; the person
using it was not. A second tell sealed it: the intruder's sessions were handed an
internal address from a different pool than the employee's, so one account was
quietly landing in two different parts of the network.

From that foothold on a single workstation the intruder moved with patience. The
first command, issued the moment the session opened, simply asked the machine what
it was. Days later they asked the directory who its administrators were — reading,
in a few seconds, the list of accounts that held the keys to the domain. Then they
went looking for credentials. An attempt to read passwords from the workstation's
memory produced nothing and failed, most likely for want of the necessary
privilege, so they changed approach and recovered a second account's password from
the machine's on-disk credential stores instead. That second account belonged to IT
and was a domain administrator.

With it they reached out from the workstation to the file server and then to the
domain controller, never sitting at either machine but driving both remotely with a
built-in management tool. On the domain controller they used a legitimate
administrative utility — the one designed to snapshot the directory database for
building a new server — to copy the entire store of every account's password hash,
and set it aside in a folder named to resemble antivirus logs. From the file server
they took the real objective: the engineering files for a military aircraft's
navigation system. They compressed those into an archive disguised as a routine
software update, converted it into plain text so a binary file would pass through
text-only channels, and, two days later, uploaded it to a web address that resolves
to a large content-delivery network — making the transfer look like ordinary
encrypted browsing. A later retrieval from the same address showed the channel ran
both ways.

Only then did they tidy up. They deleted the staged files and cleared the Windows
Security log on all three machines — locally at the console on the workstation, and
remotely on the two servers. And they left a way back in that no password change
could close: network relays written into the registry on two hosts, forwarding
connections toward the domain controller, surviving any reboot. Three days after the
theft, they logged in again.

---

## How the flags were found

### Which source wrote it down

The single table was eight sources in a trench coat, and the habit that made it
navigable was to decide, before each query, which one would have recorded the thing
being looked for — then filter to it. A VPN login lives in the authentication feed.
A typed command lives in the process feed. A registry change lives in the registry
feed, and querying for it in the process feed returns nothing, not because it didn't
happen but because that source doesn't carry that column. The clearest example was a
set of name-resolution lookups that the data dictionary filed under one source but
that actually populated under a different one entirely; an empty result meant the
wrong source, not an absent event. Field names describe what a value *is*, never
which source fills it.

### Separate the intruder from the owner of the account

Both the attacker and the real employee used the same username all fortnight, so the
name alone separated nothing. What separated them was the surrounding detail: the
employee connected from one residential address during the day; the intruder from
several non-residential addresses at night, and into a different internal address
pool. Scoping by the account mixed the two together; scoping by the *source address*
and the *hour* pulled them apart. The same discipline settled a later question about
whether a third VPN account was also compromised — tested against every marker that
convicted the first and found clean on all of them, which is a finding in itself.

### Trace the parent to the top

Telling a command run at the keyboard from one delivered remotely came down to the
process family tree. A command typed into a local shell has an ordinary shell as its
parent. A command delivered over the network arrives through a specific
remote-execution host process, and every remote command traces back up to it — even
though the immediate parent, one link down, is an ordinary shell spawned on the
target. Reading only the immediate parent would have mislabelled every remote action
as console activity; reading to the *top* of the chain distinguished the beachhead,
where the operator actually sat, from the servers they drove from a distance.

### Running is not succeeding

The attacker's attempt to dump credentials from memory produced a command in the
process feed and nothing else — no output file anywhere in the file feed, and no
security tool reacting to it. The command running proved they *tried*; the missing
output proved they *failed*. "Nothing intervened" was only safe to state after
searching the security feed by time and by keyword and finding it genuinely empty.
The failure mattered: it is why they fell back to on-disk credential stores, which
is where the account that unlocked the servers actually came from.

### The data starts before the brief says it does

The earliest footprint — a failed login the night before the stated window opened —
was invisible to any query lower-bounded to the official start date. The window a
brief gives is the framing of the incident, not the boundary of the data. Checking
where the data actually begins, with one grouping query, is the cheap habit that
avoids building a timeline on a clipped foundation.

---

## Takeaways

Everything here traces back to credential exposure. A single stolen remote-access
password was enough to get in, because the VPN asked for nothing more than a
password. And a domain-administrator credential was recoverable from an ordinary
workstation — so even after the memory dump failed, the keys to the whole domain
were sitting on the first machine the attacker landed on. A model in which
privileged accounts never authenticate to or cache on standard workstations would
have stopped the escalation at the beachhead, which is the one place worth spending
the defensive effort.

No automated control caught any of this, and that is the point rather than a
surprise. An attacker who brings no malware and uses only legitimate tools gives
signature-based detection nothing to fire on; the advisory said as much in advance.
What found the intrusion was a hunt, run on a hypothesis, by someone who went
looking. The lesson is not that the tools failed but that *detection and discovery
are different budgets* — and against this kind of operator, the second one is the
one that pays.

The sharpest finding is the quietest. The attacker's most deliberate anti-forensic
act — clearing the Security log on every host — accomplished nothing, because the
evidence that made the entire reconstruction possible was written by a second,
independent logging source in a different channel, one the clearing command never
touched, and forwarded off the host before the wipe. They cleared the log they knew
about. The investigation survived on the one they didn't. Recording the same
activity in two places is not redundancy; it is the whole game.

And the uncomfortable close: removing this attacker is not a matter of resetting
passwords. The registry relays survive a reset, and the stolen credential database
allows forged domain access that outlives one too. Three days after exfiltration
they came back — which is the clearest possible evidence that persistence built to
outlast the obvious response was working exactly as designed. Eviction here means
resetting the domain's trust and rebuilding, on the assumption that anything less
leaves a door open.
