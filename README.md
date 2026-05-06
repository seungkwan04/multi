<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>다중섬광사진 — 등속도 운동 시뮬레이션</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: #0f0f18;
      color: #e0e0e8;
      font-family: 'Segoe UI', 'Apple SD Gothic Neo', sans-serif;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 32px 16px 48px;
    }

    h1 { font-size: 22px; font-weight: 500; letter-spacing: -0.3px; margin-bottom: 4px; color: #f0f0f8; }
    .subtitle { font-size: 13px; color: rgba(255,255,255,0.38); margin-bottom: 28px; }

    .card {
      background: #15151f;
      border: 0.5px solid rgba(255,255,255,0.1);
      border-radius: 16px;
      padding: 24px;
      width: 100%;
      max-width: 720px;
    }

    .canvas-wrap {
      border: 0.5px solid rgba(255,255,255,0.1);
      border-radius: 12px;
      background: #080810;
      overflow: hidden;
      height: 210px;
      margin-bottom: 20px;
      position: relative;
    }
    #sc { width: 100%; height: 100%; display: block; }

    .metrics { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-bottom: 20px; }
    .metric { background: #1c1c28; border-radius: 10px; padding: 10px 14px; border: 0.5px solid rgba(255,255,255,0.07); }
    .metric-label { font-size: 11px; color: rgba(255,255,255,0.4); margin-bottom: 4px; }
    .metric-value { font-size: 20px; font-weight: 500; color: #f0f0f8; }
    .metric-unit { font-size: 11px; color: rgba(255,255,255,0.38); margin-left: 2px; }

    .live-ctrl { background: #1c1c28; border: 0.5px solid rgba(255,255,255,0.08); border-radius: 12px; padding: 16px; margin-bottom: 16px; }
    .live-header { font-size: 12px; color: rgba(255,255,255,0.4); margin-bottom: 12px; display: flex; align-items: center; gap: 7px; }
    .live-dot { width: 7px; height: 7px; border-radius: 50%; background: #4caf50; flex-shrink: 0; }
    .live-dot.off { background: rgba(255,255,255,0.2); }

    .speed-buttons { display: grid; grid-template-columns: repeat(5, 1fr); gap: 6px; margin-bottom: 12px; }
    .spd-btn {
      padding: 8px 4px; border: 0.5px solid rgba(255,255,255,0.15); border-radius: 8px;
      background: #12121b; color: rgba(255,255,255,0.7); font-size: 13px; font-weight: 500;
      cursor: pointer; text-align: center; font-family: inherit; transition: background 0.1s, color 0.1s;
    }
    .spd-btn:hover { background: #22223a; color: #fff; }
    .spd-btn.sel { background: rgba(55,138,221,0.25); color: #60c8ff; border-color: rgba(96,200,255,0.4); }

    .slider-row { display: flex; align-items: center; gap: 10px; }
    .slider-row label { font-size: 12px; color: rgba(255,255,255,0.4); white-space: nowrap; }
    .slider-row input[type=range] { flex: 1; }
    .slider-val { font-size: 13px; font-weight: 500; color: #f0f0f8; min-width: 58px; text-align: right; }

    .sub-controls { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 16px; }
    .ctrl-row { display: flex; flex-direction: column; gap: 6px; }
    .ctrl-label { font-size: 12px; color: rgba(255,255,255,0.4); display: flex; justify-content: space-between; }
    .ctrl-val { font-weight: 500; color: #f0f0f8; }

    input[type=range] { -webkit-appearance: none; appearance: none; height: 4px; border-radius: 2px; background: rgba(255,255,255,0.15); outline: none; cursor: pointer; }
    input[type=range]::-webkit-slider-thumb { -webkit-appearance: none; width: 16px; height: 16px; border-radius: 50%; background: #60c8ff; cursor: pointer; }
    input[type=range]::-moz-range-thumb { width: 16px; height: 16px; border-radius: 50%; background: #60c8ff; border: none; cursor: pointer; }

    .btn-row { display: flex; gap: 8px; margin-bottom: 16px; }
    .main-btn { flex: 1; padding: 9px 0; border: 0.5px solid rgba(255,255,255,0.15); border-radius: 9px; background: #12121b; color: rgba(255,255,255,0.75); font-size: 14px; cursor: pointer; font-family: inherit; transition: background 0.1s; }
    .main-btn:hover { background: #22223a; color: #fff; }
    .main-btn.active { background: rgba(55,138,221,0.25); color: #60c8ff; border-color: rgba(96,200,255,0.4); }

    .legend { font-size: 12px; color: rgba(255,255,255,0.38); display: flex; gap: 16px; flex-wrap: wrap; align-items: center; }
    .ldot { width: 10px; height: 10px; border-radius: 50%; display: inline-block; margin-right: 4px; vertical-align: middle; }
    .lline { display: inline-block; width: 16px; height: 2px; vertical-align: middle; margin-right: 4px; }

    @media (max-width: 520px) {
      .metrics { grid-template-columns: repeat(2, 1fr); }
      .speed-buttons { grid-template-columns: repeat(3, 1fr); }
      .sub-controls { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

<h1>다중섬광사진 시뮬레이션</h1>
<p class="subtitle">등속도 운동 · 속도 변화 가능 · 잔상 영구 누적</p>

<div class="card">
  <div class="canvas-wrap">
    <canvas id="sc"></canvas>
  </div>

  <div class="metrics">
    <div class="metric"><div class="metric-label">시간 t</div><div><span class="metric-value" id="m-t">0.00</span><span class="metric-unit">s</span></div></div>
    <div class="metric"><div class="metric-label">거리 x</div><div><span class="metric-value" id="m-x">0.00</span><span class="metric-unit">m</span></div></div>
    <div class="metric"><div class="metric-label">현재 속도</div><div><span class="metric-value" id="m-v" style="color:#60c8ff;">5.0</span><span class="metric-unit">m/s</span></div></div>
    <div class="metric"><div class="metric-label">섬광 주파수</div><div><span class="metric-value" id="m-hz">2</span><span class="metric-unit">Hz</span></div></div>
  </div>

  <div class="live-ctrl">
    <div class="live-header">
      <span class="live-dot off" id="live-dot"></span>
      실시간 속도 조작 — 시뮬레이션 중 언제든 변경 가능
    </div>
    <div class="speed-buttons">
      <div class="spd-btn" data-v="2">2 m/s</div>
      <div class="spd-btn sel" data-v="5">5 m/s</div>
      <div class="spd-btn" data-v="8">8 m/s</div>
      <div class="spd-btn" data-v="12">12 m/s</div>
      <div class="spd-btn" data-v="18">18 m/s</div>
    </div>
    <div class="slider-row">
      <label>세밀 조정</label>
      <input type="range" id="v-live" min="1" max="20" value="5" step="0.5">
      <span class="slider-val" id="v-live-val">5.0 m/s</span>
    </div>
  </div>

  <div class="sub-controls">
    <div class="ctrl-row">
      <div class="ctrl-label">섬광 주파수 <span class="ctrl-val" id="f-val">2</span> Hz</div>
      <input type="range" id="f-slider" min="1" max="10" value="2" step="1">
    </div>
    <div class="ctrl-row">
      <div class="ctrl-label">구간 <span class="ctrl-val" id="d-val">100</span> m</div>
      <input type="range" id="d-slider" min="40" max="200" value="100" step="10">
    </div>
  </div>

  <div class="btn-row">
    <button class="main-btn" id="btn-play">▶ 시작</button>
    <button class="main-btn" id="btn-pause">⏸ 일시정지</button>
    <button class="main-btn" id="btn-reset">↺ 초기화</button>
  </div>

  <div class="legend">
    <span><span class="ldot" style="background:#60c8ff;box-shadow:0 0 4px #60c8ff;"></span>현재 위치</span>
    <span><span class="ldot" style="background:rgba(96,200,255,0.12);border:1.5px solid rgba(96,200,255,0.7);"></span>섬광 잔상</span>
    <span><span class="lline" style="background:#f5c842;"></span>등속 구간</span>
    <span><span class="lline" style="background:#ff7832;"></span>변속 구간</span>
  </div>
</div>

<script>
  const canvas = document.getElementById('sc');
  const ctx = canvas.getContext('2d');

  let velocity = 5, maxDist = 100, strobeHz = 2;
  let simTime = 0, simDist = 0;
  let nextStrobeT = 0;
  let running = false, rafId = null;
  let ghosts = [];
  const DT = 1 / 60;

  function strobeInterval() { return 1 / strobeHz; }

  function resize() {
    const rect = canvas.parentElement.getBoundingClientRect();
    canvas.width = rect.width * devicePixelRatio;
    canvas.height = rect.height * devicePixelRatio;
    ctx.setTransform(devicePixelRatio, 0, 0, devicePixelRatio, 0, 0);
  }

  const PAD_L = 32, PAD_R = 32;
  function cw() { return canvas.width / devicePixelRatio; }
  function ch() { return canvas.height / devicePixelRatio; }
  function toX(d) { return PAD_L + (d / maxDist) * (cw() - PAD_L - PAD_R); }
  const OBJ_Y = 90;

  function ghostColor(v, alpha) {
    if (v <= 5)  return `rgba(96,200,255,${alpha})`;
    if (v <= 12) return `rgba(80,220,140,${alpha})`;
    return `rgba(255,160,60,${alpha})`;
  }

  function drawScene(dist) {
    const w = cw(), h = ch();
    ctx.clearRect(0, 0, w, h);
    ctx.fillStyle = '#080810';
    ctx.fillRect(0, 0, w, h);

    ctx.strokeStyle = 'rgba(255,255,255,0.04)';
    ctx.lineWidth = 0.5;
    for (let i = 0; i <= 10; i++) {
      const x = PAD_L + i / 10 * (w - PAD_L - PAD_R);
      ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h); ctx.stroke();
    }

    ctx.strokeStyle = 'rgba(255,255,255,0.12)';
    ctx.lineWidth = 1;
    ctx.setLineDash([5, 7]);
    ctx.beginPath(); ctx.moveTo(PAD_L, OBJ_Y + 18); ctx.lineTo(w - PAD_R, OBJ_Y + 18); ctx.stroke();
    ctx.setLineDash([]);

    ctx.fillStyle = 'rgba(255,255,255,0.28)';
    ctx.font = '10px sans-serif';
    ctx.textAlign = 'center';
    for (let i = 0; i <= 5; i++) {
      const xp = PAD_L + i / 5 * (w - PAD_L - PAD_R);
      ctx.fillText(Math.round(i / 5 * maxDist) + 'm', xp, h - 8);
      ctx.strokeStyle = 'rgba(255,255,255,0.08)';
      ctx.lineWidth = 0.5;
      ctx.beginPath(); ctx.moveTo(xp, OBJ_Y + 14); ctx.lineTo(xp, OBJ_Y + 22); ctx.stroke();
    }

    ghosts.forEach((g, idx) => {
      const gx = toX(g.dist);
      const glow = ctx.createRadialGradient(gx, OBJ_Y, 0, gx, OBJ_Y, 26);
      glow.addColorStop(0, ghostColor(g.v, 0.14));
      glow.addColorStop(1, 'rgba(0,0,0,0)');
      ctx.beginPath(); ctx.arc(gx, OBJ_Y, 26, 0, Math.PI * 2);
      ctx.fillStyle = glow; ctx.fill();

      ctx.beginPath(); ctx.arc(gx, OBJ_Y, 13, 0, Math.PI * 2);
      ctx.fillStyle = ghostColor(g.v, 0.15); ctx.fill();
      ctx.strokeStyle = ghostColor(g.v, 0.8); ctx.lineWidth = 1.5; ctx.stroke();

      ctx.fillStyle = ghostColor(g.v, 0.65);
      ctx.font = '9px sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('t=' + g.t.toFixed(2) + 's', gx, OBJ_Y - 18);

      if (idx > 0) {
        const pg = ghosts[idx - 1];
        const px = toX(pg.dist);
        const by = OBJ_Y + 32;
        const changed = Math.abs(g.v - pg.v) > 0.1;
        ctx.strokeStyle = changed ? 'rgba(255,120,60,0.75)' : 'rgba(245,200,66,0.65)';
        ctx.lineWidth = 1;
        ctx.beginPath(); ctx.moveTo(px, by); ctx.lineTo(gx, by); ctx.stroke();
        ctx.beginPath(); ctx.moveTo(px, by - 4); ctx.lineTo(px, by + 4); ctx.stroke();
        ctx.beginPath(); ctx.moveTo(gx, by - 4); ctx.lineTo(gx, by + 4); ctx.stroke();
        const dx = Math.abs(g.dist - pg.dist);
        ctx.fillStyle = changed ? 'rgba(255,120,60,0.85)' : 'rgba(245,200,66,0.75)';
        ctx.font = '9px sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText(dx.toFixed(2) + 'm', (px + gx) / 2, by + 13);
      }
    });

    const cx2 = toX(dist);
    const bigGlow = ctx.createRadialGradient(cx2, OBJ_Y, 0, cx2, OBJ_Y, 32);
    bigGlow.addColorStop(0, ghostColor(velocity, 0.45));
    bigGlow.addColorStop(1, 'rgba(0,0,0,0)');
    ctx.beginPath(); ctx.arc(cx2, OBJ_Y, 32, 0, Math.PI * 2);
    ctx.fillStyle = bigGlow; ctx.fill();

    ctx.beginPath(); ctx.arc(cx2, OBJ_Y, 14, 0, Math.PI * 2);
    ctx.fillStyle = '#1a5f99'; ctx.fill();
    ctx.strokeStyle = ghostColor(velocity, 1); ctx.lineWidth = 2.5; ctx.stroke();

    if (dist < maxDist) {
      const arrowLen = Math.min(velocity * 4, 65);
      const ax = cx2 + 16;
      ctx.strokeStyle = ghostColor(velocity, 1); ctx.lineWidth = 2;
      ctx.beginPath(); ctx.moveTo(ax, OBJ_Y); ctx.lineTo(ax + arrowLen, OBJ_Y); ctx.stroke();
      ctx.fillStyle = ghostColor(velocity, 1);
      ctx.beginPath();
      ctx.moveTo(ax + arrowLen + 7, OBJ_Y);
      ctx.lineTo(ax + arrowLen, OBJ_Y - 5);
      ctx.lineTo(ax + arrowLen, OBJ_Y + 5);
      ctx.closePath(); ctx.fill();
    }
  }

  function updateMetrics() {
    document.getElementById('m-t').textContent = simTime.toFixed(2);
    document.getElementById('m-x').textContent = simDist.toFixed(2);
    document.getElementById('m-v').textContent = velocity.toFixed(1);
    document.getElementById('m-hz').textContent = strobeHz;
  }

  function updateLiveDot() {
    document.getElementById('live-dot').className = 'live-dot' + (running ? '' : ' off');
  }

  function loop() {
    if (!running) return;
    simTime += DT;
    simDist += velocity * DT;

    while (simTime >= nextStrobeT) {
      const snapDist = simDist - (simTime - nextStrobeT) * velocity;
      if (snapDist >= 0 && snapDist <= maxDist) {
        ghosts.push({ dist: +snapDist.toFixed(4), t: +nextStrobeT.toFixed(4), v: velocity });
      }
      nextStrobeT += strobeInterval();
    }

    if (simDist >= maxDist) {
      simDist = maxDist;
      drawScene(simDist); updateMetrics();
      stop(); return;
    }

    drawScene(simDist); updateMetrics();
    rafId = requestAnimationFrame(loop);
  }

  function play() {
    if (running) return;
    if (simDist >= maxDist) reset();
    running = true; updateLiveDot();
    document.getElementById('btn-play').classList.add('active');
    rafId = requestAnimationFrame(loop);
  }
  function pause() {
    running = false;
    if (rafId) cancelAnimationFrame(rafId);
    document.getElementById('btn-play').classList.remove('active');
    updateLiveDot();
  }
  function stop() { pause(); }
  function reset() {
    pause();
    simTime = 0; simDist = 0;
    nextStrobeT = strobeInterval();
    ghosts = [];
    drawScene(0); updateMetrics();
  }

  document.getElementById('btn-play').onclick = play;
  document.getElementById('btn-pause').onclick = pause;
  document.getElementById('btn-reset').onclick = reset;

  document.querySelectorAll('.spd-btn').forEach(btn => {
    btn.onclick = () => {
      velocity = +btn.dataset.v;
      document.querySelectorAll('.spd-btn').forEach(b => b.classList.remove('sel'));
      btn.classList.add('sel');
      document.getElementById('v-live').value = velocity;
      document.getElementById('v-live-val').textContent = velocity.toFixed(1) + ' m/s';
      updateMetrics();
    };
  });

  document.getElementById('v-live').oninput = function () {
    velocity = +this.value;
    document.getElementById('v-live-val').textContent = velocity.toFixed(1) + ' m/s';
    document.querySelectorAll('.spd-btn').forEach(b => {
      b.classList.toggle('sel', +b.dataset.v === velocity);
    });
    updateMetrics();
  };

  document.getElementById('f-slider').oninput = function () {
    strobeHz = +this.value;
    document.getElementById('f-val').textContent = strobeHz;
    document.getElementById('m-hz').textContent = strobeHz;
  };

  document.getElementById('d-slider').oninput = function () {
    maxDist = +this.value;
    document.getElementById('d-val').textContent = maxDist;
    if (!running) reset();
  };

  resize();
  window.addEventListener('resize', () => { resize(); drawScene(simDist); });
  drawScene(0); updateMetrics(); updateLiveDot();
</script>
</body>
</html>
