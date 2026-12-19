<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>chavixq grade</title>
<style>
:root{--bg:#0d0d0f;--panel:#16161a;--line:#2a2a31;--txt:#d9d9e0;--mute:#7a7a85;--acc:#e8a33d}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--txt);font:13px/1.4 system-ui,sans-serif;display:grid;grid-template-columns:1fr 300px}
main{display:flex;flex-direction:column;min-width:0;min-height:0}
#stage{flex:1;position:relative;display:flex;align-items:center;justify-content:center;min-height:0;background:#000;overflow:hidden}
#c{width:auto;height:auto;max-width:100%;max-height:100%}
#drop{position:absolute;inset:16px;border:2px dashed var(--line);border-radius:8px;display:flex;align-items:center;justify-content:center;color:var(--mute);cursor:pointer}
#drop[hidden]{display:none}
#bar{display:flex;align-items:center;gap:10px;padding:10px 14px;background:var(--panel);border-top:1px solid var(--line)}
#scrub{flex:1}
#time{font-variant-numeric:tabular-nums;color:var(--mute);min-width:110px}
button{background:#23232a;color:var(--txt);border:1px solid var(--line);padding:6px 12px;border-radius:6px;cursor:pointer;font:inherit}
button:hover:not(:disabled){border-color:var(--acc)}
button:disabled{opacity:.4;cursor:default}
#export{background:var(--acc);color:#000;border-color:var(--acc);font-weight:600}
#panel{background:var(--panel);border-left:1px solid var(--line);padding:14px;overflow-y:auto}
#panel h2{font-size:11px;letter-spacing:.12em;text-transform:uppercase;color:var(--mute);margin:16px 0 6px}
#panel h2:first-child{margin-top:0}
.row{display:grid;grid-template-columns:70px 1fr 44px;align-items:center;gap:8px;margin:4px 0}
.row span{color:var(--mute)}
.row code{text-align:right;font-variant-numeric:tabular-nums}
.row.r span{color:#ff6b6b}.row.g span{color:#6bdc7f}.row.b span{color:#6ba8ff}
input[type=range]{accent-color:var(--acc);width:100%;margin:0}
.btns{display:flex;gap:6px;margin-top:16px;flex-wrap:wrap}
</style>
</head>
<body>
<main>
  <div id="stage">
    <canvas id="c"></canvas>
    <div id="drop">drop a video here, or click</div>
  </div>
  <div id="bar">
    <button id="open">open</button>
    <button id="play" disabled>play</button>
    <input id="scrub" type="range" min="0" max="1000" value="0" disabled>
    <span id="time">00:00 / 00:00</span>
    <button id="export" disabled>export</button>
  </div>
</main>
<aside id="panel">
  <div id="sliders"></div>
  <div class="btns">
    <button id="reset">reset</button>
    <button id="save">save json</button>
    <button id="load">load json</button>
  </div>
</aside>
<input id="file" type="file" accept="video/*" hidden>
<input id="jsonfile" type="file" accept="application/json" hidden>

<script>
const $ = id => document.getElementById(id);
const el = (tag, cls, text) => { const n = document.createElement(tag); if (cls) n.className = cls; if (text != null) n.textContent = text; return n; };
const once = (t, ev) => new Promise(r => t.addEventListener(ev, r, {once: true}));
const fmt = s => { if (!isFinite(s)) return '00:00'; const m = Math.floor(s / 60), sec = Math.floor(s % 60); return `${String(m).padStart(2,'0')}:${String(sec).padStart(2,'0')}`; };

// ---------- state ----------
const DEF = {exposure:0, contrast:1, saturation:1, temp:0, tint:0, lift:[0,0,0], gamma:[0,0,0], gain:[1,1,1]};
const state = structuredClone(DEF);

// ---------- webgl ----------
const canvas = $('c');
const gl = canvas.getContext('webgl', {antialias: false});
if (!gl) throw new Error('webgl not available');

const VS = `attribute vec2 a_pos;
varying vec2 v_uv;
void main(){
  v_uv = vec2(a_pos.x*0.5+0.5, 0.5-a_pos.y*0.5);
  gl_Position = vec4(a_pos, 0.0, 1.0);
}`;

const FS = `precision highp float;
uniform sampler2D u_tex;
uniform float u_exposure;
uniform float u_contrast;
uniform float u_sat;
uniform vec3 u_wb;
uniform vec3 u_lift;
uniform vec3 u_gamma;
uniform vec3 u_gain;
varying vec2 v_uv;
void main(){
  vec3 c = texture2D(u_tex, v_uv).rgb;
  c *= u_exposure * u_wb;
  c = (c - 0.5) * u_contrast + 0.5;
  c = c + u_lift * (1.0 - c);
  c = pow(max(c, 0.0), u_gamma);
  c *= u_gain;
  float l = dot(c, vec3(0.2126, 0.7152, 0.0722));
  c = mix(vec3(l), c, u_sat);
  gl_FragColor = vec4(clamp(c, 0.0, 1.0), 1.0);
}`;

function sh(type, src) {
  const s = gl.createShader(type);
  gl.shaderSource(s, src);
  gl.compileShader(s);
  if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(s));
  return s;
}
const prog = gl.createProgram();
gl.attachShader(prog, sh(gl.VERTEX_SHADER, VS));
gl.attachShader(prog, sh(gl.FRAGMENT_SHADER, FS));
gl.linkProgram(prog);
gl.useProgram(prog);

gl.bindBuffer(gl.ARRAY_BUFFER, gl.createBuffer());
gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1,-1, 1,-1, -1,1, 1,1]), gl.STATIC_DRAW);
const aPos = gl.getAttribLocation(prog, 'a_pos');
gl.enableVertexAttribArray(aPos);
gl.vertexAttribPointer(aPos, 2, gl.FLOAT, false, 0, 0);

