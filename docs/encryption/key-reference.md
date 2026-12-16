---
title: 4 · Every key at a glance
pageClass: encryption-page
aside: false
---

# Every key at a glance

Who holds what, where it lives, and what it opens.

<EncryptionDiagram block="reference.table" />

<EncryptionDiagram block="legend" />

## Where this was read from

Everything on these pages is confirmed against the web store in `valusocial-web`: `CryptographyService.js`
(derivation, encrypt, decrypt, file encryption, epoch creation), `Contexts/EncryptionContext.js` and
`Stores/ChannelEncryptionContext.js` (pouch opening and the context chain), `TextChatStore.js` (what a message
carries and the decrypt path), and `docs/cryptography.md`.

The Sapling mathematics itself — the curve, the key agreement, the note encryption — runs inside the compiled
WebAssembly module and is not readable from the JavaScript, so it is described here by what goes in and what
comes out.
