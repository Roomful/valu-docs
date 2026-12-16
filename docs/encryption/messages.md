---
title: 3 · Unlocking a message
pageClass: encryption-page
---

# Unlocking a message

Messages are not sealed to people, they are sealed to the epoch. Whoever holds the epoch's viewing key
([Unlocking a pouch](./pouches)) opens them, and the epoch's viewing key is never the key that encrypts the
bytes: each message gets its own one-time symmetric key.

## What an encrypted message carries

<EncryptionDiagram block="messages.fields" />

## Receiving: open it

<EncryptionDiagram block="messages.receiving" />

## Sending: the mirror image

<EncryptionDiagram block="messages.sending" />

<EncryptionDiagram block="legend" />

## Files follow the same recipe

The file bytes are sealed with a one-time symmetric key agreed against the **resource's** zAddress, and stored
as one blob: `[cipher bytes | tag | nonce]`. The `epk` and version travel as upload metadata. Opening it:
resource viewing key ([Unlocking a pouch](./pouches)) + `epk` → symmetric key → ChaCha20-Poly1305 open.

## When it cannot be opened

If no pouch for that epoch opens (no key, or the user was never made an owner of epoch N), the message is
shown as “ValuVerse can't decrypt this message” with the reason. The ciphertext itself is never wrong; what is
missing is always the epoch viewing key.
