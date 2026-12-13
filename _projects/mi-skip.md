---
layout: page
title: MISkip
description: Controllable reasoning-chain compression for ThinkLite-VL-7B using LoRA SFT and GRPO.
importance: 3
category: work
related_publications: false
---

MISkip trains ThinkLite-VL-7B to generate reasoning chains at a requested fraction of their original length. It ranks reasoning tokens by their relevance to the answer and their contribution to visual grounding, then uses LoRA supervised fine-tuning and GRPO to train the model to follow the requested length ratio.

[View the source code on GitHub](https://github.com/Star1950625/MI-Skip){:target="\_blank" rel="noopener noreferrer"}
