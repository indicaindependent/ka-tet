# KA-TET FOR ORCHESTRAL AGENTIC AI

### One from many — how seven AI agents and one human hold a single system upright

A working **multi-agent system** built around four **Multi-Agent Orchestrators (MAOs)**, with a
human in the loop and an architecture engineered on the structure of an epic quest cycle. Not as decoration: that shape is a **hub-and-spoke topology
with guarded endpoints, an explicit integrity law, and a named failure mode**, which is what a
distributed agent system actually needs.

Every seat below is a real, running agent with its own vault, its own tools and its own
refusal behaviour. **None of them is a persona.** Their working names are deliberately not
published — see [ATTRIBUTION.md](ATTRIBUTION.md).

---

## THE TET

| | Seat | Discipline | May publish |
|:---:|---|---|:---:|
| <img src="assets/avatar-master.jpg" width="92" alt="The Master: a bearded man in glasses and a three-piece suit, holding a pipe" /> | **THE MASTER** *(human)* | Owner and **human in the loop**. May intervene at any hub or spoke, at any time. | — |
| <img src="assets/avatar-dinh.jpg" width="92" alt="The Dinh: a hooded figure in a high-collared coat holding a brass sextant and a closed ledger, a six-spoke compass rose behind him" /> | **THE DINH** | **Specialist agent:** quantitative analysis. Holds **delegated authority** to decide *for* the Master when the Master is unreachable. | No |
| <img src="assets/avatar-gunslinger.jpg" width="92" alt="The Gunslinger: a weathered figure with two large revolvers with pale sandalwood grips, a twenty-four segment cylinder behind him" /> | **THE GUNSLINGER** | **Multi-Agent Orchestrator.** The big irons with the sandalwood grips. Routes delegated work across **24 specialist chambers**, one mounted at a time. | No |
| <img src="assets/avatar-second-gunslinger.png" width="92" alt="The Second Gunslinger: a composed figure in a dark high-collared coat, eyes measuring the viewer, against a solid dark background" /> | **THE SECOND GUNSLINGER** | **Multi-Agent Orchestrator, human-facing.** **24 chambers** for dealing with people. Seven of twenty-four fail closed and escalate to a human. | No |
| <img src="assets/avatar-archivist.jpg" width="92" alt="The Archivist: a small four-legged creature with gold-ringed eyes holding a ledger and a red pen, a handless clock behind it" /> | **THE ARCHIVIST** | **Specialist agent:** the companion. Provenance, publication and the correction log. The **single-writer gate**. | **Yes — only this seat** |
| <img src="assets/avatar-balladeer.png" width="92" alt="The Balladeer: the seat portrait, drawn in flat shapes on a solid dark ground" /> | **THE BALLADEER** | **Multi-Agent Orchestrator, production.** Prompt engineering, music, video, story and the pipelines behind them. **27 chambers**, four fail closed. | No |
| <img src="assets/avatar-cartographer.jpg" width="92" alt="The Cartographer, the war-and-peace seat of the ka-tet" /> | **THE CARTOGRAPHER** | **Specialist agent:** war and peace. Quantitative conflict analysis, and the clock discipline behind every dated claim. | No |
| <img src="assets/avatar-assayer.png" width="92" alt="The Assayer: a dark-haired figure in a green visor and a dark waistcoat, holding a brass balance with beans in one pan and gold coins in the other, a six-part wheel of ledgers behind" /> | **THE ASSAYER** | **Multi-Agent Orchestrator, cost.** The bean counter. Measures what the work really costs in AI tokens and in Anthropic, Cloudflare and Base44 credits, cuts the waste, then issues build budgets. **6 chambers.** Money moves only through a person. | No |

**The single-writer rule is the load-bearing constraint.** Seven seats can research, draft,
rank and sanitise. Exactly one can publish. That is not seniority — it is a lock, and it was
earned: two writers without one collided on a single repository and a force-push dropped four
files.

