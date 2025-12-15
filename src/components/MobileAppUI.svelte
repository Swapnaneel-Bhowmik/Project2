<script>
  import WeeklyGraph from './WeeklyGraph.svelte';
  import Toggle from './Toggle.svelte';
  import MiniMap from './MiniMap.svelte';
  import { onDestroy } from 'svelte';

  let {power, bluetooth, gpsOn = true, heatCondition = $bindable() , autoHeating = $bindable(false)} = $props();

  let gps = $state({ lat: 37.7749, lng: -122.4194 });

  let timer = $state();

  let systemActive = $derived(power && bluetooth);


  let steps = $state(5276);
  let speed = $state(4.2);
  let distance = $state(3.9);
  let elevation = $state(42);
  let temp = $state(22);
  let humidity = $state(61);
  let target = $state(8000);
  let notificationsOn = $state(true);
  // let gpsOn = $state(true);
  let wetFeet = $state(false);

  let goalCompleted = $state(false);
  let prevGoalCompleted = $state(false);

  let showNotification = $state(false);

  function triggerGoalNotification() {
    showNotification = true;

    setTimeout(() => {
        showNotification = false;
    }, 3000);
 }

  $effect(()=>{
  if (!systemActive) {
    prevGoalCompleted = goalCompleted;
    return;
  }

  goalCompleted = steps >= target;

  const justCompleted = !prevGoalCompleted && goalCompleted;

  if (justCompleted && notificationsOn) {
    triggerGoalNotification();
  }

  prevGoalCompleted = goalCompleted;
})

  
  // simulate live updates
  //let interval;
  function startUpdates() {
    if (timer) return;

    timer = setInterval(() => {
      // small random walk
      steps += Math.round(Math.random()*14);
      distance = +(steps * 0.0008).toFixed(2);
      speed = +(3 + Math.random()*2.5).toFixed(2);
      elevation = Math.round(30 + Math.sin(Date.now()/15000)*10);
      temp = +(20 + Math.sin(Date.now()/12000)*3).toFixed(1);
      gps.lat += 0.0001;
      gps.lng += 0.00015;
    }, 1200);
  }

  function stopUpdates() {
    clearInterval(timer);
    timer = null;
  }

  $effect( () => {
    if (systemActive) startUpdates();
    else stopUpdates();
  });

  let prevTemp = $state(temp);

  $effect(()=>{
    const fellBelow = prevTemp >= 18 && temp < 18;
    const roseAbove = prevTemp < 18 && temp >= 18;

    if (fellBelow) {
      heatCondition = true;
    }

    if (roseAbove) {
      heatCondition = false;
    }

    prevTemp = temp;
  })

  onDestroy(stopUpdates);
</script>

<style>
  .container { display:flex; flex-direction:column; gap:12px; padding:6px; }
  .row { display:flex; gap:12px; align-items:center; justify-content:space-between; }
  .metrics { display:flex; gap:10px; flex-wrap:wrap; }
  .metric {
    min-width: 140px;
    flex:1;
    background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0));
    border-radius:12px; padding:12px;
    box-shadow: 0 6px 14px rgba(2,6,23,0.04);
  }
  .metric .label { color:var(--muted); font-size:13px; }
  .metric .value { font-weight:800; font-size:18px; margin-top:6px; }
  .small { font-size:13px; color:var(--muted); }
  .row-actions { display:flex; gap:8px; align-items:center; }
  input[type=number] { padding:8px; border-radius:8px; border:1px solid rgba(15,23,42,0.06); width:160px; }
  .mobile-ui {
  position: relative;
}

.paused-overlay {
  position: absolute;
  inset: 0;
  background: rgba(2,6,23,0.6);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
}

.paused-text {
  font-size: 16px;
  font-weight: 600;
  color: #e5e7eb;
  letter-spacing: 0.4px;
}

