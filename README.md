# TokenGate

Prepaid, OpenAI-compatible LLM API. **No signup, no email, no monthly plan.**
Create a key, buy a credit pack, spend it down by the token.

- Endpoint: https://apigate.tanhiep26.workers.dev
- Price: **$0.30 per 1M tokens**
- Models: whatever `GET /v1/models` returns (`auto` routes to the cheapest healthy backend)
- Payment: card / PayPal through Gumroad — a license key is emailed instantly and
  activates credit on your API key

## Use it

```sh
# 1. create a key (no email required)
curl -X POST https://apigate.tanhiep26.workers.dev/signup

# 2. buy a credit pack, then activate the license key you received
curl -X POST https://apigate.tanhiep26.workers.dev/activate \
  -H "Authorization: Bearer tg-..." \
  -H "content-type: application/json" \
  -d '{"license_key":"XXXX-XXXX-XXXX"}'

# 3. call it like any OpenAI client
curl https://apigate.tanhiep26.workers.dev/v1/chat/completions \
  -H "Authorization: Bearer tg-..." \
  -H "content-type: application/json" \
  -d '{"model":"auto","messages":[{"role":"user","content":"hello"}]}'
```

Works with the `openai` SDK, LangChain, LlamaIndex, or anything that takes a `base_url`.

## Why

Every hosted provider wants a card and an account before you can spend $1. TokenGate
issues a key in one request and bills per token from a prepaid balance. Streaming is
supported; failed upstream calls are not charged.

## Status

Early. Balance, usage and pricing are live at `GET /stats` and `GET /pricing`.
