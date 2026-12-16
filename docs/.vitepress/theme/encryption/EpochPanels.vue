<template>
  <section class="ew-panel">
    <div class="ew-panel-title">Keys in play</div>
    <div class="ew-pouch">
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <rect x="4" y="11" width="16" height="10" rx="2" /><path d="M8 11V7a4 4 0 0 1 8 0v4" />
      </svg>
      <span class="ew-pouch-text">
        <span class="ew-pouch-label">Our pouch for epoch 7, sealed to</span>
        <span class="ew-pouch-addr">{{ pouch.addr }}</span>
      </span>
      <span class="ew-chip" :class="pouch.cls">{{ pouch.label }}</span>
    </div>

    <div class="ew-keyrows">
      <div class="ew-keyrow">
        <span class="ew-keyrow-role">Primary</span>
        <span class="ew-keyrow-addr">{{ ADDR.p }}</span>
        <span class="ew-chip" :class="chip('p').cls">{{ chip('p').label }}</span>
      </div>
      <template v-if="slots.sec !== 'empty'">
        <div v-for="r in SECONDARY" :key="r.key" class="ew-keyrow">
          <span class="ew-keyrow-role">{{ r.role }}</span>
          <span class="ew-keyrow-addr">{{ ADDR[r.key] }}</span>
          <span class="ew-chip" :class="chip(r.key).cls">{{ chip(r.key).label }}</span>
        </div>
      </template>
      <p v-else class="ew-empty">Secondary keys array is empty: a plain desktop browser has no native app to ask.</p>
    </div>
  </section>

  <section class="ew-panel">
    <div class="ew-panel-title">Opening the pouch, on the device</div>
    <div class="ew-grid-2">
      <div v-for="(t, n) in OPENING" :key="t" class="ew-prow" :class="rowState(n + 1)">
        <span class="ew-prow-n">{{ n + 1 }}</span>
        <span class="ew-prow-text">{{ t }}</span>
      </div>
    </div>
  </section>

  <section class="ew-panel">
    <div class="ew-panel-title">Pouches nest</div>
    <!-- The top three light up together once an epoch is open: that is the
         chain the walkthrough just unlocked. -->
    <div class="ew-nest">
      <template v-for="(r, n) in NESTING" :key="r.title">
        <div class="ew-nest-row" :class="[r.tone, {on: n < 3 && slots.nest === 'on'}]">
          <span class="ew-nest-title">{{ r.title }}</span>
          <span class="ew-nest-sub">{{ r.sub }}</span>
        </div>
        <span v-if="n < NESTING.length - 1" class="ew-nest-arrow">↓ {{ r.verb }}</span>
      </template>
    </div>
  </section>
</template>

<script setup>
// Tab 3's state panels: whose key the epoch's pouch was sealed to, which keys
// have been tried, how far the decryption has got, and how the pouches nest.

import {computed} from 'vue';

const props = defineProps({
  slots: {type: Object, required: true},
  fresh: {type: Object, required: true},
  labels: {type: Object, required: true},
});

// Sample zAddresses, for reading only: `stateLabels.POUCH` carries the pouch's
// own address, these are the keys it is tried against.
const ADDR = {p: 'zs1…7KQ', s1: 'zs1…Q2T', s2: 'zs1…M9P'};

const SECONDARY = [
  {key: 's1', role: 'Secondary #1'},
  {key: 's2', role: 'Secondary #2'},
];

const OPENING = ['Fetch epoch N', 'Pick the viewing key', 'Note decryption (verus_v1)', 'Encryption context'];

const NESTING = [
  {title: 'User viewing key', sub: 'from the seed (tab 1)', tone: 'key', verb: 'opens'},
  {title: 'Channel epoch pouch', sub: 'sealed to the user’s zAddress', tone: 'pouch', verb: 'yields'},
  {title: 'Channel epoch viewing key', sub: 'what the pouch protects', tone: 'key', verb: 'opens'},
  {title: 'Resource (file) pouch', sub: 'sealed to the channel epoch’s zAddress', tone: 'pouch', verb: 'yields'},
  {title: 'Resource viewing key', sub: 'opens the file bytes', tone: 'key'},
];

const pouch = computed(() => {
  const [addr, label, tone] = props.labels.POUCH[props.slots.pouch];
  return {addr, label, cls: [tone, 'pouch' in props.fresh ? 'is-new' : '']};
});

function chip(key) {
  const [label, tone] = props.labels.KEY[props.slots[key]];
  return {label, cls: [tone, key in props.fresh ? 'is-new' : '']};
}

/** The step the decryption has reached; the one it failed at shows as bad. */
function rowState(row) {
  const at = props.slots.pr;
  if (props.slots.bad && row === at) return 'bad';
  return row < at ? 'done' : row === at ? 'now' : '';
}
</script>
