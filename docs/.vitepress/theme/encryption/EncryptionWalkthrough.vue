<template>
  <div class="ew">
    <div ref="stageWrap" class="ew-stage-wrap">
      <!-- The diagram is authored at a fixed size (diagram.width × height) and
           scaled down to whatever the content column gives us. -->
      <div class="ew-stage" :style="{width: `${Math.round(diagram.width * scale)}px`, height: `${Math.round(diagram.height * scale)}px`}">
        <div class="ew-canvas" :style="{width: `${diagram.width}px`, height: `${diagram.height}px`, transform: `scale(${scale})`}">
          <svg class="ew-edges" :width="diagram.width" :height="diagram.height" :viewBox="`0 0 ${diagram.width} ${diagram.height}`">
            <defs>
              <marker id="ew-head" orient="auto" markerWidth="5" markerHeight="5" refX="2" refY="2" overflow="visible">
                <path d="M0 0 L4 2 L0 4 Z" fill="context-stroke" />
              </marker>
            </defs>
            <line
              v-for="e in diagram.edges"
              :key="e.id"
              class="ew-edge"
              :class="edgeClass[e.id]"
              :x1="e.from[0]"
              :y1="e.from[1]"
              :x2="e.to[0]"
              :y2="shorten(e)"
              :marker-end="e.head ? 'url(#ew-head)' : undefined"
              :role="e.ariaLabel ? 'img' : undefined"
              :aria-label="e.ariaLabel || undefined"
              :aria-hidden="e.ariaLabel ? undefined : 'true'"
            />
          </svg>

          <!-- A block the scenario passes through is a button onto its own
               step; click it again to reach its later visits. -->
          <button
            v-for="n in diagram.nodes"
            :key="n.id"
            type="button"
            class="ew-node"
            :class="[`tone-${n.tone}`, `shape-${n.shape}`, nodeClass[n.id], {stop: n.stop}]"
            :style="{left: `${n.x}px`, top: `${n.y}px`, width: `${n.w}px`, height: `${n.h}px`}"
            :disabled="!paths.onNode.has(n.id)"
            :aria-current="n.id === step.at ? 'step' : undefined"
            @click="jumpTo(n.id)"
          >
            <span>
              <b>{{ n.title }}</b>
              <span v-if="n.subtitle" class="ew-node-sub">{{ n.subtitle }}</span>
            </span>
          </button>

          <div
            v-for="b in diagram.branchLabels"
            :key="b.id"
            class="ew-branch"
            :class="[branchTone(b), edgeClass[b.followsEdge]]"
            :style="{left: `${b.x}px`, top: `${b.y}px`, width: `${b.w}px`}"
          >{{ b.text }}</div>

          <!-- Follows the step: it sits on the node the narration is talking
               about, so the eye has something to track while playing. -->
          <div class="ew-token" :class="{bad: step.tokBad}" aria-hidden="true" :style="{left: `${anchor[0] - 14}px`, top: `${anchor[1] - 14}px`}">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="8" cy="15" r="4" />
              <path d="M11 12l9-9M17 6l3 3M14 9l2 2" />
            </svg>
          </div>
        </div>
      </div>

      <ul class="ew-legend">
        <li v-for="l in LEGEND" :key="l.tone"><span class="ew-swatch" :class="`tone-${l.tone}`"></span>{{ l.text }}</li>
      </ul>
    </div>

    <aside class="ew-side">
      <div class="ew-pick">
        <label :for="`${screen}-scenario`">Scenario</label>
        <div class="ew-select-wrap">
          <select :id="`${screen}-scenario`" v-model.number="scenarioIndex" class="ew-select">
            <option v-for="(s, n) in screen_.scenarios" :key="s.id" :value="n">{{ s.title }}</option>
          </select>
        </div>
        <span class="ew-pick-sub">{{ scenario.sub }}</span>
      </div>

      <section class="ew-panel ew-narration">
        <div class="ew-panel-head">
          <span class="ew-panel-title">Step {{ index + 1 }} of {{ steps.length }}</span>
          <div class="ew-dots">
            <span v-for="(s, n) in steps" :key="n" class="ew-dot" :class="{done: n < index, now: n === index}"></span>
          </div>
        </div>
        <div :key="`${scenarioIndex}-${index}`" class="ew-narr" aria-live="polite">
          <div class="ew-narr-title">{{ step.title }}</div>
          <p class="ew-narr-body">{{ step.body }}</p>
          <code v-if="step.code" class="ew-narr-code">{{ step.code }}</code>
        </div>
        <div class="ew-controls">
          <button type="button" class="ew-btn" aria-label="Previous step" :disabled="index === 0" @click="go(index - 1)">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M15 18l-6-6 6-6" /></svg>
          </button>
          <button type="button" class="ew-btn primary" @click="toggle">
            <svg v-if="playing" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M8 5v14M16 5v14" /></svg>
            <svg v-else width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M7 5l12 7-12 7z" /></svg>
            {{ playing ? 'Pause' : playLabel }}
          </button>
          <button type="button" class="ew-btn" aria-label="Next step" :disabled="index >= steps.length - 1" @click="go(index + 1)">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 18l6-6-6-6" /></svg>
          </button>
          <button type="button" class="ew-btn" aria-label="Restart scenario" @click="go(0)">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 1 0 3-6.7" /><path d="M3 4v5h5" /></svg>
          </button>
        </div>
      </section>

      <!-- Each screen tracks different things, so the panels under the
           narration are the screen's own; `slots` is what they all read. -->
      <component :is="panels" :slots="slots" :fresh="fresh" :labels="screen_.stateLabels" />
    </aside>
  </div>
