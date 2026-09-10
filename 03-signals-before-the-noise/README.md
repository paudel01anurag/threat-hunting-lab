# Hunt 03 — Signals Before the Noise

**28 flags · 2,490 points · one paid hint**

Nobody reported anything. There was no alert, no incident, no suspected breach.
The investigation began because somebody reviewed an employee's social media — and
it turned out a machine had been quietly occupied for two days.

---

## The brief

| | |
|---|---|
| **Hunt type** | **Proactive / hypothesis-driven** — no alerts, no known incident |
| **Triggered by** | An OSINT review of employee social media |
| **Telemetry** | Microsoft Defender for Endpoint — network, logon, process, file and misc event tables |
| **Scope** | One host, which I had to identify from a photograph rather than being told |
| **Window** | 9–23 December 2025 |
| **Evidence given** | Two images: a LinkedIn post, and a cloud portal screenshot |
| **What I had to find** | What was exposed, whether anyone noticed, whether anyone acted on it — and then follow the telemetry wherever it led |

The brief also spends a full paragraph establishing a **legitimate internal
service** deployed the same week — scheduled scripts, background executables, a
cache directory, periodic outbound check-ins. *"All expected. All by design."*

Read as security telemetry, that paragraph describes malware. That is the hunt.

---

## What happened

One evening in December, **Sarah** — new to the cloud team — had a good first day.
She took a photo at her desk and put it online. Behind her, a screen showed the
details of a machine she had been setting up, including **its address on the
internet**.

Meanwhile that machine had been switched on about four minutes earlier. In those
four minutes, strangers had already begun trying its doors.

**Not because of the photo.** That is simply what happens to anything connected to
the internet. Over the next fortnight, machines from seventeen countries rattled
the handles. Almost all were robots working through lists of common names and
passwords — *admin, administrator, root, test, boss*. Six hundred and forty-six
guesses.

**Every single one wrong.**

But someone else did not guess.

On the twelfth, somebody in **South America** logged in with the right username and
password on the first try. They did not work for it — **they already knew it.** They
spent the afternoon reading: Sarah's personal notes, the project notes, the to-do
list. Then they downloaded a tool that would let them control the machine from far
away.

The antivirus spotted it immediately and threw it away. **Three times.**

Nobody noticed. The same alert screen had been beeping for two days about harmless
antivirus *test files* — the kind used to check that scanning works — and people had
stopped looking up.

So the visitor tried something simpler. The company had installed **a new piece of
software that week**, and the security team had told the antivirus to leave its
folder alone so it would not interfere with the service's own scripts. The visitor
carried the tool into that folder, **gave it the company's own name**, and turned the
antivirus down to a mode where it *watches but does not block*.

After that, it ran. And ran again.

It tried to phone home to a server **one address away from the one they had logged
in from**. That call never connected — something was blocking the way out. So they
did everything by hand instead: clicking around the desktop like any other user,
coming back over two days, locking the screen when they left and unlocking it when
they returned.

Ten days later the machine went quiet.

**Nobody at the company ever raised an alarm.**

---

## The twist I nearly got wrong

The obvious story is: *she posted a photo, someone saw it, they broke in.* It fits.
It is satisfying. **I could not find a single piece of evidence supporting it.**

The photo contained a hostname, an address, an operating system and a region. **It
contained no username and no password.** Yet the intruder arrived already knowing an
administrator account name that appears in no password list, while twenty-five other
machines burned 646 attempts failing on generic names.

The malware was even *named after Sarah*, which I took as proof they had read the
post — until I checked the timeline properly:

```
13:31   they log in
13:46   they open her notes file        ← they learn the name HERE
14:11   they name the payload after her
```

**They read her name off the machine twenty-five minutes before using it.** The
filename is explained entirely from inside the box, and my inference was wrong.

What actually caused this was **a remote-access port left open to the entire
internet** — found four minutes after the machine booted, before anyone could
possibly have seen a photograph — plus credentials from a source I never identified.

**The photo explains nothing I observed. It is, however, the only reason anyone ever
looked.** Every part of this intrusion was recorded as it happened and read by
nobody.

That is the lesson I want to keep from this hunt: a tidy narrative was available,
and it was not a finding.

---

## How I found the flags

**The first phase had no queries at all.** I had to identify the target host by
reading a photograph — hostname, public address, operating system, region — and the
most important item was the address, because a name is a guess and an address is a
door.

**Then a second host appeared that I had not been told about.** The brief said one
machine was in scope; my estate query found two, built the same day, running the
same software, with only one of them in the photograph. That second machine became a
**peer baseline** — anything true of the target that was not true of its twin is
either the exposure or the intrusion. That turned out to be more useful than a
before-and-after comparison, because both machines ran the noisy legitimate service.

### The trap that cost me the most

A perfectly reasonable filter — restricting network events to public source
addresses using the documented metadata column — **returned zero rows and looked
completely believable.**

