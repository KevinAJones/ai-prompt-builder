# Mindshare AI Prompt Builder

A real-estate-focused prompt builder for ChatGPT, Claude, Gemini, Perplexity, and Copilot. Pick a framework (5C, RTF, CARE, Concierge, etc.), fill in the fields, and the right prompt format for each model is generated live. Save, share, and export prompts.

Single-file static app — runs in any browser. No build step, no backend.

## Live site

Hosted on GitHub Pages — see the repository's Pages URL.

## Local preview

```bash
python3 -m http.server 5180
# open http://localhost:5180
```

## Stack

- React 18 (via CDN, Babel-standalone for JSX)
- All state in `localStorage` (profile, history, current draft)
- Categories, frameworks, model adapters, examples — all defined inline in `index.html`
