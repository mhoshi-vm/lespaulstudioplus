---
title: "Notes on Running Muse Glimmer 1.5 on an A100 (40GB) (and a Look Back at 2026)"
date: "2026-12-22T18:00:00+09:00"
tags: ["PrivateAI", "LLM", "GPU", "AI", "A100", "Muse", "Qwen"]
thumbnail: img_3.png
---

I ran the recently released Muse Glimmer 1.5 on an A100 (40GB).
Quality, speed and setup all came out among the best I've had so far.
<!--more-->

## Introduction

It's been about two weeks since I wrote [this post](../57), and now Muse Glimmer 1.5 is out, which you could call the savior of single-GPU LLMs.
Its highlights:

- Made by Meta
- Apache 2.0
- A 30B dense model
- Scores higher than Qwen4 35B on benchmarks
- Said to be [on par with Haiku 5.5](https://thenewstack.io/meta-muse-glimmer-1-5-local/)


I tried not to think about it too much, but until now I had been pretty dependent on the Qwen brand. Now there is finally a second option.
Also, my past posts were almost all about Mixture of Experts (MoE) models, but this is the first [dense model since Qwen3.8:27B](../52).

## 300 tok/s !?

I'm not sure how meaningful this comparison is anymore, but here is the speed when I asked it to "make some Spring sample code."

![gif1.gif](gif1.gif)

It's putting out an outrageous 300 tok/s (360 tok/s averaged over 60 seconds in the screenshot). It's so fast that I've added the word "Long." At this speed it still beats Qwen4 on benchmarks, which is a little scary.
In [this post](../57) and [this post](../53) I was getting 100-140 tok/s, so this is 2-3 times as fast as Qwen.

![img_1.png](img_1.png)

Note that this uses a dedicated engine called `Muse Inference`, which is optimized for running Muse Glimmer.

## Environment

- GPU: A100 SXM4 40GB
- CPU: 8 vCPU / RAM 64GB
- OS: Ubuntu 26.04
- Runner: `muse-inference`
- Variant: `cuda-int4-text-vision` (weights about 17GB)

As I wrote in [this post](../52), the A100 is an older GPU and doesn't support quantization formats like NVFP4, so I'm using INT4 quantization.
The 64GB of RAM is just carried over from the Strata setup; in practice it was barely used.

## Looking back at the models I've run on the A100

When I got the A100, I never expected the on-prem LLM landscape to change this much.
Guessing that nothing more will come out this year, I've put together [the various setups I've tried so far](https://notes.lespaulstudioplus.info/tags/A100) once again.

Also, as an update to [this post](../56), Qwen4 now runs on Strata too, and its speed has improved a lot.
Note that the table below shows the setups I finally settled on as stable for my own use.

### Models run on the A100 (40G) compared - 2026 edition

![img.png](img.png)

*1 "Context size" here is not the model's own limit, but the value I settled on after trying various settings.

- From this table, the winner is Muse Glimmer 1.5. Its numbers are hard to believe for a model of its size.
- Muse Glimmer's weak point for now, or rather something I haven't mastered yet, is that I don't understand how Muse Inference handles memory, and the
  `429: Request capacity exhausted; retry later` error, which signals running out of vRAM, shows up regularly. So I've marked its stability down one rank (for now).
- Going by the models themselves, Maya with GLM 5.3-Flash should have the best quality... but as I wrote in [this post](../56), the bottleneck ends up being the host's CPU and memory, not the A100.
- That said, looking at the Terminal Bench scores, Muse Glimmer 1.5 scarily comes out higher than GLM 5.3-Flash...
- Strata and Maya use an architecture that moves experts such as the engram table out of vRAM, so their weak point was needing a lot of RAM. Even Qwen4 ended up needing more than 40GB of memory. With Muse that becomes almost unnecessary, which is a very big advantage.
- Strata already has its parameters and such optimized, so I could use it with almost no tuning. That's why it gets the highest stability rank.
- Using Strata was the biggest shock of the year. That said, when I gave it agentic tasks, its quality and how slowly it produced answers really stood out.
- Don't underestimate quantization. Early on I didn't really understand it and used quantized models to save memory, but with something like IQ1 the drop in quality is noticeable. Avoid quantization as much as possible, but you have to find the largest size that just fits in the A100's 40GB of vRAM.
- Context size should also be as large as possible. When connecting to something like Claude Code, 128k feels too small (auto-compaction runs often). Being able to go up to 512k with Muse Glimmer was a big win.
- With every model, the A100 eventually leaves you feeling "it's not enough...", especially on vRAM. You really shouldn't skimp on vRAM.
- The A100's bus speed is second to none: as long as you can get around the vRAM problem, it delivers top-class speed.

I've learned a lot since getting the A100.

## Summary

Muse Glimmer 1.5 runs on an A100 (40GB). I also looked back on a year of life with the A100 in 2026.
