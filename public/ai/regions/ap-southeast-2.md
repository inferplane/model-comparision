# Amazon Bedrock model comparison: ap-southeast-2

Generated 2026-12-13 from the AWS Price List, AWS Bedrock model cards, and Artificial Analysis. Interactive version: https://inferplane.github.io/model-comparision/ . This file lists the 117 models that can be invoked from **ap-southeast-2** by at least one method. Other regions: https://inferplane.github.io/model-comparision/ai/ . Per-region prices for every model: https://inferplane.github.io/model-comparision/ai/prices.csv . Full data: https://inferplane.github.io/model-comparision/data/models.json .

## How to read this

- Prices are USD per 1M tokens, Standard tier, text tokens only. "-" means not available or not published, not zero.
- Three ways to invoke a model: **In-region** (requests stay in ap-southeast-2; "mantle endpoint only" means only the OpenAI-compatible bedrock-mantle endpoint works, not bedrock-runtime), **Geo CRIS** (cross-Region inference inside a geography such as US or EU), **Global CRIS** (routed to any commercial Region).
- "Regional" price = In-region and Geo CRIS (AWS prices them the same here). "Global" price = Global CRIS, usually about 10% cheaper.
- "yes?" means availability is inferred (no AWS model card matched), not confirmed.
- Long-context: when a prompt exceeds the threshold (e.g. >272K tokens) the whole request is billed at the long-context price instead.
- Intelligence / Coding Index are Artificial Analysis indices (higher is better); tok/s is median output speed. An individual metric can be unpublished even when other measurements exist for a model. Verified public metrics lists fields supplemented or refreshed from the same variant's public page, with source and verification date; these override that field's retained snapshot date. Fresh API values take priority. Field-level provenance is also available in models.json.
- Retained benchmark snapshot gives the date of previously sourced measurements kept when no new matching API measurement was available for this build. These are historical measurements; an actual API measurement replaces them. "-" means no retained snapshot.
- SciCode (%) is a separate scientific-programming pass rate, not Coding Index. Missing Coding Index values remain unavailable in this connected dataset and are never inferred from SciCode.
- In-region and Geo prices differ by Region; Global CRIS prices are the same in every commercial Region (except Amazon Nova).
- 4:1 blended price = (4 x input + output) / 5, ignoring caching.
- Model ID is the bare Bedrock id for In-region calls; Geo CRIS prepends the geography (e.g. us.), Global CRIS prepends global.
- ZDR = zero data retention by default. Not ZDR: OpenAI models other than gpt-oss-120b/20b and GPT OSS Safeguard 120B/20B (ZDR is an option requested through the AWS account team, approved per model version, so a new version needs a new request; without approval the default policy applies) and Claude Fable 5 / 5.1 (all traffic kept up to 30 days; ZDR only for Enterprise Frontier Safeguards customers through 2026-12-31). Source: AWS Bedrock abuse detection page. Every other model keeps its previous policy (ZDR).

## Highest Intelligence Index available in ap-southeast-2

- Claude Fable 5.2 (Anthropic): Intelligence 65.0, cheapest 4:1 blended $14.40 per 1M tokens
- OpenAI GPT-6.3 Astra (OpenAI): Intelligence 64.0, cheapest 4:1 blended $14.40 per 1M tokens
- OpenAI GPT-6.2 Astra (OpenAI): Intelligence 62.0, cheapest 4:1 blended $14.40 per 1M tokens
- Claude Opus 5.5 (Anthropic): Intelligence 59.0, cheapest 4:1 blended $7.20 per 1M tokens
- OpenAI GPT-6 Astra (OpenAI): Intelligence 57.0, cheapest 4:1 blended $58.00 per 1M tokens
- OpenAI GPT-6.2 Sol (OpenAI): Intelligence 57.0, cheapest 4:1 blended $3.60 per 1M tokens
- Claude Sonnet 5.5 (Anthropic): Intelligence 55.0, cheapest 4:1 blended $3.60 per 1M tokens
- OpenAI GPT-6.1 Sol (OpenAI): Intelligence 55.0, cheapest 4:1 blended $13.60 per 1M tokens
- OpenAI GPT-6.1 Terra (OpenAI): Intelligence 51.0, cheapest 4:1 blended $1.80 per 1M tokens
- Claude Fable 5.1 (Anthropic): Intelligence 49.0, cheapest 4:1 blended $18.00 per 1M tokens
- Kimi K3.1 (Moonshot AI): Intelligence 47.0, cheapest 4:1 blended $7.20 per 1M tokens
- Claude Opus 5 (Anthropic): Intelligence 44.0, cheapest 4:1 blended $9.00 per 1M tokens

