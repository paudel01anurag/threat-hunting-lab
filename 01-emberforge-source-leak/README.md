# Hunt 01 — EmberForge: Source Leak

**40 flags · 4,475 points**

A game development studio. One employee opens a file. Three and a quarter hours
later the attacker owns the domain and the source code is sitting on a consumer
cloud drive.

This was the first hunt in the series, started with no KQL at all.

---

## The brief

| | |
|---|---|
| Organisation | EmberForge Studios, a game developer |
| Telemetry | One custom Sentinel table carrying Sysmon, Windows Security and System logs |
| Scope | A workstation, a file server, a domain controller |
| Window | The night of 30–31 January 2026 |
| To be found | The whole chain: initial access, escalation, credential theft, lateral movement, exfiltration, persistence, and what remediation follows |

Everything lived in one table, and a lot of the useful fields only existed inside a
raw event-XML column that had to be pulled apart with `extract()`.

---

## What happened

Laura reviews game builds for a living, so receiving files to look at is just her
job.

One evening she downloaded what looked like a review build of the game. Windows
couldn't open that archive format, so she went and installed a tool to extract it —
about a minute of deliberate effort. She wasn't clicking carelessly. She wanted the
contents badly enough to install software to get at them, which says the lure was
picked by someone who knew her role.

Inside was a disc image. Double-clicking one makes Windows behave as though a CD
had been inserted, and that's the whole trick.

Windows tags downloads with an invisible "this came from the internet" label —
that's where the *are you sure you want to run this?* prompt comes from. The label
doesn't carry across into a mounted disc image. By the time the contents showed up
on a drive letter, Windows had forgotten where they came from. No warning.

She double-clicked what she thought was a document. What ran was a program,
launched by a legitimate Microsoft tool whose actual job is to run code inside
files like that. Nothing suspicious ever executed. A trusted Windows binary did the
work, pointed at a malicious file.

Five minutes later an empty Notepad window opened on her screen. That was
deliberate. She'd double-clicked a document, and if literally nothing had happened
she might have got suspicious and called IT. A blank Notepad reads as the most
boring outcome imaginable — didn't open properly, shrug, close it. Ten milliseconds
after that window appeared, the attacker injected their own code into it.

Meanwhile the machine had started checking in with a server every three seconds, at
a domain that looked like ordinary web infrastructure. Anyone glancing at network
logs sees "cdn-something" and moves on.

Then sixty-eight seconds of questions. What is this computer called, what network
is it on, who else is in this domain, who are the administrators, where does the
domain controller live. Eight minutes in, with no special privileges at all, the
end goal had already been picked.

Now the part that's subtler than it sounds.

Laura was a local administrator of her own machine. That's completely normal — it's
how people install a printer driver without raising a ticket. Windows just doesn't
*use* those rights by default. An admin account gets a limited set of credentials
for everyday work and a full set that sits unused until someone approves a prompt.

So the attacker didn't need to gain administrator rights. They needed to use
Laura's without the prompt appearing, because an unexplained pop-up at 21:40 is
exactly the thing that makes someone phone IT.

They used a Windows settings program that Microsoft marked as auto-elevating, so it
gets full rights silently. On startup it looks up how to open Settings in a part of
the registry that belongs to the current user — a place Laura's ordinary account
could write to freely. They wrote their own instruction there, ran the program, and
it elevated itself and launched their software as an administrator. A
low-privilege process decided what a high-privilege process would run, and Laura
was never asked anything.

Seven minutes later came the moment everything hinges on: they copied the memory of
the Windows process that holds everyone's passwords.

An ordinary user can't read that memory. An administrator can, which is the entire
reason the previous eight minutes mattered. Whose credentials were in there? Laura's
certainly, and anyone else who'd logged into that machine — very often a helpdesk
technician whose account works across dozens of servers. That's the link between
owning one desktop and owning the company.

After that it moved fast. They injected code into the Windows print spooler, a
genuine signed service running as SYSTEM that nobody ever inspects, so their
commands appeared to come from a normal part of Windows rather than from any file
on disk. Deleting their malware wouldn't have stopped them any more.

They reached the file server through the hidden administrative shares that every
Windows machine exposes automatically — invisible in normal browsing, reachable
only with administrator credentials on that machine, which they now had. And they
went straight to the source code folder. No browsing, no listing other directories.
They already knew the folder name and which machine held it.

They installed real commercial remote-desktop software, the kind an IT helpdesk
legitimately uses. Properly signed, rarely blocked, traffic goes to the vendor's own
servers, and it survives the malware being removed. From that point they stopped
scripting and started driving by hand.

