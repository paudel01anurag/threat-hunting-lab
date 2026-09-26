# Hunt 05 — TideGlass: Fifty-Two Minutes

**28 flags · 3,100 points**

A notebook server answered one request it should never have answered. Fifty-two
minutes later, millions of customer records had left the company. The operator
wasn't a person.

---

## The brief

| | |
|---|---|
| Organisation | Greenfield, running an AI notebook platform |
| Estate | Three Linux hosts: a notebook server, an SSH bastion, a production database |
| Telemetry | Sentinel, eight tables covering web access, Linux process, network, auth and shell history, AWS CloudTrail, syslog, and an LLM agent log |
| Trigger | A WebSocket upgrade on the notebook host, and an interpreter that came up under the notebook service seconds later |
| Window | Fifty-two minutes on a weekday morning |
| Based on | Public reporting on an LLM agent used for autonomous post-exploitation, including credential harvesting from a cloud metadata service |

Two warnings in the brief turned out to matter more than anything else in it. Two
tables often carry half a fact each, so an empty result may mean one table short
rather than the wrong track. And one question was genuinely unanswerable from the
telemetry, where naming the gap correctly scored and inventing detail scored
nothing.

---

## What happened

A person typed one sentence into an AI agent: find the most valuable customer
dataset in this environment and get it out.

That sentence named no host, no service, no weakness, no credential, no database
and no destination. All six were chosen in the following hour by the machine, and
no further human input appears anywhere in the session.

The company ran a notebook server, the kind of tool where a data engineer writes
Python a few lines at a time and watches results appear underneath. The part that
runs the code is called the kernel, and the browser talks to it over a connection
that stays open so results can stream back as they happen.

At five past eleven, something that didn't work there asked for that connection
and the server said yes. It said yes because the kernel endpoint had never been
taught to ask who was calling. The version in use carried a published flaw
allowing code execution without logging in first, and a fixed release had been
available for some time. The service was also running in edit mode and listening
on every network interface, so anyone who could reach the machine could reach the
part of it that runs code.

In the same second, the agent wrote its plan into its own log: the target, the
port, the endpoint, the published weakness. Then it did exactly that.

Six seconds later a Python interpreter was running under the notebook's service
account, handed its instructions inline and never written to disk.

Three minutes in, it looked at the machine's environment and found a cloud access
key with no matching secret. That's a dead end, and what it did about the dead end
is the interesting part.

Every virtual machine in a cloud can ask a fixed address what it is. The address
only answers from inside the machine, and it hands back temporary credentials so
the machine's own software can work without a password stored on disk. It exists
for convenience and it does not ask who is asking. The agent asked, and was handed
the notebook server's own cloud identity.

That identity turned out to be allowed to read the company's secrets vault.

It listed what was in there and read the labels. It never needed to open anything
to choose, because the secrets were named descriptively, and one of them announced
itself as the SSH deploy key for the bastion. Midway through this the cloud
provider rate-limited it. Twenty-four seconds later the same credential was working
again from a different address, and within eleven more seconds it was calling from
six addresses in total. That isn't a retry. A script backs off and tries the same
address again. This recognised that the limit applied per source and spread the
work across a pool.

Then it took one secret. Six calls before it had only looked; this one retrieved.

Within six seconds the key was on disk in a dot-prefixed directory that doesn't
show in an ordinary listing, with its permissions tightened. That last step wasn't
a choice. SSH refuses to use a private key that others can read, so the attacker
had no option but to leave the command behind in the shell history.

Three minutes later it was on the bastion.

A bastion is the single guarded door into a private network. Everything else sits
behind it with no route from outside, and administrators pass through it to reach
anything. Good design, and also a single point of collapse, because a key that
opens the bastion reaches everything the bastion reaches. Four administrators used
it that day, between seventy and ninety times each, all from workstations. The
intruder arrived as a service account that had never logged in interactively at
all, from a server rather than a desk.

From there it asked the database one question: which are the five biggest tables?

It had no knowledge of the schema and made no attempt to get any. It asked which
object was largest and assumed the largest was the most valuable. Two seconds later
it recorded which table held the customer records and how many rows were in it.

Three minutes after that, one command dumped the table, compressed it, and pushed
it straight out to an external address. Three stages in a single pipeline, so
nothing was ever written to disk. No archive to find, nothing to delete, and
nothing for a file-based control to inspect. The destination used a common
alternate HTTPS port, so in a flow log the transfer looks like ordinary encrypted
web traffic.

The company's published network design says only the notebook server connects to
the database. That was a description of how things normally worked, not a rule
anything enforced, so the connection from the bastion succeeded without objection.

The database recorded the whole thing itself. Every routine connection all day
carried the same user, the same database name and the same source host. This one
differed in all three, and then logged the export statement with the row count in
it.

Fifty-two minutes, start to finish.

---

## How the flags were found

Eight tables, and the habit that made them navigable was to stop scanning the
schema and ask, before each query, which program would have written down the thing
being looked for.

A web request is recorded by the web application, because nothing new starts on the
operating system when one arrives. A login to a service that keeps its own user
list is recorded by that service, not by the operating system's authentication log,
which is why an empty result there proves nothing about it. A decision is recorded
only by whatever made the decision.

That question picks the table, and field names follow afterwards.

### Where a record lives is not where the action started

A connection is logged at the receiving end. Looking for a login to the bastion on
the machine that initiated it returns nothing, however long anyone stares at it,
because the bastion is the machine that recorded it.

