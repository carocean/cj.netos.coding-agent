# Use the coding service in an ECM assembly

This describes version **0.1.0**. The normal Java API does not require an
ECM runtime. Use the optional ECM service when a chip should resolve coding proposals
through its service container.

## Run the executable example

After the [standalone quickstart](QUICKSTART.md), run from the Coding Agent checkout. Set
`ECM_RUNTIME` to a colon-separated classpath for ECM 2.4.1 corelib, ultimate, log4j
1.2.17, and SnakeYAML 1.26. These are external core runtime artifacts and are not included here.
Point `suite_repo` at the local artifact directory prepared in the quickstart:

```bash
gradle --no-daemon -PsuiteRepo="$suite_repo" -PecmRuntime="$ECM_RUNTIME" checkEcmAssembly
```

The task packages a fixture chip, starts it in a real ECM container, and calls its
entry service. ECM injects the coding service and the host's router supplier by service
ID. The fixture verifies the replacement and rejects a stale baseline before running
the host's check. It then stops and unloads the chip. The provider is deterministic;
this example neither calls an external API nor edits the workspace. No credential is used.

## Wire a host chip

1. Make the coding and LLM libraries, including their runtime dependencies, visible to
   the chip. The fixture uses the parent's classpath for library dependencies and
   includes the ECM service class in the chip for discovery.
2. Include `EcmCodingService` in the chip's scanned classes. See
   [the fixture assembly definition](../integration/ecm/fixture-chip/cj/properties/Assembly.yaml).
3. Register a host-owned ECM service named `ecmCodingModelRouter` implementing
   `Supplier<ModelRouter>`. Return a router containing only the providers allowed by
   the host. [FixtureRouter](../integration/ecm/fixture-chip/cj/studio/ecm/coding/fixture/FixtureRouter.java)
   demonstrates this without secrets.
4. Inject `ecmCodingService` into another service by name and call `propose` with
   a permitted provider ID, model, goal, and the single source text. Keep approval
   and the [verification callback](API.md) in the host.

The coding service is internal to its assembly. Do not expose the fixture entry service,
or publish the fixture chip as a deployment artifact. No remote coding endpoint is
provided. The assembly check covers Java 8; it does not assert container support on Java 17.
