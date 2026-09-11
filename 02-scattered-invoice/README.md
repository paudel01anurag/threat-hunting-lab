# Hunt 02 — Scattered Invoice

**30 flags · 2,335 points · no hints spent**

A finance employee taps "Approve" on his phone to stop it buzzing. Twenty-five
minutes later a colleague has been asked to send £24,500 to the wrong bank
account.

---

## The brief

| | |
|---|---|
| **Organisation** | LogN Pacific Financial Services |
| **Telemetry** | Microsoft Sentinel — `SigninLogs`, `CloudAppEvents`, `EmailEvents` |
| **Scope** | One compromised account, three hours of activity |
| **Window** | 25 February 2026, 21:00 → 00:00 UTC |
| **Reported by** | An **external bank fraud department** — not by the company |
| **To be found** | Confirm the compromise, identify the attacker's infrastructure, scope the damage, determine what persistence was created, and identify the threat actor |

**No endpoints at all.** No processes, no files on disk, nothing running anywhere.
The entire intrusion happens in a browser and a mailbox — which rendered every
technique from the previous hunt useless.

---

## What happened

**Mark works in finance.** On a Tuesday evening he was at home watching TV.

His phone buzzed. *Approve this sign-in?* He ignored it. It buzzed again. And
again. After about five minutes he **tapped Approve just to make it stop**,
assuming it was some IT glitch.

He had just let somebody into his email.

Here is the part worth understanding: **his password was never guessed.** Not
once. There is not a single wrong-password event anywhere in the data. The
attacker already had it — bought, phished, or reused from somewhere else. The only
thing standing between them and his mailbox was that prompt on his phone, and a
tired man on a sofa tapped it away.

**The push notification never said what was being approved.** Not the country, not
the device, not the application. Just: *is this you?* It was a Linux machine
running Firefox, in Amsterdam, on a device that had never been seen before. There
was no way for him to know.

What happened next took eleven minutes.

**First they read his inbox.** Not randomly — they were **shopping for a live
invoice conversation to hijack**. They found one: a real thread, about a real
invoice, with a real colleague.

**Then they built a trap with two halves.**

The first rule they created forwarded a copy of **every email mentioning invoices,
payments, wires or transfers** to an outside address. Mark still received his
copies as normal. Nothing looked wrong. It was a wiretap, not a diversion — a live
feed of the company's money conversations that would keep running long after the
attacker's access was cut off.

The second rule, created **86 seconds later**, silently deleted **every email
mentioning "suspicious", "security", "phishing", "compromised" or "verify"**.

Read those two lists together and the design is obvious. **Steal the money
conversation. Destroy the warning.** When somebody in finance eventually thought
*"this looks suspicious, let me verify with Mark"*, that message hit every keyword
in the second rule and vanished before he ever saw it. The security alerts his own
company would send him — *unusual sign-in, verify it was you* — were written to
match too.

**They did not just hide their own traffic. They blinded the victim to anyone
trying to warn him.**

Both rules were named with a single full stop. In a list of mailbox rules they
look like specks of dust.

**Then, and only then,** they replied to that real invoice thread — from Mark's
actual mailbox — with updated bank details.

The finance colleague who received it did nothing wrong. From their side it was
**the next message in a conversation they were already having, from the colleague
they were already having it with.** Same sender, same thread, same invoice number.
Nothing to verify, because nothing looked new.

They paid it.

No content filter could have stopped that email. It never crossed the company's
mail gateway, because it never left the company. It had no attachment and no link.
It passed every authentication check, because it was genuinely from that address.
**Every email control the company owned was structurally not in the path.**

The bank noticed the next morning and froze the money. **Nobody at the company
noticed anything** — because every internal path that would have caught it ran
through Mark's inbox, and his inbox had been quietly rewired 86 seconds before the
trigger was pulled.

---

## How the flags were found

**The workspace is shared and tenant-wide**, and most accounts in it are unrelated
64-character hashes. The clean cut was structural rather than name-based: filter on
the company's email domain, which left exactly four accounts.

