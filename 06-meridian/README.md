# Hunt 06 — Meridian: The Gap in the Sweep

**20 flags · 1,675 points**

A patient portal was broken into, rooted and emptied of its database in under three
hours. An automated defence stack watched the whole thing happen. It caught the
intruder, named what it found, blocked the data leaving — and the attacker kept root
access the entire time anyway.

---

## The brief

| | |
|---|---|
| Organisation | Meridian Health, running a patient portal |
| Estate | A single Linux host: web server, scripting runtime and database on one box |
| Telemetry | Sentinel, eight tables covering web access, Linux auth, process audit, a socket snapshot, network, database, syslog, and the defence stack's own log |
| Trigger | An external address moving through the portal in the early hours |
| Window | Roughly three hours on a weekday morning |
| The complication | A six-service automated defence stack ran throughout, logging its own detections and periodically reverting changes — so it produced telemetry alongside the attacker |

The brief was unusually honest about its own limits. It warned up front that three
things were not recoverable from the logs — the exact credentials, the exact export
queries, and how the first backdoor was staged — and that naming those gaps
correctly scored, while filling them with assumption did not. It also warned that
the defence stack generated noise of its own, and that not every line in the
detection log was the attacker. Both warnings turned out to be most of the work.

---

## What happened

The reconnaissance arrived in phases, and the order was the tell. First a port and
service scan across the web and SSH ports at once. Then a short run of requests
made by hand, each one landing on something real. Then a fingerprint of the web
stack. Only then a wordlist brute-force of the directory tree — eighteen thousand
requests that found almost nothing, because by that point the operator had already
found what mattered by hand.

One of the hand-made requests went straight to a sensitive page that nothing on the
site linked to. The name had been published, a few seconds earlier, in the file
that asks crawlers to stay away from certain paths — which is not an access control
and never was. Listing a path there does not hide it; it advertises it. The page
still required a login, so this was not fatal on its own, but it removed the
discovery problem entirely.

The login itself was the way in. A handful of posts to the authentication form
succeeded without the attacker ever holding an account, through a weakness in how
the form built its database query. Once authenticated, they reached a
configuration-viewer page that read back the contents of any filename handed to it.
They used it twice. The first request climbed out of the web root with a directory
traversal to read the system's account list — a target list of who exists and who
can log in. The second needed no traversal at all, because the file it wanted, the
application's own database configuration, already sat in the directory the page read
from. One page that reads arbitrary files became the account list and a set of
working credentials.

Fifty-seven seconds after that configuration file was read, those same credentials
logged in over SSH as a real account. No brute force preceded it and no failures
were recorded. The password the web application used to reach its database was also
a valid interactive login for a Unix account — two things that should never have
been the same secret. One file read became a shell.

Becoming root took three attempts and interlocked with the defence stack in a way
that only made sense once both timelines were laid side by side. The service
account was refused sudo, correctly, because it had no entitlement. So the attacker
ran a root-owned program with the setuid bit set, which executes with its owner's
privileges regardless of who launches it, and that worked. A few minutes later they
were trying to become root over SSH instead — which only makes sense if they had
*lost* the shell. The defence stack reverts temporary directories on a schedule, and
the setuid shell sat in one. The root login attempts read as the attacker scrambling
after remediation pulled their access out from under them.

Those root logins were worth measuring rather than describing. A handful of failures
against one account, spread over two hours, is not a brute force; a brute force is
thousands a minute, and a password spray is one password against many accounts. This
was a few informed guesses — credential testing. The distinction changes the fix.
"They brute-forced root" points at rate limiting. What actually needed saying was
that root password authentication was reachable at all.

The persistence is where the incident turns. Rather than leave their root shell in a
temporary directory where the stack would find it, the attacker placed a second
setuid root binary in the application's own directory, under a name that reads like a
routine maintenance job. It was detached from any shell, so it survived the attacker
logging out. And it survived every sweep that followed. The reason is the centre of
the whole case, and it is covered below.

From that foothold the implant tried to call home. The network control blocked every
outbound attempt — seventy-three of them, across fourteen minutes and continuing past
the end of the interactive session. But blocking the channel is not removing the
thing generating it. The implant stayed; only its traffic was stopped at the wire.

And then the objective: a full export of the portal's patient dataset, recorded by
the stack as exactly that. For a health provider, that is the whole impact in one
line.