## Cost/performance frontier in ap-southeast-2

No other model here is both cheaper and higher scoring than these (sorted by price):

- Gemma 3 4B (Google): Intelligence 4.8, cheapest 4:1 blended $0.04944 per 1M tokens
- Claude Haiku 5.5 (Anthropic): Intelligence 37.0, cheapest 4:1 blended $0.18 per 1M tokens
- OpenAI GPT-6.1 Terra (OpenAI): Intelligence 51.0, cheapest 4:1 blended $1.80 per 1M tokens
- OpenAI GPT-6.2 Sol (OpenAI): Intelligence 57.0, cheapest 4:1 blended $3.60 per 1M tokens
- Claude Opus 5.5 (Anthropic): Intelligence 59.0, cheapest 4:1 blended $7.20 per 1M tokens
- Claude Fable 5.2 (Anthropic): Intelligence 65.0, cheapest 4:1 blended $14.40 per 1M tokens

## All models

| Model | Provider | Model ID | ZDR | In-region | Geo CRIS | Global CRIS | Context | Max out | Intelligence | Coding Index | SciCode (%) | tok/s | Retained benchmark snapshot | Verified public metrics | Regional in/out | Regional cache read/write | Global in/out | Global cache read/write | Long-context (regional in/out) | EOL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Jamba-Instruct | AI21 Labs | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| Jurassic-2 Mid | AI21 Labs | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| Jurassic-2 Ultra | AI21 Labs | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| Amazon Ergo 1.0 | Amazon | amazon.ergo-1.0 | yes | no | no | yes | 1M | 128K | - | - | - | - | - | - | $1.10 / $3.30 | $0.033 / $1.375 | $1.00 / $3.00 | $0.03 / $1.25 | - | - |
| Nova 2.0 Lite | Amazon | amazon.nova-2-lite-v1:0 | yes | no | no | yes | 1M | 64K | - | - | - | 168 | 2026-12-10 | - | - | - | $0.32 / $2.63 | $0.08 / $0.00 | - | - |
| Nova 2.0 Omni | Amazon | - | yes | yes? | yes? | yes? | 미확인 | 미확인 | 8.2 | - | - | - | 2026-11-10 | - | - | - | $0.30 / $2.60 | - | - | - |
| Nova 2.0 Pro | Amazon | - | yes | yes? | yes? | yes? | 미확인 | 미확인 | - | - | - | 116 | 2026-12-10 | - | - | - | $1.31 / $10.51 | - | - | - |
| Nova Lite | Amazon | amazon.nova-lite-v1:0 | yes | yes | yes | no | 300K | 10K | - | - | - | 173 | 2026-12-10 | - | $0.063 / $0.252 | $0.01575 / - | - | - | - | No sooner than 12/4/2025 |
| Nova Micro | Amazon | amazon.nova-micro-v1:0 | yes | yes | yes | no | 128K | 10K | - | - | - | 279 | 2026-12-10 | - | $0.037 / $0.148 | $0.00925 / - | - | - | - | No sooner than 12/4/2025 |
| Nova Premier | Amazon | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| Nova Pro | Amazon | amazon.nova-pro-v1:0 | yes | yes | yes | no | 300K | 10K | - | - | - | 125 | 2026-12-10 | - | $0.84 / $3.36 | $0.21 / - | - | - | - | No sooner than 12/4/2025 |
| Nova Pro Latency Optimized | Amazon | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | 125 | 2026-12-10 | - | - | - | - | - | - | - |
| Nova Sonic | Amazon | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| Nova Sonic 2.0 | Amazon | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| Claude | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| Claude (100K) | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| Claude 2.0 | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | 5.5 | 12.9 | - | - | 2026-11-10 | - | - | - | - | - | - | - |
| Claude 2.1 | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | 5.6 | 14.0 | - | - | 2026-11-10 | - | - | - | - | - | - | - |
| Claude 3 Haiku | Anthropic | anthropic.claude-3-haiku-20240307-v1:0 | yes | yes | yes | no | 200K | 4K | 5.6 | - | - | - | 2026-11-10 | - | $0.25 / $1.25 | - | - | - | - | 2026-07-30 |
| Claude 3 Opus | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | 8.7 | 19.5 | - | - | 2026-11-10 | - | - | - | - | - | - | - |
| Claude 3 Sonnet | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | 5.9 | - | - | - | 2026-11-10 | - | $3.00 / $15.00 | - | - | - | - | - |
| Claude 3.5 Haiku | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | 8.9 | 15.9 | - | - | 2026-11-10 | - | - | - | - | - | - | - |
| Claude 3.5 Sonnet | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | 7.2 | 26.0 | - | - | 2026-11-10 | - | $3.00 / $15.00 | - | - | - | - | - |
| Claude 3.5 Sonnet v2 | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | 7.9 | 30.2 | - | - | 2026-11-10 | - | $3.00 / $15.00 | - | - | - | - | - |
| Claude 3.7 Sonnet | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | 15.3 | - | - | - | 2026-11-10 | - | $3.00 / $15.00 | $0.30 / $3.75 | - | - | - | - |
| Claude Fable 5 | Anthropic | anthropic.claude-fable-5 | no | no | no | yes | 1M | 128K | - | - | - | 65 | 2026-12-10 | - | $11.00 / $55.00 | $1.10 / $13.75 | $10.00 / $50.00 | $1.00 / $12.50 | - | - |
| Claude Fable 5.1 | Anthropic | anthropic.claude-fable-5-1 | no | no | no | yes | 1M | 128K | 49.0 | - | - | - | - | - | - | - | $10.00 / $50.00 | $0.25 / $12.50 | - | - |
| Claude Fable 5.2 | Anthropic | anthropic.claude-fable-5-2 | no | no | no | yes | 1M | 128K | 65.0 | - | - | - | - | - | - | - | $8.00 / $40.00 | $0.20 / $10.00 | - | - |
| Claude Haiku 4.5 | Anthropic | anthropic.claude-haiku-4-5 | yes | no | yes | yes | 200K | 64K | - | - | - | 81 | 2026-12-10 | - | $1.10 / $5.50 | $0.11 / $1.375 | $1.00 / $5.00 | $0.10 / $1.25 | - | - |
| Claude Haiku 5.5 | Anthropic | anthropic.claude-haiku-5-5 | yes | no | yes | yes | 1M | 128K | 37.0 | - | - | - | - | - | $0.11 / $0.55 | $0.011 / $0.1375 | $0.10 / $0.50 | $0.01 / $0.125 | >100K $0.55 / $2.75 | - |
| Claude Instant | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | 5.0 | 7.8 | - | - | 2026-11-10 | - | - | - | - | - | - | - |
| Claude Instant (100K) | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | 5.0 | 7.8 | - | - | 2026-11-10 | - | - | - | - | - | - | - |
| Claude Mythos 5.1 | Anthropic | anthropic.claude-mythos-5-1 | yes | no | no | yes | 1M | 128K | - | - | - | - | - | - | - | - | $10.00 / $50.00 | $0.25 / $12.50 | - | - |
| Claude Mythos 5.2 | Anthropic | anthropic.claude-mythos-5-2 | yes | no | no | yes | 1M | 128K | - | - | - | - | - | - | - | - | $8.00 / $40.00 | $0.20 / $10.00 | - | - |
| Claude Mythos Preview | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| Claude Opus 4 | Anthropic | - | yes | yes? | yes? | no | 미확인 | 미확인 | 16.6 | - | - | - | 2026-11-10 | - | - | - | - | - | - | - |
| Claude Opus 4.5 | Anthropic | anthropic.claude-opus-4-5-20251101-v1:0 | yes | no | no | yes | 200K | 64K | - | - | - | 47 | 2026-12-10 | - | - | - | - | - | - | 2027-05-23 |
| Claude Opus 4.6 | Anthropic | anthropic.claude-opus-4-6-v1 | yes | no | yes | yes | 1M | 128K | - | - | - | 37 | 2026-12-10 | - | $5.50 / $27.50 | $0.55 / $6.875 | $5.00 / $25.00 | $0.50 / $6.25 | - | - |
| Claude Opus 4.7 | Anthropic | anthropic.claude-opus-4-7 | yes | no | yes | yes | 1M | 128K | - | - | - | 49 | 2026-12-10 | - | $5.50 / $27.50 | $0.55 / $6.875 | $5.00 / $25.00 | $0.50 / $6.25 | - | - |
| Claude Opus 4.8 | Anthropic | anthropic.claude-opus-4-8 | yes | no | yes | yes | 1M | 128K | - | - | - | 55 | 2026-12-10 | - | $5.50 / $27.50 | $0.55 / $6.875 | $5.00 / $25.00 | $0.50 / $6.25 | - | - |
| Claude Opus 5 | Anthropic | anthropic.claude-opus-5 | yes | no | yes | yes | 1M | 128K | 44.0 | - | 56.4 | 81 | - | gpqa, hle, scicode, outputTokensPerSecond, timeToFirstTokenSeconds: 2026-11-10 (https://artificialanalysis.ai/models/claude-opus-5) | $5.50 / $27.50 | $0.55 / $6.875 | $5.00 / $25.00 | $0.50 / $6.25 | - | - |
| Claude Opus 5.5 | Anthropic | anthropic.claude-opus-5-5 | yes | no | yes | yes | 1M | 128K | 59.0 | - | - | - | - | - | $4.40 / $22.00 | $0.22 / $5.50 | $4.00 / $20.00 | $0.20 / $5.00 | - | - |
| Claude Sonnet 4 | Anthropic | anthropic.claude-sonnet-4-20250514-v1:0 | yes | no | yes | no | 200K | 64K | 16.6 | - | - | - | 2026-11-10 | - | $3.00 / $15.00 | $0.30 / $3.75 | - | - | - | 2026-10-14 |
| Claude Sonnet 4.5 | Anthropic | anthropic.claude-sonnet-4-5-20250929-v1:0 | yes | no | yes | yes | 200K | 64K | - | - | - | 59 | 2026-12-10 | - | $3.30 / $16.50 | $0.33 / $4.125 | $3.00 / $15.00 | $0.30 / $3.75 | - | 2027-04-08 |
| Claude Sonnet 4.6 | Anthropic | anthropic.claude-sonnet-4-6 | yes | no | yes | yes | 1M | 64K | - | - | - | 42 | 2026-12-10 | - | $3.30 / $16.50 | $0.33 / $4.125 | $3.00 / $15.00 | $0.30 / $3.75 | - | - |
| Claude Sonnet 5 | Anthropic | anthropic.claude-sonnet-5 | yes | no | yes | yes | 1M | 128K | - | - | - | 77 | 2026-12-10 | - | $2.20 / $11.00 | $0.22 / $2.75 | $2.00 / $10.00 | $0.20 / $2.50 | - | - |
| Claude Sonnet 5.5 | Anthropic | anthropic.claude-sonnet-5-5 | yes | no | yes | yes | 1M | 128K | 55.0 | - | - | - | - | - | $2.20 / $11.00 | $0.11 / $2.75 | $2.00 / $10.00 | $0.10 / $2.50 | - | - |
| Cohere Embed 3 Model - English | Cohere | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | $0.10 / - | - | - | - | - | - |
| Cohere Embed 4 Model | Cohere | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | $0.12 / - | - | - | - | - | - |
| Cohere Embed Model 3 - Multilingual | Cohere | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | $0.10 / - | - | - | - | - | - |
| Cohere Generate Model - Command | Cohere | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| Cohere Generate Model - Command-Light | Cohere | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| DeepSeek V3.1 | DeepSeek | deepseek.v3-v1:0 | yes | yes | no | no | 128K | 8K | - | - | - | 104 | 2026-12-10 | - | $0.5974 / $1.73 | - | - | - | - | March 30, 2027 |
| DeepSeek v3.2 | DeepSeek | deepseek.v3.2 | yes | yes | no | no | 164K | 8K | 16.0 | - | - | - | 2026-11-10 | - | $0.64 / $1.91 | - | - | - | - | - |
| Gemma 3 12B | Google | google.gemma-3-12b-it | yes | yes | no | no | 128K | 8K | 3.8 | 5.8 | 16.4 | - | 2026-11-10 | - | $0.0927 / $0.2987 | - | - | - | - | March 30, 2027 |
| Gemma 3 27B | Google | google.gemma-3-27b-it | yes | yes | no | no | 128K | 8K | 4.9 | 10.1 | 23.3 | - | 2026-11-10 | - | $0.2369 / $0.3914 | - | - | - | - | March 30, 2027 |
| Gemma 3 4B | Google | google.gemma-3-4b-it | yes | yes | no | no | 128K | 8K | 4.8 | 2.7 | - | - | 2026-11-10 | - | $0.0412 / $0.0824 | - | - | - | - | March 30, 2027 |
| Llama 3.1 405B Latency Optimized | Meta | - | yes | yes? | yes? | no | 미확인 | 미확인 | 7.3 | - | - | - | 2026-11-10 | - | - | - | - | - | - | - |
| Llama 3.1 70B Latency Optimized | Meta | - | yes | yes? | yes? | no | 미확인 | 미확인 | - | - | - | 18 | 2026-11-19 | - | - | - | - | - | - | - |
| Meta Llama 2 Chat 13B | Meta | - | yes | yes? | yes? | no | 미확인 | 미확인 | 5.3 | - | - | - | 2026-11-10 | - | - | - | - | - | - | - |
| Meta Llama 2 Chat 70B | Meta | - | yes | yes? | yes? | no | 미확인 | 미확인 | 5.3 | - | - | - | 2026-11-10 | - | - | - | - | - | - | - |
| Minimax M2 | MiniMax | minimax.minimax-m2 | yes | yes | no | no | 1M | 8K | - | - | - | 129 | 2026-12-10 | - | $0.309 / $1.236 | - | - | - | - | March 30, 2027 |
| Minimax M2.1 | MiniMax | minimax.minimax-m2.1 | yes | yes | no | no | 196K | 8K | - | - | - | 57 | 2026-11-12 | - | $0.31 / $1.24 | - | - | - | - | March 30, 2027 |
| MiniMax M2.5 | MiniMax | minimax.minimax-m2.5 | yes | yes | no | no | 196K | 8K | - | - | - | 62 | 2026-12-10 | - | $0.31 / $1.24 | - | - | - | - | - |
| Devstral | Mistral | mistral.devstral-2-123b | yes | yes | no | no | 256K | 32K | 9.0 | - | - | - | 2026-11-10 | - | $0.41 / $2.06 | - | - | - | - | March 30, 2027 |
| Magistral Small 1.2 | Mistral | mistral.magistral-small-2509 | yes | yes | no | no | 128K | 40K | - | - | - | 108 | 2026-12-10 | - | $0.515 / $1.545 | - | - | - | - | - |
| Ministral 14B 3.0 | Mistral | mistral.ministral-3-14b-instruct | yes | yes | no | no | 128K | 8K | - | - | - | 68 | 2026-12-10 | - | $0.206 / $0.206 | - | - | - | - | April 25, 2027 |
| Ministral 3B 3.0 | Mistral | mistral.ministral-3-3b-instruct | yes | yes | no | no | 128K | 8K | - | - | - | 261 | 2026-12-10 | - | $0.103 / $0.103 | - | - | - | - | April 25, 2027 |
| Ministral 8B 3.0 | Mistral | mistral.ministral-3-8b-instruct | yes | yes | no | no | 128K | 8K | - | - | - | 103 | 2026-12-10 | - | $0.1545 / $0.1545 | - | - | - | - | April 25, 2027 |
| Mistral 7B | Mistral | mistral.mistral-7b-instruct-v0:2 | yes | yes | no | no | 32K | 4K | 5.0 | - | - | - | 2026-11-10 | - | $0.20 / $0.26 | - | - | - | - | March 30, 2027 |
| Mistral Large | Mistral | mistral.mistral-large-2402-v1:0 | yes | yes | no | no | 32K | 4K | 5.8 | - | - | - | 2026-11-10 | - | $5.20 / $15.60 | - | - | - | - | No sooner than 4/3/2025 |
| Mistral Large 2407 | Mistral | - | yes | yes? | yes? | no | 미확인 | 미확인 | 6.8 | - | - | - | 2026-11-10 | - | - | - | - | - | - | - |
| Mistral Large 3 | Mistral | mistral.mistral-large-3-675b-instruct | yes | yes | no | no | 256K | 32K | - | - | - | 86 | 2026-12-10 | - | $0.515 / $1.545 | - | - | - | - | - |
| Mixtral 8x7B | Mistral | mistral.mixtral-8x7b-instruct-v0:1 | yes | yes | no | no | 32K | 4K | - | - | - | 27 | 2026-12-10 | - | $0.59 / $0.91 | - | - | - | - | March 30, 2027 |
| Voxtral Mini 1.0 | Mistral | mistral.voxtral-mini-3b-2507 | yes | yes | no | no | 32K | 4K | - | - | - | - | - | - | $0.0412 / $0.0412 | - | - | - | - | March 30, 2027 |
| Voxtral Small 1.0 | Mistral | mistral.voxtral-small-24b-2507 | yes | yes | no | no | 32K | 8K | - | - | - | - | - | - | $0.103 / $0.309 | - | - | - | - | March 30, 2027 |
| Kimi K2 Thinking | Moonshot AI | moonshot.kimi-k2-thinking | yes | yes | no | no | 256K | 16K | - | - | - | 123 | 2026-12-10 | - | $0.618 / $2.575 | - | - | - | - | March 30, 2027 |
| Kimi K2.5 | Moonshot AI | moonshotai.kimi-k2.5 | yes | yes | no | no | 256K | 16K | - | - | - | 68 | 2026-12-10 | - | $0.62 / $3.09 | - | - | - | - | April 25, 2027 |
| Kimi K3 | Moonshot AI | moonshotai.kimi-k3 | yes | no | no | yes | 1M | 128K | - | - | - | 57 | 2026-12-10 | - | $3.30 / $16.50 | $0.33 / $4.125 | $3.00 / $15.00 | $0.30 / $3.75 | - | - |
| Kimi K3.1 [price: manual] | Moonshot AI | moonshotai.kimi-k3.1 | yes | no | no | yes | 1M | 1.05M | 47.0 | - | - | - | - | - | - | - | $4.00 / $20.00 | $0.20 / $5.00 | - | - |
| Nemotron Nano 3 30B | NVIDIA | nvidia.nemotron-nano-3-30b | yes | yes | no | no | 256K | 8K | - | - | - | 314 | 2026-12-10 | - | $0.0618 / $0.2472 | - | - | - | - | - |
| NVIDIA Nemotron 3 Super 120B A12B | NVIDIA | nvidia.nemotron-super-3-120b | yes | yes | no | no | 256K | 32K | - | - | - | 219 | 2026-12-10 | - | $0.15 / $0.67 | - | - | - | - | - |
| NVIDIA Nemotron Nano 2 | NVIDIA | nvidia.nemotron-nano-9b-v2 | yes | yes | no | no | 128K | 8K | - | - | - | - | - | - | $0.0618 / $0.2369 | - | - | - | - | March 30, 2027 |
| NVIDIA Nemotron Nano 2 VL | NVIDIA | nvidia.nemotron-nano-12b-v2 | yes | yes | no | no | 128K | 8K | 7.5 | - | - | - | 2026-11-10 | - | $0.206 / $0.618 | - | - | - | - | March 30, 2027 |
| GPT OSS Safeguard 120B | OpenAI | openai.gpt-oss-safeguard-120b | yes | yes | no | no | 128K | 16K | - | - | - | - | - | - | $0.1545 / $0.618 | - | - | - | - | - |
| GPT OSS Safeguard 20B | OpenAI | openai.gpt-oss-safeguard-20b | yes | yes | no | no | 128K | 16K | - | - | - | - | - | - | $0.0721 / $0.206 | - | - | - | - | - |
| GPT-5.6 Luna | OpenAI | openai.gpt-5.6-luna | no | no | no | yes | 1.05M | 128K | 24.0 | - | - | - | - | - | - | - | $0.20 / $1.20 | $0.02 / $0.25 | >272K global $0.40 / $1.80 | - |
| GPT-5.6 Terra | OpenAI | openai.gpt-5.6-terra | no | no | no | yes | 1.05M | 128K | 32.0 | - | - | - | - | - | - | - | $2.00 / $12.00 | $0.20 / $2.50 | >272K global $4.00 / $18.00 | - |
| gpt-oss-120b | OpenAI | openai.gpt-oss-120b-1:0 | yes | yes | no | no | 128K | 16K | 4.0 | - | - | - | - | - | $0.1545 / $0.618 | - | - | - | - | - |
| gpt-oss-20b | OpenAI | openai.gpt-oss-20b | yes | yes | no | no | 128K | 16K | - | - | - | 147 | 2026-12-10 | - | $0.0721 / $0.309 | - | - | - | - | - |
| OpenAI Daybreak Blue: GPT-6 Luna | OpenAI | openai.gpt-daybreak-blue-6-luna | no | no | no | yes | 1.05M | 128K | - | - | - | - | - | - | - | - | $0.10 / $0.50 | $0.01 / $0.125 | >? global $0.20 / $0.75 | - |
| OpenAI Daybreak Blue: GPT-6 Sol | OpenAI | openai.gpt-daybreak-blue-6-sol | no | no | no | yes | 1.05M | 128K | - | - | - | - | - | - | - | - | $2.00 / $10.00 | $0.20 / $2.50 | >? global $4.00 / $15.00 | - |
| OpenAI Daybreak Red: GPT-6 Cyber | OpenAI | openai.gpt-6-cyber | no | no | no | yes | 1.05M | 128K | - | - | - | - | - | - | - | - | $20.00 / $100 | $2.00 / $25.00 | >? global $40.00 / $150 | - |
| OpenAI GPT-5.6 Sol | OpenAI | openai.gpt-5.6-sol | no | no | no | yes | 1.05M | 128K | - | - | - | 121 | 2026-12-10 | - | - | - | $5.00 / $30.00 | $0.50 / $6.25 | >272K global $10.00 / $45.00 | - |
| OpenAI GPT-6 Astra | OpenAI | openai.gpt-6-astra | no | no | no | yes | 1.05M | 128K | 57.0 | - | - | - | - | - | - | - | $60.00 / $50.00 | $1.00 / $75.00 | >272K global $20.00 / $450 | - |
| OpenAI GPT-6 Luna | OpenAI | openai.gpt-6-luna | no | no | no | yes | 1.05M | 128K | 28.0 | - | - | - | - | - | - | - | $0.10 / $0.50 | $0.01 / $0.125 | >272K global $0.20 / $0.75 | - |
| OpenAI GPT-6 Sol | OpenAI | openai.gpt-6-sol | no | no | no | yes | 1.05M | 128K | 44.0 | - | - | - | - | - | - | - | $2.00 / $10.00 | $0.20 / $2.50 | >272K global $4.00 / $15.00 | - |
| OpenAI GPT-6.1 Sol | OpenAI | openai.gpt-6.1-sol | no | no | no | yes | 1M | 131K | 55.0 | - | 54.2 | 63 | - | hle, scicode, outputTokensPerSecond: 2026-10-11 (https://artificialanalysis.ai/models/gpt-6-1-sol) | - | - | $2.00 / $60.00 | $0.10 / $15.00 | >272K global $4.00 / $90.00 | - |
| OpenAI GPT-6.1 Terra | OpenAI | openai.gpt-6.1-terra | no | no | no | yes | 1.05M | 128K | 51.0 | - | - | - | - | - | - | - | $1.00 / $5.00 | $0.05 / $1.25 | >272K global $2.00 / $7.50 | - |
| OpenAI GPT-6.2 Astra | OpenAI | openai.gpt-6.2-astra | no | no | no | yes | 1.05M | 128K | 62.0 | - | - | - | - | - | - | - | $8.00 / $40.00 | $0.40 / $10.00 | >272K global $48.00 / $180 | - |
| OpenAI GPT-6.2 Sol | OpenAI | openai.gpt-6.2-sol | no | no | no | yes | 1.05M | 128K | 57.0 | - | - | - | - | - | - | - | $2.00 / $10.00 | $0.10 / $2.50 | >272K global $4.00 / $15.00 | - |
| OpenAI GPT-6.3 Astra | OpenAI | openai.gpt-6.3-astra | no | yes? | yes? | yes? | 1.05M | 128K | 64.0 | - | - | - | - | - | - | - | $8.00 / $40.00 | $0.40 / $10.00 | >272K global $16.00 / $60.00 | - |
| Qwen3 235B A22B 2507 | Qwen | qwen.qwen3-235b-a22b-2507-v1:0 | yes | yes | no | no | 256K | 8K | - | - | - | 55 | 2026-12-10 | - | $0.2266 / $0.9064 | - | - | - | - | - |
| Qwen3 32B | Qwen | qwen.qwen3-32b-v1:0 | yes | yes | no | no | 32K | 8K | - | - | - | 28 | 2026-12-10 | - | $0.1545 / $0.618 | - | - | - | - | - |
| Qwen3 Coder 30B A3B | Qwen | qwen.qwen3-coder-30b-a3b-v1:0 | yes | yes | no | no | 256K | 16K | - | - | - | 215 | 2026-12-10 | - | $0.1545 / $0.618 | - | - | - | - | March 30, 2027 |
| Qwen3 Coder 480B A35B | Qwen | qwen.qwen3-coder-480b-a35b-v1:0 | yes | yes | no | no | 256K | 16K | - | - | - | 103 | 2026-12-10 | - | $0.4635 / $1.854 | - | - | - | - | March 30, 2027 |
| Qwen3 Coder Next | Qwen | qwen.qwen3-coder-next | yes | yes | no | no | 256K | 16K | - | - | - | 71 | 2026-12-10 | - | $0.52 / $1.24 | - | - | - | - | - |
| Qwen3 VL 235B A22B | Qwen | qwen.qwen3-vl-235b-a22b | yes | yes | no | no | 256K | 8K | 13.4 | - | - | - | 2026-11-10 | - | $0.5459 / $2.74 | - | - | - | - | - |
| qwen3-next-80b-a3b | Qwen | qwen.qwen3-next-80b-a3b | yes | yes | no | no | 256K | 8K | - | - | - | 171 | 2026-12-10 | - | $0.1442 / $1.236 | - | - | - | - | - |
| TwelveLabs Pegasus 1.2 | TwelveLabs | - | yes | yes? | yes? | yes? | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - | - | - | - |
| TwelveLabs Pegasus 1.5 | TwelveLabs | - | yes | yes? | yes? | yes? | 미확인 | 미확인 | - | - | - | - | - | - | - | - | - / $7.50 | - | - | - |
| Grok 4.6 | xAI | xai.grok-4.6 | yes | no | no | yes | 500K | 500K | - | - | - | 84 | 2026-12-10 | - | $2.20 / $6.60 | $0.55 / - | $2.00 / $6.00 | $0.50 / - | - | - |
| Grok 4.7 | xAI | xai.grok-4.7 | yes | no | no | yes | 524K | 524288M | 35.0 | - | - | - | - | - | $2.20 / $6.60 | $0.55 / - | $2.00 / $6.00 | $0.50 / - | - | - |
| GLM 4.7 | Z AI | zai.glm-4.7 | yes | yes | no | no | 203K | 128K | - | - | - | 77 | 2026-12-10 | - | $0.62 / $2.27 | - | - | - | - | March 30, 2027 |
| GLM 4.7 Flash | Z AI | zai.glm-4.7-flash | yes | yes | no | no | 203K | 128K | - | - | - | 78 | 2026-12-10 | - | $0.07 / $0.41 | - | - | - | - | March 30, 2027 |
| GLM 5 | Z AI | zai.glm-5 | yes | yes | no | no | 200K | 128K | - | - | - | 76 | 2026-12-10 | - | $1.03 / $3.30 | - | - | - | - | April 25, 2027 |
| GLM 5.3 [price: manual] | Z AI | zai.glm-5.3 | yes | no | no | yes | 1M | 128K | 32.0 | - | - | - | - | - | - | - | $1.68 / $5.28 | $0.312 / $2.10 | - | - |
