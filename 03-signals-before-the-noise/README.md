# Hunt 03 — Signals Before the Noise

**28 flags · 2,490 points**

Nobody reported anything. No alert, no incident, no suspected breach. The
investigation started because somebody reviewed an employee's social media, and it
turned out a machine had been quietly occupied for two days.

---

## The brief

| | |
|---|---|
| Hunt type | Proactive, hypothesis-driven. No alerts, no known incident |
| Triggered by | An OSINT review of employee social media |
| Telemetry | Defender for Endpoint — network, logon, process, file and misc event tables |
| Scope | One host, to be identified from a photograph rather than named in the brief |
| Window | 9–23 December 2025 |
| Evidence given | Two images: a LinkedIn post and a cloud portal screenshot |
| To be found | What was exposed, whether anyone noticed, whether anyone acted on it, then follow the telemetry |

The brief also spends a whole paragraph establishing a legitimate internal service
deployed that same week — scheduled scripts, background executables, a cache
directory, periodic outbound check-ins, all expected, all by design.

Read that as security telemetry and it describes malware. That's the hunt.

---

## What happened

One evening in December, Sarah — new to the cloud team — had a good first day. She
took a photo at her desk and posted it. Behind her, a monitor showed the details of
a machine she'd been setting up, including its address on the internet.

That machine had been switched on about four minutes earlier. In those four
minutes, strangers had already started trying its doors.

Not because of the photo. That's just what happens to anything connected to the
internet. Over the next fortnight, machines from seventeen countries rattled the
handles — almost all of them robots working through lists of common names and
passwords. *admin, administrator, root, test, boss.* Six hundred and forty-six
guesses, every one of them wrong.

But somebody else didn't guess.

On the twelfth, someone in South America logged in with the right username and
password on the first try. They didn't work for it. They already knew it. They
spent the afternoon reading — Sarah's personal notes, the project notes, the to-do
list — and then downloaded a tool that would let them control the machine
remotely.

The antivirus spotted it immediately and quarantined it. Three times.

Nobody noticed. The same alert console had been beeping for two days about harmless
antivirus *test files*, the kind used to check that scanning works, and people had
stopped looking up.

So the visitor tried something simpler. The company had rolled out a new piece of
software that week, and the security team had told the antivirus to leave its
folder alone so it wouldn't quarantine the service's own scripts. The visitor
carried the tool into that folder, gave it the company's own name, and turned the
antivirus down to a mode where it watches but doesn't block.

After that it ran. And ran again.

It tried to phone home to a server one address away from the one they'd logged in
from. That call never connected — something was blocking the way out. So they did
everything by hand instead: clicking around the desktop like any other user, coming
back over two days, locking the screen when they left and unlocking it when they
came back.

Ten days later the machine went quiet.

Nobody at the company ever raised an alarm.

---

## The story that didn't survive the evidence

The obvious version is: she posted a photo, somebody saw it, they broke in. It
fits, it's satisfying, and there's nothing in the data supporting it.

The photo contained a hostname, an address, an operating system and a region. It
contained no username and no password. But the intruder arrived already knowing an
administrator account name that appears in no password list, while twenty-five
other machines burned 646 attempts failing on generic ones.

The malware was even named after Sarah, which looked like proof the post had been
read — until the timeline got checked properly:

```
13:31   they log in
13:46   they open her notes file        <- the name is learned HERE
14:11   they name the payload after her
```

Her name was read off the machine twenty-five minutes before it was used. The
filename is explained entirely from inside the box, and the earlier inference was
wrong.

What actually caused this was a remote-access port left open to the whole internet,
found four minutes after the machine booted, before anyone could possibly have seen
a photograph. Plus credentials from a source that was never identified.

So the photo explains nothing that was observed. It is, however, the only reason
anyone ever looked. Every part of this intrusion was recorded as it happened and
read by nobody.

That's probably the thing worth keeping from this hunt. A tidy narrative was
available and it wasn't a finding.

---

## How the flags were found

The first phase involved no queries at all. The target host had to be identified by
reading a photograph — hostname, public address, operating system, region — and the
important item was the address, because a name is a guess and an address is a door.

Then a second host turned up that the brief never mentioned. One machine was
supposedly in scope; the estate query found two, built the same day, running the
same software, with only one of them in the photograph. That second machine became
a peer baseline: anything true of the target but not of its twin is either the
exposure or the intrusion. That's more useful here than a before-and-after
comparison would have been, because both machines ran the noisy legitimate service.

### The trap that cost the most

A perfectly reasonable filter — restricting network events to public source
addresses using the documented metadata column — returned zero rows and looked
completely believable.