.mobile-ui.paused {
  filter: grayscale(0.6) brightness(0.75);
}
.goal-toast {
  position: absolute;
  top: 16px;
  left: 50%;
  transform: translateX(-50%);
  padding: 10px 16px;
  background: linear-gradient(135deg, #22c55e, #16a34a);
  color: white;
  font-size: 13px;
  font-weight: 600;
  border-radius: 999px;
  box-shadow: 0 10px 30px rgba(34,197,94,0.35);
  z-index: 20;
}

</style>
<div class="mobile-ui {systemActive ? '' : 'paused'}">

  {#if !systemActive}
    <div class="paused-overlay">
      <div class="paused-text">
        Device Offline
      </div>
    </div>
  {/if}

  <div class="container">
  <div style="display:flex;justify-content:space-between;align-items:center;">
    <div>
      <div style="font-weight:800;font-size:18px;">Companion App</div>
      <div class="small">Live telemetry & control</div>
    </div>
    <div style="display:flex;gap:10px;align-items:center;">
      <div class="small">Notifications</div>
      {#if showNotification}
        <div class="goal-toast">
            🎉 Daily Goal Completed!
        </div>
      {/if}
      <Toggle bind:checked={notificationsOn} />
    </div>
  </div>

  <div class="metrics">
    <div class="metric">
      <div class="label">Steps</div>
      <div class="value">{steps.toLocaleString()}</div>
    </div>
    <div class="metric">
      <div class="label">Distance</div>
      <div class="value">{distance} km</div>
    </div>
    <div class="metric">
      <div class="label">Speed</div>
      <div class="value">{speed} km/h</div>
    </div>
    <div class="metric">
      <div class="label">Elevation</div>
      <div class="value">{elevation} m</div>
    </div>
  </div>

  <div style="display:flex;gap:12px; align-items:stretch;">
    <div style="flex:1;">
      <div class="card">
        <div style="display:flex;justify-content:space-between;align-items:center;">
          <div>
            <div class="label">Sensors</div>
            <div class="small">Temperature / Humidity / Wetness</div>
          </div>
          <div style="text-align:right;">
            <div style="font-weight:700">{temp}°C</div>
            <div class="small">{humidity}%</div>
          </div>
        </div>

        <div style="margin-top:12px; display:flex;gap:8px; align-items:center; justify-content:space-between;">
          <div class="muted">Wet feet</div>
          <div style="font-weight:700;">{wetFeet ? '⚠️ Moist' : 'OK'}</div>
        </div>

        <div style="margin-top:10px; display:flex; gap:10px; align-items:center;">
          <div class="small">Auto Heating</div>
          <Toggle bind:checked={autoHeating} />
        </div>
      </div>
    </div>

    <div style="width:360px;">
      <div class="card">
        <div style="display:flex;justify-content:space-between;align-items:center;">
          <div>
            <div class="label">GPS Mini Map</div>
            <div class="small">Simulated path</div>
          </div>
          <div style="display:flex;gap:8px;align-items:center;">
            <div class="small">GPS</div>
            <Toggle bind:checked={gpsOn} />
          </div>
        </div>

        <div style="margin-top:10px;">
          {#if gpsOn}
          <MiniMap lat={gps.lat} lon={gps.lng} />
          {:else}
          <div class="paused">
            GPS Paused
          </div>
          {/if}
        </div>
      </div>
    </div>
  </div>

  <div class="card">
    <div style="display:flex;justify-content:space-between;align-items:center;">
      <div>
        <div class="label">Target Setter</div>
        <div class="small">Set your daily step goal</div>
      </div>
      <div style="display:flex;align-items:center;gap:8px;">
        <input type="number" min="100" bind:value={target} oninput={e => target = +e.target.value} />
        <button class="btn" onclick={() => alert(`Target set to ${target} steps (dummy)`) }>Save</button>
      </div>
    </div>

    <div style="margin-top:12px;">
      <div class="small">Progress: <strong>{Math.min(100, Math.round((steps/target)*100))}%</strong></div>
      <div style="height:10px; background:#e6eefc; border-radius:8px; overflow:hidden; margin-top:8px;">
        <div style="width:{Math.min(100, (steps/target)*100)}%; height:100%; background:linear-gradient(90deg,var(--accent), #2563eb)"></div>
      </div>
    </div>
  </div>

  <div class="card graph-wrap">
    <div style="display:flex;justify-content:space-between;align-items:center;">
      <div class="label">Weekly Distance</div>
      <div class="small">Today updates live</div>
    </div>

    <div style="margin-top:10px;">
      <WeeklyGraph distanceToday={distance}/>
    </div>
  </div>
</div>

</div>

