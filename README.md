Copyright (c) 2026 Connor True.
This work is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). To view a copy of this license, visit https://creativecommons.org/licenses/by/4.0/.

# Local AI Mesh: Benchmarks

Measured results for small local models on a 4 GB, two-core Chromebook. Results only: the harness and the machine's setup stay private, so this is the numbers and what they mean, not a how-to.

## Why this exists

"It feels good at this" is not a measurement. Every case behind these numbers is a prompt with a mechanical pass/fail rule or a number attached, so changing the model, the prompt or the message size produces comparable results instead of an anecdote. The implementation is private; the measured output is here.

## The machine

A 4 GB, two-core Celeron Chromebook, no GPU, everything on the CPU. That size is where small local models stop being interesting: the model and the runtime share the same memory, and a model too large for the machine is slower than reading.

## What was measured

124 cases across nine suites:

| suite | cases | question it answers |
| --- | --- | --- |
| instruction | 16 | Does it obey format, length and "don't do X" constraints? |
| structured | 12 | Is the JSON valid, on-schema, right types, with and without a format hint? |
| tools | 13 | Which tool, with which arguments, and does it finish the loop? |
| reasoning | 16 | Arithmetic, word problems, ordering, calendar, comparison. |
| context | 11 | Needle recall at three depths, multi-turn memory, summarising, counting. |
| vision | 13 | Colour, counting, spatial layout, digits, a chart. |
| godot | 17 | Does the reply parse on the pinned engine, is it free of Godot 3 names, and does a task-sized crib or a pre-written skeleton beat the full one? |
| perf | 16 | Cold load, warm latency, tokens/sec, prompt-eval cost, RAM, two sweeps and a prefix-cache probe. |
| speech | 10 | Word error rate on ten self-recorded clips, with realtime factor and peak RSS. |

The perf cases are measurements: they only fail when a measurement comes back empty. Read their numbers, not their score.

## Results

### Prefill and decode

```
num_batch: 32=2.90 · 128=3.11 · 512=3.14 · 1024=3.02 tok/s (best: 512)
num_thread (prompt tok/s): 1=1.60 · 2=3.10 · 4=2.90 tok/s (best: 2)
num_thread (decode tok/s): 1=2.30 · 2=2.20 · 4=1.70 tok/s (best: 1)
```

Cold load of the 1.5B model is ~12.4 s. So "can prompt evaluation be made faster on this CPU?" is a marginal yes: threads help prefill and hurt decode, so the two settings disagree and one number per setting is what matters.

### Prefix cache

```
prefix_cache: 1=2.58 · 2=348.23 · 3=2.17 tok/s (best: 2)
```

`1` is a cold prompt, `2` is the identical repeat, `3` is the same body behind a different first line. The same 397-token prompt took 161.8 s cold and 2.3 s on the repeat, so the repeat is served from a cached prefix rather than computed, and a diverged prefix loses that entirely.

Numbers drift between sessions by more than a Celeron's noise floor: the same 2,791-token prefill measured 3.11 tok/s in one session and 2.41 in another, with model load moving 6.5 s to 8.0 s. A desktop client idling at 30% of one core is ~15% of a two-core machine and prefill wants both cores, so an open editor is enough to move it. Treat a cross-session gap under ~30% as the machine, not a regression.

### Vision

Prompt tokens per image: minicpm-v4.6 ~250, gemma3:4b ~320, qwen3-vl:2b ~1,100. On two Celeron cores that last one is roughly 35 s per frame, which is the difference between a demo and a slideshow. Counting digits is the weak case for the small vision models here.

### Speech

whisper.cpp `tiny.en` on ten fixed self-read clips, scored on word error rate against sentences fixed before recording:

```
wer 8.3% (1 sub, 0 del, 0 ins over 12 words) · rtf 0.42 (6.1s audio in 2.6s) · rss 271 MB
```

One wrong word in twelve is 8%, not a total failure. Peak RSS is 271 MB against the ~273 MB the model card claims, so on a 4 GB machine it fits comfortably next to the text model — but not next to it while it is generating.

### Memory

Plan around ~2.5 GB of model. Compressed swap in RAM is not extra RAM: a full 1.8 GB device costs ~0.5 GB of real memory plus CPU time the cores need. On this machine that means sub-2B vision or nothing; a 3B vision model wants ~6 GB loaded and will thrash.

## What these numbers don't say

* One machine, one session per case unless it says otherwise. Compare cases inside one run; a cross-session gap can be the machine.
* An open editor is enough to move prefill from ~3.0 to ~2.4 tok/s, so a quiet desktop is part of the measurement.
* No claims across hardware, phones or a machine that also hosts services.
* Pass/fail counts are prompts obeyed, not a model ranking.
* No code, commands or setup here, on purpose: this is the results page, not the harness.

## Version

Bench 1.5.0. Each push to the private harness bumps the number in its VERSION file. The suite counts above are from 1.5.0, where 17 cases were added and the total went from 107 to 124.
