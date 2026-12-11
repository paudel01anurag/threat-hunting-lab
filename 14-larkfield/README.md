# Hunt 14 — Larkfield: The Alerts Fired All Night

**31 flags**

A consulting firm ran an open-source AI agent builder on the public internet.
Analytics rules began firing at 21:24 one evening and kept firing until morning,
and nobody triaged them. What eventually raised the incident was something else
entirely: six hours later an on-call engineer noticed a process on the application
server calling an outside address at a steady rhythm.

---

## The brief

| | |
|---|---|
| Organisation | A consulting firm running an open-source AI agent builder for client work |
| Estate | Two Linux hosts in the SIEM, an application server behind nginx and a PostgreSQL database, plus an Azure storage account holding client documents. A third host, used by operations, was collected nowhere |
| Telemetry | Application logs, endpoint process, network and file tables, syslog, the database statement log, storage access logs, sign-in and control-plane logs, file integrity monitoring, and the alert queue |
| Trigger | Analytics rules firing unattended since the previous evening, plus a steady outbound rhythm noticed by on-call at 04:00 |
| Window | Seven hours stated, inside eight days of available telemetry |
| Based on | Two disclosed vulnerabilities in the agent builder, chained together |

Two things set the terms, and both were about boundaries rather than evidence.

The stated window covered seven hours. The intrusion ran for more than two days.
Every query lower-bounded to the brief returned a tidy, complete-looking picture
that stopped around noon on the second day, and the only way to find out otherwise
was to widen the bound and watch the row count keep climbing.

The file integrity monitor stopped during the incident and never resumed. Sixty-six
rows in total, the last of them written at 01:48 on the night in question. No claim
about a modified file could rest on it, and why it stopped was a question in its own
right rather than a footnote.

---

## What happened

The platform was two patch versions behind, which left two separate flaws reachable
from the internet at the same time. One let an unauthenticated request reset the
password on an existing account. The other let an authenticated user load a node
definition that executed code on the host. Neither is interesting alone. Chained,
they take an attacker from nothing to a shell as the application's service account.

Ten addresses hit those two routes during the week and got nothing. The eleventh
reset an administrative account's password, logged in with it, and reached the node
endpoint. Everything after that happened as a child of the agent builder's own
process.

The first thing the shell did was read the application's environment, which held the
database password and a storage account key. The key was in use against the storage
service from an outside address about a minute and a half later, which is a short
enough interval that the two events are effectively one action.

From there the intrusion split. On the database side it connected with the
application's own credentials, enumerated the schema, and copied a client project
table out to a file on disk. An attempt to dump the whole database with the
command-line tool failed, because the client installed on that host was older than
the server and refused. On the storage side it listed the client documents container
twice and then downloaded it, 55 files and roughly 130 kilobytes, in a ranged bulk
transfer that the service recorded as partial-content responses rather than the
ordinary success code most people filter for.

Persistence went in as a user-level scheduled task set to run at boot, pointing at a
script named after the platform's own health check. The implant called out every
thirty seconds with jitter, and kept calling for a further two days after the
incident window closed. Shell history was cleared on the way out.

---

## How the flags were found

### Ten scanners and one intruder, on the same two routes

The route question looked like it needed an indicator list and didn't. Filtering the
web log to the two interesting endpoints and excluding internal addresses returned
eleven external sources. Ten of them show only failures, the same two paths, the same
error and abandon codes, which is what untargeted scanning looks like. One shows the
reset succeeding and then a session continuing into the authenticated endpoint. The
discriminator was outcome, not origin, and it needed no reputation data at all.

### The sweep before the work

A burst of capability checks ran in a single second, testing for eighteen tools one
after another. It reads as reconnaissance of the host's toolbox before committing to
a method, and it turned out to be the cleanest behavioural marker in the whole
intrusion, because legitimate software does not interrogate its own environment that
way.

It also produced the most instructive mistake of the hunt. Written as a rule matching
the executable path, it returns nothing, because on that distribution the command is a
shell script and the recorded image is the shell. Matched on the command line instead,
it fires twice across eight days, both times the attacker. A rule that cannot fire
looks identical to an environment that is clean.

