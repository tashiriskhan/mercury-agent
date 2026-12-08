---
slug: mercury-weekly-4
title: "Mercury Weekly #4: Interoperable Context, Math Breakthroughs and the Video Assistant Problem"
description: "The week of 7 to 13 December 2026: OpenAI, Microsoft, Nvidia and Notion back Interoperable Context; Tencent's open-weight models solve 65 unsolved math problems; Anthropic's Alpöge claims Claude-aided abc conjecture proof; Kyutai's MIRAGE streams video assistants; Hancom launches Agentic OS beta; and the EU's deepfake ban goes live."
authors: [tashiriskhan]
tags: [weekly, news, ai-agents, ai-research]
image: ./cover.jpg
keywords: [mercury weekly, interoperable context, ai agents, tencent math, abc conjecture, claude, kyutai mirage, hancom agentic os, deepfake ban]
draft: false
---

The week of 7 to 13 December 2026: OpenAI, Microsoft, Nvidia and Notion back Interoperable Context; Tencent's open-weight models solve 65 unsolved math problems; Anthropic's Alpöge claims Claude-aided abc conjecture proof; Kyutai's MIRAGE streams video assistants; Hancom launches Agentic OS beta; and the EU's deepfake ban goes live.

{/* truncate */}

## OpenAI, Microsoft, Nvidia and Notion back Interoperable Context

On 7 December, OpenAI, Microsoft, Nvidia and Notion signed a joint letter committing to expand support for "Interoperable Context" standards that let skills, plugins and knowledge bases move between AI agents across platforms. The working group was started by Notion, which says its agents already generate more data than its people.

The letter names no new specification and no timeline. It is a pledge to adopt and extend existing standards so that context does not stay locked inside a single vendor's agent. The Verge reported the announcement on 4 December; the joint letter itself landed on the 7th.

## Tencent's open-weight models solve 65 unsolved math problems

On 6 December, Tencent Hunyuan announced that its open-weight Hy4 model solved 52 of 140 previously unsolved problems on the HYM140 benchmark, and its multi-agent proof system HyProver added 13 more, for 65 in total. The results include a geometry problem that has been open since 1961.

Unlike the closed labs, Tencent published everything behind the claim: all 416 proof traces are public. The combined 65 is real, but the underlying pass@1 score is fourth place on the benchmark, and HyProver's 13 additional solutions came from a separate agent system rather than Hy4 alone.

## Anthropic mathematician claims Claude-aided abc conjecture proof

On 7 December, Anthropic mathematician Levent Alpöge announced on X that he and an unnamed colleague, "heavily heavily using Claude," obtained a proof of the abc conjecture over number fields, along with a list of related results including Vojta's conjecture. Seventeen days earlier, Alpöge had claimed a Claude-assisted proof of the Riemann hypothesis.

The proofs are not yet published. Alpöge shared only statements of the results, not the full derivations. The mathematical community has not yet verified the claims.

## Kyutai's MIRAGE streams video assistants

On 8 December, Kyutai released MIRAGE, a family of streaming video assistants ranging from 0.8B to 9B parameters that decide for themselves when to speak during a live video stream. The models attend to video one frame at a time through cross-attention, never placing image tokens in the KV cache, and preserve temporal grounding through timestamp-style text tokens.

Two synthetic data pipelines — MIRAPIX, which recycles image-text datasets as synthetic streams, and MIRAVID, which uses VLMs to script multi-turn dialogues over real videos — supply the timing signal. The paper reports state-of-the-art results on proactive and temporal grounding benchmarks among streaming models, but does not publish per-benchmark numbers or per-backbone scores in the abstract.

## Hancom launches Agentic OS beta

On 8 December, Korean software company Hancom unveiled the beta of Hancom Agentic OS, a platform that connects AI agents to companies' existing business systems — collaboration tools, e-approval, ERP, email and internal databases — without requiring firms to replace their current infrastructure. Hancom says a proof-of-concept with the South Korean Maritime Police reduced a 30-day process to 60 minutes.

## EU deepfake ban goes live

The EU's rules requiring AI-generated content to be labelled as such came into force this week. The deepfake disclosure requirement is part of the broader AI Act enforcement, and applies to systems that produce synthetic audio, video or image content.

## Also this week

**Amazon runs FAR-1 on about 500 robots.** Amazon's first open-weight model, Ergo, is now free to download. Separately, Amazon is running its FAR-1 model across roughly 500 robots in warehouse testing.

**LoopMax claims 9.9x speedup for looped transformers.** A new optimisation claims near-linear speedups for transformer architectures with repeated layers.

**ReEmbody moves robot demos across bodies without new data.** A new method lets robot demonstration data transfer between different robot morphologies without retraining.

**AI tracks Russia's shadow fleet of tankers.** New AI-powered maritime surveillance is being used to monitor Russia's fleet of tankers that operate without transponders.

## The signal

Interoperable Context is the most structurally significant story of the week, even though it names no new spec. The fact that four major companies are signing a joint letter about portable agent context signals that the industry expects agent data to become a cross-platform concern — and that the first movers are trying to shape the standards before anyone else does. Tencent's math results show open-weight models closing the gap on closed ones in reasoning tasks. And MIRAGE points toward a different problem: not whether agents can reason, but whether they can observe and comment in real time without blowing up their memory budget.

## Sources

- Bloomberg, Nvidia, OpenAI, Microsoft Form Consortium to Boost AI Agent Interoperability: https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful
- The Verge, Nvidia, Microsoft, and OpenAI team up to connect AI agents: https://www.theverge.com/ai-artificial-intelligence/1051371/nvidia-microsoft-openai-ai-agents-connect
- i10X News, Interoperable Context: What Moves Between AI Agents: https://i10x.ai/news/interoperable-context-openai-microsoft-nvidia-notion-agent-memories
- MLQ.ai, Tencent says open-weight Hy4 and HyProver solved 65 unsolved math problems: https://mlq.ai/news/tencent-says-open-weight-hy4-and-hyprover-solved-65-unsolved-math-problems-releases-all-416-traces
- Traictory, Tencent's 65 solved problems come from two systems and a fourth-place model: https://traictory.com/news/2026-12-07-tencent-hy4-hym140-math-results
- MLQ.ai, Anthropic's Levent Alpöge claims Claude-aided proofs of abc and Vojta: https://mlq.ai/news/anthropics-levent-alpoge-claims-claude-aided-proofs-of-abc-and-vojta/
- CryptoBriefing, Anthropic mathematician says Claude cracked a 40-year-old puzzle: https://cryptobriefing.com/abc-conjecture-breakthrough-anthropic-claude/
- Emergent News, Kyutai MIRAGE Lets Video VLMs Speak Mid-Stream: https://emergent.sh/news/kyutai-mirage-lets-video-vlms-speak-mid
- Digital Today, Hancom launches agentic OS beta: https://www.digitaltoday.co.kr/en/view/136205/hancom-launches-agentic-os-beta-expands-poc-from-public-to-private-firms
- MoneyToday, Work that took 30 days now done in one hour: https://www.mt.co.kr/en/tech/2026/12/08/2026120809043790885
- AI Weekly, MIRAGE Streams Video via Cross-Attention: https://aiweekly.co/alerts/kyutais-mirage-streams-video-via-cross-attention-skips-kv-cache
