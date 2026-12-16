<template>
  <section class="ew-panel">
    <div class="ew-panel-title">Native keystore right now</div>
    <div class="ew-keyrows">
      <div v-for="r in KEYSTORE" :key="r.key" class="ew-keyrow">
        <span class="ew-keyrow-name">{{ r.name }}</span>
        <span class="ew-chip mono" :class="chip(r.key, r.set).cls">{{ chip(r.key, r.set).label }}</span>
      </div>
    </div>
  </section>

  <section class="ew-panel">
    <div class="ew-panel-title">What the web store sees</div>
    <p class="ew-panel-note">Keys reach the TextChat crypto store over the bridge</p>
    <div class="ew-wcard primary" :class="{now: focus === 'p' || focus === 'pseal'}">
      <span class="ew-wcard-title">Primary key</span>
      <span class="ew-wcard-sub">Handed over at launch (tab 1) → seals new content: epochs, messages, files</span>
    </div>
    <div class="ew-wcard secondary" :class="{now: focus === 's' || focus === 'sunl'}">
      <span class="ew-wcard-title">Secondary keys array</span>
      <span class="ew-wcard-sub">Requested only when the primary can’t unlock an epoch → unlock, then reseal (tab 3)</span>
    </div>
    <div class="ew-keyrows">
      <div v-for="r in WEB" :key="r.key" class="ew-keyrow">
        <span class="ew-keyrow-name">{{ r.name }}</span>
        <span class="ew-chip mono" :class="chip(r.key, r.set).cls">{{ chip(r.key, r.set).label }}</span>
      </div>
    </div>
    <p class="ew-callout">
      <b>Why this matters.</b> Content sealed under the old primary stays readable: the old key is in the secondary array, and
      each epoch it opens is resealed to the new primary. Bookkeeping from <code>docs/cryptography.md</code> §5.3.
    </p>
  </section>
</template>

<script setup>
// Tab 2's state panels: the native keystore's three slots, and what the web
// store ends up with. `wf` is not a value but a focus marker — which of the two
// web-side cards the current step is talking about.

import {computed} from 'vue';

const props = defineProps({
  slots: {type: Object, required: true},
  fresh: {type: Object, required: true},
  labels: {type: Object, required: true},
});

// `set` names which of the screen's two label tables reads the slot: single
// keys (VAL) or the secondary seeds array (SECV).
const KEYSTORE = [
  {key: 'recv', name: 'Received', set: 'VAL'},
  {key: 'prim', name: 'Primary', set: 'VAL'},
  {key: 'sec', name: 'Secondary', set: 'SECV'},
];

const WEB = [
  {key: 'wv', name: 'Web vault', set: 'VAL'},
  {key: 'wm', name: 'Web memory', set: 'SECV'},
];

const focus = computed(() => props.slots.wf || '');

function chip(key, set) {
  const [label, tone] = props.labels[set][props.slots[key]];
  return {label, cls: [tone, key in props.fresh ? 'is-new' : '']};
}
</script>
