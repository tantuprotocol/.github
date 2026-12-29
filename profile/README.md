# Tantu

Tantu is a protocol for preserving consistent action across agents with different knowledge.

An agent needs only the facts that can change its next action. The system must also preserve distinctions that could change a later action.

[Documentation](https://tantuprotocol.org/docs/2026-12-29/) · [White paper](https://tantuprotocol.org/whitepaper.pdf) · [Specification](https://github.com/tantuprotocol/specification) · [Agent index](https://tantuprotocol.org/llms.txt)

[Action rule](https://github.com/tantuprotocol/specification/blob/main/finite.md#action-rule) · [Executable example](https://github.com/tantuprotocol/specification/blob/main/execution_checks.py)

Given this view, return the outcome shared by every remaining possibility. If they disagree, obtain an authorized distinction or hold. Keep what can still change a later outcome.

## Protocol versions

- [2026-12-29 · Finite decisions and local execution](https://github.com/tantuprotocol/specification/blob/main/finite.md#local-execution) defines direct evaluation, verified reuse and sharing within a live batch.
- [2026-12-28 · File updates](https://github.com/tantuprotocol/specification/blob/main/specification.md) binds one proposal to its reviewed bytes and checks.

[Run the examples](https://github.com/tantuprotocol/specification/blob/main/execution_checks.py) or [report a difference](https://github.com/tantuprotocol/specification/issues) with a minimal synthetic case.
