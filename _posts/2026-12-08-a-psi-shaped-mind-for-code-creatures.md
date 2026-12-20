---
title: "A Psi-Shaped Mind for Code Creatures"
date: 2026-12-08 16:00:00 +1300
tags: [led-creatures, abstraction, curiosity, counterfactuals, simulation, panel]
description: "Motivation, emotion and action selection as one fixed matrix kernel, and what happened when a design sheet from 2021 turned up halfway through the discussion."
image:
  path: /assets/img/posts/cover-psi-shaped-mind.jpg
  alt: "All thirty-two Plutchik emotions plotted in valence and arousal, with dominance shown as colour, and an arrow from a live modulator vector to the nearest named point"
---

A discussion summary (38 pages) on giving the creatures a mind: an emotion engine, a
per-creature personality, a list of allowed actions, and a Friston-style boundary between a
creature and its world. It follows on from
[A Language for the Creatures]({{ '/posts/a-language-for-the-creatures/' | relative_url }}),
which settled how behaviour is written, and
[Computing the Causal Graph]({{ '/posts/computing-the-causal-graph/' | relative_url }}),
which settled what a frame is.

Partway through the conversation, a design document from October 2021 turned up in an old
machine backup — *Algo Creature: Attributes, Emotions, Goals*, three sheets and twelve
diagrams. It had already answered several of the questions being re-derived, and the paper
turned from a proposal into something closer to a reconstruction.

The central claim is that there should be no emotion engine at all. In Dörner's Psi theory,
and in Bach's implementation of it, an agent has needs with setpoints and a handful of global
modulators that scale how it perceives and decides. Anger is not a state the agent enters; it
is high arousal, low resolution, a raised selection threshold and a frustrated need, all at
once. The architecture has no node for it. Which means personality stops being a second system
that biases an emotion machine, and becomes the parameters of the same vector — the gains, the
resting levels, the decay rates.

![The recovered attribute-by-demand matrix, with three creatures run through it](/assets/img/posts/fig-psi-g-matrix.png){: width="1124" }
_The matrix recovered from the 2021 sheet, and three creatures put through it. Seven signed
integers go in; five drive gains come out._

The 2021 Goals sheet contains a signed attribute-by-demand grid, thirty-five cells. Read as a
transform it says that a creature's drive gains are that matrix times its seven attributes —
so personality compresses to seven signed integers, and rolling a creature is rolling seven
ability scores. The transcription checks out against the sheet's own total.

Then the worked example failed, which is the most useful thing in the paper. Running a kitten
through the recovered matrix gives a novelty gain of **minus six** — because exploration is
weighted by Intelligence and Wisdom alone, so a young animal gets no exploratory drive at all.
That is backwards, and it points at a real conflation: novelty-seeking and insight had been
merged into one row, and young animals are high on the first and low on the second. Splitting
them is right independently of the kitten, because novelty satiates in seconds and insight
never satiates.

A few other things fell out:

- **One masking mechanism does four jobs** — absent senses, emotion labelling, action
  preconditions, and object permanence. The fourth was not designed. Memory turns out to be the
  decay rate on a belief when its presence mask goes to zero, so a low-memory creature is not
  one that loses contests, it is one for which the world keeps disappearing.
- **Kittenishness is one parameter.** Weak coupling between drives leaves several motives
  within a hair of each other, so the winner flips frame to frame. That flicker is the
  mathematical signature of a motivational hierarchy that has not consolidated yet.
- **Triggers are Given/When/Then, returning a margin rather than a flag**, compiled to a flat
  tape of integer opcodes. The tape is stepped once per opcode across all ten thousand
  creatures rather than once per creature — which is what lets a full expression language, a
  batched kernel and a clean ONNX export stop being in tension.
- **Nothing may stop on wall-clock time.** A time budget would make two runs of the same seed
  diverge, which does not degrade replay but destroys it, and with it every counterfactual.
- **Creatures see only messages; the engine sees everything.** That looked like it conflicted
  with the third rung, and does not — the two sit on different tiers of the same graph. It is
  also what gives the sheet's Wisdom sub-attribute, *discern others' motivations, imply future
  positions*, anything to do.

What is speculative: the drive list is not settled, and every array is sized by it. The paper
offers a first-pass classification of the seventeen 2021 goals into ten drives, six actions and
one predicate, specifically so that it can be argued with row by row. The shape of a belief is
open too — one decaying number per sense, or a position with a confidence. Six open questions
are listed in full, and the suggested model in section 14 is a draft for argument rather than a
specification.

[Read the discussion (PDF, 38 pages)]({{ '/assets/pdf/A-Psi-Shaped-Mind-for-Code-Creatures.pdf' | relative_url }})

### The companion: every cell, worked

A second document goes with this one, written as the deliberately boring version. Where the
discussion argues about what the design should be, the companion does nothing but point at
tables and say which row, which column, which cell, and what arithmetic happens to it. All
twenty-four operations in order, the full Dog species tables with their real values, then
Rex taken through all five stages a number at a time --- and the same frame run again for a
bold creature and a timid one, to show where personality actually enters. It ends with a
glowing footprint, which is the same five stages with four of them empty, and six sparks
from a collision, which is where deterministic spawn addressing earns its keep.

It also carries two warnings the discussion does not: margins versus steps, and the
rescaling collapse.

[Read the companion (PDF, 26 pages)]({{ '/assets/pdf/Psi-Mind-The-Five-Stages.pdf' | relative_url }})

## Panel discussion

The panel gains Rowan, a comparative ethologist who works on juvenile behaviour and spends the
hour asking whether the thing being described is an animal or arithmetic in an animal costume.
Daniel hosts and Nina keeps asking whether it would run. 28 minutes, in 20 chapters.

<audio controls preload="none" style="width:100%" src="{{ '/assets/audio/A-Psi-Shaped-Mind-Panel.mp3' | relative_url }}"></audio>

| Time | Chapter |
|---:|:---|
| 0:00 | Welcome, and a new voice |
| 1:00 | There is no emotion engine |
| 3:01 | The six modulators |
| 4:08 | The sheet that turned up |
| 5:56 | Personality in seven integers |
| 7:11 | The matrix that cannot make a kitten |
| 9:18 | What kittenishness actually is |
| 10:28 | Appetite or capability |
| 12:00 | Emotion as a place, not a state |
| 13:50 | The mask, and its four jobs |
| 14:53 | Object permanence, and the flashing creature |
| 16:45 | Given, When, Then |
| 17:29 | Margins instead of flags |
| 18:29 | The tape, and the inversion |
| 20:17 | Many actions, one frame |
| 21:16 | Never stop on the clock |
| 22:48 | The blanket and the third rung |
| 23:47 | What Wisdom is for |
| 25:21 | What is still open |
| 26:39 | Closing |
