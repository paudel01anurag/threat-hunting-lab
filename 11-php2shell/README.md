# Hunt 11 — PHP2Shell: The Sensors Stayed Up

**18 flags · 1,750 points**

A cluster of audit alerts came off a medical group's public web server: the web
service account had written a file into its own document root. That account serves
pages. It doesn't create them. Everything that followed happened on that one machine,
and most of it was recorded by the very tools the intruder then tried, and failed, to
switch off.

---

## The brief

| | |
|---|---|
| Organisation | A regional multi-specialty physician group with a public WordPress site for scheduling and practice information |
| Estate | One internet-facing Debian server running Apache, PHP and a local-only MySQL database |
| Telemetry | Seven tables: the web access log, the web and PHP error log, an enriched HTTP feed rebuilt from packet capture with headers and bodies, Sysmon for Linux, auditd, syslog and the authentication log |
| Trigger | Audit alerts for file writes to the web root by the web service account |
| Window | Twelve hours of a single day |
| Based on | A PHP memory-corruption chain reachable through upload handling, followed by a header-driven webshell, written for the lab |

The baseline in the brief did a lot of work. Web traffic was almost all page fetches.
The service account never started a shell. Administrators logged in over SSH from two
known addresses in working hours. The database listened only on the loopback
interface. And there was no second host in scope, so any claim of lateral movement
would have to be proven or disproven from the data.

---

## What happened

One outside address scanned the site with a common scanner that announced itself in
its user agent. Later the same address began sending upload-style
requests, the kind a browser sends with a file attached, although no file was being
uploaded. PHP routes that request type through a handler that runs before any
application code, and a flaw in that handler was the target. Each attempt left the
same set of three warnings in the error log. There were twenty-five attempts.

When it worked, a new PHP file appeared in the document root, named to pass for an
uptime check. Asked for normally it returned a small, healthy-looking status reply.
Asked for with one particular custom header, named to look like the organisation's
own debugging header, it decoded the header's value and ran it as a command. The
commands were wrapped in two trivial encodings, one inside the other, so that the
usual automatic decode of the outer layer produced gibberish.

Through that channel the intruder looked around as the web service account: who am I,
what is this machine, what network is it on, who are its neighbours, what is
listening. The listening-services answer pointed at the local database. They also
looked for the monitoring, found all three components, queried the audit log for
their own activity, and tried to stop every one of them. Each attempt was refused,
because the account they held has no right to stop a service.

The password file for system accounts was out of reach for the same reason. The
WordPress configuration file wasn't, and it holds the database credentials in plain
text because the application needs them at start-up. With those the intruder read
the user table, first the roster, then the password hashes, and finally the whole
table, encoded for return. A scheduled job was added to the service account's own
schedule, pointing at a hidden file in memory-backed storage.

Nothing left by a separate route. The stolen material came back as the web server's
own responses to the intruder's requests.

---

## How the flags were found

### The access log couldn't see the commands

A standard web access log records the method, the path and the status. It doesn't
record arbitrary request headers. Every command the intruder sent was in a header, so
in the access log the whole intrusion looked like repeated, successful requests for a
status-check page. Only the packet-capture feed carried the header and its decoded
value. Which log can see a thing depends on what the program writing it was built to
keep, and here the default answer was that it kept nothing useful.

### One time column was pinned to a single second

Every table carried two timestamps. One was the event time. The other was ingestion
time, and on the endpoint table it had the same value, to the second, on every row.
Scoping on it would have put the whole twelve hours into one instant. The error log
then turned out to keep a different clock from the rest, which is the kind of thing
that only shows when each table's range is checked on its own before any are joined.

### Running is not succeeding, and the attacker checked too

The commands to stop the monitoring ran. Process telemetry proves that much and no
more. What settles the outcome is that the intruder captured the exit codes, asked
the system whether each service was still active, and then tried again. People don't
retry what worked. The monitoring stayed up for the whole intrusion, which is also
why the telemetry can be trusted end to end: there's no gap in it made by the person
it was recording.

### A query that could never match

A check for whether a database command carried a password came back false on every
row, including rows where the password was plainly visible. The operator used matches
whole terms, and the flag and its value were written as one term, so the condition
couldn't be true for any input. Nothing errored. The fix took one line, and it was
found only because the query was run and its output read rather than trusted. Run
correctly, it showed something the first pass had missed: two attempts made without
the password, both silent failures, before the intruder went back to the stolen one.

### Proving the thing that didn't happen

The lateral movement question was answered from what the decoded commands contained
and from the authentication log: no remote-access tooling in any command, and no
logons beyond the administrators' baseline. The intruder did list the neighbouring
hosts. Looking toward other machines isn't the same as reaching them. One supporting
check had to be dropped, though. The endpoint table's network destination column was
empty on every row, so "no outbound connections" from that table was a blind spot
and couldn't be offered as a finding.

Root-owned database probes turned up in the same search as the intruder's queries, a
version check repeated on a timer. The intruder never held root. Attributing those
rows to the attack would have inflated it.

---

## Takeaways

An unprivileged service account was the control that held. It couldn't read system
password hashes, couldn't stop a service and couldn't clear the audit rules, so the
intruder stayed inside the web application's own reach. That reach still included
the configuration file with the database password and, through it, every user's
hash. Least privilege limited the damage and didn't prevent it.

The persistence choice was made with the responder in mind. Memory-backed storage
never touches disk, so an image of the drive holds nothing to carve, and a reboot,
the usual first reaction, wipes the file while the scheduled entry that points at it
survives. The implant itself was a copy of an ordinary system binary under another
name, which is to say there was no malicious file to find by hash.

And the exfiltration had no second destination. It rode back on the same request and
response pairs as the commands, to the same address, inside ordinary web replies.
There was nothing extra to block. Inspecting what a web server says back, rather than
only what it's asked, is the gap this hunt points at.
