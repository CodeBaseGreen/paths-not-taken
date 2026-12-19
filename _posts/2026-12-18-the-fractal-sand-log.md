---
title: "The Fractal Sand Log"
date: 2026-12-18 22:40:00 +1300
tags: [causality, counterfactuals, abstraction, phase-2, panel]
redirect_from:
  - /posts/the-tangle-log/
description: "Sparse, self-organising logging for causal discovery inside a network that was never built to be read."
image:
  path: /assets/img/posts/cover-the-fractal-sand-log.jpg
  alt: "Sand piling up on the cells of a log, with one cell at threshold toppling and splitting while a quiet region gives a doubling back"
---

A discussion requirements document (16 pages). It is stage one: stage two is a specification.

This one points the other way from the rest of the archive. Everywhere else the argument is for small
learners that are counterfactual by construction, instead of one large associative model. Here an ordinary
trained transformer is taken as given, and the question is whether a causal graph can be recovered from it
by intervening on it enough times. The target is narrow and comes from
[Better AI, as in Better for Humans]({{ '/posts/better-ai-as-in-better-for-humans/' | relative_url }}): a site
where a low-dimensional valuation has been computed, where more than one branch is available downstream,
where the site can be driven from upstream, and where which branch runs depends on the value. A place where
valuation is observed rather than obeyed.

Which makes this a falsification test of our own claim. If a fork of that shape turns up in a toy
transformer, the negative half of the Phase 2 argument is too strong. If a careful sweep finds nothing but
smeared chains, that is better evidence for the spine than the paper currently offers, because it would be
empirical rather than architectural.

But before any of that there has to be a way to write down what the interventions do, and that is the hard
part.

**The problem in one number.** A two-layer attention-only transformer, model dimension 128, four heads a
layer, context 256. One forward pass is about a million numbers. An exhaustive sweep over *pairs* of
intervention sites is four terabytes, on one prompt. Triples are petabytes. And the mathematics of causation
forbids the obvious savings: averages can be identically zero while the mechanism fires in every single case,
diffs against a baseline compress worst on exactly the interventions that matter, and single-node ablation
systematically under-reports wherever two branches cancel.

**The proposal** is to stop trying to raise resolution and start moving it. Every cell of the log holds one
sparse distributed representation of fixed size. Cells sit in trees along several axes, and the levels of
each tree share a fixed budget of doublings. Resolution is traded between levels by a pressure rule taken
from the abelian sandpile: surprise falls as sand, a cell that reaches its threshold topples, and buys a
doubling from a region with nothing to lose.

![Planes by default, with joint cells grown only where two planes light up at once, and Oja units rotating the planes toward the direction along which interventions do the most work](/assets/img/posts/fig-fractal-sand-planes.png){: width="1650" }
_Planes add where cubes multiply — but a plane pair cannot say which site, at which moment. Joint cells are grown only where both planes are strongly active together._

**Three pieces of mathematics are taught from nothing**, because the design only makes sense if you can see
why each was chosen over the obvious alternative:

- **Sparse distributed representations.** 1024 bits with 20 on. Two unrelated patterns share 0.39 bits on
  average, so an overlap of eight is proof of a relationship rather than a coincidence. Union capacity,
  composition, the vote, and the encoder that makes near values overlap by construction.
- **Fold, level and fractal dimension.** Why fixing the budget rather than the resolution keeps memory within
  a factor of 1.87 across every possible distribution — and why a level's fold exponent *is* the box-counting
  dimension of the log's covering at that scale, which turns the trade rule into a dimension-matching procedure.
- **The abelian sandpile.** The rules, a worked avalanche, the power law, and Dhar's result that the order of
  topplings makes no difference to where you end up. That last is the property the whole design needs, and the
  proof turns out to be Newman's lemma, already taught in
  [Causal Graphs: a Primer]({{ '/posts/causal-graphs-a-primer/' | relative_url }}) under histories that split
  and merge.

**It does not hide the hole.** The obvious damping is hysteresis, and hysteresis is history, which is the
opposite of abelian. The proposed way out is to separate the decision from the actuation: let the target
configuration be a pure function of accumulated grains, and put the damping in how fast the structure moves
toward it. The target is then order-independent and only the lag is not. Whether that merely relocates the
tuned timescales, as the standard critique of self-organised criticality says it must, is an experiment
rather than an argument.

It ends with the decisions already taken and what would reopen each, six open questions, the outcomes that
would show the approach is wrong, and a test bed: induction heads in a two-layer transformer as the positive
control, and — the part most easily skipped — a negative control, because a critical system will happily
produce beautiful structure from nothing at all.

[Read the document (PDF, 16 pages)]({{ '/assets/pdf/The-Fractal-Sand-Log.pdf' | relative_url }})

It follows [Causal Graphs: a Primer]({{ '/posts/causal-graphs-a-primer/' | relative_url }}),
[Post Pearl]({{ '/posts/post-pearl/' | relative_url }}) and
[Better AI, as in Better for Humans]({{ '/posts/better-ai-as-in-better-for-humans/' | relative_url }}).

## Panel discussion

Daniel, Hugh, Clara, Maya and Ravi are joined by Ingrid, a statistical physicist, for the sandpile and the
critical state. Clara is the learner, and the three pieces of mathematics are taught to her. 55 minutes, in
16 chapters.

<audio controls preload="none" style="width:100%" src="{{ '/assets/audio/Fractal-Sand-Log-Panel.mp3' | relative_url }}"></audio>

| Time | Chapter |
|---:|:---|
| 0:00 | Welcome, and a new voice |
| 1:50 | What we are actually hunting for |
| 4:41 | The problem in one number |
| 7:52 | What the mathematics forbids |
| 15:09 | Sparse representations, from nothing |
| 18:38 | Overlap, union, and the vote |
| 21:42 | Fold, level, and the budget |
| 24:50 | Fractal dimension, and why the fold exponent is it |
| 28:03 | The sandpile: the rules |
| 30:50 | Abelian, and why the order is the whole game |
| 34:36 | Criticality, and the honest objection |
| 36:50 | Planes, not cubes |
| 39:40 | Where the planes point |
| 44:44 | Damping, and what breaks abelian |
| 48:41 | The test bed, and the negative control |
| 51:07 | Open questions, and closing |
