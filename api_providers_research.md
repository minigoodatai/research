# Groq API vs OpenRouter Free Tier Research

**Date:** May 6, 2026  
**Purpose:** Comprehensive comparison of free-tier LLM API providers

---

## GROQ API

### Overview
Groq is an AI inference company with its own LPU (Language Processing Unit) hardware, offering extremely fast inference speeds. Their free tier is notably generous with no credit card required.

### Free Tier Details

| Limit Type | Value |
|------------|-------|
| **Requests per Minute (RPM)** | 30 |
| **Requests per Day (RPD)** | 14,400 (for llama-3.1-8b-instant), 1,000 (for llama-3.3-70b-versatile) |
| **Tokens per Minute (TPM)** | ~7,000 tokens/min (varies by model) |
| **Tokens per Day** | ~40,000 tokens/min reported |
| **Credit Card Required?** | No |

### Available Models (Free Tier)

| Model | Context Window | Best Use Case |
|-------|----------------|---------------|
| `llama-3.1-8b-instant` | 8K | Fast, lightweight tasks |
| `llama-3.3-70b-versatile` | 8K | General purpose, good balance |
| `mixtral-8x7b-32768` | 32K | Balanced reasoning |
| `gemma-7b-it` | 8K | Instruction following |
| `deepseek-r1-distill-70b` | 32K | Reasoning chain-of-thought |

### Rate Limits (Verified from Live API)

```
x-ratelimit-limit-requests: 1000
x-ratelimit-limit-tokens: 12000
x-ratelimit-remaining-requests: 999
x-ratelimit-remaining-tokens: 11958
x-ratelimit-reset-requests: 1m26.4s
x-ratelimit-reset-tokens: 210ms
```

### Throughput / Speed
- **Speed:** 500+ tokens/second (fastest available due to LPU hardware)
- **Time to First Token (TTFT):** Typically <100ms
- **Advantage:** Best-in-class latency

### Pricing (Beyond Free Tier)

| Model | Input $/M tokens | Output $/M tokens |
|-------|------------------|-------------------|
| llama-3.1-8b-instant | $0.05 | $0.08 |
| llama-3.3-70b-versatile | $0.59 | $0.79 |
| mixtral-8x7b | $0.24 | $0.24 |
| gemma-7b | $0.10 | $0.10 |

### Pros

| ✅ Pros |
|---------|
| No credit card required |
| Extremely fast inference (500+ tok/s) |
| Generous free tier (14,400 requests/day for smaller models) |
| OpenAI-compatible API |
| Good model selection (Llama, Mixtral, Gemma, DeepSeek R1) |
| Simple rate limits (RPM/RPD) |
| High throughput on free tier |

### Cons

| ❌ Cons |
|---------|
| 413 errors can occur with small prompts due to token budget overflow |
| No model customization/fine-tuning |
| Limited to specific models on free tier |
| Rate limits can be hit with sustained usage |

### Best Use Cases

1. **Production applications requiring low latency** - Groq's speed is unmatched
2. **Development/testing** - Generous free tier for building apps
3. **Chatbots and real-time applications** - Fast response times
4. **Batch processing** - High throughput for non-time-critical tasks
5. **Fallback for other providers** - Use as backup when other free tiers are exhausted

---

## OPENROUTER

### Overview
OpenRouter is an aggregator/proxy service that provides access to 100+ models from multiple providers through a single unified API. It acts as a middleware, routing requests to upstream providers (Groq, Cerebras, DeepSeek, etc.).

### Free Tier Mechanics

OpenRouter's free tier works differently than direct providers:

| Aspect | Details |
|--------|---------|
| **Free Credits** | $1-5 in free credits on signup (varies by promotion) |
| **Free Models** | Select models marked with `:free` suffix are free to use |
| **Rate Limits** | Varies by model and upstream provider |
| **Credit Card Required?** | Optional (needed for paid models beyond credits) |

### Available Free Models (`:free` suffix)

| Model | Provider | Context Window | Best For |
|-------|----------|----------------|----------|
| `deepseek/deepseek-chat-v3-0324:free` | DeepSeek | 128K | Reasoning, code |
| `qwen/qwen-2.5-72b-instruct:free` | Qwen/Alibaba | 32K | General purpose |
| `meta-llama/llama-3.3-70b-instruct:free` | Meta | 8K | Balanced tasks |
| `google/gemma-2-9b-it:free` | Google | 8K | Instruction following |
| `mistralai/mistral-small-3.2:free` | Mistral | 32K | Reasoning |
| `moonshotai/kimi-k2:free` | Moonshot | 128K | Long context, code (60.4% SWE-bench) |
| `openai/gpt-oss-120b:free` | OpenAI | 128K | Research |

