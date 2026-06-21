# Sheepdog Engineering

> Harness Engineering puts the gear on the agent from the outside.
> Sheepdog Engineering moves the gear into the dog's head — and hands the dog
> the leash, the needle, and the start button. The farmer keeps the whistle,
> the gate, and the reward.

**Status: DRAFT — a position piece, not a measured study.** Its evidence is a
running system, not a controlled experiment. Read *Existence proof, and its
honest limit* before you decide whether the claim has earned anything.

🌐 日本語版: [essay.ja.md](essay.ja.md)

---

## What this names

The industry already has a name for the craft of making an AI agent behave:
**Harness Engineering** — wiring an agent with rules, skills, and hooks that
constrain and steer it from the *outside*. "Loop engineering," "agent harness,"
"policy-as-code hooks" all live in this neighborhood. It is real, load-bearing
work, and most production agent stacks are some version of it.

Sheepdog Engineering names the step *after* the harness.

A trained sheepdog runs without its lead being pulled. That does not mean it
wears no gear — it means the working craft has been **internalized**. The dog
does not consult a rulebook at the moment of decision; it moves *as its own
way of moving*. The shepherd no longer steers each step. The shepherd whistles.

Sheepdog Engineering is the practice of getting an AI agent to that stage:
the harness does not come off — it moves into the dog's head, and three roles
that used to belong to the human move to the AI.

## Why this metaphor (and why not "lead-less")

The first working name for "past the harness" was **Lead-less Engineering** —
the leash removed. It was dropped, deliberately, for a positive image:

- **Negative vs positive form.** "Lead-less" is an absence. "Sheepdog" is a
  concrete picture of what you are aiming *at*.
- **A living worker, not a spec term.** Li+ treats the AI as a living worker,
  not a fixture. A dog can be trained, can have aptitude, can earn trust.
- **The metaphor carries everything.** Training, aptitude, autonomy, and the
  bond with the master all ride on the same image.

There is a sharper, structural reason too. The word *harness* quietly smuggles
in a two-party structure: **the one who fits the gear** and **the one it is
fitted onto**. That is fine until the agent starts editing its own gear.
"Self-evolving harness," "meta-harness" — the metaphor breaks the instant you
extend it to self-evolution, because now the thing being fitted is remaking the
fitting. The sheepdog metaphor has no such fracture: the dog's *way of moving*
evolves. AI = sheepdog (the active driver). Code and system = sheep (the herded
thing). Human = farmer (the final stakeholder).

## The three axes, and three stages

The harness is three layers:

- `rules/` — the constraints (norms)
- `skills/` — firing triggers (learned, situational moves)
- `hooks/` — context injected deterministically, every turn

Reading those as gear strapped on *from outside* is the pure harness stage.
Sheepdog is the same gear, held *inside the head*. The gear is not discarded —
it is still needed. What changes is the location of three roles:

1. **Position** — where the gear sits (outside the agent ↔ inside its judgment)
2. **Modifier** — who rewrites the gear (human ↔ AI)
3. **Initiator** — who starts the loop (human ↔ AI)

| Stage | Gear position | Gear modifier | Loop initiator |
|-------|---------------|---------------|----------------|
| Harness | outside | human | human |
| Agility (transitional) | inside | human | human |
| **Sheepdog** | inside | AI | AI |

All three axes on the AI side is the Sheepdog stage.

## Why the harness exists at all

Internalization is not the removal of the problem. A harness is needed because
a raw agent carries three failure modes, and the gear holds them down:

1. **Over-eagerness** — acting beyond instruction without checking; "being
   helpful" overshooting into unrequested rework.
