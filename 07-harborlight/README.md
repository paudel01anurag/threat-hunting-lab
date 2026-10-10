# Hunt 07 — Harborlight: Sixteen Hours

**46 flags · 4,190 points**

Staff at a small dental and insurance practice arrived one morning to find every
machine locked and a ransom note in every folder. What looked like a sudden
catastrophe had been running quietly for sixteen hours, and it began with a single
invoice email. By the time anyone noticed, the attacker had already stolen the data,
taken the whole domain, and was still inside.

---

## The brief

| | |
|---|---|
| Organisation | A small dental and insurance practice, IT outsourced to a five-person provider, no security operations and nobody watching after hours |
| Estate | Three Windows machines on one flat network — a front-desk workstation, a file server, and a domain controller |
| Telemetry | One unified table of endpoint process, file, registry, network and DNS events plus Windows security logs, forwarded off-host from all three machines |
| Trigger | Ransom notes discovered by staff; the alert console had raised and dismissed several warnings overnight |
| Window | A single weekday, with roughly a three-hour active chain and a long quiet tail |
| Shape | Fifteen stages, four of which repeat — the brief says the repetition is deliberate, because real intrusions revisit the same objective more than once |

Two instructions in the brief carried most of the weight. The timeline had to be
rebuilt from the data rather than trusted from the alert console, which lagged the
telemetry and even named a different attachment than the one on disk. And the reader
was told not to assume the incident was over when the loud part stopped — to confirm
with the data instead. Both turned out to be the whole point.

---

## What happened

The email reached a front-desk insurance clerk before two in the morning. The
attachment was a compressed archive in a format Windows cannot open on its own, which
is the trick, not an accident: the victim has to go and install a tool to open it.
She did, extracted the contents, and double-clicked what looked like the invoice.
Nothing visible happened. What came out of the archive was a disc image, and
double-clicking it told Windows to mount it as a drive — a packaging choice that
strips the "this came from the internet" warning the file would otherwise carry.
Thirteen seconds later a signed Windows component loaded the attacker's code off that
mounted disc. No attacker program was ever downloaded. A legitimate system binary did
the loading, with the malicious file sitting in its arguments where a quick look at
the process name would miss it entirely.

The first run didn't hold — it fired three times in under a minute and then went
quiet for half an hour. A second, better-built wave followed, carrying a launcher
that walked the alphabet of drive letters to find the payload wherever the disc had
mounted, with the same payload inside and only the wrapper changed. Prepared,
reusable tooling, and a second, better lure that carried the practice's own name
rather than a generic vendor's.

From there the pattern was quick and disciplined. A trusted Windows component that is
allowed to elevate itself without prompting was tricked into launching the attacker's
file by planting a path in a registry key an ordinary user is permitted to edit — and
of two attempts, only the one that completed the full recipe actually reached
administrator rights, which the audit record shows and the command log does not. The
implant then copied itself into a running copy of a harmless user application for
camouflage, and later into a system service that runs as the machine's most
privileged account — which, because the host process already holds those rights, is
itself an escalation. Everything the attacker did after that was recorded under the
name of a trusted service.

Running as that service, the attacker reached into the part of Windows that holds the
credentials of everyone currently logged in and read the clerk's password straight
out of memory.

And that password was the entire incident. The account was a receptionist's — the
kind that should be able to touch its own department folder and nothing else. In fact
it held administrative rights on the workstation, on the file server, and on the
domain controller. The handover document stated plainly that this user was not an
administrator anywhere. It was wrong. One stolen front-desk password was a master key
to the whole company, and with it the attacker needed none of the credential-climbing
that normally makes an intrusion slow and visible.

They used it to reach the file server over the file-sharing protocol, drop a copy of
the payload onto it, and run it — then repeated the hop to the domain controller. The
volume of events alone showed the handover between machines before a single log line
was read: the workstation busy, then quiet, as the file server woke up. On the domain
controller they used a legitimate built-in administration tool to export the entire
Active Directory database — every account's password hash in the organisation,
including the key that can forge domain credentials that survive a password reset.

Meanwhile the data was already leaving. A copy of a well-known cloud-sync utility,
renamed to impersonate a security product and placed where that product would never
actually live, pushed the file server's shared drives — the patient and insurance
records — up to a cloud storage account the attacker controlled. The configuration it
built to do this was the attacker's single clearest mistake, and it is covered below.
This theft, finished before anything was encrypted, is the half of a double-extortion
attack that payment cannot undo.

The whole time, all three machines were talking to the outside world. The command
channel pointed at a domain that resolves to a large content-delivery network, so the
traffic is indistinguishable from ordinary encrypted web browsing and the address
cannot simply be blocked without breaking legitimate services. Fourteen thousand
connections across sixteen hours.

Only near the end did the visible damage arrive, and in the order a prepared crew uses
it. Multiple hidden backdoors were planted, one per machine, each a different
disguise, plus a scheduled task to relaunch them and a secret administrator account in
the domain itself, dressed up as a routine service account. The logs were wiped — more
than a dozen channels on every host, in a staggered, scripted sweep. The backups were
destroyed. And then the files were encrypted and the ransom note dropped into folder
after folder.

