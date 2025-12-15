<script>
  import { onMount } from 'svelte';

  let {lat = 37.7749, lon = -122.4194} = $props();

  let canvas = $state();
  let ctx = $state();
  let w = $state(320), h = $state(180);
  let t = $state(0);

  function draw(){
    if(!ctx) return;
    ctx.clearRect(0,0,w,h);

    // background tile-like gradient
    const g = ctx.createLinearGradient(0,0,w,h);
    g.addColorStop(0, '#e6f3ff');
    g.addColorStop(1, '#dff6ff');
    ctx.fillStyle = g;
    ctx.fillRect(0,0,w,h);

    // grid to simulate map
    ctx.strokeStyle = 'rgba(6,21,37,0.06)';
    for(let x=0;x<w;x+=20){
      ctx.beginPath(); ctx.moveTo(x,0); ctx.lineTo(x,h); ctx.stroke();
    }
    for(let y=0;y<h;y+=20){
      ctx.beginPath(); ctx.moveTo(0,y); ctx.lineTo(w,y); ctx.stroke();
    }

    // fake path
    ctx.strokeStyle = 'rgba(59,130,246,0.95)';
    ctx.lineWidth = 3;
    ctx.beginPath();
    for(let i=0;i<6;i++){
      const px = 30 + i*45;
      const py = 60 + Math.sin((i+t*0.8)/2)*24;
      if(i===0) ctx.moveTo(px,py); else ctx.lineTo(px,py);
    }
    ctx.stroke();

    // moving marker (simulate current point)
    const mx = 30 + 5*45;
    const my = 60 + Math.sin((5+t*0.8)/2)*24;
    ctx.beginPath();
    ctx.fillStyle = '#fff';
    ctx.arc(mx,my,11,0,Math.PI*2); ctx.fill();
    ctx.strokeStyle = '#ef4444';
    ctx.lineWidth = 3;
    ctx.beginPath(); ctx.arc(mx,my,11,0,Math.PI*2); ctx.stroke();

    // label
    ctx.fillStyle = '#04345a';
    ctx.font = '12px Inter, Arial';
    ctx.fillText(`Lat: ${lat.toFixed(4)} Lon: ${lon.toFixed(4)}`, 12, h - 12);
  }

  let anim = $state();
  onMount(()=>{
    ctx = canvas.getContext('2d');
    function loop(){
      t += 0.02;
      draw();
      anim = requestAnimationFrame(loop);
    }
    loop();
    return ()=> cancelAnimationFrame(anim);
  });
</script>

<style>
  .map-wrap {
    border-radius: 10px;
    overflow:hidden;
    box-shadow: 0 8px 20px rgba(2,6,23,0.06);
    border: 1px solid rgba(15,23,42,0.04);
  }
  canvas { display:block; width:100%; height:auto; }
  
</style>

<div class="map-wrap card" style="padding:10px;">
    <canvas bind:this={canvas} width={w} height={h} style="width:100%;height:auto;border-radius:8px;"></canvas>
</div>
