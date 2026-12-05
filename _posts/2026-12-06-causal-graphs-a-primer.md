---
title: "Causal Graphs: a Primer"
date: 2026-12-06 12:10:00 +1300
tags: [causality, counterfactuals, abstraction, panel]
description: "The standard mathematics of causal graphs, taught from nothing: seeing, doing, imagining, the do-calculus, and what happens when branches recombine."
image:
  path: /assets/img/posts/cover-causal-graphs-primer.jpg
  alt: "The three shapes every causal graph is built from: a chain, a fork where one cause branches, and a collider where branches recombine"
---

A teaching primer (18 pages), with a panel discussion. Unlike the rest of this archive it argues for nothing. It teaches
the standard mathematics of cause and effect, mostly Judea Pearl's framework and the work around it, one idea at a
time, with no prior knowledge assumed beyond basic probability.

Every idea comes three ways: in plain words, then in notation, then in a small worked example whose arithmetic you can
check. One running example, a garden with a sprinkler, rain and a slippery path, comes back in almost every section.

- **The objects.** Variables, the mechanism that sets each one, and the noise each mechanism can't see. The graph draws
  who reads whom, and compresses the probabilities.
- **Three shapes.** Chains and forks go quiet when you know the middle. Colliders, where branches recombine, wake up.
  Explaining away and d-separation follow.
- **Seeing, doing, imagining.** Conditioning and Simpson's paradox (with the kidney-stone data); intervention as surgery on
  the graph, the back-door and front-door adjustments, and the three rules of the do-calculus; counterfactuals as
  abduction, action and prediction, the twin network, and the probabilities of necessity and sufficiency.
- **Why the rungs are strict.** Two models that agree on every observation and every experiment, yet give opposite
  answers about a single case.
- **Branching and recombining**, in three standard senses: several paths into one outcome (including two that cancel
  exactly), two causes either of which would have done (actual causation), and histories that split and later merge
  (coupling, confluence and happened-before).
- **Then** time and feedback, coarse graphs, and finding a graph from data.

It ends with the ideas in one place, six check-yourself questions with answers, and a reading list. The thread through
all of it is one question: *what is held fixed?*

[Read the primer (PDF, 18 pages)]({{ '/assets/pdf/Causal-Graphs-a-Primer.pdf' | relative_url }})

Its companion, [Computing the Causal Graph for the CodeCreatures Art]({{ '/posts/computing-the-causal-graph/' | relative_url }}),
asks how all of this would actually be computed in one replayable world. For how the ladder looks after Pearl, see
[Post Pearl]({{ '/posts/post-pearl/' | relative_url }}).

## Panel discussion

Daniel, Hugh, Clara and Maya teach it through, with Clara as the learner. 33 minutes, in 15 chapters.

<audio controls preload="none" style="width:100%" src="{{ '/assets/audio/Causal-Graphs-Primer-Panel.mp3' | relative_url }}"></audio>

| Time | Chapter |
|---:|:---|
| 0:00 | Welcome, and what a causal graph is for |
| 2:07 | Variables, mechanisms and noise |
| 4:12 | The graph as compression |
| 5:59 | Three shapes: chain, fork, collider |
| 7:25 | Explaining away, and d-separation |
| 10:03 | Seeing, and Simpson's paradox |
| 11:44 | Doing: surgery on the graph |
| 13:11 | Back door and front door |
| 15:30 | The do-calculus |
| 17:28 | Imagining: counterfactuals |
| 19:18 | Necessity, sufficiency, and the hierarchy |
| 21:47 | Branches that add, cancel and compete |
| 25:12 | Histories that split and merge |
| 27:50 | Time, coarse graphs and discovery |
| 30:57 | The ideas in one place, and closing |
