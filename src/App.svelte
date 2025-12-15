<script>
  import ShoeDisplay from './components/ShoeDisplay.svelte';
  import MobileAppUI from './components/MobileAppUI.svelte';
  import { onMount } from 'svelte';

  let dark = $state(false);
  let power = $state(true);
  let bluetooth = $state(true);
  let gpsOn = $state(true);
  let heatCondition = $state(false);
  let autoHeating = $state(false);

  function toggleDark(){
    dark = !dark;
    if (dark) document.body.classList.add('dark');
    else document.body.classList.remove('dark');
  }

  onMount(()=>{
    // respect system dark mode initially
    const preferDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
    if(preferDark) { dark = true; document.body.classList.add('dark'); }
  });
</script>

<style>
  .header {
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:12px;
    padding: 6px 0 12px 0;
  }
  .title {
    font-size:18px;
    font-weight:700;
  }
  .subtitle { color: var(--muted); font-size:13px; }
</style>

<div class="app-root">
  <div style="display:flex;flex-direction:column;gap:12px; width:100%;">
    <div class="header">
      <div>
        <div class="title">Smart Shoe — Product Display</div>
        <div class="subtitle">Left: Product Display / Right: Companion Mobile App UI</div>
      </div>
      <div style="display:flex; gap:12px; align-items:center;">
        <button class="btn" onclick={toggleDark}>{dark ? 'Light Mode' : 'Dark Mode'}</button>
      </div>
    </div>

    <div style="display:flex; gap:28px; align-items:stretch;">
      <div class="panel-left">
        <div class="shoe-frame">
          <ShoeDisplay bind:power bind:bluetooth {heatCondition} {autoHeating}/>
        </div>
      </div>

      <div class="panel-right">
        <MobileAppUI {power} {bluetooth} {gpsOn} bind:heatCondition bind:autoHeating/>
      </div>
    </div>
  </div>
</div>
