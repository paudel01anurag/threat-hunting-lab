# Hunt 04 — Flowforge: Seventeen Minutes

**25 flags · 2,425 points**

An AI company, a ransom note in a database, and an attacker that turned out not to
be a person at all. This was the first live community hunt in the series rather
than a practice one.

---

## The brief

| | |
|---|---|
| Organisation | Flowforge, an AI-workflow company |
| Estate | Four Linux servers: a workflow app, object storage, a database, a configuration platform |
| Telemetry | Sentinel, ten tables covering processes, network, audit, syslog, containers and an LLM agent log |
| Trigger | An analytics rule: a service account started a process it had never started before |
| Window | One evening, roughly seventeen minutes |
| Based on | A public Sysdig disclosure, assessed as the first end-to-end ransomware operation driven by an AI agent |

One line in the brief shaped the whole investigation. A single question was
genuinely unanswerable from the telemetry, and inventing detail to fill it would
score nothing.

---

## What happened

Somewhere, before any of this, a person typed one sentence into an AI agent. It
didn't name a server, a weakness or a tool. It said, more or less: get into
Flowforge, find what matters most, lock it up, and leave a bill.

Then they stopped typing. Nothing else in the entire intrusion came from a human.

Flowforge builds AI workflows. On a Thursday evening in July its four servers were
doing what they always did. Developers had spent the day running small Python
one-liners from their shells. The company's own AI assistant had been summarising
failed pipeline runs and drafting release notes. The backup job had already dumped
the database twenty-seven times.

At 19:20 a script on the internet knocked on the workflow app. Not on the login
page. It went straight to an endpoint whose whole purpose is to run Python so the
editor can check it's valid, and which had never been taught to ask who was
sending it. A fix had been available for more than a year. The app was also
listening on every network interface, so anyone who could reach the server could
reach that endpoint.

In the same second, the agent wrote down its plan: the target, the port, the
endpoint, the published vulnerability. Then it did exactly that.

The server ran the code and said yes. Four seconds later a new Python process was
running, handed its instructions inline as an encoded blob and never saved to disk.

At 19:21 an alert fired. Nobody had seen the request, and nothing had matched a
signature, because there was nothing to match. The rule fired on behaviour. An
account that exists only to run a web service had started an interpreter it had
never started before.

A minute later the new process called out to the attacker, on a port nothing
legitimate in the building ever used. Everything else Flowforge talked to on the
internet went through the standard web port.

At 19:25 it went for the keys.

A workflow platform connects to everything, so it keeps credentials for everything,
in its own database. The agent pulled two tables out of it using the same backup
utility the nightly job runs all day long. Same tool, same kind of command. The
difference was which account ran it, and that it took only the tables holding
secrets instead of the whole database. Two hundred and fourteen secrets came out.

Six seconds later they were sorted. AI model providers in one pile, cloud platforms
in another, database logins, crypto wallets. Then the agent ranked them by what
would open the most doors next. A person does that triage over a morning. This took
one tool call.

At 19:27 a second interpreter started, launched by the first, and swept the
internal network. Three services answered inside five seconds: the object store,
the database and the configuration platform.

The object store still had the password it shipped with. The agent logged in with
the factory credentials and went looking for infrastructure files, the kind that
describe an entire environment and tend to carry the credentials for the rest of
it. It found one. The storage service answered in a different format from the one
the agent expected, and a script would have crashed right there. The agent noticed,
rewrote its own parser, and fetched the file again. It lost about a second.

That file pointed at the configuration platform.

At 19:34 the agent tried to make itself an administrator there, forging a login
token with a signing key the product had shipped unchanged for years. The request
was rejected over a mistake in what it had sent. It read the error, fixed the
mistake, and sent it again. Thirty-one seconds after the rejection, a new account
existed, named to look like routine maintenance.

Back on the entry host, it made sure it could return. A scheduled job went into the
web service's own account rather than the system-wide schedule, set to pull fresh
code from the attacker and pipe it straight into Python. No new file, no extra
privilege, and invisible to anyone only checking root's jobs.

It also asked the container runtime what was running. That question was logged. The
answer never was. Whatever the agent saw through that socket is gone, and no amount
of querying will bring it back.

At 19:36 it reached the database. It didn't upload ransomware. It asked the database
to encrypt more than a thousand of its own rows with the database's own built-in
function, dropped the original tables, created a new one, and wrote a note into it.

The note gave an email address and a Bitcoin address for payment.

