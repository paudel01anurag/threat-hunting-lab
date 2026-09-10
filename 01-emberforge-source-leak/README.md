# Hunt 01 — EmberForge: Source Leak

**40 flags · 4,475 points · one paid hint**

A game development studio. One employee opens a file. Three and a quarter hours
later the attacker owns the entire company and the source code is on a consumer
cloud drive.

This was my first hunt, and I started it knowing no KQL at all.

---

## The brief

| | |
|---|---|
| **Organisation** | EmberForge Studios, a game developer |
| **Telemetry** | A single custom Sentinel table carrying Sysmon, Windows Security and System event logs |
| **Scope** | Three machines — a workstation, a file server, a domain controller |
| **Window** | The night of 30–31 January 2026 |
| **What I had to find** | The full intrusion: initial access, escalation, credential theft, lateral movement, exfiltration, persistence, and the remediation that follows |

Everything lived in one table, and many of the fields I needed existed only inside
a raw event-XML column that had to be pulled apart with `extract()`.

---

## What happened

**Laura reviews game builds for a living.** Receiving files to look at is her job.

One evening she downloaded **a review build of the game** — an archive with a name
that matched her work exactly. Windows could not open that archive format, so she
downloaded and installed a tool to extract it. About a minute of deliberate
effort. She was not clicking carelessly; **she wanted the contents enough to
install software to get at them.** Whoever chose that lure knew her role.

Inside was a **disc image**. Double-clicking one makes Windows behave as though a
CD had been inserted.

That detail is the whole trick. Windows attaches an invisible *"this came from the
internet"* label to downloads — it is the reason we sometimes get *"are you sure
you want to run this?"*. **That label does not survive into a mounted disc image.**
By the time the contents appeared, Windows had forgotten where they came from. No
warning, no prompt.

She double-clicked what she believed was a document. What ran was **a program**,
launched by a legitimate Microsoft tool whose entire job is to run code inside
files like that. Nothing suspicious ever executed — **a trusted Windows program
did the work, pointed at a malicious file.**

Five minutes later, **an empty Notepad window opened on her screen.** Deliberate.
She had double-clicked a document; if nothing at all had happened she might have
called IT. A blank Notepad reads as the most boring outcome possible. *Did not
open. Shrug. Close it.* Ten milliseconds after that window appeared, the attacker
put their own code inside it.

Meanwhile the machine had started **checking in with a server every three
seconds**, at a domain that looked like ordinary web infrastructure. Any IT person
glancing at the logs sees "cdn-something" and moves on.

**Sixty-eight seconds of questions followed.** What is this computer called? What
network is it on? Who else is in this company? **Who are the administrators? Where
does the domain controller live?** Eight minutes in — before having any special
privileges at all — they had already identified the end goal.

Then the important part, and it is subtler than it sounds. Laura was a **local
administrator of her own machine** — completely normal, so people can install a
printer without raising a ticket. Windows just does not *use* those rights by
default; they sit dormant until someone approves a prompt.

**So the attacker did not need to gain administrator rights. They needed to use
Laura's without the prompt appearing** — because an unexplained pop-up at 21:40 is
exactly what makes someone phone IT.

They used a Windows settings program that Microsoft marked as *auto-elevating* —
it gets full rights with no prompt. On startup it looks up how to open Settings in
a part of the registry **that Laura's ordinary account could write to freely.**
They wrote their own instruction there, ran the program, and it silently elevated
itself and launched their software as an administrator.

**A low-privilege process decided what a high-privilege process would run.** Laura
was never asked anything.

Seven minutes later came the pivotal moment: **they copied the memory of the
Windows process that holds everyone's passwords.** An ordinary user cannot read
that memory. An administrator can — which is the entire reason the previous eight
minutes mattered.

Whose credentials were in there? Laura's, certainly. And **anyone else who had
ever logged into that machine** — very often a helpdesk technician whose account
works on dozens of servers.

*That is the link between owning one desktop and owning the company.*

From there it was quick. They injected their code into **the Windows print
spooler** — a genuine signed service running with full system rights that nobody
ever inspects — so their commands appeared to come from a normal part of Windows
rather than from any file on disk. Deleting their malware would no longer have
stopped them.

They reached the **file server** using hidden administrative shares that every
Windows machine exposes automatically, invisible in normal browsing and reachable
only with administrator credentials — **which they now had.**

They went **straight to the source code folder.** No browsing, no exploring. They
already knew the folder name and which machine held it.

They installed **real commercial remote-desktop software** — the kind an IT
helpdesk legitimately uses. Properly signed, rarely blocked, traffic goes to the
vendor's own servers, and it survives the malware being removed. At that point
they stopped scripting and **started driving by hand.**

