# Hunt 12 — Wrong Shell: A Name That Didn't Belong

**30 flags · 2,275 points**

Two reports reached the SOC on the same morning. An IT administrator had noticed a
workstation making repeated web connections to a domain nobody recognised, and the
employee who used that workstation had reported a suspicious email dressed up as a
streaming service. The connections were still going at handover. This was a live
incident on one machine, worked backwards from the symptom.

---

## The brief

| | |
|---|---|
| Organisation | A corporate office monitored by a managed SOC |
| Estate | One Windows workstation and the employee it's assigned to |
| Telemetry | Six tables: Sysmon process, network, DNS, file-creation and registry events, and the Windows Security log |
| Trigger | No alert. A person noticed odd outbound traffic, and another reported an email |
| Window | Seven hours of a single day, given as a starting point |
| Based on | A hands-on-keyboard intrusion over exposed remote desktop, run through an open-source command-and-control framework |

The sections ran in triage order instead of chronological order: the traffic first,
then the process making it, then how that process arrived, and only then what it
did. That order is the method. Each step starts from the one artefact already
confirmed and reaches for the next unknown.

---

## What happened

The process behind the traffic had a name one character away from a core Windows
service host. It was running from the employee's downloads folder, under her
account, in her interactive desktop session, started by her web browser. None of
those four things can be true of the real service host, which lives in the system
directory, runs as a system account in the services session, and is started by the
service manager. It was resolving a single domain that answered with two addresses
in rotation and talking to both over plain, unencrypted HTTP.

The obvious story was a phishing click. The logon records said otherwise. A few
minutes before the process appeared, someone had authenticated to the workstation
remotely with the employee's password, correct on the first try, from a machine that
introduced itself with the default hostname of a penetration-testing distribution.
The inbound remote desktop connection from the same address is recorded one second
before that logon. They logged in, used her browser to fetch the implant, and ran
it. Three and a half minutes, start to finish.

What followed was a person typing. Hostname, network configuration, local users,
administrators, shares, system details. Two hours later an attempt to add the
account to the administrators group, mistyped in three places, then typed correctly
and refused anyway. A Unix directory-listing command, twice, on a Windows machine,
before the right one. Later a third try at more privilege through a different,
built-in policy tool, also refused.

Then the documents folder. Four files were read through the implant, among them a
plain-text file of passwords and a note describing VPN access, and retrieval of
those two was requested with the framework's own transfer command. The operator
never staged or archived anything. Each file was taken from where it sat.

Last came the way back in. A second copy of the implant went into a new folder
under the user's pictures, named to match its surroundings, and a registry entry
was added to start it at every logon.

---

## How the flags were found

### Everything that convicted the process was context

The filename was the weakest evidence in the case and the only part the attacker
chose. Path, account, session, parent and behaviour were all wrong for the binary
it imitated, and four of those five are structural: no configuration of Windows
produces them for the genuine one. A glance at a process list sees a familiar name
and moves on. The same lesson came back in the data theft, where the employee and
the intruder opened the same password file under the same account a few hours
apart. One was the desktop shell starting a text editor. The other was a command
interpreter under the implant. Only the parent told them apart.

### The host writing the log appears in every row

A question asked what the legitimate remote sessions had in common, and the first
answer was the workstation's own name, which did appear on every one of them. It
appeared on the attacker's too. Each remote logon writes more than one event, and
only the network-authentication row carries the name of the machine connecting. The
other row is the local logon process and always names the host itself. A value true
of every row discriminates nothing. Filtered to the right row, the employee's laptop
kept one name across different source addresses while the intruder's machine
had another, which is why a rule keyed on that name would have held where an address
allowlist would have blocked her and still missed them.

### An empty result that proved nothing

The platform's reasoning for the failed privilege escalation was that the two audit
events recording a successful change were absent. They were absent. A census of
every event type in the day showed they were never collected at all, on any row, for
any account. The absence said nothing. The conclusion still stood, on better
ground: every process the implant started ran at medium integrity for the whole day,
which is a thing observed, and the operator kept trying new methods, which people
stop doing once one works. An earlier negative in the same hunt had been sound for
the opposite reason. No failed logons from the attacker's address meant something
because failed logons were demonstrably being recorded, thousands of them, from the
rest of the internet.

### What was typed and what was done are different tables

The persistence looked broken at first. The command history showed an upload to one
place and a registry entry pointing at another, with no copy between them. The file
table showed the implant writing the second file itself. A framework performs file
operations inside its own process, and no command line is generated for something
no shell was asked to do. The same blind spot had already cost a flag earlier, when
filtering to the implant's direct children returned the command interpreter each
time and hid the actual tools one level further down.

### Two clocks

The implant's connections settled into a steady forty-minute interval, three
consecutive gaps within eight seconds of each other. It was tempting to read the
operator's presence off that rhythm, and a prediction made that way failed: a burst
of commands sat squarely inside a stretch the connection timing called idle. The
connection interval measures the implant's sleep timer. Command timing measures the
person. They're separate signals, and only the second says when someone was there.
Ingestion time, for its part, was three days adrift of event time on every table
checked.

---

## Takeaways

Remote desktop was reachable from the internet, and the Security log shows what that
means in practice: several thousand failed logons in a day from unrelated sources.
The intruder didn't need to join in. They arrived with a working password while the
guessing went on around them. How the password was obtained isn't in this data.
There's no mail telemetry in any of the six tables, and the reported email fits
without being evidence.

The operator's planning was better than the operator. The naming was deliberate and
consistent, a whole persistence path built on one theme. The execution left a
default hostname in the logon record, Unix habits in the command history and, in one
pasted upload command, the attacker's own home directory with the framework's name
in the path. That last artefact moved the framework from something the case notes
asserted to something the telemetry shows.

The standard account held. Three attempts at administrator rights failed, so the
persistence could only be written per user, nothing was installed machine-wide, and
no connection was ever made to another internal host. The same boundary that stopped
the escalation shaped everything after it.

One limit has to be stated plainly. The logs show which files were read and that
retrieval was requested. They carry no payload and no byte counts, so they can't
show that anything arrived at the other end. And the sensor had already labelled
the registry change as persistence at the moment it was written. Nobody acted on
that label. The response began hours later because a person looked at some traffic
and thought it was odd.
