---
title: "Surprise, Not Minimised"
date: 2026-12-20 18:15:00 +1300
tags: [free-energy, abstraction, causality, reading-list, panel]
description: "The free energy principle says systems act to minimise surprise. Reading one Friston review properly produced a great deal of it, including a reading list this archive wrote for itself and did not follow."
image:
  path: /assets/img/posts/cover-surprise-not-minimised.jpg
  alt: "Two panels showing a prior distribution, sensory evidence and the resulting posterior, where only the width of the evidence differs and the posterior moves accordingly"
---

The free energy principle says that any persisting thing acts so as to minimise surprise.
That is its one sentence. Reading *The Phantastic Organ: predictive processing in the brain*
(Friston and Parr, *Frontiers in Psychology*, September 2026) produced a great deal of
surprise, and not the technical kind.

The paper is [*The Phantastic Organ: predictive processing in the brain*](https://doi.org/10.3389/fpsyg.2026.1901293),
a review running from Elias in 1955 through to structure learning now. Its value here is not novelty. It is that reading it properly exposed a mechanism this
programme needed and had no name for, a bridge from the theory to the object the programme
actually studies, and a reading list the archive wrote for itself and then did not follow.

## Precision is the whole mechanism

An estimate is a value and a confidence. Precision is the confidence, and in the brain it
is a **gain**: every prediction error, ascending the hierarchy, is multiplied by how far
that error should be trusted.

![Precision as a gain on evidence](/assets/img/posts/fig-precision.png){: width="1365" }
_The predictions did not change and the evidence did not change. Only the weight on one
relative to the other._

One quantity then does a conspicuous amount of work. Attention is precision optimisation.
Sensory attenuation — why you cannot tickle yourself — is turning the gain down on the
consequences of your own movement. In engineering terms it is the Kalman gain. And aberrant
precision is the dominant account of a list of clinical conditions running to nine
categories.

## The sentence that matters most

In its machine-learning section the paper notes, almost in passing, developments connecting
transformers to Bayesian filtering in which **attention heads can be cast as estimates of
precision, or Kalman gain**.

The programme's method is to look inside a trained transformer for a structure described in
an entirely different vocabulary. The hard part is not the looking — it is that the target
is defined in the language of minds and the object in the language of matrix
multiplications, with no dictionary between them. If attention is precision, that is a page
of the dictionary. And it is the relevant page, because what sits on the arrow from feeling
to wanting is a gain: how much this valuation is allowed to count.

Elsewhere: the paper's three-way split of states, precision and parameters into inference,
attention and learning is the spine's first claim arriving from mathematics rather than
from contemplative practice. Dopamine turns out to encode confidence in a policy rather
than a reward prediction error. And the Complete Class Theorems set a trap worth knowing
about — any behaviour is Bayes-optimal under *some* priors, so a mechanism that surprises
you is never "doing the wrong thing"; the question is what it would have to believe for
this to be right.

## The papers that had not been read

This is the uncomfortable part, and it is better said in public than tidied away.

[Close Work, Elsewhere]({{ '/posts/close-work-elsewhere/' | relative_url }}) has a section
headed *Seven to read first*. At number two is Sandved-Smith, Hesp, Mattout, Friston, Lutz
and Ramstead, *Towards a computational phenomenology of mental action* (2021), described
there in eight words: the spine, built formally, by someone else, five years ago. The same
survey says it is close enough that it should be read **before any further design is done**.
That instruction was written by this archive, about this archive, and design continued.

It builds a formal model of meta-awareness and attentional control in deep parametric active
inference, with mind-wandering as the worked example: the system notices attention has
drifted, and the noticing is modelled rather than assumed. It supplies a vocabulary the
archive lacked — **transparency**, a level you look through without awareness of it, and
**opacity**, a level whose operation is itself represented above. That is exactly the
distinction the spine needs and currently makes only in Buddhist terms.

What it does not supply is the test. Those are designed architectures, simulated to show the
structure produces the phenomenology. Nobody in that line asks whether a trained transformer
contains anything of the kind.

So the question survives and the novelty claim shrinks: from "nobody has described this" to
"nobody has gone looking for it in something that was not built to have it". Narrower, and
more defensible. Two others belong with it — *A beautiful loop* (Laukkonen, Friston and
Chandaria, 2025), and *Contemplative Artificial Intelligence*, which the survey ranks sixth
and says should be cited earlier in the archive than it is.

## Persona vectors and the third rung

A current line of work extracts a direction in activation space for a character trait from
nothing but a natural-language description of it. Steering along that direction is a rung-two
intervention in Pearl's sense. But a deterministic network can be run twice on the identical
input, steered and unsteered, everything else held fixed — so **rung-three answers come from
rung-two operations**, because the system is re-runnable. That is the methodological gift of
working on a machine rather than a brain.

On size the answer is a qualified yes. If a trait lives on one direction, the causal variable
is one-dimensional rather than a billion weights, and a log would index a handful of
directions rather than millions of sites. It is also empirical support for something the
survey already flagged: the causal variable generally does not live at a site, but in a
subspace cutting across sites at an angle. The qualification is that a steerable direction
tells you a variable exists — not where in the pipeline it is read, which is what the
programme is after.

## What is not settled

Every *pair* of the programme's three ingredients is occupied. Sandved-Smith has Buddhist
structure and active inference. Contemplative AI has the same two under different doctrine.
The interpretability people have the tools and have pointed them elsewhere. What remains
unoccupied is the triple: going and looking, mechanistically and with interventions, for a
place in a trained network where a valuation has been computed and the action has not yet
been selected.

[Read the note (PDF, 5 pages)]({{ '/assets/pdf/Surprise-Not-Minimised.pdf' | relative_url }})

## The papers

The Friston and Parr review is open access under CC BY, so a copy is kept here as well as
linked, in case the publisher's link moves.

- Friston, K. & Parr, T. (2026). The phantastic organ: predictive processing in the brain.
  *Frontiers in Psychology* 17, 1901293.
  [Publisher](https://doi.org/10.3389/fpsyg.2026.1901293) ·
  [local copy (PDF, 20 pages)]({{ '/assets/pdf/Friston-Parr-2026-The-Phantastic-Organ.pdf' | relative_url }})
- Sandved-Smith, L., Hesp, C., Mattout, J., Friston, K., Lutz, A. & Ramstead, M. J. D. (2021).
  Towards a computational phenomenology of mental action. *Neuroscience of Consciousness*
  2021(2), niab018. [Publisher](https://doi.org/10.1093/nc/niab018)
- Laukkonen, R. E., Friston, K. J. & Chandaria, S. (2025). A beautiful loop: an active
  inference theory of consciousness. *Neuroscience & Biobehavioral Reviews* 176, 106296.
  [Publisher](https://doi.org/10.1016/j.neubiorev.2025.106296)
- Laukkonen, R. E. et al. (2025). Contemplative artificial intelligence.
  [arXiv:2504.15125](https://arxiv.org/abs/2504.15125)

## Panel discussion

The free energy principle built from nothing — what surprise means technically, why
predictions descend and errors ascend, and the chain of commitments from a principle that
predicts nothing to equations you can look for in tissue. Then precision, the transformer
bridge, and the reading the archive told itself to do. 37 minutes, in 17 chapters.

<audio controls preload="none" style="width:100%" src="{{ '/assets/audio/Surprise-Not-Minimised-Panel.mp3' | relative_url }}"></audio>

| Time | Chapter |
|---:|:---|
| 0:00 | A joke at the archive's expense |
| 1:27 | The spine, rebuilt from nothing |
| 4:04 | Feeling, then wanting |
| 5:38 | What the free energy principle actually says |
| 7:18 | Surprise, and why it is a technical word |
| 10:08 | Predictions down, errors up |
| 12:01 | Precision: the quantity that does the work |
| 14:58 | Carving at the joints |
| 17:03 | Attention heads as precision |
| 19:37 | Dopamine is not what you were told |
| 21:58 | Risk, and ambiguity |
| 23:30 | Structure learning, which is causal discovery |
| 25:28 | Nobody is suboptimal |
| 26:35 | The papers that had not been read |
| 29:54 | A beautiful loop, and the parallel programme |
| 31:44 | Persona vectors and the third rung |
| 34:21 | What is not settled |
