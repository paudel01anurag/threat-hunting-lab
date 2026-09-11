# Hunt 02 — Scattered Invoice

**30 flags · 2,335 points**

A finance employee taps "Approve" on his phone to make it stop buzzing.
Twenty-five minutes later a colleague has been asked to send £24,500 to the wrong
bank account.

---

## The brief

| | |
|---|---|
| Organisation | LogN Pacific Financial Services |
| Telemetry | Sentinel — `SigninLogs`, `CloudAppEvents`, `EmailEvents` |
| Scope | One compromised account, three hours |
| Window | 25 February 2026, 21:00 → 00:00 UTC |
| Reported by | An external bank fraud department, not the company |
| To be found | Confirm the compromise, identify the attacker's infrastructure, scope the damage, work out what persistence was left behind, and name the threat actor |

No endpoints at all in this one. No processes, no files on disk, nothing running
anywhere. The whole intrusion happens in a browser and a mailbox, which makes
everything learned in the previous hunt useless.

---

## What happened

Mark works in finance. On a Tuesday evening he was at home watching TV.

His phone buzzed. *Approve this sign-in?* He ignored it. It buzzed again. And
again. After about five minutes he tapped Approve just to make it stop, figuring it
was some IT glitch.

He'd just let somebody into his email.

The part worth understanding is that his password was never guessed. Not once.
There isn't a single wrong-password event anywhere in the data. Whoever this was
already had it — bought, phished, or reused from a breach somewhere else. The only
thing between them and his mailbox was that prompt on his phone, and a tired man on
a sofa tapped it away.

The prompt never told him what he was approving, either. Not the country, not the
device, not the app. Just *is this you?* It was a Linux machine running Firefox, in
Amsterdam, on a device that had never been seen before. There was no way for him to
know that.

What happened next took eleven minutes.

They read his inbox first — and not randomly. They were shopping for a live invoice
conversation to hijack, and they found one. A real thread, a real invoice number, a
real colleague.

Then they built a trap with two halves.

The first rule forwarded a copy of every email mentioning invoices, payments, wires
or transfers to an outside address. Mark still got his copies as normal, so nothing
looked wrong. It's a wiretap rather than a diversion: a live feed of the company's
money conversations that would keep running long after his access was cut off.

The second rule went up 86 seconds later. It silently deleted every email
mentioning "suspicious", "security", "phishing", "compromised" or "verify".

Read the two keyword lists next to each other and the design is obvious. Steal the
money conversation, destroy the warning. When somebody in finance eventually
thought *this looks suspicious, let me verify with Mark*, that message hit every
keyword in the second rule and vanished before he ever saw it. The automated
security alerts his own company would send him — unusual sign-in, verify it was you
— match too.

They didn't just hide their own traffic. They blinded the victim to anyone trying
to warn him.

Both rules were named with a single full stop. In a list of mailbox rules they look
like specks of dust on the screen.

Then, and only then, they replied to that real invoice thread from Mark's actual
mailbox with updated bank details.

The colleague who received it did nothing wrong. From their side this was the next
message in a conversation they were already having, from the person they were
already having it with. Same sender, same thread, same invoice number. Nothing to
verify, because nothing looked new.

They paid it.

No content filter could have caught that email. It never crossed the company's mail
gateway because it never left the company. No attachment, no link, and it passed
every authentication check because it genuinely was from that address. Every email
control they owned was structurally not in the path.

The bank spotted it the next morning and froze the money. Nobody at the company
noticed anything at all, because every internal route that would have caught it ran
through Mark's inbox, and his inbox had been quietly rewired 86 seconds before the
trigger was pulled.

---

## How the flags were found

The workspace is shared and tenant-wide, and most of the accounts in it are
unrelated 64-character hashes. The clean cut was structural rather than name-based:
filter on the company's email domain, which left exactly four accounts.

The compromised one surfaced through a single anomaly — one identity signing in
from two countries inside the same 47-minute window. One person can't be in both
places.

That only proves one of them is false, though, not which. Behaviour separated them:
one address produced three events across twelve seconds, which is somebody checking
mail and putting the laptop down, while the other produced 47 minutes and 28
resource requests.

There's a mistake in here worth recording. A summary grouped by account showed both
addresses and both countries sitting in single cells, and it's very tempting to
read that as "the suspicious login came from the foreign address". The data doesn't
say that. A set of distinct values doesn't pair them up. Adding the address and
country as grouping keys is what turned co-presence into evidence, and without that
step a conclusion the data never supported would have gone into the findings.

The single most useful idea in this hunt: one row is not one login.

Entra writes a sign-in record every time an application asks for a token. The
attacker's session showed 28 successes, which looks like repeated break-ins and
isn't. All 28 shared a single session ID — one authenticated session opening 28
doors.

That session ID became the pivot for everything after it. The victim was using the
same account at the same time, so filtering by *account* mixes the two together and
filtering by *session* separates them cleanly. It's the cloud equivalent of
tracking a process ID.

Reading the inbox rules meant unpacking a JSON array of settings nested inside a
raw event blob, and that array is genuinely confusing at first: every entry has a
field called `Name` meaning "this setting is called X", and one of the settings
happens to *be* called `Name`. Renaming the columns during extraction to something
like `ParamName` and `ParamValue` made the ambiguity vanish. The naming did the
teaching.

A stack count sorted rarest-first is what surfaced the rules at all — the rule
creations were a handful of events buried under thousands of routine ones, and
sorting by frequency descending would have hidden them completely.

And reading raw rows in time order rather than summarising is what produced the
sequence: read inbox, build the wiretap, build the blindfold, *then* send the
fraud. A `summarize` will tell you how much and between when. It won't tell you in
what order, and the order was the finding.

The threat actor was identifiable from the brief alone, before any query — the
techniques listed and the victims named fingerprint exactly one group.

---

## Takeaways

MFA worked perfectly here. The human failed. The push prompt is the weak point, not
the cryptography, and it's weak because it asks a yes/no question without giving
the information needed to answer it. Number matching fixes this — typing the digits
shown on screen. A tired person can tap Approve reflexively, but nobody can type a
number they were never shown.

The attack also evaded standard detection by being slow. Most published MFA-fatigue
rules look for something like five failures in five minutes. This used two
challenges thirty minutes apart, and worked better for it: a flurry of twenty
prompts might have made the victim suspicious enough to call IT, whereas two across
an evening just look like the flaky corporate login everyone's used to. Detection
rules encode an assumption about tempo, and an attacker who knows the rule changes
tempo. Rules that survive that are conditional, not count-based.

On containment, revoking sessions and resetting passwords are different things and
only one of them works. The attacker holds a token, not a password. Change the
password and the token keeps working until it expires. Resetting the password is
changing the locks while the burglar is still inside.

Revoking sessions doesn't stop the inbox rules either. Those run on the mail
provider's servers, indefinitely, with no login required. An incident response that
revokes access and stops there has left a live wiretap running.

The root cause isn't "the user clicked approve". The tenant had no conditional
access policies at all — every sign-in showed no policy evaluated, with only the
free baseline in play. Nothing checked whether the device was managed, whether the
location made sense, or whether the sign-in looked risky. A Linux machine in
Amsterdam authenticated into a UK finance mailbox and nothing objected beyond one
push notification.

The entire identity defence was a single control with no conditions attached, so
when the human factor in that one control failed there was nothing behind it. That
distinction matters, because it's the finding that changes what an organisation
does on Monday. "Train users better" doesn't.