</template>

<script setup>
import {computed, markRaw, onBeforeUnmount, onMounted, ref, shallowRef, watch} from 'vue';
import data from '../../encryption/scenarios.json';
import SeedPanels from './SeedPanels.vue';
import SafeSeedPanels from './SafeSeedPanels.vue';
import EpochPanels from './EpochPanels.vue';

// One walkthrough of one screen of the Scooprot encryption explainer: the flow
// chart on the left, the scenario picker, narration and playback on the right.
// Everything it draws comes from scenarios.json (.vitepress/encryption), the
// design canvas's own export; nothing here is hardcoded per screen except
// which panel component tracks that screen's state.

const props = defineProps({
  /** Screen id in scenarios.json: seed-on-launch, safe-seed, unlocking-an-epoch. */
  screen: {type: String, required: true},
});

const PANELS = {
  'seed-on-launch': markRaw(SeedPanels),
  'safe-seed': markRaw(SafeSeedPanels),
  'unlocking-an-epoch': markRaw(EpochPanels),
};

const LEGEND = [
  {tone: 'question', text: 'Question'},
  {tone: 'works', text: 'Works'},
  {tone: 'keyAction', text: 'Seed source / key action'},
  {tone: 'fallback', text: 'Fallback key'},
  {tone: 'stop', text: 'Stops here'},
];

const screen_ = computed(() => data.screens.find(s => s.id === props.screen));
const diagram = computed(() => screen_.value.diagram);
const panels = computed(() => PANELS[props.screen]);

const scenarioIndex = ref(0);
const index = ref(0);
const playing = ref(false);

const scenario = computed(() => screen_.value.scenarios[scenarioIndex.value]);
const steps = computed(() => scenario.value.steps);
const step = computed(() => steps.value[Math.min(index.value, steps.value.length - 1)]);
const playLabel = computed(() => (index.value >= steps.value.length - 1 ? 'Replay' : index.value === 0 ? 'Play' : 'Resume'));

/* ── the diagram's state at this step ─────────────────────────────────────── */

