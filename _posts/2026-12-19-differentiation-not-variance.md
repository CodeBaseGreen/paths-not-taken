---
title: "Differentiation, Not Variance"
date: 2026-12-19 15:00:00 +1300
tags: [causality, abstraction, phase-2, panel]
description: "An addendum correcting Section 7 of The Fractal Sand Log: why a local second-order rule cannot find a causal direction."
image:
  path: /assets/img/posts/cover-differentiation-not-variance.jpg
  alt: "A scatter of points spread widely along one axis and narrowly along another, with an arrow marking the high-variance direction and a second arrow marking the direction that decides the output"
---

A 15-page addendum (not a new direction — a correction) to Section 7 of
[The Fractal Sand Log]({{ '/posts/the-fractal-sand-log/' | relative_url }}).

That section proposes that the log's planes be oriented by Oja's rule, a local Hebbian rule that drifts
toward the direction of greatest variance, and then adds what looked like a clever correction: feed the rule
the *difference* between the clean and intervened runs rather than the activations, so that it tracks where
interventions do work rather than where activity happens to be loud.

**The correction does nothing.** Under a resample intervention — the kind the self-repair literature prefers,
and the kind that document adopts — the clean and patched values at the intervened site are two independent
draws from the same distribution. The difference between two such draws has the same covariance structure as
the distribution itself, scaled by two. Same eigenvectors. The rule converges on precisely the direction it
would have found from raw activations, slightly faster. Not weaker than hoped: a no-op.

The general version is simpler than the special case. Oja is a second-order method on whatever it is fed; it
reports the shape of its input and never sees an output. To make it select for causal relevance you would
have to hand it a quantity whose second moment *is* the causal effect, and no such quantity exists without
running the rest of the network. Once you are running the rest of the network, you are already doing
something else — and that something else is gradient descent on a counterfactual prediction.

**Why the map has to be reversible.** An intervention is a surgical claim: this one thing changed and nothing
else did. With a compressing alignment — an encoder, a bottleneck, anything that discards — you can read a
variable out but you cannot write one back, because many full states are consistent with the edited summary
and something has to pick one. That pick is applied to everything, including all the parts the edit was meant
to leave alone. So you never intervene on one variable; you intervene on one variable *and silently reset
whatever the compression discarded*. The experiment logs the edit you intended and not the thousand small
resets that came with it.

With a reversible map the claim becomes checkable rather than hopeful: re-describe the result afterwards and
the complement is bit-identical to what you started with. Orthogonality on top of that buys a free inverse,
preserved norms (which matters under layer normalisation), immunity to a scaling cheat gradient descent will
otherwise find, and — the real reason — it keeps the map a change of view rather than a computation. A map
that can compute can manufacture the variable you asked for.

![Patching a coordinate moves the state along an axis; patching a subspace of a rotated basis moves it along the learned direction and preserves the complement exactly](/assets/img/posts/fig-subspace-patch.png){: width="1650" }
_The intervention in two forms. Coordinate patching is the special case with the rotation fixed to the identity — the one choice with no reason behind it._

**The expensive version collapses.** Learning a full rotation of the state would be sixteen thousand
parameters on the toy model and impossible at realistic width. But every part of the rotation dealing with
coordinates you are *not* swapping is applied and then undone, so it cancels. What survives is a handful of
directions: take the base state, measure how far the source differs along those directions only, and move the
base state that far along them and nowhere else. About a thousand parameters instead of sixteen thousand on
the toy model, and six orders of magnitude at realistic width.

**The recommendation is a split, not a swap.** Section 7's error was not choosing Oja. It was not noticing it
had two questions. Deciding *where to spend resolution* is a covering problem that runs continuously with no
hypothesis available; deciding *whether what was found is a causal variable* is a confirmation problem that
runs rarely, in one place, with a hypothesis. The second costs roughly a thousand times the first per
candidate, which settles the architecture: a cheap unsupervised rule proposes, a fitted subspace confirms, and
the log's real job is to narrow the search enough to make the confirmation affordable. Which is the same
division the archive already uses in
[Program Fragments as Compression]({{ '/posts/program-fragments-as-compression/' | relative_url }}) — pressure
proposes, counterfactual confirms.

The addendum ends with the risk that matters: a map fitted by gradient descent until a prediction comes true
can succeed by doing the work itself rather than by locating work the network was already doing. The defence
is to fit the same machinery against a deliberately scrambled hypothesis and check that it fails. If the wrong
story also fits, nothing has been found. Oja cannot fit anything, which is the one real advantage it has.

[Read the addendum (PDF, 15 pages)]({{ '/assets/pdf/Differentiation-Not-Variance.pdf' | relative_url }})

## Panel discussion

Daniel, Clara, Priya, Maya and Hugh. A smaller room than usual for a single argument. No equation is spoken
aloud in this one — the PDF carries the mathematics and the recording carries the reasoning. 35 minutes, in
10 chapters.

<audio controls preload="none" style="width:100%" src="{{ '/assets/audio/Differentiation-Not-Variance-Panel.mp3' | relative_url }}"></audio>

| Time | Chapter |
|---:|:---|
| 0:00 | Why we are revisiting one paragraph |
| 1:29 | What Oja's rule is actually asking |
| 3:40 | Loud and irrelevant |
| 6:47 | The correction that was not a correction |
| 11:26 | What breaks when you cannot undo the map |
| 15:04 | Why a rotation, and not just any map |
| 18:24 | The part that makes it affordable |
| 21:13 | What supervises the new method |
| 25:48 | Two jobs, not one |
| 29:58 | What could still go wrong |

It corrects [The Fractal Sand Log]({{ '/posts/the-fractal-sand-log/' | relative_url }}) and follows
[Close Work, Elsewhere]({{ '/posts/close-work-elsewhere/' | relative_url }}), which is where the problem
surfaced.
