# Tantu

What can the next agent decide from the facts it already has?

Tantu defines when a receiver needs another observation, what a host must retain for later decisions and when a verified answer can be used again. A local read can finish without sending a message. A file change still needs independent approval.

[Documentation](https://tantuprotocol.org/docs/2026-12-29/) · [White paper](https://tantuprotocol.org/whitepaper.pdf) · [Specification](https://github.com/tantuprotocol/specification) · [Agent index](https://tantuprotocol.org/llms.txt)

## Protocol versions

- [2026-12-29 · Finite decisions and local execution](https://github.com/tantuprotocol/specification/blob/main/finite.md#local-execution) defines direct evaluation, verified reuse and sharing within a live batch.
- [2026-12-28 · File updates](https://github.com/tantuprotocol/specification/blob/main/specification.md) binds one proposal to its reviewed bytes and checks.

[Run the examples](https://github.com/tantuprotocol/specification/blob/main/execution_checks.py) or [report a difference](https://github.com/tantuprotocol/specification/issues) with a minimal synthetic case.
