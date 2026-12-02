# 0010. Stop an abandoned live run before its next model call

- Status: Accepted
- Date: 2026-12-02
- Deciders: the maintainer

## Context

A live run streams one JSON line per step (ADR 0006) while a worker thread makes up to three model calls. Until now the worker stopped only when the run's deadline passed. If the visitor closed the page or dropped the connection, the server closed the stream, but the worker went on and made every remaining call. A local check in stand-in mode (no key) showed that a stream closed after its first event still made the extraction, support-check and draft calls. Whether Vercel keeps that thread running after the response ends has not been checked.

## Decision

When the stream is closed for any reason, the run is cancelled the same way the deadline cancels it: it stops before its next model call. A call already in progress finishes, so an abandoned run makes at most one more call instead of all of them.

Design: `live.stream()` sets the run's `cancelled` event in a `finally` around its loop. Closing the generator (what the server does when the client goes away) raises `GeneratorExit` at the `yield`, so the `finally` runs. The worker's existing check before each call then raises `Cancelled`. Nothing else changes: the deadline path, the events and the backends stay as they are.

## Options considered

1. **Stop before the next call (chosen, J on 2026-12-02).** One small change in `stream()`, using the cancel the deadline already uses.
2. **Also cut off the call in progress.** Saves that one call, but needs the Anthropic client to be closed or the request aborted from another thread, which changes how the backend is built. Anthropic may still bill for tokens already generated, so the saving is uncertain.

## Consequences

- The worst case for an abandoned run drops from three calls to one.
- This doesn't change the per-IP rate limit or the spend limit in ADR 0008, which stay the hard caps.
- A run that finishes normally also sets the event on the way out, which has no effect because no call follows.
