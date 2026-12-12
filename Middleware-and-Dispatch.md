# Middleware and dispatch

Middleware is an async function that receives an event and a continuation. It runs around ordinary handler dispatch. Register it once on the application, not inside a handler:

```python
from collections import deque
from time import perf_counter

timings = deque(maxlen=1000)

@app.middleware
async def count_time(event, next_handler):
    start = perf_counter()
    try:
        await next_handler()
    finally:
        timings.append(perf_counter() - start)
```

A production service can send the sample to its metrics client instead of keeping a local buffer. Do not log tokens, update payloads, private message text or user IDs by default.

## Control flow

Call `await next_handler()` at most once, during the current middleware call. Return without calling it to skip downstream dispatch for that event. Registration order is the order in which middleware enters; the code after each awaited continuation unwinds in reverse order. Do not start a detached task that uses the continuation.

Inside a handler, `raise StopPropagation()` stops later handlers for the same update. Prefer a filter when you only want to select that handler, not suppress other handlers. An error raised by user code can reach `@app.on_error`; keep the error hook fast and avoid printing unredacted event data.

## Concurrency and backpressure

`dispatch_workers=1` preserves serial ordinary handler execution. More workers allow unrelated updates to overlap, so do not rely on a global completion order. Keep mutable state with the owning chat/account or use a suitable persistent store. `dispatch_max_pending` bounds the dispatcher queue when set; `bus_max` configures the separate intake queue. Set bounds that reflect your workload, and measure slow handlers and backlog rather than only successful replies.

Move blocking files, database work, and synchronous third-party calls off the event loop. `await app.run()` owns intake and dispatch. Signal shutdown through `app.stop()` and let the running coroutine finish; do not start a second poller for the same token.

Read [Handlers and updates](https://github.com/GoyGram/GoyGram/wiki/Handlers-and-Updates) for event registration and [Configuration and transports](https://github.com/GoyGram/GoyGram/wiki/Configuration-and-Transports) for intake and outgoing routing.
