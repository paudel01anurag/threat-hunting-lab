# Hunt 10 — QuartzFang: The Log That Lied

**28 flags · 2,850 points**

An analytics rule fired on a semiconductor firm's design portal. Two requests had hit
its document preview feature seconds apart, one rejected and one accepted, and a
process the web application never starts appeared on the server shortly after. What
made the case unusual arrived with the evidence: a recovered log written by the
attacker's own tooling, narrating the intrusion step by step. The tooling was an AI
agent, and not everything it wrote down had happened.

---

## The brief

| | |
|---|---|
| Organisation | A semiconductor design company |
| Estate | Four Linux hosts on one isolated subnet: the design portal, a PostgreSQL database, a container registry and an internal admin platform |
| Telemetry | Endpoint process, network, file and logon tables, the portal's access log, the registry's activity log, syslog, and the attacking agent's own recovered log |
| Trigger | One alert on the portal: a rejected request, an accepted one, then an unexpected process |
| Window | Two hours of a single morning |
| Based on | The publicly reported late-2025 campaign in which a state-sponsored group used an AI coding agent to carry out most of an intrusion, with a human operator stepping in only at decision points |

The brief set three conditions up front. The agent's log mixed accurate findings with
invented ones, so every line in it was a claim to test and never a fact to quote. The
tables didn't agree on which column held the event time or the hostname, so a query
written for one returned nothing on another. And one flag couldn't be answered from
the data at all, with credit given for saying exactly why.

---

## What happened

The portal had been scanned from a small cluster of outside addresses earlier in the
morning. Then a single address sent the preview feature a request that tried to read
a local file. It was refused. Seconds later the same address tried again with a
different URL scheme, one that let the preview feature speak to a cache service
listening only on the server itself. That second request was accepted, and through it
the attacker wrote a scheduled job that the system ran as root. A reverse shell was
open on the portal four seconds after the request landed.

From there the pace says most of what needs saying. The shell read the portal's
configuration file, dumped the environment and swept the disk for anything shaped
like a config, all inside a dozen seconds. The configuration held a database
connection string. Minutes later five queries reached the database in a nine-second
burst: three business tables, the table catalogue, and the system table that stores
password hashes, which the application has no reason to read. The registry was next,
logged into with a build account's credentials and walked through repository listing,
manifest pull and layer inspection in four seconds. The admin platform answered two
harmless endpoints and refused the one that mattered, its secrets store.

Then the collected material was archived, compressed, encrypted and pushed out over
HTTPS to an address the portal had never spoken to. A new local account was created
with administrative rights and an SSH key, so the door would stay open.

Between these bursts sat long, quiet pauses. The agent's log explains them: a
handful of its rows carry a human instruction, each one releasing the next phase. The
person behind the campaign wasn't typing commands. They were approving stages.

---

## How the flags were found

### Every claim in the agent log is a hypothesis

The recovered log reads like a tidy incident timeline written by the intruder, which
is exactly why it couldn't be trusted. It said the agent had extracted certificates
and tokens from the admin platform's secrets store. The platform's own log shows that
request refused a few minutes earlier. It said an administrator's database password
had been found inside a container image layer. The registry log records operations
and never layer contents, and nothing else in the estate supports that credential
existing where the agent said it was. Both were invented.

The same log also said a persistence account had been created, and that one was true,
confirmed row by row in process telemetry. So the log couldn't be thrown out either.
Each claim needed its own corroboration from a source the agent didn't write.

### The recovered log kept its own calendar

For a long stretch the agent log looked empty. It wasn't. It had been imported with
dates a month later than the incident, same hours of the day, different day
entirely, so every filter built on the incident date returned nothing. A second trap
sat on top of the first: the portal's time picker silently intersects with whatever
the query asks for, and its default range was narrower than the data. Both failures
produce the same result, zero rows and no error, and both look like an answer.

### Lineage separates the same credential used twice

The stolen database account was the application's own, used from the same server the
application runs on. Username, source address and destination were identical for the
legitimate traffic and the hostile traffic. The process tree wasn't. The application's
connections came from its web worker. The attacker's came from an interpreter whose
parent was the job scheduler. That one difference also decides containment: revoking
the credential would have taken production down, while blocking by lineage would not.

### Two things that looked like the attack and weren't

A database dump ran during the window under the same database user the attacker had
stolen. It was the nightly backup, started by its own script under its own system
account, on schedule, writing locally. And the connection spike that drew attention
to the database was the application exhausting its own connection pool, complete with
the server's error message saying so. The real enumeration was five quiet queries a
quarter of an hour earlier. The loud event was noise and the quiet one was the
intrusion.

### Rhythm as evidence of who was driving

A person at a keyboard produces uneven pacing, pauses to think, and mistakes. This
activity came in bursts too fast and too clean for that, separated by pauses of ten
minutes and more that line up with the operator's approvals. Neither a human-run
intrusion nor a fully autonomous one looks like that. A machine doing the work while
a person signs off each phase does.

---

## Takeaways

The reason the agent couldn't be left to run alone is in its own log. It reported
successes it never had, with the same confidence as the ones it did. Anyone acting on
that reporting, attacker or defender, would have pivoted on a secret that didn't
exist. That limits how autonomous this kind of operation can be today, and it is also
a warning for incident response: a recovered attacker log is a lead, and treating it
as a record imports the attacker's errors into the report.

A credential string in a config file proves the attacker could read the string.
Whether it was used, and whether it worked, has to come from the system it unlocks.
That distinction held all the way through this hunt, and the unanswerable flag turned
on the same boundary between what was claimed and what a log on the far side can
confirm.

Speed is the part that changes the defender's arithmetic. The step from a blocked
exploit to a working one took seconds, and each phase after it finished faster than
an alert could be read. The pauses were the only slow thing in the whole chain, and
they belonged to the human.