### Additional Notable Models (Paid, but Cheap)

| Model | Price/M input | Price/M output |
|-------|---------------|----------------|
| `deepseek/deepseek-v3-0324` | $0.28 | $0.84 |
| `qwen/qwen3-32b` | ~$0.000369/call | ~$0.000369/call |
| `google/gemini-2.5-flash` | Very cheap | Very cheap |

### Rate Limits

Rate limits vary by upstream provider. Observed from health checks:

| Provider Status | Notes |
|----------------|-------|
| groq | ✅ OK - 1000 req/limit, 12000 token limit |
| openrouter | ⚠️ Can fail with 429 when upstream is rate-limited |
| free models | Subject to upstream provider fluctuations |

### Benchmarks (From Citation Checker Project)

| Provider | 4-class Accuracy | Binary Accuracy | Avg Latency | Cost/citation |
|----------|-----------------|----------------|-------------|----------------|
| **5-model voting panel** | **52.7%** | **84.4%** | ~9-18s | $0.0019 |
| `openrouter-qwen-3-32b` | 52.4% | 81.8% | 9.0s | $0.000369 |
| `openrouter-gemma-4-26b` | 51.3% | 80.7% | 3.3s | $0.000359 |
| `openrouter-granite-4.1-8b` | 50.8% | 80.2% | 1.4s | $0.000172 |
| `openrouter-mistral-small-3.2` | 48.1% | 81.8% | 2.0s | $0.000317 |

### Pros

| ✅ Pros |
|---------|
| Access to 100+ models through single API |
| Free tier with `:free` model suffix |
| Unified API key for multiple providers |
| Model diversity (Claude, GPT, Llama, Gemini, DeepSeek, Qwen) |
| Automatic failover between providers |
| Competitive pricing on paid models |
| Can use as proxy to access other providers' free tiers |
| Multi-model voting ensembles possible |

### Cons

| ❌ Cons |
|---------|
| Adds latency (proxy layer) |
| Rate limits are less predictable (depends on upstream) |
| Free models can be temporarily rate-limited |
| Requires understanding of upstream providers |
| Less transparent about actual rate limits |
| Quality depends on underlying provider |

### Best Use Cases

1. **Model experimentation** - Easy access to many different models
2. **Cost-sensitive applications** - Free models + cheap paid options
3. **Ensemble/voting systems** - Multiple models for improved accuracy
4. **Universal fallback** - Route around failed providers automatically
5. **Access to models not available elsewhere** - Unified access point
6. **Comparative testing** - Easy A/B testing across providers

---

## COMPARISON SUMMARY

| Feature | Groq | OpenRouter |
|---------|------|------------|
| **Speed** | 🚀 500+ tok/s (fastest) | 🐢 Varies (proxy adds latency) |
| **Free Tier Generosity** | ⭐⭐⭐⭐⭐ Very generous | ⭐⭐⭐⭐ Good (free models + credits) |
| **Model Selection** | ⭐⭐⭐ Limited (5-6 models) | ⭐⭐⭐⭐⭐ 100+ models |
| **Predictability** | ⭐⭐⭐⭐⭐ Very predictable | ⭐⭐⭐ Variable (upstream dependent) |
| **Setup Complexity** | ⭐⭐⭐ Simple | ⭐⭐⭐⭐ More complex |
| **API Consistency** | ⭐⭐⭐⭐⭐ Direct API | ⭐⭐⭐⭐ Proxied (adds abstraction) |
| **Best For** | Low-latency production | Model flexibility, ensembles |

### Recommended Strategy

**For Production (Low Latency Critical):**
```
Primary: Groq (free tier)
Fallback: Cerebras (also fast, different models)
```

**For Development/Experimentation:**
```
Primary: OpenRouter (free models)
Fallback: Groq (when OpenRouter free models exhausted)
```

**For Maximum Quality:**
```
Use OpenRouter ensemble voting (5-model panel achieves 84.4% binary accuracy)
```

---

## QUICK REFERENCE: FREE TIER LIMITS

| Provider | RPM | RPD | TPM | Notes |
|----------|----:|----:|----:|-------|
| **Groq** | 30 | 14,400 (8B), 1,000 (70B) | ~7,000 | Very predictable |
| **Cerebras** | 30 | 14,400 | 30,000 | Clean quota tracking |
| **OpenRouter** | Varies | Varies | Varies | Depends on upstream |
| **DeepSeek** | Varies | Varies | Varies | $0.14/M input (paid) |

---

## KEY LINKS

- Groq Console: https://console.groq.com
- OpenRouter: https://openrouter.ai
- OpenRouter Docs: https://openrouter.ai/docs

---

*Research compiled from GitHub issues, PRs, live API observations, and benchmark data as of May 2026.*