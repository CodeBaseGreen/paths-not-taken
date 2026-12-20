---
title: "The Algebra Was Already There"
date: 2026-12-20 16:30:00 +1300
tags: [abstraction, counterfactuals, simulation, reading-list, panel]
description: "A survey we cited in passing turns out to specify an algebra the design already half-implements, and to close an open question we had written down as unsolved."
image:
  path: /assets/img/posts/cover-the-algebra-was-already-there.jpg
  alt: "Four rows of sparse binary codes showing that bundling two vectors with OR grows the number of active positions while binding produces a composite resembling neither input"
---

[Close Work, Elsewhere]({{ '/posts/close-work-elsewhere/' | relative_url }}) named a
two-part survey by Kleyko, Rachkovskij, Osipov and Rahimi as the reference for the sparse
distributed representation at the heart of
[The Fractal Sand Log]({{ '/posts/the-fractal-sand-log/' | relative_url }}), and drew two
conclusions from it in a paragraph. This is what happened on reading it properly.

A survey is normally where you go to find out what exists. This one turns out to be a
**specification of an algebra** that the design already half-implements. Reading it closely
converts several things written down as open questions into closed ones, with names,
operations and characterised failure modes.

## The representation already had a name

The log specifies a sparse distributed representation: a thousand and twenty-four
positions, twenty of them active. In the survey's taxonomy that is Sparse Binary
Distributed Representations, a named member of a family alongside Holographic Reduced
Representations, Multiply-Add-Permute, Binary Spatter Codes and Sparse Block Codes. The
family share an algebra, so adopting the name changes not one bit of the representation
and imports thirty years of operations and capacity results.

That algebra has two operations. **Superposition** combines vectors into something similar
to each of them, like a set. **Binding** combines two vectors into something dissimilar to
both, which is how you say that a value fills a role, and it can be undone.

![Two sparse codes, their bundle and their binding](/assets/img/posts/fig-bundle-bind.png){: width="1347" }
_Bundling makes a heap and raises the number of active positions each time. Binding holds
the weight and produces a composite that resembles neither input._

The log has the first and not the second. Which is why it can represent sets of features
and cannot represent that one particular feature was at one particular layer under one
particular intervention — the pairing is lost even though every ingredient survives. The
design document says as much, noting that composition assumes independence and leaving it
there.

## What closes, and what the constraints decide

**Factorisation.** Recovering several unknown components from one composite is a search
whose space is the product of the codebook sizes. Resonator networks do it by holding a
guess for every factor at once and letting them refine each other. The capacity is
characterised. This was written down in the design as an unsolved problem and it has been
solved for years.

**Model choice is made for us.** Each family member is a vector type plus two operations,
and four of the six need real or complex arithmetic, a Fourier transform, or a multiply in
the hot path. Against rules the engine already lives under — integers only, no floats, and
source that must compile to JavaScript where sixty-four-bit integers are emulated and slow
— only the two bitwise models survive. The sparse representation was chosen on biological
grounds in the nineteen-eighties, long before any of these constraints existed. That it is
also the only branch compatible with them is luck, and the kind that can be squandered by
drifting to a real-valued model for a tidier derivation.

**Capacity is a model, not a number.** It depends on dimensionality, item-memory size,
superposition type and how many vectors were bundled. The portable figures are roughly
1.2 bits of recoverable information per position, and about 1.4 with later decoding work.

## Four things change

- **Sequences must use permutation, not repeated binding.** The elegant method binds a
  position vector to itself once per step, and binding in the binary models is
  self-inverse, so it collapses rather than degrades.
- **Bundling with OR saturates and must be thinned.** Every superposition turns positions
  on and none off, so the density drifts and the overlap arithmetic silently stops
  applying. Context-dependent thinning exists for this and is part of the model, not an
  optimisation. It will pass every test with three items in a bundle.
- **Scalars need receptive-field or correlated codes.** Fractional power encoding, the
  natural method elsewhere in the family, rests on the same repeated self-binding and does
  not transfer.
- **A graph has a standard encoding** — nodes random, each edge the binding of its
  endpoints, the graph their superposition — with one stated limitation: isolated vertices
  are not represented at all.

Underneath all of it sits **clean-up**: unbinding returns a noisy vector, and recovery is
always unbind-then-match against a store of legitimate vectors. It is error correction
rather than tidying, and it is what stops noise accumulating across operations. The design
does not currently name that component, and nothing works without it.

What stays open is whether binding is needed at all. If what the log records is only ever
sets of co-occurring features with no role structure in them, this is machinery for a
problem the design does not have — and deciding that is cheaper than building it.

[Read the note (PDF, 5 pages)]({{ '/assets/pdf/The-Algebra-Was-Already-There.pdf' | relative_url }})

## Panel discussion

Ingrid joins as the hyperdimensional computing specialist, and Clara asks for everything to
be rebuilt from nothing — the spine and its four claims, the junction in dependent
origination the programme is named for, what mechanistic interpretability is for, and what
a sparse code actually is — before any of the algebra arrives. 44 minutes, in 22 chapters.

<audio controls preload="none" style="width:100%" src="{{ '/assets/audio/The-Algebra-Was-Already-There-Panel.mp3' | relative_url }}"></audio>

| Time | Chapter |
|---:|:---|
| 0:00 | A survey that answers rather than informs |
| 1:51 | The spine, rebuilt from nothing |
| 5:30 | The gap between feeling and wanting |
| 8:17 | Why anybody would look inside a network |
| 10:12 | What the Fractal Sand Log actually is |
| 12:51 | What a sparse distributed representation is |
| 14:16 | Why high dimension is a blessing |
| 16:54 | Two operations: bundling and binding |
| 19:08 | The operation the log does not have |
| 20:14 | An argument from nineteen eighty-eight |
| 22:20 | The family, and what each member is made of |
| 24:13 | The constraint that chooses for you |
| 26:19 | The luck of having chosen correctly in advance |
| 27:28 | Getting things back out |
| 29:51 | Factorisation, and a question that closes |
| 32:35 | How much fits in one vector |
| 33:55 | Why sequences cannot be done the obvious way |
| 35:25 | Saturation, and why thinning is not an optimisation |
| 36:41 | Numbers, and the encoding that does not transfer |
| 38:14 | A world in one vector |
| 39:37 | What it looks like as actual code |
| 41:35 | What the paper does not settle |
