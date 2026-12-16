<template>
  <section class="ew-panel">
    <div class="ew-panel-title">Where the seed is right now</div>
    <div class="ew-grid-2">
      <div v-for="s in SLOTS" :key="s.key" class="ew-slot">
        <span class="ew-slot-name">{{ s.name }}</span>
        <span class="ew-chip" :class="chip(s.key).cls">{{ chip(s.key).label }}</span>
      </div>
    </div>
  </section>

  <section class="ew-panel">
    <div class="ew-panel-title">From the seed to the keys</div>
    <!-- Lit once the seed has actually been derived, dim until then. -->
    <div class="ew-grid-2" :class="slots.dv === 'on' ? 'ew-derived-on' : 'ew-derived-off'">
      <div v-for="d in DERIVATION" :key="d.title" class="ew-derive" :class="d.tone">
        <span class="ew-derive-kind">{{ d.kind }}</span>
        <span class="ew-derive-title">{{ d.title }}</span>
        <span class="ew-derive-sub">{{ d.sub }}</span>
      </div>
    </div>
  </section>
</template>

<script setup>
// Tab 1's state panels: which store holds the seed at this step, and what the
// seed turns into once it is derived. Slot values come from the scenario's
// `init`/`set`; their wording comes from the screen's `stateLabels.SLOT`.

const props = defineProps({
  slots: {type: Object, required: true},
  fresh: {type: Object, required: true},
  labels: {type: Object, required: true},
});

const SLOTS = [
  {key: 'ks', name: 'Native keystore'},
  {key: 'vault', name: 'Device vault'},
  {key: 'src', name: 'Seed source'},
  {key: 'mem', name: 'Device memory'},
];

const DERIVATION = [
  {kind: 'SECRET', title: 'Seed', sub: '32 random bytes', tone: 'secret'},
  {kind: 'ON THE DEVICE', title: 'Sapling derivation', sub: 'WASM, no network', tone: 'local'},
  {kind: 'PUBLIC', title: 'zAddress', sub: 'published; others seal to it', tone: 'public'},
  {kind: 'SECRET', title: 'Viewing key', sub: 'memory only', tone: 'secret'},
];

function chip(key) {
  const [label, tone] = props.labels.SLOT[props.slots[key]];
  return {label, cls: [tone, key in props.fresh ? 'is-new' : '']};
}
</script>