const tex = gl.createTexture();
gl.bindTexture(gl.TEXTURE_2D, tex);
[[gl.TEXTURE_MIN_FILTER, gl.LINEAR], [gl.TEXTURE_MAG_FILTER, gl.LINEAR],
 [gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE], [gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE]]
  .forEach(([p, v]) => gl.texParameteri(gl.TEXTURE_2D, p, v));

const U = Object.fromEntries(['tex','exposure','contrast','sat','wb','lift','gamma','gain']
  .map(n => [n, gl.getUniformLocation(prog, 'u_' + n)]));
gl.uniform1i(U.tex, 0);

// ---------- sliders ----------
const bindings = [];
function slider(label, min, max, step, get, set, cls = '') {
  const row = el('label', 'row ' + cls);
  const input = el('input');
  input.type = 'range'; input.min = min; input.max = max; input.step = step;
  const out = el('code');
  input.addEventListener('input', () => { set(+input.value); out.textContent = (+input.value).toFixed(2); });
  row.append(el('span', null, label), input, out);
  bindings.push({input, out, get});
  return row;
}
function sync() {
  for (const b of bindings) { const v = b.get(); b.input.value = v; b.out.textContent = v.toFixed(2); }
}

const sliders = $('sliders');
sliders.append(el('h2', null, 'basic'));
for (const [k, min, max, step] of [
  ['exposure', -3, 3, 0.01], ['contrast', 0, 2, 0.01], ['saturation', 0, 2, 0.01],
  ['temp', -1, 1, 0.01], ['tint', -1, 1, 0.01]
]) sliders.append(slider(k, min, max, step, () => state[k], v => state[k] = v));

for (const [k, min, max, step] of [['lift', -0.5, 0.5, 0.005], ['gamma', -0.5, 0.5, 0.005], ['gain', 0, 2, 0.005]]) {
  sliders.append(el('h2', null, k));
  ['r','g','b'].forEach((ch, i) =>
    sliders.append(slider(ch, min, max, step, () => state[k][i], v => state[k][i] = v, ch)));
}

$('reset').onclick = () => { Object.assign(state, structuredClone(DEF)); sync(); };
$('save').onclick = () => {
  const a = el('a');
  a.href = URL.createObjectURL(new Blob([JSON.stringify(state, null, 2)], {type: 'application/json'}));
  a.download = 'grade.json';
  a.click();
};
$('load').onclick = () => $('jsonfile').click();
$('jsonfile').onchange = async e => {
  const f = e.target.files[0];
  if (!f) return;
  const data = JSON.parse(await f.text());
  for (const k of Object.keys(DEF)) if (k in data) state[k] = data[k];
  sync();
  e.target.value = '';
};
sync();

// ---------- video ----------
const video = document.createElement('video');
video.playsInline = true;
video.preload = 'auto';