---

## How the flags were found

### Read the deliberate requests, not the volume

The directory brute-force was ninety-nine per cent of all attacker traffic and
carried almost no information, because a wordlist generated it. The dozen or so
requests made by hand were every actual decision the operator took, and each one
landed on something that existed. Sorting by volume buries the signal under the
noise the attacker produced on purpose. The identity of each scanning tool, in any
case, lived in the user-agent string rather than the request path — and every one of
them led with a browser-like prefix so it would pass a glance.

### Path traversal has a signature, and it isn't the page name

Finding the entry point by the page's name would have required already knowing the
name. The technique is visible without it: any request whose query string carries a
`../` or its encoded forms is climbing directories, and nothing legitimate needs to.
That rule finds the intrusion on a host nobody has described, which is the point.
The same held for the privilege escalation — searching for the setuid *permission
bit* rather than the filename finds every setuid binary regardless of where it sits
or what it's called.

### Running is not surviving, and detected is not remediated

Two binaries used the identical technique, the same permission bits, the same owner,
the same launching account. One sat in a temporary directory and matched two of the
stack's cleanup rules, so it was killed. The other sat in the application directory
and matched none, so it lived.

The stack's sweep log is explicit about this. It names the surviving binary, every
sweep, as a non-baseline file in that directory — and takes no action, because it has
a detection for the category and no remediation for it. This is not a detection
failure. The thing was seen, named, and logged in plain sight, repeatedly, and never
touched. Detection coverage and remediation coverage were two different sets, and
nobody had compared them. A finding that is logged, repeated and never actioned is
indistinguishable from never having detected it at all.

### Tell the attacker apart from the defender tripping over itself

The hardest part of the hunt was not the intrusion; it was the automated stack's own
noise. Several of its loudest "detections" fired before the attacker's first request
— the stack reacting to its own startup, reverting changes it had just made, and in
one case logging a "full patient table query" that was really a harmless row count,
seventy-one minutes before the attacker held any database credential at all. Timing
settled every one of these: a detection that precedes the earliest attacker activity
cannot be the attacker. Any report that lists the bootstrap noise as part of the
intrusion is wrong before it starts.

### Measure the claim before you make it

Three plausible conclusions were tested and discarded by counting. The row-count
query was not the data theft. The root logins were not a brute force. And the blocked
outbound attempts did not belong to the interactive SSH session — aggregated, they
ran well past it, through the second implant's lifetime. Each was the obvious reading;
each was wrong; each fell to a single query that measured rather than assumed.

---

## What the telemetry couldn't say

Three gaps, all declared in the brief, all confirmed rather than guessed around.

The exact credentials are not recoverable. The web log records that the configuration
file was read and how many bytes came back, never the body, so the password that
became an SSH login is known to exist and to have worked, but not its value.

The exact export statements are not recoverable in full for the same reason the
contents aren't — the theft is established by the stack's own "export" event and the
database's record of a non-local connection, not by a captured query returning rows.

And nothing records the first setuid shell being created. No copy, no compile, no
permission change. The binary's existence and execution are both proven; its staging
is not. The honest version of each of these scored. Inventing the missing detail would
not have.

---

## Takeaways

The one worth carrying out of this hunt is the difference between **seeing** a thing
and **doing** something about it. The defence stack here was not blind. It saw the
scanning, saw the root binary, saw the export, and blocked the outbound channel. On
paper that is a stack doing its job. In practice the attacker held root persistence
the entire time, because the one thing the stack never did was remove the implant it
kept naming. Blocking command-and-control traffic at the network reads as a win and
is not one if the host generating it is left running; the attacker simply waits for a
channel that isn't filtered. Every detection category needs to map to either an
automated response or an alert a human actually receives, or it is decoration.

The near-miss worth noting is that two controls genuinely held — the service account
had no sudo rights, and root password authentication did not succeed. Those are the
reason the attacker needed the setuid trick at all. The failure wasn't that nothing
worked; it was that what worked and what was watched were different lists, and the
gap between them was exactly wide enough to fit a root shell.

And the credential reuse underneath all of it is the kind of thing that looks minor
until it's the whole intrusion. A database service password that is also a shell
login, held in cleartext in a file the application must read to function, turns a
single arbitrary-file-read into interactive access in under a minute. The file-read
weakness was the opening; the shared secret is what made it worth anything.
