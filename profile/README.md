# Tantu

Tantu defines which facts agents exchange at a handoff and what a host must verify before applying a file update.

A ticket identifies the exact change a producer prepared. The receiver checks the proposal against current permissions, dependencies and any recorded outcome. The host that controls the files retains authority over the write.

[Documentation](https://tantuprotocol.org/) · [Quickstart](https://tantuprotocol.org/quickstart/) · [Specification](https://github.com/tantuprotocol/specification) · [Try a handoff](https://tantuprotocol.org/examples/)

## Protocol versions

- [2026-12-29 · Finite decisions](https://github.com/tantuprotocol/specification/blob/main/finite.md) defines the observations a receiver needs to distinguish outcomes.
- [2026-12-28 · File updates](https://github.com/tantuprotocol/specification/blob/main/specification.md) covers creation and replacement within one work scope.

[White paper](https://tantuprotocol.org/whitepaper/) · [Version history](https://tantuprotocol.org/evolution/) · [Agent index](https://tantuprotocol.org/llms.txt)

Implementing a reader? Start with the [worked example](https://tantuprotocol.org/specification/#section-10) and compare your results with the [decision examples](https://github.com/tantuprotocol/specification/blob/main/examples.md). If two readers disagree, [report a minimal synthetic example](https://github.com/tantuprotocol/specification/issues).