**The compromised account surfaced through a single anomaly** — one identity
signing in from **two countries inside the same 47-minute window**. One person
cannot be in both places.

But that only proves one of them is false, not which. The behaviour separated them:
one address produced **three events across twelve seconds** (someone checking mail
and putting the laptop down); the other produced **47 minutes and 28 resource
requests**.

**Then a mistake worth recording.** A summary grouped by account showed both
addresses and both countries sitting in single cells, and it is very tempting to
read that as *"the suspicious login came from the foreign address"*. **The data does
not say that.** A set of distinct values does not pair them up. Adding the address
and country as *grouping keys* is what turned co-presence into evidence — and
without that step, a conclusion the data never supported would have gone into the
findings.

**The most important idea in the whole hunt: one row is not one login.**

Entra writes a sign-in record every time an application requests a token. The
attacker's session showed **28 successes**, which looks like repeated break-ins and
is not. Every one of them shared **a single session ID** — one authenticated
session opening 28 doors.

That session ID became the pivot for everything afterwards. **The victim was using
the same account at the same time**, so filtering by *account* mixes the two
together. Filtering by *session* proves which actions belonged to the attacker. It
is the cloud equivalent of tracking a process ID.

**Reading the inbox rules** meant unpacking a JSON array of settings nested inside a
raw event blob. The confusing part: every entry has a field called `Name` meaning
*"this setting is called X"*, and one of the settings happens to *be* called `Name`.
Renaming the columns during extraction — to something like `ParamName` and
`ParamValue` — made the ambiguity disappear completely. The naming did the teaching.

**A stack count, rarest first, is what surfaced the rules at all.** The rule
creations were a handful of events buried under thousands of routine ones. Sorting
by frequency descending would have hidden them entirely.

**And reading raw rows in time order rather than summarising is what produced the
sequence** — read inbox, build the wiretap, build the blindfold, *then* send the
fraud. A `summarize` answers how much and between when. It cannot answer in what
order, and here the order was the finding.

**The threat actor was identifiable from the brief alone**, before a single query —
the listed techniques and named victims fingerprint exactly one group.

---

## Takeaways

**Multi-factor authentication worked perfectly. The human failed.** The push prompt
is the weak point, not the cryptography, and it is weak because it asks a yes/no
question without supplying the information needed to answer it. The fix is **number
matching** — typing the digits shown on screen. A tired person can tap "Approve"
reflexively. Nobody can type a number they were never shown.

**The attack evaded standard detection by being slow.** Most published MFA-fatigue
rules look for something like *five failures in five minutes*. This used **two
challenges, thirty minutes apart** — and worked better for it. A flurry of twenty
prompts might have made the victim suspicious enough to call IT. Two across an
evening just look like the flaky corporate login everyone is used to.

> **Detection rules encode an assumption about tempo, and an attacker who knows the
> rule simply changes tempo.** Rules that survive this are conditional, not
> count-based.

**Revoking sessions and resetting passwords are different things, and only one of
them works.** The attacker holds a token, not a password. Change the password and
that token keeps working until it expires. *Resetting the password is changing the
locks while the burglar is still inside; revoking sessions is removing them from
the building.*

**And revoking sessions does not stop the inbox rules.** Those run on the mail
provider's servers, forever, with no login required. An incident response that
revokes access and stops there has left a live wiretap running.

**The root cause was not "the user clicked approve".** The tenant had no conditional
access policies at all — every sign-in showed no policy evaluated, with only the
free baseline in play. Nothing checked whether the device was managed, whether the
location made sense, or whether the sign-in looked risky. A Linux machine in
Amsterdam authenticated into a UK finance mailbox and nothing objected beyond one
push notification.

> **The tenant's entire identity defence was a single control with no conditions
> attached. When the human factor in that one control failed, there was nothing
> behind it.**

That is the finding that changes what an organisation does on Monday. *"Train users
better"* does not.
