<script>
  let {checked = $bindable(false), disabled = false} = $props();

  function toggle(){
    !disabled && (checked = !checked);
    // dispatch not needed for dummy UI, but could use createEventDispatcher if desired
  }

  function keypress(e){
    if(e.key === ' ' || e.key === 'Enter'){ e.preventDefault(); toggle(); }
  }
</script>

<style>
  .toggle {
    width: 52px;
    height: 28px;
    border-radius: 30px;
    background: rgba(15,23,42,0.06);
    display:inline-flex;
    align-items:center;
    padding:3px;
    cursor:pointer;
    transition: background .2s;
  }
  .toggle.on { background: linear-gradient(90deg,var(--accent), #2563eb); box-shadow: 0 6px 16px rgba(59,130,246,0.16); }
  .knob {
    width:22px; height:22px; border-radius:22px; background:white; box-shadow:0 2px 6px rgba(2,6,23,0.12); transform:translateX(0); transition: transform .18s cubic-bezier(.2,.9,.3,1);
  }
  .toggle.on .knob { transform:translateX(24px); }
</style>

<div class="toggle {checked ? 'on' : ''}" role="switch" aria-checked={checked} tabindex="0" onclick={toggle} onkeydown={keypress}>
  <div class="knob"></div>
</div>