// A node or an edge the chosen scenario never touches is dimmed for the whole
// run; one it has already passed stays lit, and the current one is highlighted.
const paths = computed(() => {
  const onNode = new Set(), onEdge = new Set(), seenNode = new Set(), litEdge = new Set();
  steps.value.forEach((s, n) => {
    onNode.add(s.at);
    if (n <= index.value) seenNode.add(s.at);
    (s.via || []).forEach(e => {
      onEdge.add(e);
      if (n <= index.value) litEdge.add(e);
    });
  });
  return {onNode, onEdge, seenNode, litEdge};
});

const nodeClass = computed(() => {
  const {onNode, seenNode} = paths.value;
  return Object.fromEntries(diagram.value.nodes.map(n =>
    [n.id, !onNode.has(n.id) ? 'is-off' : n.id === step.value.at ? 'is-now' : seenNode.has(n.id) ? 'is-done' : '']));
});

const edgeClass = computed(() => {
  const {onEdge, litEdge} = paths.value;
  return Object.fromEntries(diagram.value.edges.map(e =>
    [e.id, !onEdge.has(e.id) ? 'is-off' : litEdge.has(e.id) ? 'is-lit' : '']));
});

const anchor = computed(() => diagram.value.nodes.find(n => n.id === step.value.at)?.anchor ?? [0, 0]);

const branchTone = b => (b.color === '#15803D' ? 'yes' : 'no');

/** Leave room for the arrow head so it stops short of the node it points at. */
function shorten(e) {
  if (!e.head || e.from[0] !== e.to[0]) return e.to[1];
  return e.to[1] > e.from[1] ? e.to[1] - 4 : e.to[1] + 4;
}

/* ── the side panels' state at this step ─────────────────────────────────── */

// Steps carry a `set` of slot values; folding them over the run gives what the
// panels show, and the last fold's keys are what just changed (they pop).
const folded = computed(() => {
  const current = {...scenario.value.init};
  let last = {};
  for (let n = 0; n <= Math.min(index.value, steps.value.length - 1); n++) {
    const set = steps.value[n].set || {};
    Object.assign(current, set);
    last = set;
  }
  return {current, last};
});

const slots = computed(() => folded.value.current);
const fresh = computed(() => folded.value.last);

/* ── playback ─────────────────────────────────────────────────────────────── */

const timer = shallowRef(null);

function stop() {
  if (timer.value) clearInterval(timer.value);
  timer.value = null;
  playing.value = false;
}

function go(n) {
  stop();
  index.value = Math.max(0, Math.min(steps.value.length - 1, n));
}

/**
 * Clicking a block the scenario visits moves the narration to that block's
 * step. A scenario can pass the same block twice (a retry loop, a reseal), so
 * a click lands on its next visit after the current step and wraps around.
 */
function jumpTo(id) {
  const visits = steps.value.reduce((at, s, n) => (s.at === id ? [...at, n] : at), []);
  if (!visits.length) return;
  go(visits.find(n => n > index.value) ?? visits[0]);
}

function toggle() {
  if (playing.value) return stop();
  const last = steps.value.length - 1;
  if (index.value >= last) index.value = 0;
  if (index.value >= last) return;
  playing.value = true;
  timer.value = setInterval(() => {
    const next = Math.min(last, index.value + 1);
    index.value = next;
    if (next >= last) stop();
  }, data.playback.stepMsDefault);
}

watch(scenarioIndex, () => go(0));
onBeforeUnmount(stop);

/* ── fitting the fixed-size diagram into the content column ──────────────── */

const stageWrap = ref(null);
const scale = ref(1);
let observer = null;

function measure() {
  const el = stageWrap.value;
  if (!el) return;
  // Never upscale: the diagram is drawn at its authored size or smaller.
  scale.value = Math.max(0.35, Math.min(1, el.clientWidth / diagram.value.width));
}

onMounted(() => {
  measure();
  if (typeof ResizeObserver === 'undefined') return;
  observer = new ResizeObserver(measure);
  observer.observe(stageWrap.value);
});

onBeforeUnmount(() => observer?.disconnect());
</script>
