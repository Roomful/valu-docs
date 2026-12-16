---
title: 1 · From the seed to the zAddress
pageClass: encryption-page
---

# From the seed to the zAddress and the viewing key

One secret in, one key pair out. The derivation is deterministic: the same seed yields the same zAddress and
viewing key on every device, so the seed is the only thing that has to travel.

<EncryptionDiagram block="derivation.main" />

<EncryptionDiagram block="legend" />

## The same derivation mints every epoch's own pair

<EncryptionDiagram block="derivation.epochPair" />

Every channel epoch, every encrypted file and every marketplace offer gets its own pair this way. The user
pair is the root; the epoch pairs are what content is actually sealed to. Rotating a channel's key means
minting a new epoch pair.

## What is sealed to which address

- **To the user's zAddress:** the epoch viewing keys, one sealed copy per member. Those sealed copies are the
  **pouches** of [Unlocking a pouch](./pouches). Opened with the user's viewing key.
- **To an epoch's zAddress:** the messages and files of that epoch ([Unlocking a message](./messages)). Opened
  with the epoch's viewing key, which comes out of the pouch.
- **Nothing is sealed to a seed.** The seed is only ever used to derive, never to encrypt.

Where the seed itself comes from, and what happens when a new one arrives, is the other half of this section:
[Seed on launch](./seed-on-launch) and [Safe Seed](./safe-seed).
