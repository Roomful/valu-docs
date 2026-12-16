---
title: 2 · Unlocking a pouch
pageClass: encryption-page
---

# Unlocking a pouch

A pouch is one member's sealed copy of an epoch's viewing key. The server keeps one pouch per member next to
the epoch, and can open none of them. Opening your pouch is what turns “I am a member” into “I can read this
epoch”.

<EncryptionDiagram block="pouches.steps" />

<EncryptionDiagram block="legend" />

## Pouches nest: user → channel → resource

<EncryptionDiagram block="pouches.nesting" />

A file's pouch is sealed to the channel, not to each member, so a new member who can open the channel epoch
can open all of its files. Sharing a file into another encrypted channel adds a second pouch sealed to that
channel's epoch; the file bytes are never re-encrypted.

## Where this runs

The pouch is the epoch's owner-key row — `vkCypher` + `vkEpk` + `ownerZAddress` — and it is opened in
`EncryptionContext.setEpochData`. The context it produces is cached for the session, which is why the cost of
opening a pouch is paid once per epoch and not once per message.