### A process ID that belonged to the wrong program

Tracing the database dump attempt ran into a wrapper. On Debian-derived systems the
dump command is a Perl script that works out which server version is wanted and then
replaces itself with the matching binary, in the same process. Two different programs
share one process ID, in sequence, and the telemetry shows the second one without ever
showing a child being created. Reading the first few rows of the raw event rather than
projecting the fields that seemed relevant is what surfaced it.

### The window ended, the channel didn't

The beacon was measured at a thirty-second interval and reported as running until
shortly before noon on the second day. It wasn't. Re-running the same count across the
full span of available telemetry instead of the stated incident window showed roughly
a hundred and twenty connections an hour continuing for another two days. The original
query had been bounded by the brief, and the brief described the investigation, not the
intrusion. The channel outlived the window by a factor of four.

Dwell time was reported as a floor for the same reason. Persistence was never observed
being removed, so the data establishes a minimum and cannot establish a total.

### Which key signed the request

The storage service records how each request was authorised. That turns a vague
question about credential exposure into a precise one, because the log distinguishes a
delegated signature with an expiry from the account's master key, and it records which
of the two account keys did the signing. It was the master key, which does not expire
and is not scoped, so the remediation is a rotation that breaks every legitimate
consumer of that key at the same moment. Naming the specific key moved that from a
recommendation to a measurable blast radius.

### Who was at the keyboard

The last question was whether a person or an automated agent ran the intrusion, and
the answer came from a terminal feature rather than from behaviour. The collector had
stored the bracketing markers that a terminal wraps around pasted text, as literal
characters inside recorded command lines. Those markers exist to tell an interactive
shell that what follows was pasted rather than typed. A script invoking a shell
produces none of them. Their presence puts a human at an interactive terminal, pasting
prepared commands, which is also consistent with the long idle gaps between bursts of
activity.

### Three things that looked like findings and weren't

A second account reading from the same storage container during the window turned out
to be a scheduled compliance scanner with a months-long history of doing exactly that.
A process name that appeared in a command line, and looked like a staging binary, had
never existed on the host, because the command line was a pattern being searched for
rather than a program being run. A database rule number that implied a third host
turned out to resolve to the loopback address on the database server itself. Each one
would have added a host or an actor to the report that was never there.

---

## Takeaways

The detections worked and the response didn't. Seventeen distinct rules fired sixty-three
times during the window, against a nightly baseline in the low hundreds, which means the
signal was present and the volume wasn't even unusual. Nothing in the telemetry shows a
gate between an alert firing and somebody deciding about it. Adding a detection to an
environment in that state changes nothing, and the recommendation that follows from the
evidence is about the route an alert takes after it fires, not about coverage.

Alert fatigue had a specific engine behind it, too. A legitimate nightly maintenance task
raised a high-severity alert on both hosts every single night, with a title that points a
responder at the wrong behaviour. A rule that cries wolf nightly for months is training
people to close its descendants.

Collected and transmitted stayed separate throughout. The client documents served out of
storage are proven by the storage service's own records, which log each object and its
size. The database table copied to a file on disk is proven only as far as the file. No
network event ties that file to an outbound transfer, so the honest verdict is that the
data was staged, that transmission is a reasonable inference, and that the logs do not
establish it. The two claims carry different weight and the report keeps them apart,
because the notification decision rests on the first and not the second.

Credential blast radius is a property of the credential, not of the breach. A delegated,
expiring signature would have aged out on its own. The master key does not, so it stays
valid after the hosts are rebuilt and the implant is gone, and rotating it is a scheduled
outage rather than a cleanup step.

The platform was the perimeter and nobody had treated it as one. An agent builder that
accepts node definitions is an execution service by design, and it was reachable from the
internet, two versions behind, with its service account holding a database password and a
non-expiring cloud key in a file it has to be able to read.

A query bounded by the window in the brief answers the question that was asked rather than
the one that matters.
