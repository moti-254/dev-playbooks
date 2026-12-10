# OpenRouter Thinking Models (OpenAI Standard API Format)

## 1. Environment Variables (`.env`)
```env
OPENROUTER_API_KEY=sk-or-v1-your-key-here
OPENROUTER_BASE_URL=https://openrouter.ai
OPENROUTER_MODEL=deepseek/deepseek-r1
APP_URL=http://localhost:3000
APP_TITLE=My AI App
```

## 2. Python Implementation (`uv add openai`)
```python
import os

from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()

client = OpenAI(
    base_url=os.getenv("OPENROUTER_BASE_URL", "https://openrouter.ai"),
    api_key=os.getenv("OPENROUTER_API_KEY"),
    default_headers={
        "HTTP-Referer": os.getenv("APP_URL", "http://localhost:3000"),
        "X-Title": os.getenv("APP_TITLE", "My AI App"),
    },
)


def ask_thinking_model(prompt: str, model: str | None = None) -> str:
    response = client.chat.completions.create(
        model=model or os.getenv("OPENROUTER_MODEL", "deepseek/deepseek-r1"),
        messages=[{"role": "user", "content": prompt}],
        extra_body={"reasoning": {"effort": "medium"}},
    )
    return response.choices[0].message.content or ""
```

## 3. TypeScript / Node Implementation (`pnpm add openai`)
```ts
import OpenAI from "openai";

export const openrouter = new OpenAI({
  baseURL: process.env.OPENROUTER_BASE_URL || "https://openrouter.ai",
  apiKey: process.env.OPENROUTER_API_KEY,
  defaultHeaders: {
    "HTTP-Referer": process.env.APP_URL || "http://localhost:3000",
    "X-Title": process.env.APP_TITLE || "My AI App",
  },
});

export async function askThinkingModel(prompt: string) {
  const completion = await openrouter.chat.completions.create({
    model: process.env.OPENROUTER_MODEL || "deepseek/deepseek-r1",
    messages: [{ role: "user", content: prompt }],
  });
  return completion.choices[0]?.message?.content ?? "";
}
```
