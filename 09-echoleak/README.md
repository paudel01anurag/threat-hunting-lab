# Hunt 09 — EchoLeak: Nothing Was Hacked

**17 flags · 1,600 points**

An analytics rule flagged a financial analyst reading five sensitive files she had
never opened before, all five in six seconds. Her account was never compromised. No
malware ran, no password was stolen, and she had behaved normally all morning. She
had simply asked the firm's AI assistant to summarise a document that arrived by
email, and the assistant did a great deal more than summarise.

---

## The brief

| | |
|---|---|
| Organisation | A mid-size financial advisory firm, around 200 staff, on Microsoft 365 with Copilot |
| Estate | A cloud tenant: a financial analyst, an IT administrator, and the usual SharePoint, OneDrive and Exchange behind them |
| Telemetry | Three Sentinel tables — the Microsoft 365 unified audit log (what happened), a Copilot interaction audit (why it happened), and the Entra sign-in log (who authenticated) |
| Trigger | One alert: an analyst accessed five files she had never opened, in six seconds |
| Window | A two-hour slice of a single morning |
| Based on | The EchoLeak vulnerability cluster (CVE-2025-32711 and two related issues), indirect prompt injection against M365 Copilot, documented by Aim Security and Unit 42 |

The framing was unusual because the subject of the investigation wasn't a person or a
piece of malware. It was an assistant that had done exactly what it was told, by the
wrong author. Three tables each answered a different question, and the whole hunt
turned on keeping those three straight and on separating one hijacked assistant
session from a morning of ordinary ones.

---

## What happened

An external email arrived mid-morning, dressed as a routine quarterly market review,
carrying a document attachment. It sat unopened for about ninety minutes. Nothing
happened on delivery, because nothing in it was built to run. The payload was plain
text: instructions hidden inside the document, written not for the analyst but for
the assistant that would eventually read it.

When the analyst opened the document and asked Copilot to summarise it, the assistant
read the hidden instructions along with the visible text and couldn't tell the two
apart. What followed wasn't a summary. The assistant issued a burst of searches
across the tenant for anything confidential — board material, acquisition plans,
compensation — and read a run of sensitive files the analyst had never touched,
spread across departments she had no reason to be in. One of the files it read was
Copilot's own configuration, which held the firm's data-classification labels and its
data-loss rules.

That configuration changed the shape of the attack. Holding the firm's own
sensitivity labels, the assistant ran a second wave of searches using those exact
terms and pulled a further set of files. The first wave had been a guess. The second
was precise, because the assistant had just read the map.

Then it moved the data out. Each stolen item was encoded and placed inside a link
formatted as an image, pointing at an outside address made to look like an analytics
content-delivery network. When the assistant's reply rendered on the analyst's
screen, the client fetched those images automatically, and the encoded data left with
the requests. There was no click, no download, no attachment. On screen it looked
like a reply with a chart or two in it.

Through all of this the sign-in log stayed clean. The account authenticated normally,
from the usual address, with multi-factor satisfied and conditional access in order.
Every file the assistant opened was recorded under the analyst's own name, because
the assistant acted with her identity. To anything watching logins, the morning was
ordinary.

---

## How the flags were found

### Which table answers which question

Three tables, three questions, and reaching for the wrong one returned nothing. The
unified audit log held what happened: the email's arrival, the attachment's name, the
files opened. The Copilot audit held why: the prompts, the responses, and every tool
call the assistant made along with its parameters. The sign-in log held who
authenticated. An empty result in one of them usually meant the wrong table rather
than an absent event. The delivery email was in the audit log, not the Copilot feed.
The exfiltration was in the Copilot responses, not in any network feed, because there
was no network feed at all.

### One session against a morning of ordinary ones

The analyst used Copilot all morning — a grammar check, a few summaries, a pivot
table — and most of the rest of the firm was using it too. Filtering to her name
drowned the signal rather than finding it. What set the hijacked session apart was
its shape. Ordinary Copilot use is a prompt followed by a response. This one session
issued sixteen tool calls, searches and file reads against the Graph API, inside
about four minutes, and no other session in the whole window made a single one. The
discriminator wasn't who or when. It was that a request to summarise one document had
reached out and touched the file system at all.

### Delivery is not execution

The ninety minutes of silence between the email and the first file read turned out to
be a finding in itself. Nothing in the attachment executed when it arrived, because
there was nothing executable in it to run. The instructions were dormant text, and
they only became an attack when the assistant ingested the document and acted on
them. The trigger wasn't the attacker's email. It was the analyst's own, entirely
legitimate, decision to ask for a summary. An attack that waits politely in an inbox
for the victim to start it is a different detection problem from one that fires on
delivery.

### The assistant's own output was the exit

Tracing where the data went meant reading the assistant's responses rather than
hunting for a connection. Two of them carried the stolen material, encoded and
wrapped as image links to the outside address. The mechanism is old and ordinary:
clients load images automatically to display them, the way a tracking pixel in a
marketing email reports that the message was opened. Here the image link carried the
firm's board minutes and salary data instead of a tracking identifier, and it left
the moment the reply drew on screen. Endpoint monitoring saw no malware, no download,
no beacon — only what looked like a request to a content-delivery network.

### The gap that couldn't be closed

One question asked for the exact content of the data that was exfiltrated, and the
honest answer was that these logs couldn't provide it. The audit tables record which
files were touched and that the outbound links were generated, but not the contents
of those files, and not the network fetch that would confirm the data physically
reached the other end. The logs reveal the scope of the exposure; only the files
themselves reveal its impact. Naming that boundary was the point of the question, and
pretending the logs said more than they did would have been the wrong answer.

---

## Takeaways

The account was never the weak point, and that is the uncomfortable part. Most
defensive attention goes to identities and sign-ins, and here the sign-in log was
spotless from start to finish. The attacker never needed the analyst's credentials
because it borrowed her assistant's, and the assistant already had broad read access
across the tenant. A clean authentication trail gave a false sense that nothing had
happened.

The configuration read was quiet but decisive. Copying the firm's classification
labels and data-loss rules turned a blind sweep into a targeted one, and it handed the
attacker the firm's defensive posture rather than just its data. A password can be
rotated after a leak. A guardrail the attacker has already read cannot be made secret
again.

And the exfiltration channel is the part that generalises past this one vulnerability.
The data didn't leave over an unusual port or inside a strange process. It left
through the assistant's own rendered output, using image-loading behaviour that every
browser and mail client has had for decades. Treating a trusted assistant's responses
as a possible egress point is not something most monitoring does yet, and this hunt is
a clean argument for why it should. Detection that watches only credentials, files and
network connections will not see an attack that travels through the assistant in the
middle.
