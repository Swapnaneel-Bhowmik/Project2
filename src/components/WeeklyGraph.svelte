<script>
  import { spring } from 'svelte/motion';

  let {distanceToday} = $props(); // live data passed from MobileUI

  // Dummy weekly data for other days
  let week = [
    { day: 'Sun', value: 4.0 },
    { day: 'Mon', value: 7.0 },
    { day: 'Tue', value: 4.2 },
    { day: 'Wed', value: 9.1 },
    { day: 'Thu', value: 5.2 },
    { day: 'Fri', value: 13.3 },
    { day: 'Sat', value: 4.0 } // placeholder for today
  ];

  const maxVal = 16; // max value for scaling
  const WeekDay = $derived(new Date().getDay());
  // Spring for today's bar
  //console.log(week[WeekDay].day)
  const today = $derived(spring(week[WeekDay].value, { stiffness: 0.08, damping: 0.6 }));

  // Update spring whenever distanceToday changes
  $effect(()=>{today.set(distanceToday)});

  // Y-axis labels
  const yAxisLabels = [maxVal, maxVal*0.75, maxVal*0.5, maxVal*0.25, 0];
</script>

<style>
  .wrap { display:flex; flex-direction:row; width:100%; gap:12px; align-items:flex-end; padding-left:40px; }
  .y-axis { position:absolute; left:0; top:6px; bottom:6px; display:flex; flex-direction:column; justify-content:space-between; font-size:10px; color:#475569; }
  .bar-column { display:flex; flex-direction:column; align-items:center; transform: translateY(58px)}
  .bar {
    width: 38px;
    border-radius:8px 8px 6px 6px;
    background: linear-gradient(180deg, rgba(59,130,246,0.95), rgba(37,99,235,0.95));
    box-shadow: 0 6px 14px rgba(37,99,235,0.12);
    display:flex;
    align-items:flex-end;
    justify-content:center;
    transition: height .24s ease;
  }
  .bar.today { background: linear-gradient(180deg,#10b981,#06b6d4); box-shadow: 0 8px 20px rgba(16,185,129,0.14); }
  .label { font-size:12px; margin-top:6px; text-align:center; color:#475569; }
  .value-badge { font-size:12px; color:white; padding:4px 6px; border-radius:6px; margin-bottom:8px; }
</style>

<div style="position:relative; width:100%; height:160px;">
  <!-- Y-axis -->
  <div class="y-axis">
    <div style="text-align:right; font-size:10px; margin-bottom:4px;">km</div>
    {#each yAxisLabels as val}
      <span>{val.toFixed(1)}</span>
    {/each}
  </div>

  <!-- Bars -->
  <div class="wrap">
    {#each week as item, i (item.day)}
      <div class="bar-column">
        {#if i === WeekDay}
          <div class="bar today" style="height: {($today / maxVal) * 110}px;">
            <div class="value-badge">{$today.toFixed(2)} </div>
          </div>
        {:else}
          <div class="bar" style="height: {(item.value / maxVal) * 110}px;">
            <div class="value-badge">{item.value}</div>
          </div>
        {/if}
        <div class="label">{item.day}</div>
      </div>
    {/each}
  </div>
</div>
