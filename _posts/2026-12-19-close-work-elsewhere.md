---
title: "Close Work, Elsewhere"
date: 2026-12-19 13:30:00 +1300
tags: [reading-list, causality, abstraction, phase-2, panel]
description: "A survey of who else is building this, weighted toward the spine and toward the last three years."
image:
  path: /assets/img/posts/cover-close-work-elsewhere.jpg
  alt: "A coverage map of the programme's elements against the existing literature, with two rows marked as having no coverage found"
---

A literature survey (21 pages), asking what the rest of the world has already built that bears on this
programme: the spine, with its claim that valuation can be observed before it is obeyed, and
[The Fractal Sand Log]({{ '/posts/the-fractal-sand-log/' | relative_url }}), the instrument proposed for
finding whether anything of that shape exists inside a trained transformer.

The short answer is that the programme is well covered on three sides and nearly alone on two. It was a
humbling afternoon in three places and an encouraging one in two, and the humbling parts are more useful.

**What was already there, done better.** The theoretical framework the design assumed has been written up
properly: causal abstraction now has a unifying treatment that puts activation patching, causal scrubbing,
circuit analysis, sparse autoencoders, concept erasure and activation steering into one language, and
supplies a standard method with a metric attached. Three requirements the design derived from first
principles turn out to be named results with literatures behind them. The cancellation problem that
motivated set-wise interventions is the hydra effect, measured since 2023 and already turned into discovery
algorithms that avoid the enumeration the design was dreading. And the open question about pulling composed
sparse representations apart again was solved around 2020, by resonator networks, in a field — hyperdimensional
computing — that is the same idea under a different name.

**Two findings reverse positions taken here.** The first is that causal variables generally do not live at
sites. They live in subspaces at an angle to the coordinates, which is why brute-force alignment search
failed and why distributed alignment search replaced it. The rotating planes that
[The Fractal Sand Log]({{ '/posts/the-fractal-sand-log/' | relative_url }}) treats as a refinement are a
requirement, and gradient descent on an invertible map is a better tool for finding them than the local
Hebbian rule proposed there. The second is that
[Contemplative AI]({{ '/posts/contemplative-ai/' | relative_url }}) is nearer to a
competitor than this archive has been treating it. The Buddhist framing is no longer an empty field. What
remains distinctive is narrower and better: one structural junction, a mechanistic test rather than a
behavioural one, and an instrument built to run it.

**One result is unexpectedly favourable.** The logarithmic bound on how many simultaneous interventions are
needed — the thing the whole budget argument rests on — was extended this year into the nonlinear,
latent-variable setting, which is where a transformer actually lives and where the twenty-year-old result
did not apply. Separately, work on neural cellular automata reports that mass-conserving systems show
*stronger* criticality. The fixed fold budget was introduced as bookkeeping, to stop memory growing. It turns
out conservation is also what drives a system to criticality, so the budget and the power-law diagnostic are
one decision seen twice.

**And two rows came back empty.** Nobody treats the resolution of interpretability instrumentation as a
dynamic quantity, allocated by informativeness under a conserved budget; the field's adaptivity is all in
*which intervention to run*, never in *what to record about it*. And nobody is looking mechanistically for a
site where a valuation has been computed and the action has not yet been selected. The architecture people
build it. The metacognition people elicit reports about it. The interpretability people have the tools and
have pointed them elsewhere.

An unoccupied intersection is not automatically a valuable one, and the survey closes with the six reasons
the literature would give for thinking the question is ill-posed — including that a critical system will
happily manufacture structure from uniform input, which makes the negative control the experiment to run
first rather than last.

[Read the survey (PDF, 21 pages)]({{ '/assets/pdf/Close-Work-Elsewhere.pdf' | relative_url }})

## Panel discussion

Daniel, Hugh, Clara, Maya, Ravi and Ingrid are joined by Priya, a mechanistic interpretability researcher,
since most of the survey is her field. 50 minutes, in 16 chapters.

<audio controls preload="none" style="width:100%" src="{{ '/assets/audio/Close-Work-Elsewhere-Panel.mp3' | relative_url }}"></audio>

| Time | Chapter |
|---:|:---|
| 0:00 | Welcome, and a new voice |
| 1:32 | Stating the claim so someone else could falsify it |
| 3:47 | The closest thing: a meta-awareness layer, built in 2021 |
| 7:35 | Contemplative AI, and an uncomfortable overlap |
| 11:00 | Can a model watch itself? |
| 14:46 | Causal abstraction: the theory we assumed, written properly |
| 17:38 | The result that breaks one of our assumptions |
| 20:16 | Circuit tracing, and a better index than sites |
| 22:17 | The hydra has a literature now |
| 26:05 | Faithfulness under attack |
| 28:28 | How many experiments: the logarithm survives |
| 31:51 | Adaptive design, and the thing nobody allocates |
| 34:19 | Criticality, and a result that backs the budget |
| 37:20 | Sparse representation has another name, and a gift |
| 42:14 | Compression meets interpretability |
| 45:24 | What we are alone on, and what could sink it |

It follows [The Fractal Sand Log]({{ '/posts/the-fractal-sand-log/' | relative_url }}) and
[Causal Graphs: a Primer]({{ '/posts/causal-graphs-a-primer/' | relative_url }}).
