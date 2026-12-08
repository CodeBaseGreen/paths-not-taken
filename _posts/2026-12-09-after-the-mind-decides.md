---
title: "After the Mind Decides"
date: 2026-12-09 07:20:00 +1300
tags: [led-creatures, simulation, free-energy, counterfactuals]
description: "What a code creature's chosen actions do at the end of a frame, on an engine that runs one phase at a time, in order, and never touches floating point."
image:
  path: /assets/img/posts/cover-after-the-mind-decides.jpg
  alt: "One frame end to end: a snapshot, a pure mind, an end-of-frame action list, five sequential engine phases, a pure render step, and a streamer that holds the only clock"
---

A discussion summary (27 pages) that picks up where
[A Psi-Shaped Mind for Code Creatures]({{ '/posts/a-psi-shaped-mind-for-code-creatures/' | relative_url }})
stopped. That paper gave the [LED creatures]({{ '/posts/led-creatures-a-research-playground/' | relative_url }})
a mind and ended its frame in two lines: apply the chosen actions, and emit the messages. This one is
about those two lines, meaning what the mind hands over and what a plain sequential engine does with
it before the LEDs light.

The end-of-frame list turns out to be the outward-facing half of a creature's Markov blanket: one
choice per channel, or nothing. Idle is not a special case but the starting value of every combine,
so when no proposal is worth acting on, the body stays put and the costume stays as it is. The engine
takes a snapshot, applies the list in five phases in a fixed order, writes a second buffer and swaps
it in. Only the streamer that feeds the LEDs is allowed to know what time it is.

![Two kittens either side of a loose tumbleweed, with batting shown as shared and grabbing as exclusive](/assets/img/posts/fig-two-kittens-one-tumbleweed.png){: width="1402" }
_Two kittens reach a loose tumbleweed in the same frame. Whether there is a contest at all depends on
the verb._

The worked example is two kittens arriving at a loose tumbleweed in the same frame. Batting it is
shared: the pushes add, and equal pushes leave it wobbling between them, so there is nothing to tie.
Grabbing it is exclusive, and distance to touch decides first, then an ordered list of further keys.
That leads to the paper's clearest idea. A tie is exactly what stops a "better of two" combine from
being a monoid, and once the ordering is complete, processing order stops mattering, which a test
can check by shuffling.

A few other things fell out:

- **Distress is a sound, not a message.** Emitted at the end of one frame, heard by every creature at
  the start of the next, fading with straight-line distance. It removes the need for a neighbour
  inbox altogether.
- **Bodies are exclusive, seven LEDs each, and move head first.** Between LEDs, position is integer
  progress; a blocked creature holds at the boundary rather than storing up a jump. Lower ids winning
  ties is accepted, because this is art.
- **Render must be pure.** A heartbeat that pulses with arousal needs a phase that remembers, so the
  phase is state and the renderer only reads it. Otherwise a replay from halfway would not match.
- **Integers only, always.** No floating point anywhere in the simulation or the render, and the paper
  works through what that changes for rounding, overflow, random numbers and the music analysis.

What is speculative: the integer scales are proposed, not fixed; the point at which a sculpture
gridlocks is a guess offered so that it can be measured; and how loud a chorus of distress should be
is open. Nine open questions are listed, along with a set of corrections to the previous paper,
including a worked rule that, as written, could never fire when it was safe.

[Read the discussion (PDF, 27 pages)]({{ '/assets/pdf/After-the-Mind-Decides.pdf' | relative_url }})
