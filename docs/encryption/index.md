---
title: Encryption
pageClass: encryption-page
---

# How the encryption keys work

Everything a user sends through TextChat is sealed with keys derived from one secret: the **seed**. This
section walks through the three decisions that secret goes through — where it comes from, what happens when
a new one arrives, and how a channel epoch gets opened — as diagrams you can play step by step.

Each page runs one flow chart. Pick a scenario, then press **Play** or step through it; the panels beside the
chart show what each store holds at that moment.

## The three walkthroughs

| | What it answers |
| --- | --- |
| [1 · Seed on launch](./seed-on-launch) | Where the seed comes from when the app starts, and why a seed already on the device always wins. |
| [2 · Safe Seed](./safe-seed) | What happens when a new scope root key arrives and one is already saved. |
| [3 · Unlocking an epoch](./unlocking-an-epoch) | How a channel epoch's key is found: the primary key first, then the secondary keys array. |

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
