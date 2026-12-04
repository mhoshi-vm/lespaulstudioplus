---
title: "Notes on Running GLM5.3-Flash with Maya on an A100 (40GB) (Plus a Strata Update)"
date: "2026-12-04T12:00:00+09:00"
tags: ["PrivateAI", "LLM", "CPU", "AI", "Qwen", "A100","GLM"]
thumbnail: img_3.png
---

It has been a few months since an NVIDIA A100 GPU arrived at my house. I'm quite happy with Strata, but this time I tried running GLM 5.3, an even higher-tier model, with Maya.
Strata has also been running stably, so I'll share an update on that too.
<!--more-->

If you're wondering what "tok/s" feels like in practice, use [the GIF of 140 tok/s from my previous post](../53#140-tokens-s) as a reference point for speed.

## Trying Out Maya

I use Strata in [this post](../52), and for GLM 5.3 there is [Project Maya](https://github.com/mw00/project-maya), a dedicated engine for running it on consumer GPUs.
Like Strata, Maya is a project for running huge models (100B+ parameters, 100GB+ in size) on a GPU with less vRAM than that. That is normally hard to do, but it takes advantage of the characteristics of Mixture of Experts (MoE)
and optimizes how much has to sit in GPU vRAM to make it work.

Strata is heavily optimized for Qwen 3.8, while Maya is optimized for GLM 5.3, an even bigger model, so I wanted to see what kind of performance it could deliver.
For reference, Qwen3.8 Flash-Next is a 125B model, whereas GLM5.3-Flash-Next is a 321B model. Even quantized, the model is over 100GB.
It is bound to overflow the vRAM of my A100, which has only 40GB, so the fact that it runs at all is impressive.

## 30 Tokens/s... Hmm

This is the speed of Maya-XS: roughly 30 tok/s. (The model name in the top left says Swift, but GLM5.3 is actually being used.)

![gif_1.gif](gif_1.gif)

I originally tried Maya-S, but the results were underwhelming, so I switched to Maya-XS, which is what you see here.
Below I'll go into a bit more detail.

### First, Maya-S

First, the Maya-S benchmarks. Hmmmm.
It is clearly slower than Strata. I'm using Maya-S, so the model is already quantized to a fair degree.

| Metric | Strata, Swift 1.5 IQ3_S (128K) | Maya v1.1.92, Maya-S (128K) |
|---|---|---|
| Model size | 84 GB | 96.5 GB |
| Decode, steady | 91–111 tok/s | **15–18 tok/s** |
| Prefill | ~2,860 tok/s | **1,002 tok/s** |

[Compared with benchmarks other people have reported](https://github.com/mw00/project-maya/tree/main/bench/results), decode (output tokens) in particular is slow...

The slowness seems to come less from the A100 and more from the slow CPU and memory of my machine, which hit performance directly.
The "Xeon E5-2697 v4" is a CPU more than 10 years old, and its memory (DDR3 and the like) is much slower than modern specs.
With Strata, thanks to the model size, most of the work could be done in vRAM, but Maya is the opposite: it seems to lean on the CPU and memory more than on vRAM.

Prefill, on the other hand, exceeds 1000 tok/s, which is actually fast. I think this is precisely because it needs no transfers between the GPU and CPU, so it can run purely on the A100's own specs.
It's the A100's memory bus transfer speed being put to full use.

### Next, Maya-XS

Below are the benchmark results for Maya-XS, a lower-precision model.

| Maya v1.1.92 on A100 40 GB, 128K context, no drafting | Maya-S (96.5 GB, IQ2_XXS) | Maya-XS (73.4 GB, IQ1_S) |
|---|---|---|
| Decode (median of 3 x 256 tokens) | 16.4 tok/s (15.9-18.3) | **25.9 tok/s (23.6-28.5)** |
| Prefill, 2K prompt | 324 tok/s | **489 tok/s** |
| Prefill, 8K prompt | 1,002 tok/s | **1,341 tok/s** |
| Experts in VRAM / RAM tier | 4,607 / 8,739 | **6,338 / 7,292** |
| Load time | 144 s | 100 s |

That brings it up to 20-30 tok/s, which is in practical territory.
Maya-XS uses 1-bit quantization, so I do wonder whether its accuracy holds up.

### Conclusion: Does Speed Really Matter That Much?

So, judging by speed alone, Maya-XS is at a "maybe it's usable" level.
That said, perceived speed isn't everything when it comes to LLMs.
Strata is my main engine, but depending on the accuracy, I might use Maya a bit more.

## Strata Since Then

It has been a few months since [this post](../52), and here is the environment my LLM currently runs on.

- A virtual machine on vSphere
- CPU 8 Cores / Xeon E5-2697 v4
- Memory 80GB
- Disk 150GB / NVMe
- A100 40GB assigned via passthrough
- Model: the IQ3_S size of [Swift 1.5](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md#swift-15)
- Context size: 256K

This is how it looks in vCenter.

![img.png](img.png)

I tweak the memory size every now and then. Mostly I change the KV Cache settings, and I assign enough memory to hold a context of up to 256K.

Now, the speed. The lightest Strata model reached 140 Tokens/s, but it got a little slower after I switched to IQ3_S.
Decode (output tokens) averages in the 70-80 token/s range, and exceeds 100 token/s on a good run.
Prefill (input tokens), on the other hand, exceeds 2000 token/s, and on a good run goes over 4000 token/s(!!!).

![img_2.png](img_2.png)

These are the main things I use it for (all for building demo applications):

- Coding assistance
- Data classification, such as image analysis and sentiment analysis
- [Stock price prediction (a toy)](https://github.com/mhoshi-vm/avgo-stock-blog/tree/main)
- Automated upgrades of my environment over the weekend

What I like most is that I can leave prompts running for hours while I'm not working.
"Automated upgrades of my environment over the weekend" is an interesting use case, so I'll write it up someday.

## Strata's Weaknesses

After a few months with Strata, I've also found some weaknesses. Here they are.

### Weakness 1: Poor at Parallel Execution

This is the one that bothers me most. Strata works by reading the prompt ahead, placing experts, and completing as much of the processing as possible on the GPU / vRAM.
Thanks to this, it sustains 100 tokens per sec for a single prompt, but when multiple prompts on completely different topics come in, expert reuse doesn't seem to work well and performance drops sharply.
As a result, it falls to around 20 tokens per sec. It feels even slower than the numbers suggest.

That said, if everything, including the model and the KV Cache, fits in vRAM, as with vLLM, I'd expect overall performance to hold up much better under parallel execution.
In other words, I see this as a weakness specific to Strata's architecture.

My current workaround is to stick to a single prompt, but the Claude Code harness sometimes launches subagents on its own, so I have to take the extra step of instructing it with things like "Never launch subagents!"

### Weakness 2: vs. Frontier Models

At first I thought it might rival frontier models, but after using it, I admit that was an exaggeration.
First of all, it takes a very long time to complete a task. My impression is that something Opus 5.5 finishes in 10 minutes takes an hour.

The quality of the results depends on what you're asking for, but compared with Opus, I find myself having to ask for corrections several times.

### Weakness 3: Handling Models Other Than Qwen

As of this writing, Strata also supports [Inkling 2 Mini](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md#inkling-2-mini-thinking-levels) and [Tencent Hy4-flash](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md#tencent-hy4-flash),
so at first glance multi-model support looks like it's progressing, but honestly, I haven't gotten the same wow factor I had with Qwen.

There are two big problems. First, infinite loops like the one below happen often, which I never saw with Qwen.
This is what happened when I sent the prompt "hi" to Hy4-Flash... Something similar happened with Inkling too. I haven't yet tried whether settings can avoid it.

![img_1.png](img_1.png)

Speed is also a problem. Output speed is one thing (Hy4-Flash barely manages 30 Tokens/s), but the gap in input token processing speed is striking.
Here are the numbers compared with Hy4-Flash as of this writing.

| Metric | Swift 1.5 IQ3_S, 256K | Hy4-Flash Prune25, best setup (128K, 22 GiB expert cache) |
|---|---|---|
| Model size | 84 GB | 133 GB |
| Decode, steady | 116–128 tok/s | 27.3 tok/s |
| Prefill (no cache hit) | ~2,800 tok/s | **84 tok/s median** |

As the results show, where Qwen does over 2000 tok/s, this only manages around 80 token/s. Reading input is extremely slow, which makes it impractical for a coding agent.

<del>Another concern is that, as of this writing, [nothing but Max has been released for Qwen 4](https://qwen.ai/blog?id=qwen4-max).
I'm no longer sure I'll be able to keep using Qwen models... I'd like to be able to use models other than Qwen, but the options have shrunk.</del>

Or so I thought, and then [Qwen4-35B-A3B came out](https://huggingface.co/Qwen/Qwen4-35B-A3B) right on cue.

### Conclusion: More Investment Needed

The A100, with its attractive 1.6TB/s bus transfer speed, is quite fast for simple workloads, but as 100B+ LLMs become the norm, 40GB of memory is getting pretty tight.
Unless another big innovation like MoE comes along, I think GPUs with more vRAM are better suited to today's needs.
Linking multiple GPUs with NVLink and the like also seems necessary. And for architectures that spread the work across GPU and CPU like this, the server-side specs will matter a lot too.

That said, I'm attached to it, so I'll keep using it. As the YouTube video below says, I think it's far too early to call this GPU retired.

https://www.youtube.com/shorts/vxKbSGtdD6w

## Summary

I tried Maya, and my impression was... hmm. I also shared an update on where Strata stands.
