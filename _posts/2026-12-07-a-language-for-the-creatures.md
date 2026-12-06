---
title: "A Language for the Creatures"
date: 2026-12-07 17:30:00 +1300
tags: [led-creatures, counterfactuals, causality, simulation, abstraction, roadmap, panel]
description: "Twelve decisions about how creature behaviour is written, stored and run, and the one mechanism that three unrelated requirements turned out to share."
image:
  path: /assets/img/posts/cover-a-language-for-the-creatures.jpg
  alt: "The creature contract: genes contributing into named channels, each combining under a declared monoid, with resolvers handing the result to the physics"
---

A design record (27 pages) for the [LED creatures]({{ '/posts/led-creatures-a-research-playground/' | relative_url }}),
with a five-voice panel. The previous two papers described the art at the level of ideas: the
[primer]({{ '/posts/causal-graphs-a-primer/' | relative_url }}) taught the mathematics, and
[Computing the Causal Graph]({{ '/posts/computing-the-causal-graph/' | relative_url }}) asked how
those quantities would be calculated. This one goes a level further down and answers a narrow
question: in what form is a creature actually written?

It is a decision record rather than a specification. Twelve decisions, each with what was
considered, what was set aside, and what was chosen, with the reasoning left where a later reader
can see which conclusions were forced and which were merely preferred.

The central finding is a convergence. Three requirements arrived from different directions --- a
way to express structural variation between creatures, an intervention operator for causal work,
and a way to run a hundred thousand variants at once --- and all three wanted the same object: a
mask vector supplied to a single union graph from outside. Several other decisions fall out of
that one.

![The gene mask as variant encoding. Each row is one variant's subset of a single union graph, supplied from outside as an exogenous input. Two adjacent rows differing in one entry are a counterfactual pair, evaluated in the same pass and sharing their noise by construction.](/assets/img/posts/fig-gene-mask.png){: width="1040" }
_The gene mask: one row per variant, one column per gene. Setting an entry to zero is simultaneously a knock-out, an intervention, and the way a hundred thousand structurally different creatures share one computation._

Some of what the paper argues:

- **No conditionals.** The language has no `if`, only a `select` that evaluates both branches.
  This keeps the graph fixed, so an intervention changes a value rather than changing which model
  you are in --- and it means the branch not taken has a value, which for this blog is more than
  a pun.
- **Whole numbers, never floating point.** Not for precision but for reproducibility: integer
  addition is exactly associative, so reduction order cannot change a result, and determinism
  becomes a property of the arithmetic rather than a promise extracted from the runtime.
- **Arrays from the first day.** Not an optimisation but a change of type, and the payoff is
  immediate rather than deferred: with a lane dimension, a counterfactual is a lane rather than a
  second run.
- **Genes propose, accumulators dispose.** Genes contribute into named channels under declared
  monoids and never set a value, which is what makes a gene removable, makes gene order
  irrelevant, and gives breeding and [fragment compression]({{ '/posts/program-fragments-as-compression/' | relative_url }})
  a shared vocabulary.
- **A creature is its edit sequence**, not its graph. That gives a canonical basis for
  counterfactuals: one ablation per edit, enumerable, with no judgement about which nodes
  constitute a gene.
- **The interpreter is the oracle.** ONNX turns out to be deterministic for whole numbers after
  all --- the usual worry is a floating-point worry --- but it is an export format, not a second
  home.

A long section records what is deliberately **not** being built: no population genetics, no
fitness, no selection, no grammatical evolution. Creatures are written by hand and tuned, and the
only breeding in scope is a festival mechanic in which two people touch their key fobs together
and an offspring appears. The paper also marks one of its own arguments as having weakened once
that scope narrowed, rather than leaving a conclusion propped up by an expired reason.

It ends with the technical requirements gathered in one place, under language, structure and
architecture, and a short list of what is still open.

[Read the paper (PDF, 27 pages)]({{ '/assets/pdf/A-Language-for-the-Creatures.pdf' | relative_url }})

It builds on [Post Pearl]({{ '/posts/post-pearl/' | relative_url }}) and
[Opening the Markov Blanket]({{ '/posts/opening-the-markov-blanket/' | relative_url }}).

## Panel discussion

Daniel, Maya, Clara, Hugh and Nina work through the twelve decisions, with Clara as the learner
and Nina asking throughout whether any of it would actually run. 41 minutes, in 19 chapters.

<audio controls preload="none" style="width:100%" src="{{ '/assets/audio/A-Language-for-the-Creatures-Panel.mp3' | relative_url }}"></audio>

| Time | Chapter |
|---:|:---|
| 0:00 | Welcome |
| 1:29 | The central result |
| 2:42 | The three forces |
| 4:58 | Scratch, considered and rejected |
| 8:06 | No ifs, only select |
| 10:06 | Turning iteration into indexing |
| 11:37 | Why whole numbers |
| 14:42 | Arrays from day one |
| 17:50 | The railway, and why not a monad |
| 20:18 | Select, and the untaken branch |
| 21:55 | Genes propose, accumulators dispose |
| 24:42 | Intent, and the boundary |
| 26:58 | A creature is its edit sequence |
| 29:48 | Two things called masks |
| 32:20 | Backends, and which one is the oracle |
| 35:15 | Versions, epochs and the archive |
| 36:33 | Observation |
| 37:51 | What is deliberately out of scope |
| 39:41 | Closing |
