---
"@convex-dev/agent": patch
---

Deleting a thread or a user also deletes messages saved while it runs, aborts a
stream still streaming instead of deleting its deltas under its writer, and
saving to a deleted thread throws even with a `userId` (#544).
