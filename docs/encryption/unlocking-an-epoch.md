---
title: 3 · Unlocking an epoch
pageClass: encryption-page
aside: false
---

# Unlocking an epoch

Every channel epoch holds a copy of its key sealed to us. Opening it is a two-step try: the primary key first,
then the secondary keys array.

<EncryptionWalkthrough screen="unlocking-an-epoch" />

## Resealing

When a secondary key is the one that opens an epoch, the epoch key is re-encrypted to the primary address in
the background, test-decrypted, and our copy on the server replaced. Once per epoch per session, and our own
copy only — no other member's pouch is touched. Next time, the primary unlocks it directly.

## What a locked epoch means

Nothing is corrupt. The ciphertext is fine; what is missing is the epoch viewing key, so the content shows as
undecryptable with the reason. A plain desktop browser has no native app to ask for secondary keys, so it can
sit in this state until the mobile app — which still holds the older key — opens that epoch and reseals it.

## Pouches nest

A file's pouch is sealed to the channel epoch, not to each member, so anyone who can open the channel epoch
can open all of its files. Resource and marketplace epochs loaded on their own do not try secondary keys.