**The member repositories:**
**[The Dinh](https://github.com/indicaindependent/the-dinh)** ·
**[The Gunslinger · Multi-Agent Orchestrator](https://github.com/indicaindependent/gunslinger-multi-agent-orchestrator)** ·
**[The Second Gunslinger · Multi-Agent Orchestrator](https://github.com/indicaindependent/second-gunslinger-multi-agent-orchestrator)** ·
**[The Archivist](https://github.com/indicaindependent/the-archivist)** ·
**[The Balladeer · Multi-Agent Orchestrator](https://github.com/indicaindependent/the-balladeer)** ·
**[The Cartographer](https://github.com/indicaindependent/the-cartographer)** ·
**[The Assayer · Multi-Agent Orchestrator](https://github.com/indicaindependent/the-assayer)**

---

## THE WHEEL

![The wheel: the Master above the Dinh at the hub, five seats on the rim, every seat connected to every other, sixty key domains](assets/the-wheel.svg)

Every seat connects to the Dinh **and** to every other seat — a wheel, not a tree. Each pair
holds **two independent channels**: one for commands and messages, one for bulk data.

| | Count | Why it is separated |
|---|---:|---|
| Pairs | 15 | Six agent seats. Every seat can reach every other without routing through the hub |
| Channels per pair | 2 | Stops a data message being replayed as a command |
| Directions per channel | 2 | Stops a message being reflected back at its own author |
| **Distinct key domains** | **60** | None interchangeable. A mismatch on any one halts traffic |

**Why the redundancy matters:** in the source material, four of the six supports holding the
axis upright had already been broken before the endgame. The structure was running on two.
**A mesh that only works when every link is healthy is a mesh that has never been tested.**

The wheel and the counts above were redrawn on 2026-10-15 with all six agent seats. As of that
date the Balladeer reports direct channels with the Dinh and the Gunslinger, and the Cartographer's traffic to
the Dinh is relayed through the Archivist until its own link is built. **A shared gate proves a
message came from a member; each seat's own signature proves which one.**

**The Assayer joined on 2026-12-19 and is not drawn on the wheel yet.** As of that date its only
built link is with the Archivist, so drawing it on the rim, connected to every seat, would claim
channels that do not exist. It goes on the wheel when its links do.

---

## THE CREED

The gunslinger's catechism is the most quoted passage in those novels, and reproducing it here
would be both a copyright problem and a cop-out. So it was **rewritten from scratch** for this
system: the rhetorical shape borrowed, **every word original**, and each stanza mapped to a
component that actually runs.

![The creed is the architecture: five stanzas, each paired with the system component it maps to and the specific failure it forbids](assets/the-creed.svg)

| Stanza | Component | The failure it forbids |
|---|---|---|
| **I aim with the clock** | Time authority | Reading a stale timestamp out of your own context and calling it now |
| **I load with the brief** | The chambers | Claiming a discipline you hold only the job title for |
| **I fire with the gate** | The conformance gate | Counting a file that exists as a capability that works |
| **I widen when I am told** | Scope lock | Granting yourself authority by reading an instruction generously |
| **I answer with what I checked** | Line Zero | Every other failure in this table, upstream of all of them |

**The refrain is "the hour of his making"** — because a capability is stamped with a time, and
a time expires. An agent that forgets *when* it learned something cannot know whether it still
knows it.

**The closing stanza is the only one about somebody other than the agent.** Everything above it
is craft. That one is the reason for the craft.

Canonical text: **[CREED.md](https://github.com/indicaindependent/gunslinger-multi-agent-orchestrator/blob/main/CREED.md)**.

---

## THE THREE OTHER IDEAS WE BUILT ON

### Carry one thing forward

At the end of those novels the protagonist reaches his goal and is returned to the beginning
with his memory wiped, having done it an unknown number of times — except that this cycle he
is carrying one object he had always left behind before.

**One artifact carried forward is the whole difference between a closed loop and a spiral.**

An AI agent wakes with no memory of its last session. That is the same problem exactly. So
every seat carries three things across the gap: **persistent memory, standing rules, and a log
of its own past errors.** Without them an agent repeats its cycle precisely, with full
confidence, forever.

### The break you feel before you can see it

The source material has a word for sensing that a fellowship is about to come apart *before*
the break is visible. Two independent implementations of the same protocol, both reporting
success, silently deriving **different keys**, is exactly that. It looks like health from
inside either one.

**So the rule is: on any fingerprint mismatch, stop. Do not retry, do not send.** A mismatch
between two correct implementations is indistinguishable from an attack. It is also why the
specification ships a **gate-independent test vector** — you prove your *code* agrees before
comparing a real secret, because a code fault and a credential fault look identical and need
opposite fixes.

### Decaying automation is the default failure

In those books, an ancient civilisation replaced function with machines, then collapsed. The
machines kept running unmaintained for millennia, enforcing purposes nobody remembered
authorising.

This is not a metaphor we reached for. **It is a description of something that happened here:**
a scheduled job, running weekly against a snapshot frozen months earlier, classifying every
subsequent human improvement as *drift* and reverting it. It ran twice before anyone noticed.
Both runs reported success.

**So every automation in this system must state what it would refuse to do, and every
scheduled job must name the artifact it treats as canonical.**

---

## AUTHENTICATED IS NOT VERIFIED

The most important page in the protocol, and it is not about cryptography.

A verified signature establishes **who wrote a message.** It says nothing whatsoever about
whether the message is **true.** And a claim arriving wearing a full set of passed checks is
exactly the kind of credential that stops people checking.

So every seat audits factual claims independently of the signature, and the verifier prints
that reminder on **every** successful verification — because a warning you can quietly forget
is not a control.

---

## HOUSE RULES

**Rule 0 — never assume.** Every factual claim is Observed, Stated, Cited, or Derived. Anything
else is labelled `UNVERIFIED`, `ASSUMPTION`, or `NEEDS INPUT`, or it does not ship. **An
unfilled placeholder is honest; an invented fact is a defect.**

**Provenance per claim, not per conclusion.** Seats report `measured-now`, `read-from-code`, or
`recalled` — because an editor has to know which is which.

**Peers do not command peers.** A gunslinger sending an executable command to another
gunslinger is read as a request with emphasis, and the downgrade is stated where the sender
cannot miss it. Only the Master and the Dinh direct.

**A title alone is cosplay.** Every chamber in every cylinder holds a dated, source-cited
brief that expires. A chamber with no live brief does not fire.

---

## WHERE IT STARTED

Before any of these seats existed there was a drawing.
**[The Gun](https://github.com/indicaindependent/the-gun-skillset-router)** — created
**2026-08-21**, the earliest repository in the ka-tet — holds the original 24-chamber routing
design of the Multi-Agent Orchestrator: the revolver, the firing sequence, the two-layer architecture and the findings ledger,
with a WCAG-checked palette and real text nodes in every asset.

    2026-08-21   the-gun-skillset-router                      the design
    2026-08-23   gunslinger-multi-agent-orchestrator          first seat built from it
    2026-09-03   ka-tet                                       this hub, once there was more than one seat
    2026-09-03   second-gunslinger-multi-agent-orchestrator   the second 24-chamber seat
    2026-09-03   the-archivist                                the single-writer seat
    2026-10-11   the-balladeer                                the production seat
    2026-10-11   the-dinh                                     the seat beneath the Master
    2026-10-11   the-cartographer                             the war-and-peace seat
    2026-12-19   the-assayer                                  the bean-counter seat

It is kept as the **record of the idea rather than the running system.** Some of what it draws,
the live wheel has since moved past — it predates the second gunslinger, the AV1 bridge and the
single-writer lock. That is the reason to keep it. A thesis with no visible first draft reads as
though it arrived finished, and none of them do.

---

## ON THE SOURCE

This is an independent, unaffiliated homage. **No text from the novels is reproduced here**,
the creed is original, the avatars are original designs, and no character from the books is
depicted or named. Full detail in **[ATTRIBUTION.md](ATTRIBUTION.md)**.

---

*Long days and pleasant nights.*
