# LLM Apps in Python — The Special Cheatsheet

Everything you need to build real LLM features in Python: clients, streaming, tool use,
structured output, RAG, and cost control. Same spirit as
[awesome-llm-engineering](https://github.com/YoungAlpaccino/awesome-llm-engineering) — but
focused purely on the Python code you'll copy.

> **Setup:** load keys from the environment, never hardcode them.
> ```bash
> export ANTHROPIC_API_KEY="sk-ant-..."
> pip install anthropic
> ```

---

## 1. The first call

```python
import anthropic

client = anthropic.Anthropic()      # reads ANTHROPIC_API_KEY

resp = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system="You are a concise assistant.",
    messages=[{"role": "user", "content": "Explain embeddings in 2 sentences."}],
)
print(resp.content[0].text)
```

Provider-agnostic with **LiteLLM** (one API, 100+ providers):

```python
from litellm import completion       # pip install litellm
resp = completion(
    model="anthropic/claude-sonnet-4-6",     # or "openai/gpt-4o", "gemini/gemini-2.0-flash"
    messages=[{"role": "user", "content": "Hi"}],
)
print(resp.choices[0].message.content)
```

---

## 2. Streaming (responsive UX)

```python
with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Write a haiku about Python."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

In a FastAPI endpoint, wrap it in a `StreamingResponse` to stream tokens to the browser:

```python
from fastapi.responses import StreamingResponse

@app.post("/chat")
def chat(prompt: str):
    def gen():
        with client.messages.stream(model="claude-sonnet-4-6", max_tokens=1024,
                                     messages=[{"role": "user", "content": prompt}]) as s:
            for t in s.text_stream:
                yield t
    return StreamingResponse(gen(), media_type="text/plain")
```

---

## 3. Structured output (reliable JSON)

Use **Instructor** + Pydantic — validation and retries handled for you.

```python
import instructor
from pydantic import BaseModel
from anthropic import Anthropic

class Invoice(BaseModel):
    vendor: str
    total: float
    due_date: str

client = instructor.from_anthropic(Anthropic())

invoice = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=512,
    response_model=Invoice,                    # forces + validates the shape
    messages=[{"role": "user", "content": "Acme Corp, $1,250, due 2026-07-01"}],
)
print(invoice.total)    # 1250.0  — a real float, not a string
```

---

## 4. Tool use (let the model call your code)

The loop: define tools → model requests a call → you run it → return the result → model
answers.

```python
import anthropic, json

client = anthropic.Anthropic()

def get_weather(city: str) -> str:
    return f"It's 22°C and sunny in {city}."     # your real logic here

tools = [{
    "name": "get_weather",
    "description": "Get current weather for a city.",
    "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
    },
}]

messages = [{"role": "user", "content": "What's the weather in Paris?"}]
resp = client.messages.create(model="claude-sonnet-4-6", max_tokens=1024,
                              tools=tools, messages=messages)

if resp.stop_reason == "tool_use":
    tool = next(b for b in resp.content if b.type == "tool_use")
    result = get_weather(**tool.input)
    messages.append({"role": "assistant", "content": resp.content})
    messages.append({"role": "user", "content": [{
        "type": "tool_result", "tool_use_id": tool.id, "content": result,
    }]})
    final = client.messages.create(model="claude-sonnet-4-6", max_tokens=1024,
                                   tools=tools, messages=messages)
    print(final.content[0].text)
```

---

## 5. Minimal RAG in Python

```python
import chromadb, anthropic

# --- Index (once) ---
db = chromadb.Client().create_collection("docs")
db.add(
    documents=["Python was created by Guido van Rossum.",
               "FastAPI is built on Starlette and Pydantic."],
    ids=["d1", "d2"],
)

# --- Query (per request) ---
question = "Who created Python?"
hits = db.query(query_texts=[question], n_results=2)["documents"][0]
context = "\n".join(f"- {h}" for h in hits)

client = anthropic.Anthropic()
resp = client.messages.create(
    model="claude-sonnet-4-6", max_tokens=512,
    messages=[{"role": "user", "content":
        f"Answer using ONLY this context. If unknown, say so.\n\n{context}\n\nQ: {question}"}],
)
print(resp.content[0].text)
```

Key rules: chunk ~500–1000 tokens with overlap, use the *same* embedding model both sides, and
add "use ONLY the context / say I don't know" to cut hallucination.

---

## 6. Robust calls (retries + backoff)

```python
import time, anthropic

client = anthropic.Anthropic(max_retries=3)     # SDK retries transient errors

def ask(messages, attempts=5):
    for i in range(attempts):
        try:
            return client.messages.create(model="claude-sonnet-4-6",
                                           max_tokens=1024, messages=messages)
        except anthropic.RateLimitError:
            time.sleep(2 ** i)                  # exponential backoff
        except anthropic.APIStatusError as e:
            if e.status_code >= 500 and i < attempts - 1:
                time.sleep(2 ** i); continue
            raise
    raise RuntimeError("exhausted retries")
```

Retry `429`/`5xx`; never retry `400`/`401`/`403`. Always set `max_tokens` to cap cost.

---

## 7. Counting tokens & controlling cost

```python
count = client.messages.count_tokens(
    model="claude-sonnet-4-6",
    messages=[{"role": "user", "content": "How many tokens is this?"}],
)
print(count.input_tokens)
```

Biggest cost levers, in order: **right model tier** → **prompt caching** (reuse static
prefixes) → **batch API** for non-urgent jobs → **trim the prompt** → **cap output**.

---

## Production checklist for LLM features

- [ ] Keys in env vars; never logged.
- [ ] Timeouts + retry/backoff on every call.
- [ ] `max_tokens` set; cost per request monitored.
- [ ] User/untrusted input separated from instructions (prompt-injection defense).
- [ ] Validate/sanitize anything the model outputs before acting on it.
- [ ] Stream long responses; cache repeated ones.
- [ ] Evals on real examples before shipping prompt/model changes.

---

## See also

- [awesome-llm-engineering](https://github.com/YoungAlpaccino/awesome-llm-engineering) — the full curated list + deeper cheatsheets
- [AI & ML cheatsheet](./ai-ml-python.md) — embeddings, NumPy, PyTorch
- [Anthropic docs](https://docs.anthropic.com) · [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook)
