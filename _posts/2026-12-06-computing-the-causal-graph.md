---
title: "Computing the Causal Graph for the CodeCreatures Art"
date: 2026-12-06 12:25:00 +1300
tags: [led-creatures, causality, counterfactuals, simulation, curiosity, panel]
description: "How a replayable world of light creatures turns seeing, doing and imagining into code, using only quantities that can actually be calculated."
image:
  path: /assets/img/posts/cover-computing-the-causal-graph.jpg
  alt: "One frame of a creature world's causal graph: positions at one frame, a look, a decision and a move computed from the snapshot, and new positions at the next frame"
---

The applied companion (16 pages) to [Causal Graphs: a Primer]({{ '/posts/causal-graphs-a-primer/' | relative_url }}),
with a five-voice panel. The primer taught the mathematics on its own terms. This paper asks how to compute it, for
real, in the world of the [LED creatures]({{ '/posts/led-creatures-a-research-playground/' | relative_url }}): small light
creatures that wander strips of LEDs and react to music, in a world where every source of chance is owned, so any run
can be replayed exactly with one thing changed.

Every section takes an idea from the primer and links it to the art:

- **The art is a causal model by construction.** Its design layers map one-to-one onto the parts of a structural causal
  model, and its frame cycle (snapshot, process, publish) unrolls a rave into an acyclic graph, however tangled the
  creatures' behaviour. The graph exists at four levels: operations, variables per frame, messages across each
  creature's boundary, and concepts.
- **Owned noise makes the twin network free.** Every random number is looked up by an address (who, when, what for), so
  the actual and imagined runs share their noise by construction. The hardest step of a counterfactual, inferring the
  noise, costs nothing. Every rung of the ladder becomes a calculation on recordings, and probabilities of necessity are
  counted rather than bounded.
- **Recording the graph.** Because engine code never branches on a raw value, a second implementation of the maths can
  record a frame step as an ONNX graph instead of computing it. Interventions become input data, and the batch
  dimension holds thousands of paired what-ifs for a graphics card. Whole-number arithmetic keeps every difference exact
  on every engine.
- **Nothing uncomputable.** Each intractable quantity from Friston's free energy principle and full Bayesian inference
  is replaced by one that can be counted: description length, paired rollouts, and disagreement between candidate graphs.
- **Creatures as data.** The Lisp idea of code as data, Simonyi's intentional programming, grammatical evolution, and
  the phylogeny–ontogeny–epigenesis (POE) model, with Schmidhuber's compression progress and simplest-first search
  running through the later sections.

It ends with the blog's spine traced through the graph, a staged plan with a test for each stage, and a table linking
every primer idea to its form in the art. The LED World design is described at the level of ideas only.

[Read the paper (PDF, 16 pages)]({{ '/assets/pdf/Computing-the-Causal-Graph.pdf' | relative_url }})

It builds on [The Research Path Forward]({{ '/posts/the-research-path-forward/' | relative_url }}),
[Opening the Markov Blanket]({{ '/posts/opening-the-markov-blanket/' | relative_url }}) and
[Program Fragments as Compression]({{ '/posts/program-fragments-as-compression/' | relative_url }}).

## Panel discussion

The panel gains Nina, an engineer who has built compute graphs for graphics cards and asks whether any of it would
run. 38 minutes, in 22 chapters.

<audio controls preload="none" style="width:100%" src="{{ '/assets/audio/Computing-the-Causal-Graph-Panel.mp3' | relative_url }}"></audio>

| Time | Chapter |
|---:|:---|
| 0:00 | Welcome, and a new voice |
| 1:38 | The art in two minutes |
| 2:50 | The art as a causal model |
| 4:24 | A rave is a DAG |
| 5:56 | Four levels of graph |
| 7:37 | Owned noise: the twin network for free |
| 9:39 | Why the tree's details matter |
| 11:15 | The ladder, computed |
| 13:34 | Recording the graph: the handle rule |
| 15:24 | ONNX, and keeping the engine pure |
| 17:06 | Interventions as data, and many worlds |
| 18:50 | Random numbers on two engines |
| 21:15 | Why whole numbers |
| 22:31 | Cheap answers |
| 23:42 | Computable stand-ins |
| 25:32 | Finding the coarse graph |
| 27:13 | Creatures as data |
| 29:55 | Phylogeny, ontogeny, epigenesis |
| 31:41 | Schmidhuber's thread |
| 33:23 | The spine through the graph |
| 34:50 | A staged plan, and what could go wrong |
| 36:43 | Closing |
