# Locus

[Locus](https://github.com/oracle/locus) is Oracle's open-source Python SDK for AI agents and multi-agent workflows. Consequential tool calls pass a policy gate that can allow them, hold them for a person, or deny them, and every decision is written to an audit trail.

Locus connects to vLLM's OpenAI-compatible server through the `vllm:` model prefix.

## Prerequisites

Set up the vLLM and Locus environment:

```bash
pip install vllm
pip install "locus-sdk[openai]"
```

## Deploy

1. Start the vLLM server with a model that supports tool calling, with tool calling enabled. For example, GLM-4.7:

    ```bash
    vllm serve zai-org/GLM-4.7 \
        --enable-auto-tool-choice \
        --tool-call-parser glm47
    ```

    See [Tool Calling](../../features/tool_calling.md) for the parser that matches your model.

1. Point an agent at it with the `vllm:` prefix followed by the served model name:

    ```python
    from locus.agent import Agent
    from locus.tools import tool


    @tool
    def get_weather(city: str) -> str:
        """Return the current weather for a city."""
        return f"Sunny, 24°C in {city}"


    agent = Agent(
        model="vllm:zai-org/GLM-4.7",
        tools=[get_weather],
        context_window=200_000,  # the context length you serve the model with
    )
    print(agent.run_sync("What's the weather in Austin?").message)
    ```

    The prefix targets `http://localhost:8000/v1`. For a server on another host, set `VLLM_BASE_URL`, for example `VLLM_BASE_URL=http://{your-vllm-host-ip}:{your-vllm-host-port}/v1`. If the server was started with `--api-key`, set `VLLM_API_KEY` to the same value.

For more details, see the [Locus guide to local and self-hosted models](https://locusagents.ai/use-cases/local-model-agents/).
