# Quickstart: run a coding proposal locally

**Version:** 0.1.0. Use a full Java 8 JDK and Gradle 6.9.4 for the commands below.

Clone the Coding Agent and [Multi-LLM Adapter](https://github.com/carocean/cj.netos.llm/blob/v0.1.0/README.md) as sibling checkouts,
both at tag `v0.1.0`. The agent depends on the independently built adapter artifact rather
than on any ECM core project.

```bash
suite_repo="$(pwd)/suite-maven"
(cd cj.netos.llm && gradle --no-daemon -PsuiteRepo="$suite_repo" publish)
(cd cj.netos.coding-agent && gradle --no-daemon -PsuiteRepo="$suite_repo" check)
```

Here `publish` writes only to the local directory specified by `suiteRepo`; it does not
upload to a package registry. Gradle may download ordinary dependencies on the first run.

The coding check routes synthetic input to a deterministic provider, runs a host-owned JDK
compiler check, rejects invalid and stale candidates, and confirms that failures do not trigger
fallback. No API key, live request, repository write, or executed candidate is involved.
To exercise service injection too, run the [optional ECM consumer fixture](ECM-ASSEMBLY.md).
See the [Java API](API.md) for the standalone example.
