---
title: konversacio
subtitle: "One address for every conversation"  # quoted: a tagline may contain a colon; new-project refuses " and \
version: 0.1
status: Draft
---

> [!NOTE]
> Structure from falkoss/starterpack (docs/practices.md, "The whitepaper"). Notes like this one and the section "Open
> points" stay in the Markdown only – the PDF leaves them out. Statements that are not verified yet are marked **OPEN**.

*This paper says why konversacio exists and what it wants to become. What it can do today is in the
[main repository](https://github.com/konversacio/konversacio).*

## 1. The problem

To write a mail, you need one thing: the other person's address. It does not matter who runs their server, which program
they use, or whether you have ever heard of either.

To write a message, you need the same app. The family is in one, the club in another, work in a third, and the
community of a free project in a fourth. Everybody carries several of them, and whoever leaves one leaves the people in
it. So hardly anybody leaves, however little they like the app, its owner or its rules.

The choice of an app also decides everything else at once: how well a message is encrypted, who learns who talks to
whom, whether a newcomer can read what was said before, whether an organisation may run its own server. These are
different questions, and a family, a company and a public community answer them differently. Today they answer them by
installing another app.

For an organisation it costs more than convenience. Each messenger has its own accounts, groups and rules for deletion
beside the ones that already exist for mail and files. When somebody leaves, somebody else has to remember all of them.

## 2. How it came to this

It was not always so. SMTP, the protocol that carries mail between servers, was written down in 1982 [1], and servers of
different operators still exchange mail by its descendants. Chat began in the same spirit: IRC, documented in 1993,
connected servers into a network that spanned the world [2]. XMPP became a standard of the IETF in 2004, with addresses
like those of mail and connections between servers [3].

Then the large services went the other way. In 2013 Google replaced its chat Talk, which spoke XMPP, with Hangouts,
which used a protocol of its own; the Electronic Frontier Foundation described it as a move from open protocols to
proprietary ones [4].

There were reasons, too. In 2016 Signal's founder explained why Signal does not federate: a protocol that many
independent servers and apps speak is hard to change, and a messenger that cannot change falls behind [5]. An open network
has to answer that.

Meanwhile the law has moved. The European Digital Markets Act requires the largest messengers to open their basic
functions to other providers who ask for it; the first two services connected to WhatsApp started in November 2025 [6].
That opens a door in the wall. It does not yet give people one address.

## 3. What there is today

Good answers exist, each to a part of the question.

- **Matrix** is a set of open interfaces for a federation of servers without a single point of control, with rooms, files
  and calls. Each homeserver stores the history and accounts of its users and shares rooms with the other servers [7].
  That makes it strong for communities – and means that servers learn a good deal about who is in a room.
- **XMPP** is a mature standard with addresses, servers of your own and room for extensions [3]. What a conversation can
  do depends on which extensions both apps support.
- **Delta Chat** is a decentralised messenger built on the technology of mail: its messages travel over mail servers
  that it calls relays. An address used with it is for chat only, not for ordinary mail beside it [8].
- **Signal** is the model for how little a service needs to know: with *sealed sender* it set out to hide even who sends a
  message from its own servers [9]. It is one service, by decision [5].
- **SimpleX** goes further and gives its users no identifiers at all [10]. That protects them, and it also means that
  there is no address to put on a business card.
- **MLS** is an open standard for encryption in groups from two people to thousands [11]. On top of it the IETF works on
  **MIMI**, by which providers of different messengers can share a room: one provider hosts it, the others take part
  [12].

What is missing is not another one of these. It is what lies above them: one address that leads to all the ways
a person can be reached, one understanding of what a message, a reply, a member or a deletion is, and an honest answer to
the question of what the way in use protects.

## 4. The idea

**konversacio is a protocol: a common core above the protocols there are.** It knows the person, the room and what
happens in it, and it always says what the way in use protects.

| Layer | What it does |
|---|---|
| Person | an address `name@domain`, with keys and devices |
| Contact card | a signed list of the ways to reach this person |
| Room | its kind, its rights, how long things are kept, who may invite |
| Events | message, reply, reaction, change, deletion, membership, file, call |
| Ways | a server, a relay, directly from device to device, a storage medium |

An **adapter** translates rooms and events into a protocol: the encrypted spaces of
[kernoid](https://github.com/kernoid/kernoid), mail, Matrix and MIMI. An app compares two contact cards with the
conditions of the room and proposes the best way that fits. In public a card shows only what the person releases; the rest
follows once a request for contact is accepted.

### Open to everybody

The protocol is an open specification. Anybody may implement it, in any language and under any licence, without asking
and without paying.

falkOSS builds a server with a web and a terminal interface, and apps for desktop and mobile. They are to stand on
kernoid, which brings accounts, groups, mail and encrypted spaces. They get no rights that others do not have. Nobody
needs them, or kernoid, to be reached; otherwise konversacio would be one more island.

### Three kinds of rooms, and the letter

Whether a server should know the members of a room has no single right answer. So the room decides. There are three
kinds, and beside them the letter, for people who have only mail:

| | Private | Team | Public | Letter |
|---|---|---|---|---|
| For | family, friends, sources | companies, clubs, projects | open communities | people who have only mail |
| Encrypted end to end | always | always | no – everybody can read along anyway | no – the mail servers can read it |
| The server knows the members | no – an aim, see below | yes | yes | yes |
| Newcomers see the history | no | as set | yes | only what is quoted |
| Who keeps order | the members | the organisation | moderators, by public rules | – |

There are only these four, because every further combination would have to be secure, and people have to understand
what they choose.

**A letter is never sent by itself.** If somebody can only be reached by mail, the app says so and asks. A letter looks
different from a room and never turns into one.

Talking belongs to a room like writing, from a call between two to a stage with many listeners. The kind of the room
applies to the voice, too: a media server can pass on sound and picture without being able to decrypt them [13].

### The rules

1. **The room sets conditions, and a way has to meet them.** There is no silent fall back to a weaker one.
2. **Every room is at home in exactly one protocol.** Otherwise there would be several truths about it.
3. **Three levels, always visible:** *direct* – encrypted up to the recipient; *bridge* – somebody in between can read
   along; *notice* – only a hint that a message is waiting. Private and team rooms allow no bridge.
4. **What an app does not know is kept.** Every event carries a version in words for apps that cannot show it.
5. **A server learns only what the room allows.** Everything is built from the strictest case.
6. **A room can be loosened, but not tightened.** Loosening holds only for what comes after it. A server does not forget
   what it saw; whoever needs a stricter room opens a new one.
7. **The kind of a room is visible to all and secured.** Neither a server nor an administrator changes it in secret.
8. **Private is the default,** so that a private room does not stand out.
9. **The app speaks the protocols itself,** instead of a server that translates and has to decrypt for it.
10. **The first contact is a request,** not a message.

### What a server sees

That a server does not know the members of a private room is the hardest part, and it is an aim, not something we can
show today.

A server without a list of members is possible. Signal keeps the list of a group encrypted, and members prove that they
belong to it without saying who they are [14]; SimpleX keeps no list at all [10]. Each does it in a network of its own
design. For many independent servers with one address per person we have found no finished solution.

A server that can guess nothing is not possible this way. It still sees when something arrives and from which connection.
In models, two people could be linked after as few as five messages although the sender was hidden [15].

So konversacio promises this to nobody until its solution has been reviewed independently, and the app says so.

### Moving to another provider

People see an address; beneath it lies a key that belongs to the person and not to the provider.

With a domain of your own the address stays, for mail as well, and contacts have nothing to do. With an address of the
provider, the old key signs the new address, and contacts confirm it – even if the old provider does not help. If domain
and key contradict each other, neither wins by itself: the app warns. Rooms can move to another server, too, as a whole.

### What it cannot do

Two ways of encryption cannot be glued together: whoever translates between them can read along. That is why a bridge is
called a bridge. A deletion cannot be enforced in somebody else's mailbox. Mail does not follow somebody to a new address.
And protection against spam is harder the less a server knows; it must not end in shutting out small servers.

### Is this not just one more standard?

A well-known comic tells of somebody who wants to unite fourteen competing standards, and then there are fifteen [16].
Two things are to keep konversacio from that end.

**It is of use before anybody else takes part.** Whoever has a mail address can be reached with a letter from the first
day, and rooms in Matrix or MIMI by their adapters. Nobody has to give up what they have.

**It does not replace what works.** Encryption for groups, the federation of rooms and mail are there already. New are
only the parts between them: the contact card, the kinds of rooms, the events they have in common and the rules.

If in some years only our own programs speak it, it has become the fifteenth standard, and we should say so.

### How it stays able to change

Signal's argument of 2016 goes on: extensions do not help, because each program supports different ones; most people
gather at one large provider anyway; and hiding who talks to whom is more likely to succeed in a single hand [5].

Our answer to the first is **editions instead of extensions.** The specification appears as a whole, and a program keeps
an edition or it does not. What an edition demands is kept small. Every room names its edition and moves to a newer one as
a whole, as Matrix does with its room versions [17]. Old editions end on a day known from the beginning. And change is
practised all the time, because a protocol stays changeable only if its means of change are really used [18].

The other two we cannot refute. People may gather at a few large providers here, too; what we can do is keep leaving easy.
Whether many servers can know as little as a single good one is open, as described above. And a single service that updates all its apps in one night will always be faster. konversacio can be slower than that, but
it must not stand still.

How moving, moderation, voice and editions are to work in detail is in the
[design notes](https://github.com/konversacio/konversacio/blob/main/docs/design.md) of the main repository.

## 5. The vision

An address on a business card is enough. Whoever types it in reaches the person: in a room, if both sides can, and
otherwise with a letter, knowing that it is one. Nobody asks which app.

A family has a room of which the server sees that something is there, but not who is in it. A club has its channels on a
server of its own, with the accounts it already has. A free project has a public square where questions and answers can be found
years later. All three are in the same app, and it is plain to see which one you are in.

Whoever is unhappy with their provider changes it and takes along contacts and conversations – and, with a domain of
their own, the address, too. Whoever is unhappy with the app takes another one. And when a better protocol appears, it
becomes one more way, and not one more island.

## 6. Why free and open

The specification is under CC BY 4.0, and the library that implements it is to be under MIT, so that other programs, free
or not, can take part. Our server is free software under AGPL-3.0-or-later, our apps are under MIT. All of it is published
by falkOSS – everything included, no telemetry.

A promise about what a server knows is worth as much as the possibility to check it. That takes the source code of the
server and of the app, and the right to run both yourself.

A network of many also needs an owner who gains nothing from closing it. falkOSS is being founded as a non-profit; its
software has one edition, and no function waits behind a payment.

## 7. The name

```
konversacio   Esperanto   → conversation
```

*konversacio* is Esperanto for *conversation*. The [Reta Vortaro](https://www.reta-vortaro.de/revo/art/konver2.html) describes it as familiar talk,
usually just for pleasure. Esperanto is a language for people who do not share one, and everybody keeps their own;
konversacio is meant to do the same for messengers. Say *kon-ver-sa-TSEE-o*.

## Sources

Looked up on 2026-12-30.

1. J. Postel: [RFC 821, Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc821), 1982
2. J. Oikarinen, D. Reed: [RFC 1459, Internet Relay Chat Protocol](https://www.rfc-editor.org/rfc/rfc1459), 1993
3. P. Saint-Andre: [RFC 3920, XMPP Core](https://www.rfc-editor.org/rfc/rfc3920), 2004, replaced by
   [RFC 6120](https://www.rfc-editor.org/rfc/rfc6120), 2011
4. P. Higgins, EFF: [Google Abandons Open Standards for Instant Messaging](https://www.eff.org/deeplinks/2013/05/google-abandons-open-standards-instant-messaging), 2013
5. M. Marlinspike, Signal: [Reflections: The ecosystem is moving](https://signal.org/blog/the-ecosystem-is-moving/), 2016
6. European Commission: [Messaging interoperability under the Digital Markets Act](https://digital-markets-act.ec.europa.eu/messaging-interoperability_en)
7. The Matrix.org Foundation: [Matrix Specification](https://spec.matrix.org/latest/)
8. Delta Chat: [Help](https://delta.chat/en/help)
9. Signal: [Technology preview: Sealed sender](https://signal.org/blog/sealed-sender/), 2018
10. SimpleX: [simplex.chat](https://simplex.chat/)
11. R. Barnes and others: [RFC 9420, The Messaging Layer Security (MLS) Protocol](https://www.rfc-editor.org/rfc/rfc9420), 2023
12. R. L. Barnes and others: [More Instant Messaging Interoperability (MIMI) using HTTPS and MLS](https://datatracker.ietf.org/doc/draft-ietf-mimi-protocol/), draft 07, 2026
13. E. Omara and others: [RFC 9605, Secure Frame (SFrame)](https://www.rfc-editor.org/rfc/rfc9605), 2024
14. M. Chase, T. Perrin, G. Zaverucha: [The Signal Private Group System](https://signal.org/blog/pdfs/signal_private_group_system.pdf), 2019
15. I. Martiny and others: [Improving Signal's Sealed Sender](https://www.ndss-symposium.org/ndss-paper/improving-signals-sealed-sender/), 2021
16. R. Munroe, xkcd: [Standards](https://xkcd.com/927/)
17. The Matrix.org Foundation: [Room Versions](https://spec.matrix.org/latest/rooms/)
18. M. Thomson, T. Pauly: [RFC 9170, Long-Term Viability of Protocol Extension Mechanisms](https://www.rfc-editor.org/rfc/rfc9170), 2021

---

## Open points

Open questions of the design are in the [design notes](https://github.com/konversacio/konversacio/blob/main/docs/design.md).

- OPEN: a protocol is only proven once somebody else has implemented it; until then the specification and our
  implementation can hide each other's gaps. Test cases that belong to the specification help against that.
- OPEN: an independent review of every new construction before anybody relies on it.
- OPEN: trademark search for the name; similar names of chat products exist (Konverse, Konversable).
