# 0010. Stop an abandoned live run before its next model call

- Status: Accepted
- Date: 2026-12-02, revised 2026-12-03
- Deciders: the maintainer

## Context

A live run streams one JSON line per step (ADR 0006) while a worker thread makes up to three model calls. Until now the worker stopped only when the run's deadline passed. If the visitor closed the page or dropped the connection, the server stopped sending, but the worker went on and made every remaining call. A local check in stand-in mode (no key) showed that a run abandoned after its first event still made the extraction, support-check and draft calls. Whether Vercel keeps that thread running after the response ends has not been checked.

## Decision

When the connection closes for any reason, the run is cancelled the same way the deadline cancels it: it stops before its next model call. A call already in progress finishes, so an abandoned run normally makes just that call instead of all the remaining ones. If the connection closes within about 0.1 s of a call ending on a server without Starlette's disconnect listener (ASGI 2.4), the next call can still start, so the worst case is two calls; the draft after it doesn't start.

Design (revised 2026-12-03, J chose to watch for the closed page): the first version set the cancel when the stream's generator was closed. Both reviews showed that Starlette's `StreamingResponse` never closes a sync generator: it runs it in a thread pool and drops it, so the cancel came only after the next step's event, usually after the next call had started. So `live.stream()` is now an async generator that the endpoint hands the request's `is_disconnected`:

- It waits for the worker's events without blocking the event loop, checking about every 0.1 s for the deadline and for a closed connection.
- When the server cancels the response (ASGI 2.3 and earlier, where Starlette listens for the disconnect) or the check sees the disconnect (ASGI 2.4, where Starlette only notices on the next send), it sets the run's `cancelled` event in a `finally`.
- The worker's existing check before each call then raises `Cancelled`.

The deadline path, the events and the backends stay as they are.

## Options considered

1. **Stop before the next call (chosen, J on 2026-12-02).** Reuses the cancel the deadline already uses.
   - 1a. Set the cancel when the generator closes (first version, rejected on review): Starlette doesn't close it, so it saved at most the draft call.
   - 1b. Watch for the disconnect in the endpoint (chosen, J on 2026-12-03): the cancel is set as soon as the server sees the closed connection, even while a call runs.
2. **Also cut off the call in progress.** Saves that one call, but needs the Anthropic client to be closed or the request aborted from another thread, which changes how the backend is built. Anthropic may still bill for tokens already generated, so the saving is uncertain.

## Consequences

- An abandoned run normally makes only the call in progress; the worst case is two calls (see Decision). A test drives this through the real endpoint on both ASGI disconnect paths. Over real HTTP it was checked with uvicorn, which declares ASGI 2.3, so the 2.4 path is checked in-process only.
- On the 2.4 path, and when a send fails, the `finally` runs because CPython finalizes the abandoned async generator once nothing references it; Starlette doesn't close it. A reference cycle holding the response would delay the cancel.
- How Vercel's Python runtime reports a disconnect has not been checked. If it declared ASGI 2.4 and answered `receive()` with `http.disconnect` right after the request body while the client was still connected, every live run would stop at its first check, after at most one call and with no verdict. Before live mode runs on this change, run one stand-in request on a preview deployment and confirm every event arrives.
- Events reach the page up to about 0.1 s later than before, because of the polling.
- This doesn't change the per-IP rate limit or the spend limit in ADR 0008, which stay the hard caps.
- A run that finishes normally also sets the event on the way out, which has no effect because no call follows.