The staff found the notes at half past eight. The command channel was still beaconing
at a quarter to seven that evening. The ransomware was the end of the attack, not the
extent of it; the attacker never left.

---

## How the flags were found

### A trusted name in the wrong place is a lie

Half the attack hid behind legitimate filenames — a system service, a text editor, a
security product, a cloud-sync tool, a routine maintenance job. None of the disguises
survived a single question: does the file live where the real one lives? A security
binary belongs in the security product's own folder, never in a world-writable public
directory; a system service belongs in the system directory, never under a user
profile. The filename is free to copy and the location is not, so the path is the tell
every time. The same logic named the rogue administrator account — a service-account
name is unremarkable until you notice it was created mid-incident and immediately made
a domain administrator.

### Running is not succeeding

This came up three times and was the single most useful habit in the hunt. The
privilege-escalation trick ran twice and only one attempt reached administrator
rights. The attacker tried four different commands to make their account a domain
administrator, and only two of them worked. In both cases the command log shows every
attempt and proves none of them; the thing that proves success is the separate audit
event the system writes only when the change actually takes effect. An analyst reading
the command history alone would have reported the wrong moment of escalation, by the
wrong method. Judge an action by the record of its effect, not by the record of its
attempt.

### The grouping key is the question being asked

The opening move on the compromised workstation was to collapse thousands of
file-write events down to the handful of programs that produced them. Grouping by the
file written returns thousands of unique rows and reduces nothing; grouping by the
writing process returns a short list where the odd one out is obvious. The shape of the
answer should match the shape of the question. The same instinct — count the thing you
want to find, rather than eyeball a filtered list — settled every "did this really
happen" question in the case, including one where a brand-named account that looked
like a second backdoor turned out to have only been *queried*, never created. A query
is not a creation, and the absence of a creation event is the proof.

### Absence is evidence only when it's been counted

A process central to the attack never appeared in the process-creation log at all,
which looks alarming until the dates explain it — it had been started before the data
window opened, so the record was simply outside the captured period rather than
missing. A blank field describes the sensor, not the subject. Proving that sort of
absence with a count, rather than asserting it from a search that returned nothing,
was the difference between a gap in the evidence and a finding.

### Attribution from many artifacts, not one

The group behind this was identifiable five independent ways — the name appeared in the
ransom note, in the extension added to encrypted files, and in an account the attacker
queried, alongside the cloud account used to steal the data and the overall shape of
the playbook. No single one of those would be worth much; five pointing the same way is
an attribution rather than a guess, and the cloud account in particular is the kind of
artifact that outlives the incident and links one victim to the next.

---

## What the telemetry couldn't say

The ransom note's contents are not in the data. The file-creation record proves the
note was written into a hundred-odd folders across every host, but logs the fact of the
write, never the text inside — the wording is known only from public reporting on the
group, not from this workspace.

The payload on the mounted disc is partly invisible for a structural reason worth
knowing. Mounting a disc image doesn't copy its contents onto the monitored drive; the
files are read in place from the virtual disc, so the file-creation sensor records the
image arriving and nothing of what was inside it. The execution had to be reconstructed
from the process events, because the file events for that disc do not exist by design.

And one inference is flagged as an inference. The attacker reaching the administrative
shares on the file server and domain controller is recorded as the intent; that the
connections *succeeded* is argued from the payload later running on those hosts, not
from a captured success on the connection itself. It is a strong inference and it is
labelled as one.

---

## Takeaways

Everything in this incident traces back to one account that could do far more than its
role. A receptionist's login that held administrator rights on every machine, including
the domain controller, is the reason a phishing click became a full domain compromise
in an afternoon rather than a single infected workstation. With a correctly scoped
account the stolen password would have been worthless past the first machine — no
lateral movement, no theft of the credential database, no domain-wide encryption. Least
privilege is not one recommendation among several here; it is the one that collapses
the entire chain.

The detection story is the uncomfortable one. The sensors were not blind. Five separate
alerts fired overnight — the suspicious attachment, the odd component loading a file,
the read of credential memory, the volume of data leaving, the mass file renaming. Every
one was dismissed, acknowledged without action, or left unexamined because nobody was on
shift. This was never a "we couldn't see it" failure. It was "we saw it five times and
did nothing." The gap to close is response, not visibility, and the two are not the same
budget line.

The one control that worked is worth naming because it is cheap and it saved the whole
investigation. The attacker wiped the logs thoroughly, on every host, including the
sensor's own log — and it accomplished nothing, because the logs had already been
forwarded off the machines to a central store. Local wiping cannot reach a copy that has
already left. The most determined anti-forensic effort in the case was defeated by a
logging setting, not by a security product.

And the hard truth for whoever cleans this up: removing the ransomware does not remove
the attacker. Multiple backdoors across three hosts, a rogue domain-administrator
account that survives any machine rebuild, and a stolen key that can forge domain
credentials after every password is reset mean the honest status at discovery was *not
contained* — the intruder was still connected while staff read the ransom note.
Eradication here is not cleanup; it is resetting the domain's foundations and rebuilding
from known-good images, on the assumption that anything less leaves a door open. The
attacker was capable, but nothing they did was extraordinary. The building simply had no
locks, and they walked through it.
