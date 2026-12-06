---
title: "Reusing the Grammar"
date: 2026-12-07 11:30:00 +1300
tags: [led-creatures, abstraction, roadmap, simulation]
description: "An analysis of a 2019 ANTLR grammar set against the new creature language, and two grammars proposed in its style."
image:
  path: /assets/img/posts/cover-reusing-the-grammar.jpg
  alt: "The 2019 BlockScript to BIL to VM pipeline beside the proposed pair of creature grammars, with the block-definition pattern carrying across"
---

A short companion (13 pages) to [A Language for the Creatures]({{ '/posts/a-language-for-the-creatures/' | relative_url }}).
That paper settled how creature behaviour should be written. This one looks at a grammar set
written in 2019, asks whether it can be resumed rather than replaced, and proposes two grammars
in its style.

Eight ANTLR grammars turned up in an old backup, and they are not drafts of one language. They
are a four-stage pipeline: a textual Scratch, an internal language it compiled into, a virtual
machine, and a Graphviz emitter. The architecture now being proposed had already been built once.

The interesting finding is that the grammars use three *different* degrees of explicitness, and
the most useful one was not the one being remembered:

- One enumerates every block name inside a single grammar rule, so the catalogue is closed and a
  new block means editing the grammar.
- One groups arithmetic by precedence, so addition and subtraction share a rule and are told
  apart by a token — less explicit than it looked.
- One declares each block type **as data**: a shape, a category, typed input parts with captions,
  an audience field, and a body. The catalogue is open, and the grammar never changes.

The third is the pattern to resume, and it already answers the three things explicit node types
were wanted for — one handler per type, a direct mapping into relational tables, and gating so
that beginners see fewer node types than advanced users. The audience field for that gating is
in the 2019 grammar already. The cost that seemed unavoidable, editing the grammar whenever a
node type is added, turns out not to be charged.

The paper also argues that explicitness matters more now than it did then. Every primitive must
carry its own domain condition, fault class, total fallback value and scale rule, and a generic
two-in-one-out operation node has nowhere to put any of them.

On the symbol table question: a parse-time symbol table is avoided, which is the one that
matters. Name resolution is not, and should not be — but it becomes a lookup into a persistent
catalogue rather than a structure rebuilt on every parse.

Appendices give both proposed grammars in full, a worked example of one shy creature in each,
and a short list of defects found in the old grammar along the way.

[Read the analysis (PDF, 13 pages)]({{ '/assets/pdf/Reusing-the-Grammar.pdf' | relative_url }})
