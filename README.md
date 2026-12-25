# Computer Use Agent

Computer-use agent starter for screenshot, plan, and click/type loops on desktop or browser tasks.

This is one of the hottest agent patterns: models that operate UIs instead of only calling APIs.

## Features

- Observe -> plan -> act loop
- Action log for debugging
- Safety gates for destructive clicks
- Stub backends you can replace with Playwright or desktop control

## Project layout

```text
src/
  agent.py       # control loop
  actions.py     # click / type / scroll helpers (stub)
requirements.txt
```

## Quick start

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python -m src.agent
```

## Loop

1. Capture current screen  
2. Ask the model for the next UI action  
3. Execute click, type, or scroll  
4. Re-check until the task is done  

## Roadmap

- [ ] Playwright browser backend
- [ ] OCR + accessibility tree fusion
- [ ] Human confirmation for payments / deletes
- [ ] Session recordings

## License

MIT