Then they **zipped the source code and uploaded it to a consumer cloud drive**
using a genuine open-source backup tool. Ordinary people use it for backups.
Attackers use it because it moves data well and looks entirely legitimate.

They made one mistake: **they typed the cloud account's password directly onto a
command line**, where Windows recorded it permanently.

Finally, on the domain controller, they took a **snapshot of the disk** to get at
the file holding every password in the company — a file normally locked while the
system runs — created themselves **a new administrator account** that would
survive every machine being rebuilt, and **cleared the event logs** on their way
out.

The log clearing did not work. Clearing logs generates its own event, a separate
logging system kept recording, and the logs had already been forwarded off the
machines. **Nothing can recall what has already left.**

---

## How I found the flags

**I started by verifying the environment, and six of my assumptions were wrong
before I found a single attacker artifact.** The table name in the documentation
did not exist. The portal's time picker filtered on the wrong column. I picked the
wrong event-time column twice. And the column I took for the event code held a
serial number instead.

My most expensive mistake, which I made **three separate times**, was a time
filter that silently deleted whole categories of data:

| What I filtered on | What it silently hid |
|---|---|
| The Sysmon time column alone | Every Windows Security event — all logons, account changes, tickets |
| The Security time column alone | Every Sysmon event — all processes, file writes, DNS |
| A combination of just those two | 344 events across three more channels, including the service-installation records that answered a 400-point question |

Each failure is invisible: converting an empty value to a date produces nothing,
and *"nothing is between these two dates"* is false, so rows vanish **with no
error**. I lost hours to a confident, repeated, wrong conclusion that certain
events "did not exist in this dataset".

That became a fixed habit afterwards: **normalise every source's time column into
one field, then verify that the total row count equals the count of rows that
successfully got a time — for every channel.**

The rest of the hunt ran on five moves.

**Subtract noise by path, with a stated reason.** I made 18,250 events readable by
removing one host at a time, then one event type, then the log-forwarding agent,
then system accounts, then the browser's process swarm — about 20 events left, and
the answer visible by eye. I always excluded by **full path**, never by name, so a
malicious binary with a familiar name somewhere else would not be hidden too.

**Judge by parent and children, never by name.** This decided more questions for
me than anything else. The same Windows binary appeared twice five minutes apart —
one benign, one the implant. A system process with nineteen children was normal; a
different one with seventeen command prompts was the intrusion.

**Ask what a process actually did, rather than guessing what it might have done.**
Filtering on a specific process ID gave me the operator's real keystrokes in order,
including commands I would never have thought to search for. Running the same pivot
against the malware's filename exposed the escalation, the persistence, the
injection, the exfiltration tool and the domain controller access in one result.

**Stack count, rarest first.** Sorting by frequency ascending surfaces the things
that happened once — which is where intrusions live.

**Name the field that would disprove the conclusion, then go and look at it.** Four
questions here were *"is this real or is this noise"*, and I got every one right by
doing that rather than by judging how plausible the story sounded.

### What went wrong

| My mistake | What it cost |
|---|---|
| Trusted the documented table name | Wasted setup time; the documentation described a different dataset |
| Let a time filter silently hide entire log sources, three times | Hours, plus a confidently wrong conclusion I repeated for most of a session |
| Assumed a column held what its name implied | Several queries run against a serial number |
| Narrowed the time window around where the activity *seemed* to be | Twice hid the answer; both times the real event was 30–45 minutes earlier |
| Filtered on an assumed mechanism | The technique had multiple variants, and filtering for one made the other invisible |

**The theme running through all of it: every expensive mistake I made was a `where`
clause encoding an assumption.** Not a hard query, not a missing skill — a filter
that quietly excluded the answer.

---

## Takeaways

**The whole intrusion used no exploits.** No zero-day, no cracked password, no
vulnerability. Every stage used a legitimate tool or a documented Windows
behaviour, chosen because it looks normal — a trusted Microsoft binary to run the
malware, an auto-elevating settings program to get admin, a real Windows service
to hide in, commercial remote-desktop software for persistence, a popular backup
tool to steal the data.

**Local administrator is the hinge.** Not because it grants power over other
machines — it grants none — but because it allows reading the memory where
credentials live. Everything after that point depends on it. Had the user been a
standard user, the escalation trick would have done *nothing*, and the intrusion
very likely stops at one workstation.

**Persistence was deliberately spread across hosts.** Cleaning the machine it was
found on leaves the others. Enumerate every host before remediating any host.

**And the human point: the employee did nothing careless.** She received something
that looked exactly like her job and worked hard to open it. Blaming her would be
both unfair and useless — several ordinary controls would have stopped this
without anyone needing to spot anything.
