---
title: Encryption
pageClass: encryption-page
---

# How the encryption keys work

Everything a user sends through TextChat is sealed with keys derived from one secret: the **seed**, handed
over as the **scope root key**. This section comes in two halves: where that secret is kept and which one is
used, then what is actually done with it.

## Scope root key storage

Three decisions the secret goes through, as flow charts you can play step by step. Pick a scenario, then
press **Play** or step through it; the panels beside the chart show what each store holds at that moment, and
clicking a block in the chart jumps to its step.

| | What it answers |
| --- | --- |
| [1 · Seed on launch](./seed-on-launch) | Where the seed comes from when the app starts, and why a seed already on the device always wins. |
| [2 · Safe Seed](./safe-seed) | What happens when a new scope root key arrives and one is already saved. |
| [3 · Unlocking an epoch](./unlocking-an-epoch) | How a channel epoch's key is found: the primary key first, then the secondary keys array. |

## How encryption works

What the seed turns into, and how a message or a file is sealed and opened with it.

| | What it answers |
| --- | --- |
| [1 · From the seed to the zAddress](./derivation) | The one derivation every key in the system comes out of, for the user and for every epoch. |
| [2 · Unlocking a pouch](./pouches) | How a member's sealed copy of an epoch's viewing key is opened, and how pouches nest. |
| [3 · Unlocking a message](./messages) | What an encrypted message carries, and the two mirror paths that seal and open it. |
| [4 · Every key at a glance](./key-reference) | Every key in one table: what it is made from, where it lives, what it opens. |

## The words used here

**Seed** — 32 random bytes. Every key below is derived from it, on the device, with no network call.

**Scope root key** — the seed as the seed source hands it over, scoped to this app.

**Primary key** — the key the device currently uses. New content is always sealed to it.

**Secondary keys array** — earlier primary keys, kept so content sealed under them stays readable. Appended to,
never trimmed.

**Epoch** — a slice of a channel's life with its own key. Each member gets a copy of that key sealed to them:
their **pouch**.

**Seed source** — the abstraction the store asks for a seed. Today our server answers it; soon a wallet will,
and nothing above this line changes.

**zAddress** — the shielded address the seed derives. Content is sealed *to* an address; the matching
**viewing key** is what opens it again.

**Pouch** — an epoch's viewing key sealed to one member's zAddress. The server stores it and cannot open it.
