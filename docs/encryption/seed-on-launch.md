---
title: 1 · Seed on launch
pageClass: encryption-page
aside: false
---

# Launch: getting the seed

A seed already on the device always wins. Only an empty device asks the seed source. Pick a scenario, then
play it or step through.

<EncryptionWalkthrough screen="seed-on-launch" />

## The seed source abstraction

The store asks one place for a seed and gets back a seed or “none yet”. **Today** that is our server: it gets a
one-shot public key and returns the scoped root key encrypted to it. **Soon** a wallet answers the same request.

Nothing above that call knows the difference, which is the point: swapping the server for a wallet changes one
implementation and no flow on this page.

## Why the device wins

If a seed is on the device, the seed source is not asked at all — even when it would now hand out a different
key. That case is not lost, it is just handled somewhere else: see [Safe Seed](./safe-seed).

Guests skip all of this. Nothing is encrypted for them, so no seed is needed.
