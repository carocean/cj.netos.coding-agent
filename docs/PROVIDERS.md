# Model providers

**Version:** 0.1.0. The Coding Agent pins the Multi-LLM Adapter at `0.1.0`.

See the adapter's [version-matched provider guide](https://github.com/carocean/cj.netos.llm/blob/v0.1.0/docs/PROVIDERS.md)
for OpenAI Chat Completions and Claude Messages endpoint configuration. The agent selects only
the provider registered by the host. When connecting a hosted provider, the host is responsible
for permission to transmit the supplied source. An offline fixture is the default example.
