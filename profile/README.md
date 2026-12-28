# Tantu

Tantu is a protocol for verifying proposed file updates across agent handoffs.

A ticket identifies the exact change a producer prepared. The receiver checks the proposal against current permissions, dependencies and any recorded outcome. The host that controls the files retains authority over the write.

[Documentation](https://tantuprotocol.org/) · [Quickstart](https://tantuprotocol.org/quickstart/) · [Specification](https://github.com/tantuprotocol/specification) · [Try a handoff](https://tantuprotocol.org/examples/)

## Current work

**Tantu 0.1 is an editor’s draft.** The first version covers file creation and replacement within a single work scope.

Implementing a reader? Start with the [worked example](https://tantuprotocol.org/specification/#section-10) and compare your results with the [decision examples](https://github.com/tantuprotocol/specification/blob/main/examples.md). If two readers disagree, [report a minimal synthetic example](https://github.com/tantuprotocol/specification/issues).
