# Delegating small tasks to Workers AI models

Use this gateway's cheap models for small, well-bounded tasks so your main Claude
session spends fewer tokens. Send one request per task and use only the result.

Base URL: `https://<your-worker-domain>` with header `Authorization: Bearer <API_KEY>`.

```bash
curl -s https://<worker>/run-model \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"@cf/google/gemma-4-26b-a4b-it","modelPayload":{"messages":[{"role":"user","content":"Summarize: ..."}]}}'
```

Text models return `text/plain`. Embedding, classification and other structured models return JSON.

## Recommended models by task

| Task | Model | Why |
|---|---|---|
| Summarize, rewrite, extract short facts | `@cf/google/gemma-4-26b-a4b-it` | Low-cost instruct model ($0.10 / $0.30 per M tokens). Good default for simple text work. |
| Chat-style Q&A, reformatting, lists | `@cf/zai-org/glm-4.7-flash` | Fast multilingual model, 131k context. |
| Code snippets, small refactors, test stubs | `@cf/qwen/qwen2.5-coder-32b-instruct` | Code-tuned. Use it for anything touching source. |
| Harder reasoning on a short problem | `@cf/openai/gpt-oss-20b` | Reasoning model, cheaper than the 120b variant. |
| Long-context reading (big files, logs) | `@cf/mistralai/mistral-small-3.1-24b-instruct` | Good quality on long inputs. Use it when context is large. |
| Translation | `@cf/meta/m2m100-1.2b` | Dedicated translation model. |
| Sentiment or label classification | `@cf/huggingface/distilbert-sst-2-int8` | Very cheap binary sentiment. |
| Semantic search, dedupe, clustering | `@cf/baai/bge-small-en-v1.5` | Small, fast English embeddings. Use `@cf/baai/bge-m3` for multilingual. |
| Re-ranking search results | `@cf/baai/bge-reranker-base` | Scores query/document pairs. |
| Speech to text (short clips) | `@cf/openai/whisper-large-v3-turbo` | Fast multilingual ASR model. |
| Image description | `@cf/meta/llama-3.2-11b-vision-instruct` | Vision input. Send `image` as base64. |

## Caveats

- **Access and plan:** `apertus` and `eurollm` need an access form. Some newer models need a paid plan. The `/models` endpoint lists everything, but availability depends on your account.
- **Deprecated models:** Do not use models whose deprecation date has passed (for example `llama-3.2-1b-instruct` and `kimi-k2.6`, both 11/20/2026). Check `GET /models/content-type?model=...` before you rely on one.
- **Streaming:** Use `"stream": true` only for models with `stream` in `connectionTypes`.
- **Realtime (WebSocket):** Only Deepgram and smart-turn models. Use `GET /realtime?model=...`.
- **Quality:** These models are weaker than frontier Claude models. Use them for bounded work and review their output before you act on it.