Working out why exposed something the documentation never mentions: this table holds
**two mutually exclusive families of record**. Raw packet events carry a direction
and TCP flags but no address classification. Process-attributed connections carry the
classification but no direction. **No event ever has both.**

Scans arrive before any process handles them, so they land in the family my
"obvious" filter deleted.

The fix was to **derive the answer from the address itself** instead of trusting a
metadata column that turned out to be half empty.

> **Derive from the data; do not trust the label.**

I only caught it by running the query **without** the filter and noticing the
difference. An error message would have been a gift. A believable empty result is
the thing I now actively fear.

### Techniques that carried the hunt

**Breadth is unique sources, not event count.** One port had six times the traffic of
another but a third of the distinct sources — a few machines talking a lot. Another
had hundreds of addresses sending roughly one packet each, which is what broad
automated scanning actually looks like. Sorting by volume puts the wrong answer on
top.

**Counting two things about the same group in one pass** answered *"which sources did
both A and B?"* without a join — a different question shape from anything I had
written before.

**Distinct counts cannot be added.** Two groups of 173 and 105 did not give me 278
unique addresses, because the overlap is exactly the thing I did not know — and in
that case the overlap *was* the answer.

**Enriching addresses against CIDR ranges** needed a lookup that understands
containment, since an address is never equal to a range. Worth knowing: that lookup
**silently drops anything it cannot match**, so I now verify the matched count
against the input count before trusting the result.

**Telling a human apart from a machine** was the most transferable idea I took from
this hunt, and it is not about who launched the process. It is: **does this program
ever run without a person?** Browsers, shells and scripting engines all run
unattended constantly, so seeing one proves nothing. A text editor, a calculator, a
task manager have **no automated use case at all**. If one is running, somebody
pressed something.

**Renames are how an inert file becomes a weapon.** The payload arrived with a double
extension so the operating system treated it as a text document — it could not
execute, was not scanned as a program, and passed transfer controls. One rename armed
it. It was then moved into the trusted service's folder, renamed again to match the
company's own software, and given a launcher armed the same way. **Four deliberate
steps. The end state looks entirely innocent; I could only see it by watching it
become that.**

**Names lie, hashes do not.** Pivoting on the file's hash rather than its name
followed it through every rename, across the file, process **and network** tables —
including the outbound connections it attempted, which is how I identified the
command-and-control channel without guessing at ports.

### What went wrong

| My mistake | What it cost |
|---|---|
| Trusted a documented metadata column | A zero-row result that looked believable, while half the relevant data was invisible |
| Added filters the question never asked for | Three wrong submissions on one flag, four on another |
| Guessed at subsets when only the definition was uncertain | Eight wasted attempts and a paid hint — there were only six possible subsets, and enumerating them all would have taken three |
| Read parentage as the sole "a human did this" signal | Three wrong answers before I found the better rule |

**The theme here is the opposite of my first hunt's.** There I failed by being too
careless with filters. Here I failed by being **too clever** — every extra filter was
individually defensible, and none of them was asked for.

> When a result will not match, check whether I am being more rigorous than the
> question.

---

## Takeaways

**Anything on a public address is found in minutes.** Four, in this case. Scanners do
not check what the target is first — hundreds of machines sprayed a Linux remote-login port
at a Windows box. **Broad scanning is weather, not an attack.** Treating it as
evidence of targeting is the mistake this hunt is built to teach.

**Detection, prevention and response fail independently — and all three failed here
within 24 hours:**

| Failure | What happened |
|---|---|
| Detection worked, **humans** failed | Three real antivirus alerts, unactioned for twenty hours |
| Detection worked, **the product** was disabled | The scanner was switched to watch-only: it saw everything and blocked nothing |
| Detection **silenced entirely** | The payload moved into an excluded folder and the alerts stopped |

> When something is still being *seen* but no longer *stopped*, the sensor did not
> fail. The response did.

**The place a security team tells its tools to ignore is where the attacker will
live.** The
legitimate service was deployed on the 11th. The payload moved into its folder on the
13th. **A newly deployed internal tool is the best hiding place on a network** —
freshly whitelisted, unfamiliar to the security team, and already generating the kind
of noise that makes malicious activity look ordinary.

**Real alerts about harmless things bury real alerts about dangerous things.** A dozen
antivirus *test file* detections trained whoever watched that console to ignore the
machine. Both were true positives. Only one mattered.

**Their command-and-control failing is the reason this hunt has evidence at all.** A
working remote-control channel is quiet — everything tunnels through one connection.
**A human clicking around a desktop generates process, file and logon events for
every single action.** The intrusion was visible precisely because the convenient
option did not work for them.

**And the practical lesson for anyone posting about their work:** the real failure
was not the photograph. It was a management port exposed to the whole internet with
no restriction on who could reach it. Close that, and the photo is an embarrassing
overshare and nothing more.
