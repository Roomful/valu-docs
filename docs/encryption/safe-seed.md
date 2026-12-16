---
title: 2 · Safe Seed
pageClass: encryption-page
aside: false
---

# Safe Seed: a new scope root key never replaces the old one silently

A key arrives from the seed source. Where it came from does not matter: the primary / secondary logic decides
what happens to the key already saved.

<EncryptionWalkthrough screen="safe-seed" />

## Primary / secondary bookkeeping

The bookkeeping runs where the seed is kept: the native app on mobile. Three outcomes, and only one of them
moves anything:

- **Nothing saved yet** — the arriving key becomes the primary. The secondary seeds array stays empty.
- **The same key arrives** — nothing changes.
- **A different key arrives** — the saved primary is *appended* to the secondary seeds array, and the arriving
  key becomes the new primary. Nothing is removed from that array, ever.

## Why this matters

Content sealed under the old primary stays readable: the old key is in the secondary array, and each epoch it
opens is resealed to the new primary. [Unlocking an epoch](./unlocking-an-epoch) walks through that.

The web side keeps no list of older keys. It gets the primary at launch over the bridge, and asks for the
secondary keys array only when the primary cannot open an epoch — held in memory only, never written to the
vault.
