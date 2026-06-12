# Awesome Video Understanding Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of papers on **agentic video understanding** — LLM/VLM-powered agents that actively perceive, plan, and reason over video through tool use, multi-agent collaboration, and reinforcement learning (2023–2026).

## Table of Contents

- [A. Foundational / Precursor Work (2023)](#a-foundational--precursor-work-2023)
- [B. Caption-then-Reason Pipelines (2024)](#b-caption-then-reason-pipelines-2024)
- [C. Single-Agent Tool-Use Frameworks (2024–2026)](#c-single-agent-tool-use-frameworks-20242026)
- [D. Iterative / Active Perception Agents (2025–2026)](#d-iterative--active-perception-agents-20252026)
- [E. Multi-Agent Systems (2025–2026)](#e-multi-agent-systems-20252026)
- [F. RL-Trained Agentic Frame Selection (2025–2026)](#f-rl-trained-agentic-frame-selection-20252026)
- [G. Streaming / Real-Time Video Agents (2024–2026)](#g-streaming--real-time-video-agents-20242026)
- [H. Benchmarks](#h-benchmarks)
- [Cross-Cutting Themes](#cross-cutting-themes)

## A. Foundational / Precursor Work (2023)


| #   | Paper                              | Date    | arXiv                                          | Venue     | Summary                                                                                                                                                                                   |
| --- | ---------------------------------- | ------- | ---------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **ViperGPT** (Suris et al.)        | 2023-03 | [2303.08128](https://arxiv.org/abs/2303.08128) | ICCV 2023 | LLM generates Python programs that compose vision APIs (find, detect, depth, etc.) for visual reasoning over images/videos. Training-free.                                                |
| 2   | **AssistGPT** (Gao et al.)         | 2023-06 | [2306.08640](https://arxiv.org/abs/2306.08640) | —         | Plan-Execute-Inspect-Learn (PEIL) framework. LLM planner dynamically invokes tools and maintains live visual grounding across reasoning steps. SOTA on A-OKVQA, NExT-QA.                  |
| 3   | **MM-VID** (Lin et al., Microsoft) | 2023-10 | [2310.19773](https://arxiv.org/abs/2310.19773) | —         | GPT-4V-based video-to-script pipeline. Transcribes multimodal elements (actions, expressions, dialogue) into long scripts for LLM reasoning. Handles hour-long and multi-episode content. |


## B. Caption-then-Reason Pipelines (2024)


| #   | Paper                       | Date    | arXiv                                          | Venue      | Summary                                                                                                                                                     |
| --- | --------------------------- | ------- | ---------------------------------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 4   | **LLoVi** (Zhang et al.)    | 2023-12 | [2312.17235](https://arxiv.org/abs/2312.17235) | EMNLP 2024 | Two-stage: dense short-clip captions then LLM reasoning with multi-round summarization prompt. Training-free. +18.1% on EgoSchema over prior SOTA.          |
| 5   | **VideoTree** (Wang et al.) | 2024-05 | [2405.19209](https://arxiv.org/abs/2405.19209) | CVPR 2025  | Query-adaptive hierarchical tree over video. Coarse-to-fine keyframe extraction via relevance-scored clusters. Training-free, 40% inference time reduction. |


## C. Single-Agent Tool-Use Frameworks (2024–2026)


| #   | Paper                                                   | Date    | arXiv                                          | Venue      | Summary                                                                                                                                                                                     |
| --- | ------------------------------------------------------- | ------- | ---------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 6   | **DoraemonGPT** (Yang et al.)                           | 2024-01 | [2401.08392](https://arxiv.org/abs/2401.08392) | ICML 2024  | Symbolic memory + Monte Carlo Tree Search (MCTS) planner for tool scheduling. SQL-based spatial-temporal querying. Handles specialized domains.                                             |
| 7   | **VideoAgent** (Wang et al., Stanford)                  | 2024-02 | [2403.10517](https://arxiv.org/abs/2403.10517) | —          | LLM as central agent that iteratively selects and examines frames via VLM tools. 54.1% on EgoSchema using only ~8 frames.                                                                   |
| 8   | **VideoAgent** (Fan et al.)                             | 2024-03 | [2403.11481](https://arxiv.org/abs/2403.11481) | ECCV 2024  | Structured memory with temporal events + object-centric tracking. Tools for segment localization and object memory querying. +26% on EgoSchema.                                             |
| 9   | **TraveLER** (Shang et al.)                             | 2024-04 | [2404.01476](https://arxiv.org/abs/2404.01476) | EMNLP 2024 | Traverse-Locate-Evaluate-Replan loop with modular multi-LMM agents (Planner, Retriever, Extractor, Evaluator). Zero-shot SOTA on EgoSchema, NExT-QA, STAR.                                  |
| 10  | **OmAgent** (Zhang et al.)                              | 2024-06 | [2406.16620](https://arxiv.org/abs/2406.16620) | —          | Divide-and-conquer loop with autonomous reasoning and dynamic tool invocation. Handles 24-hour CCTV and full-length films.                                                                  |
| 11  | **DVD: Deep Video Discovery** (Zhang et al., Microsoft) | 2025-05 | [2505.18079](https://arxiv.org/abs/2505.18079) | —          | Agentic search over multi-granular video database with search-centric tools. Autonomous adaptive workflows per query. SOTA on LVBench (74.2%).                                              |
| 12  | **AVI: Agentic Video Intelligence** (Gao et al.)        | 2025-11 | [2511.14446](https://arxiv.org/abs/2511.14446) | —          | Training-free Retrieve-Perceive-Review. Entity-graph knowledge base. Open-source model ensemble, no proprietary API needed.                                                                 |
| 13  | **VideoThinker** (Li et al.)                            | 2026-01 | [2601.15724](https://arxiv.org/abs/2601.15724) | —          | Trains on synthetic tool-interaction trajectories (temporal retrieval, spatial/temporal zoom). Breaks the circular dependency of needing strong long-video models to generate agentic data. |
| 14  | **EGAgent** (Rege et al., Meta)                         | 2026-01 | [2601.18157](https://arxiv.org/abs/2601.18157) | —          | Entity scene graphs for days/weeks of egocentric video. Cross-modal (visual + audio) search. Multi-hop graph reasoning. SOTA on EgoLifeQA (57.5%).                                          |


## D. Iterative / Active Perception Agents (2025–2026)


| #   | Paper                                          | Date    | arXiv                                          | Venue | Summary                                                                                                                               |
| --- | ---------------------------------------------- | ------- | ---------------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------- |
| 15  | **AVP: Active Video Perception** (Wang et al.) | 2025-12 | [2512.05774](https://arxiv.org/abs/2512.05774) | —     | Video as interactive environment. Iterative plan-observe-reflect. +5.7% over best agentic baseline using only 18.4% inference time.   |
| 16  | **VideoARM** (Yin et al.)                      | 2025-12 | [2512.12360](https://arxiv.org/abs/2512.12360) | —     | Observe-think-act-memorize loop with coarse-to-fine tool invocation. Hierarchical multimodal memory. Beats DVD with lower token cost. |


## E. Multi-Agent Systems (2025–2026)


| #   | Paper                           | Date    | arXiv                                                    | Venue | Summary                                                                                                                                             |
| --- | ------------------------------- | ------- | -------------------------------------------------------- | ----- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 17  | **VideoMind** (Liu et al.)      | 2025-03 | [2503.13444](https://arxiv.org/abs/2503.13444)           | —     | Chain-of-LoRA: one base model, multiple LoRA adapters for planner/grounder/verifier/answerer roles. 15 benchmarks.                                  |
| 18  | **LVAgent** (Chen et al.)       | 2025-03 | [2503.10200](https://arxiv.org/abs/2503.10200)           | —     | Multi-MLLM agent collaboration with Selection-Perception-Action-Reflection. Dynamic team optimization per round. 80% acc, +13.3% on LongVideoBench. |
| 19  | **VideoMultiAgents**            | 2025-04 | [2504.20091](https://arxiv.org/abs/2504.20091)           | —     | Specialized agents (vision, scene graph, text) with question-guided caption generation. SOTA on Intent-QA (79.0%), EgoSchema (75.4%).               |
| 20  | **TVA: Temporal Video Agents**  | 2025    | [OpenReview](https://openreview.net/forum?id=nBp1omOQ4P) | —     | Planner + Temporal Scoper decompose video QA into sub-problems. +2.6% over Gemini 2.5 Pro on Minerva.                                               |
| 21  | **ReAgent-V**                   | 2025-06 | [2506.01300](https://arxiv.org/abs/2506.01300)           | —     | Reward-driven frame selection + multi-perspective reflection. Auto-filters data for SFT/DPO/GRPO.                                                   |
| 22  | **LongVideoAgent** (Liu et al.) | 2025-12 | [2512.20618](https://arxiv.org/abs/2512.20618)           | —     | MasterAgent coordinates GroundingAgent + VisionAgent. RL (GRPO) for multi-agent cooperation. +14.1% on episode-level QA.                            |
| 23  | **A4VL**                        | 2026-03 | [2603.14052](https://arxiv.org/abs/2603.14052)           | —     | Multi-agent perception-action alliance for long video. Iterative collaboration + consensus building.                                                |


## F. RL-Trained Agentic Frame Selection (2025–2026)


| #   | Paper                               | Date    | arXiv                                          | Venue     | Summary                                                                                                                                                              |
| --- | ----------------------------------- | ------- | ---------------------------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 24  | **FrameMind** (Ge et al.)           | 2025-09 | [2509.24008](https://arxiv.org/abs/2509.24008) | —         | Frame-Interleaved Chain-of-Thought (FiCOT). Model alternates reasoning and active frame extraction. DRFS-GRPO learns from outcome rewards without frame annotations. |
| 25  | **EARL** (Select Less, Reason More) | 2025-10 | [2510.15440](https://arxiv.org/abs/2510.15440) | —         | Evidence-Aware RL for dynamic keyframe selection + localized re-sampling. "Evidence purity" over quantity. SOTA 7B: 59.8% LongVideoBench.                            |
| 26  | **VideoZoomer** (Ding et al.)       | 2025-12 | [2512.22315](https://arxiv.org/abs/2512.22315) | —         | Agentic temporal zoom tool with SFT cold-start + RL refinement. 7B model rivals proprietary systems.                                                                 |
| 27  | **REVISE** (Xu et al.)              | 2026-02 | [2602.13602](https://arxiv.org/abs/2602.13602) | —         | Multi-round agent with summary-as-state. EAGER reward: confidence gain + summary sufficiency + early stopping. Plug-and-play for proprietary VLMs.                   |
| 28  | **LongVideo-R1** (Qiu et al.)       | 2026-02 | [2602.20913](https://arxiv.org/abs/2602.20913) | CVPR 2026 | Hierarchical top-down navigation with SFT + RL. 33K GPT-5-generated CoT-with-tool trajectories.                                                                      |


## G. Streaming / Real-Time Video Agents (2024–2026)


| #   | Paper               | Date    | arXiv                                          | Venue     | Summary                                                                                                                     |
| --- | ------------------- | ------- | ---------------------------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------- |
| 29  | **VideoLLM-online** | 2024-06 | [2406.11816](https://arxiv.org/abs/2406.11816) | —         | LIVE framework for streaming dialogue in continuous video. >10 FPS on A100.                                                 |
| 30  | **StreamAgent**     | 2025-08 | [2508.01875](https://arxiv.org/abs/2508.01875) | ICLR 2026 | Anticipatory agent for streaming video. Predicts where future task-relevant info will appear. Hierarchical KV-cache memory. |


## H. Benchmarks


| #   | Paper                                         | Date    | arXiv                                          | Venue     | Summary                                                                                                                    |
| --- | --------------------------------------------- | ------- | ---------------------------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------- |
| 31  | **MINERVA** (Nagrani et al., Google DeepMind) | 2025-05 | [2505.00681](https://arxiv.org/abs/2505.00681) | ICCV 2025 | Hand-crafted reasoning traces (not just answers). Fine-grained evaluation of temporal localization, perception, and logic. |
| 32  | **GameplayQA** (Wang et al., HATS-ICT) | 2026-03 | [2603.24329](https://arxiv.org/abs/2603.24329) | ACL 2026 | Diagnostic benchmark (~2.4K QA pairs, 15 task categories, 3 cognitive levels) for first-person/POV-synced multi-video understanding of multi-agent 3D gameplay. Tests perception and reasoning of agentic video systems over decision-dense, cross-video scenes. [[project]](https://hats-ict.github.io/gameplayqa/) [[data]](https://huggingface.co/datasets/wangyz1999/GameplayQA) |


## Cross-Cutting Themes

- **Caption-then-reason vs. direct-perception**: Early work (LLoVi, VideoTree) converts video to text first; newer agents (AVP, VideoARM, REVISE) keep the visual loop open.
- **Tool repertoire convergence**: Temporal retrieval, spatial zoom, temporal zoom, object tracking, and segment localization recur across most frameworks.
- **RL for agentic policies**: A growing line (FrameMind, EARL, VideoZoomer, REVISE, LongVideo-R1, LongVideoAgent) uses GRPO or custom rewards to train when/where/what to observe, replacing hand-crafted heuristics.
- **Multi-agent role decomposition**: Planner–Grounder–Verifier–Answerer patterns appear in VideoMind, TVA, LVAgent, and LongVideoAgent.
- **Token efficiency**: Nearly all recent papers report how few frames/tokens they use relative to brute-force, reflecting the practical cost constraint of long video.
- **Memory structures**: Flat captions → structured memory (VideoAgent) → entity scene graphs (EGAgent) → hierarchical multimodal memory (VideoARM), showing increasing representational sophistication.