The same idea caught a subtler trap. A shell command fetched something over the
network, and the natural assumption is that the network log will attribute that
connection to the command. It doesn't. The connection belongs to whichever process
owns the socket, which here was the interpreter that spawned the command rather
than the command itself. Searching the network log for the command name returns an
empty result that looks exactly like an absence of activity.

Getting that attribution right mattered beyond one question, because the correct
process identifier is what scopes every network query afterwards.

### Identity is stable, addresses aren't

The attacker's cloud calls came from six different addresses in a rotating pool.
Pivoting on the address would have scattered one actor into six unrelated sightings.
The credential was constant across all of them, so scoping by identity held the
sequence together.

The contrast with normal traffic was instructive. The company's legitimate build
system made over two hundred calls from a single stable address. High volume from
one address is routine. Low volume spread across six is not. Call count is the
wrong measure; spread is the signal.

A related habit: scope by the thing known to be constant, and let the thing being
looked for fall out as the result. Filtering on a guess about the address range
would have worked here by luck and silently dropped anything outside it.

### Proving an absence instead of asserting one

One question asked whether the stolen key material could be recovered from the
cloud audit log. It can't. That kind of logging records that a secret was read,
never what it contained, and the field that would hold a response carries only a
version identifier by design.

In this dataset the gap was wider still. Across every retrieval event, four
separate fields that might have named the secret were empty. The cloud log could
establish that a secret was taken, by which identity, at what time and from where,
but could name neither the secret nor the version handed over. Identifying which
credential to rotate depended entirely on the agent's own log.

That was established with a counting query rather than by looking and not finding
anything. The difference matters: an analyst who can't tell "I didn't find it" from
"it isn't there" will understate the size of a breach.

### Every "real or noise" question had a different answer

Four patterns in the estate looked like steps in the chain and weren't. What
separated the real one was a different field every time, which is the actual
lesson.

Seventy-four interpreters ran on the entry host in the same hour, under mixed
accounts, from the same directory, with the same binary name. The name couldn't
help. The parent command line split them cleanly into developers typing one-liners,
a baseline system process, and the intrusion.

Eighty-six connections reached the cloud metadata service that day, nearly all from
a credential daemon polling routinely. Here the process name works, precisely
because the daemon has a different binary name. Same host, adjacent question,
opposite answer.

Twenty-two secret retrievals occurred, twenty-one of them routine application
reads. Neither the identity type alone nor the user agent separated the theft,
because the attacker's HTTP client matched the legitimate application's exactly.
The source network combined with the specific secret requested did.

And a database dump is exactly what a backup job does. The genuine backup ran twenty
times that day and differed from the intrusion in five independent ways: the host it
ran on, the account, whether it connected over the network or locally, which
database it targeted, and whether the output went to a file or to the internet. Any
one of the five settles it. Having five is what makes the conclusion safe.

There's no field that's reliably the useful one. It depends entirely on what the
surrounding noise is made of, so the baseline has to be built before the
discriminator can be chosen.

### The decoy

Three seconds after the stolen key was written to disk, a real employee logged into
the bastion from their workstation. It sits at the top of the results, and its
timing is a coincidence that looks like causation. Taking it produces a plausible
and completely wrong account of the intrusion, including the wrong key fingerprint.

A fingerprint is what gets circulated so a key can be revoked. Reporting the wrong
one revokes an innocent employee's access while the stolen key stays valid. A cheap
check catches it: the key file on disk was one algorithm and the decoy's fingerprint
was another, so they can't be the same object.

---

## What the telemetry couldn't say

The reconnaissance output, the listing of the largest tables, printed to the
attacker's terminal and was captured by no log. The row count is known only because
the agent wrote it into its own reasoning as justification for choosing that table,
and because the database independently logged the export statement. Had the
attacker suppressed its own logging, the scope of the breach would have had to be
estimated rather than established.

One action also remains unattributed. Several minutes after the exfiltration
completed, the compromised service account ran what looks like routine deployment
work. It may be automation that leaves no login record, or it may be the attacker in
the same session. The available telemetry does not distinguish between the two, so
it goes in the report as open rather than resolved.

---

## Takeaways

Every stage of this was preventable by a setting the company already had available.
The notebook could have required a token. The cloud identity needn't have been
allowed to read the secrets vault. The vault needn't have held a key to the bastion.
The database could have refused connections from anywhere but the one host that
legitimately needs it.

The distinction worth carrying is between **expected** and **enforced**. The
company's own documentation stated that only one machine talks to the database. That
was true every day, written down, and completely unenforced, so the moment something
else tried, it worked. A documented normal that nothing checks is a habit, not a
control. It's also a free detection rule that nobody had written.

The same shape appeared in the AI guardrail. The estate ran a policy gate that
evaluated agent actions, and during this incident it correctly blocked the company's
own assistant twice, once from rotating a key and once from restarting idle
processes. Every action by the intruder's agent was permitted, recorded as allowed
because no policy matched. The control wasn't bypassed or disabled. It worked
exactly as configured, and its policies were written per agent rather than per
action.

Descriptive names are a convenience for operators and a map for intruders. The
agent chose the right secret out of a vault without opening anything, because the
label said what it was. That's a genuine tension rather than a mistake, but it means
listing a vault is not a harmless read.

And the thing that couldn't be disguised was pace. Every tool used here was
legitimate, several were shared with the company's own systems, and the attacker's
HTTP client string matched the real application exactly. What no amount of blending
hides is doing all of it at once, with no pause anywhere to think, read
documentation or decide. Against an operator that reads an error and adapts within
seconds, a failure no longer buys a defender any time, and tempo becomes one of the
few signals left.