const drop = $('drop'), file = $('file'), playBtn = $('play'), scrub = $('scrub'), timeEl = $('time'), exportBtn = $('export');
let seeking = false;

function openFile(f) {
  if (!f) return;
  video.pause();
  if (video.src) URL.revokeObjectURL(video.src);
  video.src = URL.createObjectURL(f);
}
video.onloadedmetadata = () => {
  canvas.width = video.videoWidth;
  canvas.height = video.videoHeight;
  gl.viewport(0, 0, canvas.width, canvas.height);
  drop.hidden = true;
  for (const b of [playBtn, scrub, exportBtn]) b.disabled = false;
};
video.onplay = () => playBtn.textContent = 'pause';
video.onpause = () => playBtn.textContent = 'play';

file.onchange = e => openFile(e.target.files[0]);
$('open').onclick = () => file.click();
drop.onclick = () => file.click();
const stage = $('stage');
stage.addEventListener('dragover', e => e.preventDefault());
stage.addEventListener('drop', e => { e.preventDefault(); openFile(e.dataTransfer.files[0]); });

function togglePlay() { if (video.src) video.paused ? video.play() : video.pause(); }
playBtn.onclick = togglePlay;
addEventListener('keydown', e => {
  if (e.code === 'Space' && e.target.tagName !== 'BUTTON') { e.preventDefault(); togglePlay(); }
});

scrub.addEventListener('pointerdown', () => seeking = true);
addEventListener('pointerup', () => seeking = false);
scrub.addEventListener('input', () => {
  if (video.duration) video.currentTime = scrub.value / 1000 * video.duration;
});

// ---------- render loop ----------
function draw() {
  if (video.readyState >= 2) {
    gl.bindTexture(gl.TEXTURE_2D, tex);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, video);
    const t = state.temp, ti = state.tint;
    gl.uniform1f(U.exposure, Math.pow(2, state.exposure));
    gl.uniform1f(U.contrast, state.contrast);
    gl.uniform1f(U.sat, state.saturation);
    gl.uniform3f(U.wb, 1 + 0.25*t + 0.05*ti, 1 - 0.15*ti, 1 - 0.25*t + 0.05*ti);
    gl.uniform3fv(U.lift, state.lift);
    gl.uniform3fv(U.gamma, state.gamma.map(g => 1 / (1 + g)));
    gl.uniform3fv(U.gain, state.gain);
    gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
  }
  if (video.duration) {
    if (!seeking) scrub.value = video.currentTime / video.duration * 1000;
    timeEl.textContent = `${fmt(video.currentTime)} / ${fmt(video.duration)}`;
  }
  requestAnimationFrame(draw);
}
requestAnimationFrame(draw);

// ---------- export ----------
exportBtn.onclick = async () => {
  if (!video.src || exportBtn.disabled) return;
  const mime = ['video/webm;codecs=vp9,opus', 'video/webm;codecs=vp8,opus', 'video/webm', 'video/mp4']
    .find(t => MediaRecorder.isTypeSupported(t));
  if (!mime) { alert('no recording format in this browser'); return; }

  const stream = canvas.captureStream(30);
  const audio = (video.captureStream || video.mozCaptureStream)?.call(video);
  audio?.getAudioTracks().forEach(t => stream.addTrack(t));

  const rec = new MediaRecorder(stream, {mimeType: mime, videoBitsPerSecond: 16_000_000});
  const chunks = [];
  rec.ondataavailable = e => { if (e.data.size) chunks.push(e.data); };
  rec.onstop = () => {
    const ext = mime.includes('mp4') ? 'mp4' : 'webm';
    const a = el('a');
    a.href = URL.createObjectURL(new Blob(chunks, {type: mime.split(';')[0]}));
    a.download = `graded.${ext}`;
    a.click();
    exportBtn.disabled = false; exportBtn.textContent = 'export'; playBtn.disabled = false;
  };

  exportBtn.disabled = true; exportBtn.textContent = 'rendering…'; playBtn.disabled = true;
  video.pause();
  if (video.currentTime > 0) { video.currentTime = 0; await once(video, 'seeked'); }

  const stop = () => { if (rec.state !== 'inactive') rec.stop(); };
  video.addEventListener('pause', stop);
  video.addEventListener('ended', stop, {once: true});

  rec.start(1000);
  video.play();
};
</script>
</body>
</html>