<script>
  import Toggle from './Toggle.svelte';
  import { tweened } from 'svelte/motion';
  import { cubicOut } from 'svelte/easing';
  import { onMount } from 'svelte';

  let {power = $bindable(false), bluetooth = $bindable(false), heatCondition, autoHeating} = $props();
  let heating = $state(false);
  let wet = $state(false);
  let ambientDark = $state(false);

  const rotation = tweened(0, { duration: 900, easing: cubicOut });
  let angle = $state(0);
  let anim = $state();

  function rotate() {
    angle = (angle + 0.6) % 360;
    rotation.set(angle);
    anim = requestAnimationFrame(rotate);
  }

  onMount(() => {
    rotate();
    return () => cancelAnimationFrame(anim);
  });

  let prevAutoHeating = $state(autoHeating);
  let prevHeatCondition = $state(heatCondition);

  $effect(() => {
    const autoOn  = !prevAutoHeating && autoHeating;
    const autoOff = prevAutoHeating && !autoHeating;

    const heatOn  = !prevHeatCondition && heatCondition;
    const heatOff = prevHeatCondition && !heatCondition;

    /* 🔥 TURN ON */
    if (
      (autoOn && heatCondition) ||
      (heatOn && autoHeating)
    ) {
      heating = true;
    }

    /* ❄ TURN OFF */
    if (
      (autoOff && heatCondition) ||
      (heatOff && autoHeating)
    ) {
      heating = false;
    }

    prevAutoHeating = autoHeating;
    prevHeatCondition = heatCondition;
  });
</script>

<style>
/* =========================
   OVERALL LAYOUT
========================= */

.displaying {
  display: flex;
  flex-direction: column;
  width: 880px;
  height: 950px;
  gap: 14px;
  overflow: hidden;
}

/* =========================
   TOP HALF: CONTROLS
========================= */

.top {
  flex: 0 0 48%;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: flex-start;
}

.controls {
  width: 100%;
  max-width: 720px;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 12px;
  padding: 10px 15px 10px 15px;
  position: relative;

}

/* =========================
   DISABLED STATE (POWER OFF)
========================= */

.controls.disabled {
  opacity: 0.55;
  pointer-events: none;
  filter: grayscale(0.6);
}

/* Allow power button even when disabled */
.controls.disabled .card:first-child {
  pointer-events: auto;
  opacity: 1;
  filter: none;
}

/* Disabled buttons look inactive */
.btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}


/* =========================
   CONTROL CARDS
========================= */

.card {
  background: linear-gradient(180deg, #e4e6eb, #d2d4df85);
  border-radius: 14px;
  padding: 10px 12px 10px 12px;
  box-shadow:
    inset 0 1px 0 rgba(255,255,255,0.04),
    0 6px 16px rgba(2,6,23,0.45);
}

.row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
}

/* =========================
   TYPOGRAPHY (COMPACT)
========================= */

.label {
  font-size: 12px;
  font-weight: 600;
  color: #0e2f9e;
}

.big {
  font-size: 18px;
  font-weight: 700;
  color: #e5e7eb;
}

.muted {
  font-size: 12px;
  color: #94a3b8;
}

/* =========================
   BUTTONS (SMALL)
========================= */

