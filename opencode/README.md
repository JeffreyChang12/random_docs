# OpenCode / Oh My OpenAgent setup

This directory contains a sanitized copy of the global OpenCode setup.

## Files

- `opencode.json`: OpenCode plugin/provider configuration. It references `~/.config/opencode/openai-api-key` and does not contain the key itself.
- `oh-my-openagent.json`: Oh My OpenAgent agent/category model defaults.

## Install

Copy these files into `~/.config/opencode/`:

```bash
cp opencode.json ~/.config/opencode/opencode.json
cp oh-my-openagent.json ~/.config/opencode/oh-my-openagent.json
```

Then restart OpenCode and verify:

```bash
opencode models
opencode debug config
opencode agent list
```

## Notes

- Gemini is not configured in this snapshot; no Google/Gemini provider credentials were detected when this was captured.
- `openai-api/gpt-5.5-pro` requires `~/.config/opencode/openai-api-key`.
- Repo-local `.opencode/oh-my-openagent.json` files can override these global defaults.
