# Agentic Search

A curated collection of papers on agentic search — retrieval systems, benchmarks, and agents built around autonomous, multi-step search and research.

## Table of Contents

- [Retrieval](#retrieval)
- [Search Agents](#search-agents)
- [Deep Research](#deep-research)
- [Evaluation Agentic Search](#evaluation-agentic-search)
- [Related Companies](#related-companies)

## Retrieval

- **Microsoft Retriever 1 brings sub-second agentic retrieval to Foundry IQ**, Nov 2026, [Microsoft](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/microsoft-retriever-1-brings-sub-second-agentic-retrieval-to-foundry-iq/4573431)
  Microsoft Retriever 1 is a model trained only for agentic retrieval: it interprets the information need, rewrites queries in the corpus's terminology, decides whether to search again, and returns results, and it can run inside Foundry IQ knowledge bases, as an agentic query type in the Azure AI Search API, or as a tool an LLM agent delegates to. In "auto" mode it handles about 80% of queries alone and escalates the rest to a larger LLM, keeping 90% of the medium-effort recall while cutting median latency by 85% (5.09s → 0.76s) and LLM tokens by 84%. As an agentic query type it adds 8-16 points of evidence recall over BM25, hybrid, and semantic-ranking baselines for under a second of extra latency, and as an agent tool it uses 32% fewer input tokens and raises answer accuracy from 63.3% to 69.1% (results are vendor-reported, mostly on private datasets).

- **Beyond Ranking: Are Decision Models Calibrated Relevance Scorers?**, Nov 2026, [arxiv](https://arxiv.org/abs/2611.11480)
  Tests whether decision models such as Jev, which return a probability per relevance level directly instead of token likelihoods, really give calibrated relevance scores. Reproducing the FLAN-UL2 setting of "Beyond Yes and No" on eight BEIR collections, Jev and the 27B pplx-decider rerank better on average than FLAN-UL2 and three cross-encoders, but Jev is overconfident (only 66% of DL21 pairs scored above 0.9 are relevant). A two-parameter calibration fit on DL19 transfers to DL21 and gives Jev the lowest Brier score, and with calibrated probabilities a per-query expected-F1 cut-off beats a fixed top-10 cut and matches a threshold tuned on DL19.

- **Octen-WebGR: Scaling Generative Retrieval to 200 Million Web Pages**, Oct 2026, [arxiv](https://arxiv.org/abs/2610.35256) · [code](https://huggingface.co/Octen/Octen-WebGR-4B)
  A generative retrieval framework for navigational web search that stores 201M web pages in a 4B-parameter language model's weights: given a query, the model generates a two-token semantic identifier, constrained to a table of real URLs. On a month of real navigational traffic it reaches 59.6% top-1 accuracy, compared with 46.5% for a click-enhanced dense retriever and up to 37.5% for frontier LLMs answering from memory, which cost at least 40x more per query. It runs on a single GPU in about 10 GB of memory, versus 412 GB for exact dense retrieval. Generative retrieval is strongest on new phrasings for pages with substantial interaction history, while embeddings do better on rarely visited pages, so the two complement each other. Scaling experiments up to 32M URLs suggest the required model size grows sublinearly with index size, and that page exposure limits retrieval more than model capacity does.

- **How We Built Photon**, Sep 2026, [Perplexity](https://www.perplexity.ai/hub/blog/photon)
  Photon is Perplexity's new Rust-based retrieval and ranking service, built by a small engineering team working with hundreds of coding agents. It indexes over 200B URLs using compact index reads and asynchronous batched disk I/O, and ranks results in multiple stages that combine lexical and semantic retrieval with embedding scorers and cross-encoder rerankers. Internal p99 latency fell from ~800ms to ~65ms on about 20% fewer serving machines while storing 2.5x more data per document, and it powers the new Fast Search API, which returns 95% of results within 230ms.

- **ITER: Interaction-Aware Retrieval for Agentic Search**, Aug 2026, [arxiv](https://arxiv.org/abs/2608.27912) · [code](https://github.com/ielab/ITER)
  A dense retriever for agent-based search that conditions on the main question, the agent's pre-search reasoning, and preceding sub-queries, rather than just the current query and results. Trained with trajectory-based signals where previously seen documents act as negatives, it gives an average relative improvement of 6.9% on InfoSeek-Eval and 15.4% on BrowseComp-Plus across multiple agent models.

- **3x Faster Search: Parallel Test-Time Scaling with Instructed-Retriever-1**, Jun 2026, [Databricks](https://www.databricks.com/blog/3x-faster-search-parallel-test-time-scaling-instructed-retriever-1)
  Introduces Instructed-Retriever-1, a single retrieval-specialized model that runs query generation (broadening search scope) and multi-pivot reranking (improving precision) in parallel instead of sequential agent reasoning, cutting search time by over 3x and halving answer generation time (~2s time-to-first-token) in Databricks' Knowledge Assistant. Trained on synthetic enterprise-style environments and served with FP8 quantization, speculative decoding, and a Mixture-of-Experts architecture, it matches Claude Sonnet 4.5 quality at much lower latency.

- **Beyond Semantic Similarity: Rethinking Retrieval for Agentic Search via Direct Corpus Interaction**, May 2026, [arxiv](https://arxiv.org/abs/2605.05242) · [code](https://github.com/DCI-Agent/DCI-Agent-Lite)
  Challenges the single-shot embedding-and-vector-index retrieval pipeline, proposing direct corpus interaction (DCI) where agents search raw corpora with general-purpose tools like grep and file operations instead of a fixed semantic retriever. Effective across BRIGHT and BEIR benchmarks, showing retrieval quality depends not just on an agent's reasoning ability but on the resolution of the interface it uses to access the corpus.

- **Rethinking Reasoning-Intensive Retrieval: Evaluating and Advancing Retrievers in Agentic Search Systems**, May 2026, [arxiv](https://arxiv.org/abs/2605.04018)
  Argues that reasoning-intensive retrievers should surface complementary evidence for multi-step agentic search rather than single-passage topical matches, and that BRIGHT's narrow gold sets and isolated evaluation miss this. Introduces BRIGHT-Pro, an expert-annotated benchmark with multi-aspect gold evidence evaluated under both static and agentic search protocols, and RTriever-Synth, an aspect-decomposed synthetic corpus with complementary positives and positive-conditioned hard negatives used to LoRA-tune Qwen3-Embedding-4B into RTriever-4B. Aspect-aware and agentic evaluation exposes retriever behaviors hidden by standard metrics, and RTriever-4B substantially improves over its base model (ACL 2026).

- **Learning to Retrieve from Agent Trajectories**, Mar 2026, [arxiv](https://arxiv.org/abs/2604.04949) · [code](https://github.com/Yuqi-Zhou/LRAT)
  Argues that retrieval models for agentic search should be trained directly on agent interaction data rather than human-centric signals. Introduces LRAT, which extracts training signals from agents' browsing actions and reasoning traces, improving evidence recall, task success, and efficiency across different agent architectures.

- **Instructed Retriever: Unlocking System-Level Reasoning in Search Agents**, Jan 2026, [Databricks](https://www.databricks.com/blog/instructed-retriever-unlocking-system-level-reasoning-search-agents)
  Proposes an architecture that propagates system specifications — instructions, examples, and index schema — through every stage of the search pipeline, letting agents follow complex instructions and reason across heterogeneous sources via query decomposition, relevance assessment, and metadata-to-filter translation. On the new StaRK-Instruct benchmark it achieves 35–50% higher recall than basic retrieval, and deployed in Databricks' Agent Bricks Knowledge Assistant it delivers 70%+ gains over a simple RAG baseline, with fine-tuned smaller models matching larger proprietary models.

- **Introducing Contextual Retrieval**, Sep 2024, [Anthropic](https://www.anthropic.com/engineering/contextual-retrieval) · [code](https://platform.claude.com/cookbook/capabilities-contextual-embeddings-guide)
  Fixes the loss of context when documents are split into chunks by having an LLM (Claude 3 Haiku) prepend a short, chunk-specific explanation (50-100 tokens) to each chunk before building both the embedding index (Contextual Embeddings) and the BM25 index (Contextual BM25). Together the two cut the top-20-chunk retrieval failure rate by 49% (5.7% → 2.9%), and adding a reranker brings the reduction to 67% (→ 1.9%). With prompt caching, the one-time cost is about $1.02 per million document tokens.

## Search Agents

- **How Web Time Travel Helps Post-Train Models in Forecasting**, Dec 2026, [Latent Space](https://latent.space/p/time-travel/)
  Surveys "point-in-time" web search APIs that only return pages that existed before a given date cutoff, so an agent can answer a time-bound question as if it were asked in the past and a grader can score its answer against what actually happened, producing reward signals for post-training forecasting agents. Covers Parallel's Lookback ($1 per 1K requests), Perplexity's Time Machine ($5 per 1K requests), Exa's Snapshot, and Epochal's Time Portal, and cites Perplexity's result that a model trained with Time Machine beat one trained with live search on held-out Polymarket questions, plus Mantic and Thinking Machines' forecasting agent post-trained on point-in-time data.

- **SearchJev: A Fast and Calibrated System-1 Model for Search Agents**, Oct 2026, [arxiv](https://arxiv.org/abs/2610.05107)
  A fast "System-1" model that makes a search agent's short decisions (relevance, evidence sufficiency, search actions) by directly scoring the allowed options instead of generating text, and passes uncertain cases to a slower "System-2" model that handles planning, query generation, and answer writing. Trained with Soft-Label Learning for Calibrated Decisions (SLCD) and evaluated on the new SearchDecision-Bench, which covers six decision types, it makes decisions 5.2-5.3x faster than same-size Qwen3.5 generative models and cuts calibration error by 41-74%; on BrowseComp-Plus the combined agent's search is 3.7-4.7x faster and answer accuracy rises from 45% to up to 54%.

- **R²-Searcher: Calibrating Retrieval and Reasoning Boundaries for Agentic Search**, Jun 2026, [arxiv](https://arxiv.org/abs/2606.28566)
  Targets the "retrieval-reasoning boundary shift" in multi-hop search agents, where they either retrieve incomplete evidence or reason over irrelevant parts of what they retrieve. R²-Searcher extracts precise facts from retrieved content guided by query-token semantics (subjects, actions, temporal markers, degree modifiers), adds a post-retrieval reflection step that corrects boundary deviations and writes better follow-up queries, and trains both end to end with R²PO, an RL algorithm using tree-based exploration of reasoning and reflection paths. It outperforms state-of-the-art agentic search methods in answer accuracy and retrieval-reasoning quality on seven multi-hop QA benchmarks.

- **Harness-1: Reinforcement Learning for Search Agents with State-Externalizing Harnesses**, Jun 2026, [arxiv](https://arxiv.org/abs/2606.02373) · [code](https://github.com/pat-jj/harness-1)
  Separates state management from policy decisions in search agents: a stateful harness handles bookkeeping (a candidate pool, importance-tagged curated set, evidence links, verification records, deduplicated observations, budget-aware context rendering) while a 20B RL-trained policy focuses on high-level decisions — what to search for, which documents matter, what to verify, when to stop. Across eight retrieval benchmarks it reaches 0.730 average curated recall, beating the next-best open search subagent by +11.4 points, with especially strong generalization on held-out transfer benchmarks.

- **Training SID-1 to Beat GPT-5 at Search with 1k+ QPS RL**, May 2026, [turbopuffer](https://turbopuffer.com/blog/reinforcement-learning-sid-ai)
  SID-1 is a search model that runs retrieval as a multi-turn loop: it picks among ANN vector search, BM25, metadata filters, regex, and glob, writes the queries, decides when to stop, and returns a ranked list of documents, so it can also serve as a search subagent for frontier models. It is trained with a modified synchronous GRPO (256 questions × 16 rollouts per step) on corpora of up to 10M+ records, with rewards for finding the right documents, ranking them well, and answering quickly; the speed reward teaches it to run searches in parallel (about 5 → 20 tool calls per turn over 3-4 turns), and turbopuffer absorbs bursts of 1k+ QPS during training. It reaches 0.77 recall (0.84 with 4x sampling) at about 5.5s and $0.62 per 1k questions, compared with 0.78 for GPT-5.1 (high) at 131s and $240, and roughly doubles the recall of vector-only and reranker pipelines.

- **How Search Quality Shapes RL Outcomes**, May 2026, [Exa](https://exa.ai/blog/rl-search-outcomes)
  Compares RL-trained search agents using Exa's search engine versus a Google SERP baseline with all else held constant, finding Exa-trained agents reach higher pass@k across benchmarks (often beating larger untrained 235B models) while needing 20% fewer tokens and 62% fewer search calls, because Exa surfaces correct answers 10.7% more often per call. The efficiency gains hold even when agents are evaluated with a different search backend at inference time, across MuSiQue, HotpotQA, and out-of-distribution benchmarks like SimpleQA, FRAMES, and 2WikiMultihopQA.

- **Chroma Context-1: Training a Self-Editing Search Agent**, Mar 2026, [Chroma](https://www.trychroma.com/research/context-1) · [code](https://github.com/chroma-core/context-1-data-gen)
  A 20B-parameter model trained as a specialized search subagent for multi-hop retrieval, ranking relevant documents from large corpora for a downstream reasoning model rather than answering questions itself. Its key idea is "self-editing context" — discarding irrelevant retrieved documents mid-search to stay within bounded context windows — trained via RL with synthetic tasks across web, finance, legal, and email domains, matching much larger frontier models while running up to 10x faster; model weights and the data generation pipeline are released publicly.

- **SID-1 Technical Report: Test-Time Compute for Retrieval**, Dec 2025, [SID](https://www.sid.ai/research/sid-1-technical-report)
  Replaces multi-model retrieval pipelines (prompted search tools plus rerankers) with a single model that iteratively searches and reads documents over a closed corpus and returns a ranked list of relevant document IDs rather than an answer. SID-1 is Qwen3-14B trained with RL only (no SFT), using Magistral's modified GRPO across per-corpus environments (general knowledge, finance, science, legal, email); it is rewarded on NDCG over the documents it returns and trained on public plus synthetic multi-hop questions, and it learns to issue parallel tool calls. On a 191-question benchmark it reaches 0.77 recall (0.84 when four rollouts are fused with reciprocal rank fusion), matching GPT-5.1 (high) at 0.78 while running about 20x faster and far cheaper, and roughly doubling the recall of vector-only and reranker pipelines.

- **Recursive Language Models**, Dec 2025, [arxiv](https://arxiv.org/abs/2512.24601) · [code](https://github.com/alexzhang13/rlm)
  Proposes an inference-time paradigm where long prompts are treated as an external environment that the LLM programmatically examines, decomposes, and recursively calls itself over, rather than feeding them directly into the context window. RLMs handle inputs up to two orders of magnitude beyond the model's context window and, on GPT-5, beat compaction by a median 26%, CodeAct with sub-calls by 130%, and Claude Code by 13% across four long-context tasks at comparable cost. A post-trained RLM-Qwen3-8B improves on its base model by 28.3% on average, approaching vanilla GPT-5 on three tasks.

- **Beneficial Reasoning Behaviors in Agentic Search and Effective Post-training to Obtain Them**, Oct 2025, [arxiv](https://arxiv.org/abs/2510.06534) · [code](https://github.com/cxcscmu/Behavior-Priming-for-Agentic-Search)
  Compares successful and failed agentic search trajectories with an LLM-based analysis pipeline and identifies four beneficial reasoning behaviors: Information Verification, Authority Evaluation, Adaptive Search, and Error Recovery. Proposes Behavior Priming, which first fine-tunes on trajectories that show these behaviors and then applies standard RL; on Qwen3-1.7B and Llama3.2-3B-Instruct it gives relative gains over direct RL of 37.2% on three web benchmarks and 6.2% on seven multi-hop QA benchmarks, and beats SFT-then-RL on outcome-correct trajectories. The behaviors matter more than outcome correctness during priming, and priming improves exploration (pass@8) and test-time scaling in search steps.

- **s3: You Don't Need That Much Data to Train a Search Agent via RL**, May 2025, [arxiv](https://arxiv.org/abs/2505.14146) · [code](https://github.com/pat-jj/s3)
  A model-agnostic RAG framework that decouples the searcher from the generator, training only the searcher via RL with a reward measuring improvement over baseline RAG performance rather than fine-tuning the whole LLM or optimizing retrieval metrics directly. Achieves superior results across multiple benchmarks using just 2,400 training samples — about 70x fewer than competing approaches.

- **Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning**, Mar 2025, [arxiv](https://arxiv.org/abs/2503.09516) · [code](https://github.com/PeterGriffinJin/Search-R1)
  Trains an LLM end-to-end with RL to interleave step-by-step reasoning with autonomously generated search queries against real-time retrieval, using retrieved-token masking for stable training and a simple outcome-based reward rather than process supervision. Supports multiple RL algorithms (PPO, GRPO, REINFORCE), backbone LLMs, and search engines, improving over comparable RAG baselines by 41% on Qwen2.5-7B and 20% on Qwen2.5-3B across seven QA datasets.

## Deep Research

- **Tongyi DeepResearch Technical Report**, Oct 2025, [arxiv](https://arxiv.org/abs/2510.24701) · [code](https://github.com/Alibaba-NLP/DeepResearch)
  Describes an agentic research model (~30.5B parameters, 3.3B active per inference step) trained via a fully-automated, human-label-free data pipeline with dedicated environments for each training stage. Achieves leading results on deep-research benchmarks including Humanity's Last Exam, BrowseComp, BrowseComp-ZH, and WebWalkerQA, with model and training framework released publicly.

## Evaluation Agentic Search

- **Q2D-Web: A Large-Scale Benchmark for Retrieval in Agentic RAG Systems**, Sep 2026, [arxiv](https://arxiv.org/abs/2609.08887)
  Introduces a 190M-document web corpus with 70k agentic search queries across ten languages, reformulated from real user queries to evaluate machine-written (rather than human-written) query reformulations. Benchmarking 13 retrievers shows model rankings stay consistent across judgment sets but diverge by domain, language, and query type, and the authors show subcorpus sampling via reciprocal rank fusion can approximate full-corpus evaluation while preserving ranking accuracy.

- **NEEDLE: The Benchmark Your Search Engine Can't Memorize**, Aug 2026, [Keenable](https://keenable.ai/blog/needle-the-benchmark-your-search-engine-can-t-memorize) · [code](https://github.com/keenableai/needle)
  A live, open-source benchmark comparing search engines on agent-style query patterns rather than human search behavior, covering News, Finance, Scholar, AgenticRare (obscure entities), and Legal categories. Query sets are continuously refreshed from real agent search logs and live sources like RSS feeds and Google Trends (hourly for News, daily for the rest) to prevent overfitting and memorization, with runs executed in public GitHub Actions and results published to a Hugging Face dataset.

- **Agentic Search in the Wild: Intents and Trajectory Dynamics from 14M+ Real Search Requests**, Jan 2026, [arxiv](https://arxiv.org/abs/2601.17617)
  A large-scale log analysis of 14.44M search requests in 3.97M sessions issued by external agentic clients to the open DeepResearchGym search API, with LLM-annotated session intents and step-wise query-reformulation labels, plus a new metric, Context-driven Term Adoption Rate (CTAR), which measures how often new query terms can be traced to previously retrieved evidence. Over 90% of multi-turn sessions take at most ten steps and 89% of inter-step gaps are under a minute; fact-seeking sessions grow increasingly repetitive while reasoning-oriented ones keep exploring, and on average 54% of newly introduced query terms appear in the accumulated evidence. The authors suggest repetition-aware stopping, intent-adaptive retrieval budgets, and cross-step context tracking, and release the anonymized logs on Hugging Face (SIGIR 2026).

## Related Companies

- **Brave**, [Brave Search API](https://brave.com/search/api/)
  Search API backed by Brave's own independent web index, commonly used as a web search tool for LLM agents.

- **Ceramic.ai**, [ceramic.ai](https://www.ceramic.ai/)
  Web search API built for LLMs and AI agents, priced per query over an index it says holds 40B+ pages.

- **Entire**, [entire.com](https://entire.com/)
  Git forge for agent-human collaboration whose Agentic Search queries code, commits, and agent sessions in one search.

- **Epochal**, [epochal.com](https://epochal.com/)
  Builds Time Portal, a point-in-time web environment (search, fetch, and sandbox APIs) that lets forecasting agents see the web as it existed at a past date.

- **Exa**, [exa.ai](https://exa.ai)
  Neural web search engine and API built for AI, with point-in-time search (Snapshot) and research on how search quality affects RL.

- **Keenable**, [keenable.ai](https://keenable.ai)
  Web search for AI agents; maintains the live NEEDLE search benchmark.

- **Linkup**, [linkup.so](https://www.linkup.so/)
  Web search API for AI agents with Search, Fetch, and Research endpoints that return raw context, sourced answers, or structured output.

- **Octen**, [octen.ai](https://octen.ai/)
  Search infrastructure for AI, including real-time web search APIs, embedding models, extraction, and deep-research products.

- **Parallel**, [parallel.ai](https://parallel.ai)
  Web search and research APIs designed for AI agents, including point-in-time search (Lookback).

- **Perplexity**, [perplexity.ai](https://www.perplexity.ai)
  AI answer engine that also offers Search and Context APIs, including point-in-time search (Time Machine).

- **SID**, [sid.ai](https://www.sid.ai)
  Builds retrieval models trained with RL for test-time search (SID-1).

- **Tavily**, [tavily.com](https://www.tavily.com)
  Search, extract, and crawl APIs designed for LLM agents and RAG.

## Contributing

Add new papers under the relevant topic section (create a new `##` section if none fits) using the format:

```
- **Title**, Month Year, [arxiv](link) · [code](repo-link)
  A 2-3 sentence summary.
```

If the paper has a public code/implementation repo, include a `[code](link)` link after the source link (omit it otherwise).

Within each section, entries are sorted by date descending (newest first).

Update the Table of Contents if you add a new section.

The Related Companies section uses a different format, sorted alphabetically:

```
- **Company**, [site-label](link)
  A one-sentence description of what they build for agentic search.
```