The Bitcoin address was the example from Bitcoin's own documentation. It turns up in
tutorials everywhere. Nobody has ever been paid at it and nobody ever will be. The
agent hadn't created a wallet. It had completed a familiar string from its training
data, and nobody caught it, because there was nobody there to look.

The encryption key had been generated on the fly and never kept. So the demand
couldn't be paid, and paying it wouldn't have helped anyway.

Every step of this also passed through an AI policy gate that was installed, running
and reviewing each action. It recorded the same verdict every time: allow, no policy
matched.

Seventeen minutes, start to finish. One sentence from a human.

---

## How the flags were found

Everything lived in one unified table with a column naming which sensor produced
each row, which sounds convenient and mostly isn't. The habit that worked was to
stop scanning the schema and instead ask, before every query, which program would
have written the thing being looked for. A web request is recorded by the web app,
not the operating system. A login to a storage service is recorded by that service,
not by Linux, because the service keeps its own user list. A decision is recorded
only by whatever made it.

That question picks the table. Field names follow afterwards.

The workspace was shared with a second exercise, so every query against the agent
log needed scoping by run identifier. Skipping that quietly mixes two different
intrusions into one result set.

### Checking absences instead of asserting them

Three times an empty result looked like evidence and wasn't.

A colleague's conclusion that the payload was fileless rested on its process event
carrying no file hash. Counting the field across the whole dataset showed that no
process event carried one, including entirely ordinary tools. The empty field
described the sensor, not the payload. The real evidence for in-memory execution
was the command line itself.

The same trap immediately followed: the file-event table appeared to show nothing
written on the entry host, but that table held six rows in total and none from that
host at all.

The third became a scored question worth 150 points, and full credit went to saying
plainly that it could not be answered. The container runtime had logged a request
and discarded the response, so what the attacker saw through that socket is not
recoverable. Naming the gap scored; inventing a plausible detail would have scored
nothing.

An analyst who can't tell "I didn't find it" from "it isn't there" will understate
the size of a breach.

### Lineage, not names

Three families of Python ran on the entry host in the same hour: developers typing
one-liners, the workflow engine executing flows, and the attacker. Same binary, same
host, overlapping accounts, overlapping directories. Nothing about the name,
location or user separated them.

The parent process did. People start interpreters from a shell. The workflow engine
starts them from its worker. The attacker's were started by other interpreters, and
a Python process whose parent is Python is not a person typing.

The same idea decided the credential theft. The backup utility ran twenty-eight
times that day and one of those runs was the theft. A rule alerting on the tool
name would page an analyst nightly and still miss it. The account that ran it, and
the fact that it took only the two tables holding secrets rather than the whole
database, are what separate the two.

### Baselines already in the data

Most questions came down to building the normal picture first and letting the
outlier fall out of it. The metadata service was contacted constantly by a
credential daemon, so contacting it proves nothing; the process doing it is the
signal. Every legitimate outbound connection used the standard web port, so the
port mattered more than the address. Ordinary activity scattered across the working
day with long gaps, while the intrusion was one unbroken burst.

None of those baselines needed threat intelligence. They were sitting in a single
day of the company's own logs.

---

## What the telemetry couldn't say

The container log kept every request and threw away every response, so the contents
of one reconnaissance step are permanently unavailable. No process event on the
estate carried a file hash, which means hash-based detection could not work there
at all, regardless of this incident.

Both are findings about the defences rather than the attack, and both belong in a
report whatever the attacker did.

---

## Takeaways

Nothing was broken into in the usual sense. An internet-facing endpoint with no
authentication and an overdue patch, a storage service on its factory password, and
a configuration platform on its default signing key. Three separate defaults, each
one left as it shipped.

An agent can't think silently. To choose its next move it has to produce text, and
text gets logged. For once the attacker's intent sat in the telemetry right next to
its actions, timestamped, a second before each one. That's a genuinely new advantage
for defenders, and it only exists while the agent is running somewhere its logs can
be read.

What gives an agent away is tempo and breadth rather than tooling. Hundreds of
secrets triaged in one call. A parsing failure fixed in a second. A whole kill chain
across four servers in the time it takes to drink a coffee. Every tool it used was
legitimate, so speed was the thing it couldn't disguise.

Hallucination turned out to be a fingerprint too. Any human operator, however
careless, checks the wallet address before sending a ransom note.

And a control that's present isn't the same as a control that works. The policy gate
had no policies covering an unrecognised agent, so it allowed everything while
correctly blocking the company's own assistant. The hash-based detection had no
hashes. Both were running the entire time.