.btn {
  padding: 6px 10px;
  font-size: 12px;
  font-weight: 600;
  border-radius: 8px;
  background: linear-gradient(180deg, #eceff3dc, #3d5dd1dc);
  color: #e5e7eb;
  border: 1px solid rgba(148,163,184,0.18);
  cursor: pointer;
  transition: background 0.2s ease, transform 0.15s ease;
}

.btn:hover {
  background: linear-gradient(180deg, #334155, #020617);
}

.btn:active {
  transform: scale(0.96);
}

/* =========================
   LED CLUSTER (CONTROL SIDE)
========================= */

.led {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  opacity: 0.35;
}

.power-on { background:#34d399; }
.bt-on { background:#60a5fa; }
.heat-on { background:#fb923c; }

.led-glow {
  grid-column: 1 / -1;
  justify-self: end;
  display: flex;
  gap: 8px;
  margin-top: 4px;
}

/* =========================
   BOTTOM HALF: SHOE
========================= */

.bottom {
  flex: 1;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.shoe-area {
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  perspective: 1200px;
}

/* =========================
   3D SHOE
========================= */
/* =========================
   REALISTIC SHOE GEOMETRY
========================= */

.shoe-3d {
  width: 420px;
  height: 180px;
  position: relative;
  transform-style: preserve-3d;
}

/* ---- Upper body ---- */
.shoe-upper {
  position: absolute;
  width: 380px;
  height: 120px;
  left: 20px;
  top: 20px;
  background: linear-gradient(135deg, #2563eb, #0ea5a9);
  border-radius: 80px 120px 60px 60px;
  transform: translateZ(18px);
  box-shadow: inset -12px -6px 18px rgba(255,255,255,0.15);
}

/* ---- Toe cap (rounded front) ---- */
.shoe-toe {
  position: absolute;
  width: 120px;
  height: 90px;
  left: 0;
  top: 36px;
  background: linear-gradient(135deg, #3b82f6, #06b6d4);
  border-radius: 80% 120% 60% 60%;
  transform: translateZ(22px);
}

/* ---- Heel ---- */
.shoe-heel {
  position: absolute;
  width: 90px;
  height: 110px;
  right: 0;
  top: 26px;
  background: linear-gradient(135deg, #1e40af, #0284c7);
  border-radius: 40px 60px 40px 40px;
  transform: translateZ(16px);
}

/* ---- Midsole ---- */
.shoe-midsole {
  position: absolute;
  width: 400px;
  height: 36px;
  left: 10px;
  bottom: 14px;
  background: linear-gradient(180deg, #e5e7eb, #cbd5f5);
  border-radius: 60px;
  transform: translateZ(6px);
}

/* ---- Outsole ---- */
.shoe-outsole {
  position: absolute;
  width: 410px;
  height: 22px;
  left: 6px;
  bottom: 6px;
  background: linear-gradient(180deg, #020617, #020617);
  border-radius: 60px;
  transform: translateZ(0);
  opacity: 0.85;
}

.slice {
  position: absolute;
  width: 420px;
  height: 220px;
  border-radius: 40px;
  filter: drop-shadow(0 10px 20px rgba(2,6,23,0.35));
}

.slice-1 {
  background: linear-gradient(120deg,#0ea5a9,#2563eb);
  transform: translateZ(-18px) scale(.96) rotateX(12deg);
}

.slice-2 {
  background: linear-gradient(120deg,#60a5fa,#0ea5a9);
  transform: translateZ(-8px) scale(.98);
}

.slice-3 {
  background: linear-gradient(120deg,#3b82f6,#06b6d4);
  transform: translateZ(6px) scale(1.02);
}

.slice-4 {
  background: linear-gradient(120deg,#7dd3fc,#60a5fa);
  transform: translateZ(20px) scale(1.04);
}

/* =========================
   SHOE LEDs
========================= */

.shoe-leds {
  position: absolute;
  left: 36px;
  top: 52px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  transform: translateZ(26px);
}


.shoe-led {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #475569;
  transition: box-shadow .25s, background .25s;
}

.shoe-led.bt { background: #60a5fa; }
.shoe-led.heat { background: #fb923c; }

.shoe-led.on {
  box-shadow: 0 0 14px rgba(99,102,241,0.8);
}

/* =========================
   RESPONSIVE SAFETY
========================= */

@media (max-width: 900px) {
  .controls {
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  }

  .shoe-3d {
    scale: 0.92;
  }
}

@media (max-width: 640px) {
  .controls {
    grid-template-columns: 1fr;
  }

  .bottom {
    min-height: 280px;
  }
}

</style>

<div class="displaying">

  <!-- ================= TOP: CONTROLS ================= -->
  <div class="top">
    <div class="controls {power ? '' : 'disabled'}">

      <div class="card">
        <div class="row">
          <div>
            <div class="label">Power</div>
            <div class="big">{power ? 'ON' : 'OFF'}</div>
          </div>
          <button class="btn" onclick={() => power = !power}>
            {power ? 'Shutdown' : 'Power On'}
          </button>
        </div>
      </div>

      <div class="card">
        <div class="label">Bluetooth</div>
        <div class="row">
          <div style="display:flex;align-items:center;gap:10px;">
            <div
              class="led bt-on"
              style="opacity:{bluetooth ? 1 : 0.25};
                     box-shadow:{bluetooth && ambientDark ? '0 0 12px rgba(96,165,250,.8)' : 'none'}">
            </div>
            <div class="muted">{bluetooth ? 'Connected' : 'Disconnected'}</div>
          </div>
          <button class="btn" disabled={!power} onclick={() => bluetooth = !bluetooth}>
            {bluetooth ? 'Disconnect' : 'Connect'}
          </button>
        </div>
      </div>

      <div class="card">
        <div class="label">Foot Heating (auto)</div>
        <div class="row">
          <div class="muted">Heating is {heating ? 'ON' : 'OFF'}</div>
          <button class="btn" disabled={!power} onclick={() => heating = !heating}>
            {heating ? 'Disable' : 'Enable'}
          </button>
        </div>
        <div class="muted" style="margin-top:6px;font-size:13px;">
          Auto-heating below 18°C (simulated)
        </div>
      </div>

      <div class="card">
        <div class="label">Wet Feet Warning</div>
        <div class="row">
          <div class="muted">{wet ? 'Moisture detected' : 'Dry'}</div>
          <button class="btn" disabled={!power} onclick={() => wet = !wet}>
            {wet ? 'Clear' : 'Simulate Wet'}
          </button>
        </div>
      </div>

      <div class="card" style="display:flex;justify-content:space-between;align-items:center;">
        <div>
          <div class="label">Ambient Darkness</div>
          <div class="muted">Boost LED glow</div>
        </div>
        <Toggle bind:checked={ambientDark} disabled={!power}/>
      </div>

      <div class="led-glow">
        <div class="led power-on" style="opacity:{power ? 1 : .25}"></div>
        <div class="led bt-on" style="opacity:{bluetooth ? 1 : .25}"></div>
        <div class="led heat-on" style="opacity:{heating ? 1 : .25}"></div>
      </div>

    </div>
  </div>

  <!-- ================= BOTTOM: SHOE ================= -->
  <div class="bottom">
    <div class="shoe-area">
      <div
        class="shoe-3d"
        style="transform: rotateY({$rotation}deg) rotateX(6deg);"
      >
        <div class="shoe-upper"></div>
        <div class="shoe-toe"></div>
        <div class="shoe-heel"></div>
        <div class="shoe-midsole"></div>
        <div class="shoe-outsole"></div>


        <div class="shoe-leds">
          <div class="shoe-led bt {bluetooth && ambientDark ? 'on' : ''}"></div>
          <div class="shoe-led heat {heating && ambientDark ? 'on' : ''}"></div>
          <div class="shoe-led {power && ambientDark ? 'on' : ''}"></div>
        </div>
      </div>
    </div>
  </div>

</div>
