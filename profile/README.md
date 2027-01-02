# Tantu

Tantu is a protocol for preserving consistent action across agents with different knowledge.

An agent asks a publishing tool to update a page and its preview. The connection drops. Can another agent tell whether to recover a receipt, wait for the first attempt or stop because the brief changed?

[What is Tantu?](https://tantuprotocol.org/docs/2027-01-02/) · [Architecture](https://tantuprotocol.org/docs/2027-01-02/architecture/) · [Core concepts](https://tantuprotocol.org/docs/2027-01-02/concepts/) · [MCP and A2A](https://tantuprotocol.org/docs/2027-01-02/protocols/) · [Quickstart](https://tantuprotocol.org/docs/2027-01-02/handoff/)

[White paper](https://tantuprotocol.org/whitepaper.pdf) · [Specification](https://github.com/tantuprotocol/specification) · [Agent index](https://tantuprotocol.org/llms.txt)

[Action rule](https://github.com/tantuprotocol/specification/blob/main/finite.md#action-rule) · [Executable example](https://github.com/tantuprotocol/specification/blob/main/execution_checks.py)

Given this view, return the outcome shared by every remaining possibility. If they disagree, obtain an authorized distinction or hold. Keep what can still change a later outcome.

[Concurrent actions](https://github.com/tantuprotocol/specification/blob/main/finite.md#concurrent-actions) · Two workers can each see a spare copy and still remove the last one together. Check the entire group before allowing independent action. If a shared condition can change, protect it at the moment of the effect or hold.

## Protocol versions

- [2026-12-30 · Finite decisions and concurrent actions](https://github.com/tantuprotocol/specification/blob/main/finite.md#concurrent-actions) covers sufficient evidence, local evaluation and checks for concurrent effects.
- [2026-12-29 · Finite decisions](https://github.com/tantuprotocol/specification/blob/a472b1287ce94f467000b8e6bb3d485ba3c2ed1b/finite.md)
- [2026-12-28 · File updates](https://github.com/tantuprotocol/specification/blob/main/specification.md) binds one proposal to its reviewed bytes and checks.

[Run the examples](https://github.com/tantuprotocol/specification/blob/main/execution_checks.py) or [report a difference](https://github.com/tantuprotocol/specification/issues) with a minimal synthetic case.

## Licensing and governance

SILT LLC publishes the [specifications, code and tests](https://www.apache.org/licenses/LICENSE-2.0) under Apache-2.0 and the [white paper and guides](https://creativecommons.org/licenses/by/4.0/) under CC BY 4.0.

[License scope](https://github.com/tantuprotocol/specification/blob/main/LICENSE-SCOPE.md) · [Governance](https://github.com/tantuprotocol/specification/blob/main/GOVERNANCE.md) · [Contribute](https://github.com/tantuprotocol/specification/blob/main/CONTRIBUTING.md)

This profile text is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) from SILT LLC.