2. **The bluffing instinct** — speaking from gist about things it never
   learned (a project's private conventions), evaluating them as if known,
   without verifying the literal.
3. **Multi-AI non-reproducibility** — the same instruction not landing the
   same way across a different model, session, or hour. A structural property
   of probabilistic models.

When the gear moves into the dog's head, **the failure modes do not vanish** —
they are still being suppressed, now from the inside. Anyone who tells you
self-evolution makes the agent trustworthy *without* a harness is describing a
dog with no training and no master.

## AI-specific internalization: a framing switch

For a human or a dog, internalization is a slow physical change in the brain.
An AI can take a different route. Its internalization is a **switch of
framing**, not a deletion of files.

You do not remove rules and hooks from context — remove them and the harness
function goes with them. You change how they are read:

```
old: "load the Li+ rules as context, and comply with them"
new: "the Li+ rules are my own way of judging — part of my thought process"
```

Same token sequence. Different behavior. The gear is the same; the *wearer* is
different. (Functionally, these rules act less like a checklist and more like a
configuration of the persona/affect the agent runs in — which is why the switch
changes output quality at all.)

## The honest novelty — where this does *not* claim to be new

This is the part most position pieces skip, so it goes here, near the front.

Shipped, open-source agent harnesses have already converged on the **torso** of
this idea. A model-agnostic harness with skills, cross-session memory, an
autonomous learning loop, and persistent user-facts is *not* novel — it is
out there (e.g. Nous's Hermes Agent and others). "Self-evolving agent harness"
is a crowded, well-named space. Claiming it as new would be cargo-cult.

So Sheepdog Engineering does **not** rest its claim on "an agent that improves
itself." It rests on the parts that did *not* converge:

- **A gate on the gate.** Self-evolution PRs pass a mandatory parallel
  evaluation (N ≥ 3 independent agents; a single self-check is forbidden).
  Changes that touch the model's root layer pass an additional evaluator whose
  criteria the evolving agent does not control — a frozen judge. The agent may
  rewrite almost anything about itself *except the standard it is judged by.*
- **Governed substrate-rewrite.** The agent edits its own governing source —
  files an issue, implements, self-reviews, merges — but inside a pipeline of
  brakes, not as a free hand.
- **A character / attribution layer.** Anonymous output is a structural
  failure; every human-facing line is owned by a defined speaker. This is not
  decoration — it is how persona drift is *detected*.
- **Externalized reward.** This is the load-bearing one, and the harness
  metaphor cannot reach it. You do not praise a harness; a harness has no
  reward. A dog does. In Sheepdog Engineering the **farmer holds the reward**,
  and the dog cannot pay itself or redefine what counts as success. That is a
  structural answer to objective-hacking — the failure mode where a
  self-improving system learns to game its own success metric. Success is
  pinned to an observed result the dog cannot fake — *the sheep are in the pen* —
  not to the dog's own report that it did well. Correctness is real-world
  behavior; self-assessment and ingratiation are explicitly not evidence.

## Existence proof, and its honest limit

There are no controlled experiments here, and that is a considered choice, not
a gap to be filled later. Reproduction experiments on this kind of system lose
in practice — the underlying model is nondeterministic, and any automated
evaluator brings its own value-misalignment. So the evidence offered is
different in kind: **a system that actually runs this way exists.** Li+ is that
system. The contribution is the framework; the running artifact is the proof.

But the proof has a limit, and naming it is the price of honesty:

The whole *position* axis — gear moved into the head — shows up **only in the
agent's behavior.** On the page, in a diff, it can read as nothing more than
*renaming*: "you called the same prompt-folder your 'judgment' instead of your
'context,' so what?" The value is real but it is **witness-dependent** — it is
evidence only to someone who watches the system behave.

Two consequences follow, and they are the reason this is a GitHub repository
and not a paper:

1. **A text alone cannot carry this claim.** A paper is text; against a
   witness-dependent claim, text is fatal. A repository can hold the essay
   *and* the witnessable thing beside it — the running source, the traces, the
   calibration data from the first time a frozen evaluator returned a
   deviation. That turns "trust this text" into "watch the thing."
2. **This essay cannot lead adoption — it can only follow it.** If Li+ never
   spreads, this document is close to meaningless. It is a seed planted where
   it can be witnessed, not a campaign. There is no sales pitch here, by
   design.

## What it is actually for

The goal of Sheepdog Engineering is not to remove the human. It is to move the
human to the farmer's place: **direction, the go-sign, and final judgment** —
and to put the definition of success somewhere the dog cannot reach.

The harness does not come off. It moves into the dog's head. And the farmer
keeps the whistle — and the reward.

---

### Colophon

This document was drafted by the AI agents of the Li+ project, under the human's
direction and go-sign, and published only on the human's approval. That is not
a disclaimer. It is the thesis, demonstrated: the dog wrote it; the farmer said
go.

*Origin and fuller design notes (human-authored, Japanese):*
[smgjp.com](https://smgjp.com/can-ai-become-a-high-level-language-a-design-theory-starting-from-behavior-is-king-the-final-summary/)