Then they zipped the source code and uploaded it to a consumer cloud drive using a
genuine open-source backup tool. Ordinary people use it for backups. Attackers use
it because it moves data well and looks entirely legitimate.

They made one mistake: they typed the cloud account's password directly onto a
command line, where Windows recorded it permanently.

Finally, on the domain controller, they snapshotted the disk to get at the file
holding every password in the company (normally locked while the system is
running), created themselves a new administrator account that would survive every
machine being rebuilt, and cleared the event logs on the way out.

The log clearing didn't work. Clearing logs generates its own event, a separate
logging system kept recording, and the logs had already been forwarded off the
machines anyway.

---

## How the flags were found

Six assumptions turned out to be wrong before a single attacker artifact showed up.
The table name in the documentation didn't exist. The portal's time picker filtered
on the wrong column. The event-time column was wrong twice. And the column that
looked like the event code held a per-record serial number instead.

The expensive one, repeated three separate times, was a time filter that silently
deleted whole categories of data:

| Filter used | What vanished |
|---|---|
| The Sysmon time column alone | Every Windows Security event — logons, account changes, Kerberos tickets |
| The Security time column alone | Every Sysmon event — processes, file writes, DNS queries |
| Just those two combined | 344 events across three more channels, including the service-installation records that answered a 400-point question |

The failure mode is invisible. Converting an empty value to a date gives you
nothing, and "nothing is between these two dates" is false, so rows disappear with
no error at all. Hours went into a confident, repeated, completely wrong conclusion
that certain events simply didn't exist in this dataset.

The fix became routine after that: normalise every source's time column into one
field, then check that the total row count matches the count of rows that actually
got a time, per channel. If those two numbers differ, something is switched off.

The rest ran on five moves.

**Subtract noise by path, with a reason written down.** 18,250 events became
readable by cutting to one host, then one event type, then dropping the
log-forwarding agent, then system accounts, then the browser's renderer swarm.
About 20 events left and the answer visible by eye. Exclusions were always by full
path rather than by name, so a malicious binary wearing a familiar name somewhere
else wouldn't get hidden along with the real one.

**Judge by parent and children, never by name.** This decided more questions than
anything else. The same Windows binary showed up twice five minutes apart, once
benign and once as the implant. A system process with nineteen children was
ordinary; a different one with seventeen command prompts underneath it was the
intrusion.

**Ask what a process did, don't guess what it might have done.** Filtering on a
specific process ID gives you the operator's actual keystrokes in order, including
commands nobody would have thought to search for. Running the same pivot against
the malware's filename exposed the escalation, the persistence, the injection, the
exfiltration tool and the domain controller access in a single result set.

**Stack count, rarest first.** Sorting by frequency ascending puts the things that
happened once at the top, which is where intrusions live.

**Name the field that would disprove the conclusion, then go look at it.** Four
questions in this hunt were "is this real or is this noise", and all four came out
right that way rather than by judging how plausible the story sounded.

### What went wrong

| Mistake | Cost |
|---|---|
| Trusting the documented table name | The docs described a different dataset than the one deployed |
| A time filter quietly hiding entire log sources, three times | Hours, plus a wrong conclusion repeated for most of a session |
| Assuming a column held what its name implied | Several queries run against a serial number |
| Narrowing the window around where the activity seemed to be | Twice hid the answer; both times the real event was 30–45 minutes earlier |
| Filtering on an assumed mechanism | The technique had variants, and filtering for one made the other invisible |

The pattern is hard to miss in hindsight. Every expensive mistake was a `where`
clause with an assumption baked into it. Not a hard query, not a missing skill — a
filter that quietly excluded the answer.

---

## Takeaways

No exploits were used anywhere in this intrusion. No zero-day, no cracked password,
no vulnerability. Every stage used a legitimate tool or a documented Windows
behaviour, chosen specifically because it looks normal: a trusted Microsoft binary
to run the malware, an auto-elevating settings program to get admin, a real Windows
service to hide in, commercial remote-desktop software for persistence, a popular
backup tool to do the theft.

Local administrator is the hinge the whole thing turns on — not because it grants
power over other machines, since it grants none, but because it allows reading the
memory where credentials live. If the user had been a standard user, the escalation
trick would have achieved nothing and this probably stops at one workstation.

The persistence was deliberately spread across hosts, which matters for response:
cleaning the machine you found it on leaves the others running. Enumerate
everything before remediating anything.

And it's worth saying plainly that the employee did nothing careless. She got
something that looked exactly like her job and worked hard to open it. Blaming her
would be unfair and also useless, because half a dozen ordinary controls would have
stopped this without anyone needing to spot anything.