Working out why turned up something the documentation never mentions. This table
holds two mutually exclusive families of record. Raw packet events carry a
direction and TCP flags but no address classification. Process-attributed
connections carry the classification but no direction. No event ever has both.

Scans arrive before any process handles them, so they land in the family that
"obvious" filter deletes.

The fix was to derive public-versus-private from the address itself rather than
trust a metadata column that turns out to be half empty. Derive from the data,
don't trust the label.

It was caught by running the query without the filter and noticing the difference.
An error message would have been a gift. A believable empty result is the thing to
be afraid of.

### Techniques that carried the hunt

Breadth is unique sources, not event count. One port had six times the traffic of
another but a third of the distinct sources, which is a few machines talking a lot.
Another had hundreds of addresses sending roughly one packet each, which is what
broad automated scanning actually looks like. Sorting by volume puts the wrong
answer on top.

Counting two things about the same group in one pass answers "which sources did
both A and B?" without needing a join — a different question shape from anything
earlier in the series.

Distinct counts can't be added. Two groups of 173 and 105 didn't give 278 unique
addresses, because the overlap is exactly the unknown, and in that case the overlap
*was* the answer.

Enriching addresses against CIDR ranges needs a lookup that understands
containment, since an address is never equal to a range. Worth knowing that the
lookup silently drops anything it can't match, so the matched count has to be
checked against the input count before the result means anything.

Telling a human apart from a machine turned out to be the most transferable idea
here, and it isn't about who launched the process. It's whether the program ever
runs without a person at all. Browsers, shells and scripting engines run unattended
constantly, so seeing one proves nothing. A text editor, a calculator, a task
manager have no automated use case whatsoever. If one of those is running, somebody
pressed something.

Renames are how an inert file becomes a weapon. The payload arrived with a double
extension so the operating system treated it as a text document — couldn't execute,
wasn't scanned as a program, passed transfer controls. One rename armed it. It was
then moved into the trusted service's folder, renamed again to match the company's
own software, and given a launcher armed the same way. Four deliberate steps, and
the end state looks entirely innocent. It's only visible by watching it become
that.

Names lie, hashes don't. Pivoting on the file's hash rather than its name followed
it through every rename and across the file, process and network tables — including
the outbound connections it attempted, which identified the command-and-control
channel without any guessing about ports.

### What went wrong

| Mistake | Cost |
|---|---|
| Trusting a documented metadata column | A zero-row result that looked believable while half the relevant data was invisible |
| Adding filters the question never asked for | Three wrong submissions on one flag, four on another |
| Guessing at subsets when only the definition was uncertain | Eight wasted attempts, when there were only six possible subsets and enumerating all of them would have taken three |
| Reading parentage as the only "a human did this" signal | Three wrong answers before a better rule emerged |

This is the opposite of the first hunt's failure mode. There the mistakes came from
being careless with filters. Here they came from being too clever — every extra
filter was individually defensible, and none of them was asked for. When a result
won't match, it's worth checking whether the analysis has got more rigorous than
the question.

---

## Takeaways

Anything on a public address gets found in minutes. Four, in this case. Scanners
don't check what the target is first — hundreds of machines sprayed a Linux
remote-login port at a Windows box. Broad scanning is weather, not an attack, and
treating it as evidence of targeting is the mistake this hunt is built to teach.

Detection, prevention and response fail independently, and all three failed here
inside 24 hours:

| Failure | What happened |
|---|---|
| Detection worked, humans didn't | Three real antivirus alerts, unactioned for twenty hours |
| Detection worked, the product was disabled | The scanner was switched to watch-only. It saw everything and blocked nothing |
| Detection silenced entirely | The payload moved into an excluded folder and the alerts stopped |

When something is still being seen but no longer stopped, the sensor didn't fail —
the response did.

The place a security team tells its tools to ignore is where the attacker will
live. The legitimate service was deployed on the 11th and the payload moved into
its folder on the 13th. A newly deployed internal tool is close to the best hiding
place on a network: freshly whitelisted, unfamiliar to the SOC, and already
generating exactly the kind of noise that makes malicious activity look ordinary.

Real alerts about harmless things bury real alerts about dangerous things. A dozen
antivirus test-file detections trained whoever watched that console to ignore the
machine. Both were true positives. Only one mattered.

The failed command-and-control channel is the reason this hunt has any evidence at
all. A working remote-control session is quiet, because everything tunnels through
one connection. A human clicking around a desktop generates process, file and logon
events for every single action. The intrusion was visible precisely because the
convenient option didn't work for them.

And for anyone tempted to post about their work: the real failure here wasn't the
photograph. It was a management port exposed to the entire internet with no
restriction on who could reach it. Close that, and the photo is an embarrassing
overshare and nothing more.
