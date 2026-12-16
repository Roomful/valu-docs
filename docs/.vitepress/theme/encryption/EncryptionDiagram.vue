<template>
  <!-- the legend of the five tones, shared by the four pages -->
  <ul v-if="block === 'legend'" class="ed-legend">
    <li v-for="l in data.legend" :key="l.tone"><span class="ed-swatch" :class="`tone-${l.tone}`"></span>{{ l.text }}</li>
  </ul>

  <!-- a chain of cards, arrow between each: the derivation and the two
       message paths. An item may be a stack, and then the arrow points at
       the pair (one derivation, two keys out). -->
  <div v-else-if="b.kind === 'chain'" class="ed-chain" :class="{compact: b.compact}">
    <template v-for="(item, n) in b.items" :key="n">
      <span v-if="n" class="ed-arrow" aria-hidden="true">
        <svg width="22" height="14" viewBox="0 0 22 14" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M1 7h18M14 2l5 5-5 5" /></svg>
      </span>
      <div v-if="item.stack" class="ed-stack">
        <article v-for="(card, k) in item.stack" :key="k" class="ed-card" :class="`tone-${card.tone}`">
          <span v-if="card.badge" class="ed-badge">{{ card.badge }}</span>
          <h4 class="ed-card-title">{{ card.title }}</h4>
          <p v-if="card.body" class="ed-card-body"><Inline :text="card.body" /></p>
        </article>
      </div>
      <article v-else class="ed-card" :class="`tone-${item.tone}`">
        <span v-if="item.badge" class="ed-badge">{{ item.badge }}</span>
        <h4 class="ed-card-title"><Inline :text="item.title" /></h4>
        <p v-if="item.body" class="ed-card-body"><Inline :text="item.body" /></p>
      </article>
    </template>
  </div>

  <!-- numbered steps down the page: opening a pouch -->
  <ol v-else-if="b.kind === 'steps'" class="ed-steps">
    <li v-for="(item, n) in b.items" :key="n" class="ed-step">
      <span class="ed-step-no" aria-hidden="true">{{ n + 1 }}</span>
      <article class="ed-card" :class="`tone-${item.tone}`">
        <span v-if="item.badge" class="ed-badge">{{ item.badge }}</span>
        <h4 class="ed-card-title"><Inline :text="item.title" /></h4>
        <p v-if="item.body" class="ed-card-body"><Inline :text="item.body" /></p>
      </article>
    </li>
  </ol>

  <!-- a ladder: each rung opens or yields the next one -->
  <div v-else-if="b.kind === 'ladder'" class="ed-ladder">
    <template v-for="(item, n) in b.items" :key="n">
      <div v-if="n" class="ed-rung" aria-hidden="true">{{ b.labels[n - 1] }} ↓</div>
      <article class="ed-card ed-rung-card" :class="`tone-${item.tone}`">
        <h4 class="ed-card-title">{{ item.title }}</h4>
        <p v-if="item.sub" class="ed-card-body"><Inline :text="item.sub" /></p>
      </article>
    </template>
  </div>

  <!-- cards side by side, no order implied: what a message carries -->
  <div v-else-if="b.kind === 'cards'" class="ed-cards">
    <article v-for="(item, n) in b.items" :key="n" class="ed-card" :class="`tone-${item.tone}`">
      <h4 class="ed-card-title" :class="{code: item.code}">{{ item.title }}</h4>
      <p v-if="item.body" class="ed-card-body"><Inline :text="item.body" /></p>
    </article>
  </div>

  <!-- every key at a glance -->
  <div v-else-if="b.kind === 'table'" class="ed-table-wrap">
    <table class="ed-table">
      <thead>
        <tr><th v-for="c in b.columns" :key="c" scope="col">{{ c }}</th></tr>
      </thead>
      <tbody>
        <tr v-for="r in b.rows" :key="r.thing">
          <th scope="row">{{ r.thing }}</th>
          <td><span class="ed-kind" :class="`tone-${r.kind}`">{{ r.kind }}</span></td>
          <td><Inline :text="r.from" /></td>
          <td><Inline :text="r.lives" /></td>
          <td><Inline :text="r.does" /></td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import {computed, h} from 'vue';
import data from '../../encryption/how-encryption-works.json';

// One block of the "how encryption works" explainer, drawn from
// .vitepress/encryption/how-encryption-works.json — the design hand-off's four
// pages, one entry per diagram block. Pages name a block and nothing else, so
// the wording and the tones live in the data, not in the markdown.

const props = defineProps({
  /** `legend`, or a `page.block` key from the JSON's `blocks`. */
  block: {type: String, required: true},
});

const b = computed(() => data.blocks[props.block] ?? {});

// The hand-off's copy carries bold, code spans and cross-references. Parsing
// the three of them here keeps the data a plain string and the output plain
// nodes — no v-html, so nothing in the JSON can inject markup.
const INLINE = /\*\*(.+?)\*\*|`(.+?)`|\[(.+?)\]\((.+?)\)/g;

const Inline = (p) => {
  const out = [];
  let at = 0;
  for (const m of p.text.matchAll(INLINE)) {
    if (m.index > at) out.push(p.text.slice(at, m.index));
    if (m[1] !== undefined) out.push(h('strong', m[1]));
    else if (m[2] !== undefined) out.push(h('code', m[2]));
    else out.push(h('a', {href: m[4]}, m[3]));
    at = m.index + m[0].length;
  }
  if (at < p.text.length) out.push(p.text.slice(at));
  return out;
};
Inline.props = {text: {type: String, required: true}};
</script>
