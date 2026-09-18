Kula features an AI assistant via [Ollama](https://github.com/ollama/ollama).

https://github.com/c0m4r/kula/blob/main/docs/user/10-ai-assistant.md

It's disabled by default and you can enable it in the config.

It's recommended to use models like [Gemma4](https://ollama.com/library/gemma4) or [Qwen3.5](https://ollama.com/library/qwen3.5), however only capable models, with higher number of parameters and less aggressive quantization will be actually usefull. Smaller models will hallucinate a lot and produce inaccurate responses with false positives.

## Quick setup

Run Ollama with increased context lenght (default is 4096, which is too small for this use-case).

```bash
export OLLAMA_CONTEXT_LENGTH=32000
ollama serve
ollama pull gemma4:e4b
```

Enable Ollama in the Kula config:

```yaml
# Ollama AI analysis (optional)
# Requires Ollama running locally
# The AI button (🤖) appears in the web UI header when enabled.
ollama:
  enabled: true
  url: "http://localhost:11434"
  model: "gemma4:e4b"
  # Maximum time to wait for the model to finish streaming (default: 300s)
  timeout: "300s"
```

Restart Kula and you should see 🤖 icon next to graphs and in the dashboard header. Use it to interact with the AI assistant.

### Troubleshooting

Run Kula in debug mode to view Ollama communication logs.

```bash
KULA_LOGLEVEL=debug ./kula
```