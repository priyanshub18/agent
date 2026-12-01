---
"@convex-dev/agent": patch
---

A failed or stopped stream keeps the text it had streamed, in its deltas and its
failed message. A stream that fails to start now stops the generation and calls
`onAbort`, with or without `returnImmediately`. `DeltaStreamer.handOver` is
deprecated (#531).
