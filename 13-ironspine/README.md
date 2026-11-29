# Hunt 13 — Ironspine: Verified and Poisoned

**23 flags · 2,250 points**

A process monitor on a production API server caught a CPU and memory spike during
application start-up, an outbound connection to an address missing from the proxy
configuration, and a Python subprocess nobody expected. The operations team had an
explanation ready: a container restart storm during a routine weekend deployment.
It hadn't been checked.

---

## The brief

| | |
|---|---|
| Organisation | A mid-size data analytics company running an open-source LLM gateway in front of several model providers |
| Estate | Three Linux hosts: a self-hosted CI/CD runner, the production API server with the gateway, and a PostgreSQL database |
| Telemetry | Endpoint process, network, file and logon tables, the CI/CD pipeline log, a package installation audit, and syslog carrying the database's statement log |
| Trigger | A resource spike at start-up, an unlisted outbound connection and an unexpected subprocess, with a colleague's benign explanation attached |
| Window | Two hours of one afternoon, inside three days of baseline |
| Based on | The 2026 compromise of a widely used Python LLM gateway package on the public package index, as documented in public security reporting |

Two things set the terms. The gateway legitimately makes outbound HTTPS calls to
model providers all day, so the hostile connection had to be separated from a busy
and entirely normal baseline. And the public reporting on the real incident was
detailed enough to answer half the hunt from memory. The brief allowed it for two
flags only. Everything else had to come from telemetry, with the line between
observed and read kept visible.

---

## What happened

Nothing on the company's side looked new. A scheduled dependency-update job ran on
the CI/CD runner as it does every week and installed the latest release of the
gateway package. The package index served it, the hash matched, the audit recorded
the install as verified. Three seconds separated the pipeline's decision from the
package on disk. No approval sat in between.

The release was backdoored at the source. Along with the library it placed a path
configuration file in the environment's package directory, a kind of file Python
reads on its own at interpreter start. The installer writes files and starts no
interpreter, so for some minutes nothing happened. Then the same job's test step
launched Python in that environment, and the payload ran on the build server. It
read the runner's environment file, cloud credentials, registry credentials and
repository configuration, and made its first connection to an address the estate
had never contacted.

The job carried on doing its work. It built the application's container image with
the poisoned dependency inside, tagged it with the commit, and pushed it to the
registry. The deployment pulled it onto production seconds later. When the
application server started inside the new container, the interpreter loaded its
package directory and the payload ran again, this time on the production host,
under the service account.

On production it harvested the same classes of file, including an application
environment file holding the database password and a customer encryption key. It
wrote a script and a user-level service unit named after a well-known monitoring
tool, set to restart forever. That second process then connected to the database
with the application's own credentials. It mapped the schema, ranked the tables by
size, enumerated the accounts allowed to log in, and read the customer, account and
API key tables in bulk. The reads and the outbound transfers interleave to the
second.

From the package install to code running on production took minutes, and no person
acted anywhere in that chain.

---

## How the flags were found

### Start from the known thing

The first question asked which job brought the dependency in. The slow way was to
list every job and look for one that seemed wrong, and none did, because none was.
The package name was already known from the brief. Searching the pipeline's step
output for it answered the question directly. A supply chain compromise is built so
that every step on the victim's side is a legitimate system doing its job, which
makes hunting for the unusual a method that finds nothing by design.

### A file that isn't a process

The trigger file never appears in process telemetry. Nothing executes it. Python
reads it. It shows up once, in the file table, with the trusted installer as its
creator. The delay before the first execution had a similarly plain cause, and a
correction came with it: the file doesn't fire at every interpreter start on the
host, only at starts that load the package directory it sits in. Python ran several
times in the gap from a different environment and triggered nothing. Which
environment each interpreter loaded isn't recorded, and that had to be stated as a
gap.

### Lineage has a ceiling, and identifiers don't cross hosts

On production the payload's ancestry climbs to the container daemon and stops.
A boot-time daemon has no informative parent, so the route in had to come from
artefact identity instead: the image name and the commit tag that tie the pull on
production to the build on the runner. The package audit had no install row for the
production host at all, and that absence was evidence. The host never ran the
installer. The code arrived already built.

Following the intrusion to the database hit the same wall from another side.
Filtering the database host on the backdoor's process ID returned nothing, as it
had to, because a process ID is a number one kernel hands out and means nothing to
another. What crosses a host boundary is the connection. The source port the
backdoor used appears in production's network table and, three seconds later, in
the database's own connection log.

### The destination's name was the attacker's choice

The colleague's claim was that the odd connection was the gateway reaching a model
provider, and the domain did look the part. The domain is the one thing in the
whole picture the attacker picked. Port, protocol, process name, folder and account
were identical to legitimate traffic, and volume didn't separate it either. First
appearance did. Every genuine provider endpoint had been in contact since the first
hour of the baseline, days earlier. This one appeared for the first time mid
incident, seconds after the payload ran, from the payload's process and never from
the gateway's. Sorted by first-seen time, newest first, the exfiltration channel is
the top row, and finding it that way needs no indicator list. The domain name
itself never appears in the estate's DNS logs, which were confirmed to be recording.
Only the address was observed here, and the name comes from the reporting.

### Telemetry sees what a program delegates

Compression and encoding show up as processes because the payload called external
tools for them. Encryption doesn't show up anywhere. A search of every command line
for cipher tooling returned nothing, from a field that demonstrably records other
tools, because the encryption ran inside the Python process and no process event
exists for work a program does itself. So the cipher is known from public reporting
and can't be derived here, and the contents of what was sent can't be recovered:
the logs hold connection metadata and the key is the attacker's. That was the
unanswerable flag. Impact had to be established from the collection side, from what
was read and queried, and never from what was transmitted.

On the database, the statement log made the same cut by rarity. The application's
queries ran hundreds or thousands of times each across three days. The attacker's
ran once each, all inside seven minutes, and began with questions about the schema
that an application written against that schema never asks.

---

## Takeaways

Integrity checking passed. The poisoned release was published through the
legitimate path with a stolen publishing credential, so the hash was correct for
what the index served. Checksums defend against tampering in transit. They say
nothing about a compromised publisher. Version pinning, a review step before a
dependency moves, and provenance attestation address that, and the three-second gap
between decision and install is the measured argument for a gate.

Access control passed as well. The database authorised the connection because the
credentials were valid, lifted from a file that has to be readable in plain text
for the application to start. Statement logging was the only witness. An alert on
catalogue queries from an application account would have fired within seconds here
and almost never otherwise, since the application made no such query in three days.

Cleaning the hosts doesn't end it. The backdoored image is in the registry and
redeploys on the next release unless it's rebuilt. The API keys read from the
database stay valid after the backdoor is gone and the service password is rotated.
Stolen data is a loss, and a live key is a door.

The public account of how the upstream publisher was compromised carries two open
points of its own, one step that the reporting calls probable and an actor link it
calls unsettled. A write-up that states the chain without those caveats claims more
than the sources do.

The restart-storm explanation was reasonable and wrong, and it would have closed
the ticket.
