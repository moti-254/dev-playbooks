# Gradio App Setup (`uv` + Python 3.12)

## 1. Bootstrap Commands
```powershell
uv init my-gradio-app --app --python 3.12
cd my-gradio-app
uv add gradio python-dotenv
uv add --dev ruff
```

## 2. Project Structure
```text
my-gradio-app/
├── .env                 # OPENROUTER_API_KEY, etc.
├── app.py               # Gradio UI entry point (rename main.py -> app.py)
├── pyproject.toml
└── src/
    ├── __init__.py
    └── logic.py         # Core backend / AI logic
```

## 3. Run & Lint
```powershell
# Start with hot-reload
uv run gradio app.py

# Lint & format
uv run ruff check --fix .
uv run ruff format .
```
