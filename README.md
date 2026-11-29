<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">
<title>WF2026's IHTX-er</title>
<style>
@font-face {
    font-family: 'TikTokDisplay';
    src: url('TikTokDisplay-Bold.ttf') format('truetype');
    font-weight: bold;
  }
  :root {
    --ice:        #eaf7ff;
    --aqua:       #24c0f0;
    --gel-clear:  rgba(255,255,255,.10);
    --gel-light:  rgba(255,255,255,.22);
    --gel-line:   rgba(255,255,255,.38);
    --deep:       #073a78;
    --glow-blue:  #63d7ff;
    --shadow:     0 10px 30px rgba(0,20,60,.45);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'TikTokDisplay', monospace; }
  body {
    background:
      radial-gradient(120% 90% at 50% -10%, #6fd3ff 0%, transparent 55%),
      linear-gradient(180deg, #3ba6ef 0%, #1f7fdd 45%, #1355b6 100%);
    background-attachment: fixed;
    color: var(--ice); font-family: 'TikTokDisplay', monospace; font-size: 13px;
    display: flex; flex-direction: column; min-height: 100vh; overflow-y: auto;
    --font-family: 'TikTokDisplay', monospace;
  }

  #top-bar {
    background: linear-gradient(180deg, rgba(255,255,255,.30), rgba(255,255,255,.06));
    backdrop-filter: blur(10px) saturate(140%);
    padding: 6px 12px; display: flex; align-items: center;
    gap: 8px; border-bottom: 1px solid var(--gel-line);
    box-shadow: inset 0 1px 0 rgba(255,255,255,.5); flex-shrink: 0;
  }
  #top-bar h1 {
    font-size: 13px; font-weight: bold; flex: 1; letter-spacing: 1px;
    color: #fff; text-shadow: 0 0 14px var(--glow-blue), 0 1px 2px rgba(0,0,40,.4);
  }
  button, label.toolbar-btn {
    background: linear-gradient(180deg, #ffffff 0%, #dff6ff 50%, #9ce0ff 100%);
    color: #095fae; border: 1px solid rgba(255,255,255,.9);
    padding: 4px 11px; cursor: pointer;
    font-family: 'TikTokDisplay', Arial, sans-serif; font-weight: bold; font-size: 12px;
    border-radius: 9px;
    box-shadow: inset 0 1px 0 #fff, 0 2px 6px rgba(0,30,70,.35);
    transition: transform .12s ease, box-shadow .15s ease, filter .15s ease;
  }
  button:hover:not(:disabled), label.toolbar-btn:not(.disabled):hover {
    filter: brightness(1.06); transform: translateY(-1px);
    box-shadow: inset 0 1px 0 #fff, 0 4px 12px var(--glow-blue);
  }
  button:active:not(:disabled), label.toolbar-btn:not(.disabled):active { transform: translateY(0px); }
  button:disabled { color: rgba(255,255,255,.4); background: rgba(255,255,255,.12); border-color: rgba(255,255,255,.2); box-shadow: none; cursor: default; }
  label.toolbar-btn.disabled { color: rgba(255,255,255,.4); background: rgba(255,255,255,.12); border-color: rgba(255,255,255,.2); box-shadow: none; cursor: default; pointer-events: none; }
  #cancelBtn { border-color: #ffb066; color: #fff; background: linear-gradient(180deg,#ffb066,#f9741f); }
  #cancelBtn:hover:not(:disabled) { filter: brightness(1.06); box-shadow: inset 0 1px 0 #ffd, 0 4px 12px rgba(255,150,60,.7); }

  #canvas-panel {
    flex: 0 0 38vh; display: flex; align-items: center;
    justify-content: center; position: relative; overflow: hidden;
    background:
      radial-gradient(90% 60% at 50% 0%, rgba(120,220,255,.28), transparent 70%),
      linear-gradient(180deg,#0a2547,#061630);
    border-top: 1px solid rgba(255,255,255,.12);
    border-bottom: 1px solid rgba(255,255,255,.30);
    box-shadow: inset 0 0 60px rgba(0,90,180,.35);
  }
  #glCanvas { display: block; max-width: 100%; max-height: 100%; filter: drop-shadow(0 6px 24px rgba(0,120,220,.5)); }
  #no-video  { color: rgba(255,255,255,.4); font-size: 12px; position: absolute; text-shadow: 0 0 8px rgba(120,220,255,.6); }
  #webgl-error {
    color: #ffb2a0; font-size: 12px; position: absolute;
    text-align: center; padding: 20px; display: none;
  }

  #layers-section {
    flex-shrink: 0; display: flex; flex-direction: column;
    background: rgba(8,60,120,.16); backdrop-filter: blur(8px) saturate(1.2);
    border-top: 1px solid rgba(255,255,255,.14);
  }
  #layers-header {
    padding: 6px 10px; border-bottom: 1px solid rgba(255,255,255,.22);
    display: flex; align-items: center; gap: 8px; flex-shrink: 0;
    background: linear-gradient(180deg, rgba(255,255,255,.16), rgba(255,255,255,.02));
  }
  #layers-header span { flex: 1; font-weight: bold; font-size: 12px; letter-spacing: 2px; color:#fff; text-shadow: 0 0 10px var(--glow-blue); }
  #layers-list { padding: 8px; display: flex; flex-direction: column; gap: 10px; }

  @keyframes aeroIn {
    0%   { opacity: 0; transform: translateY(10px) scale(.985); }
    60%  { transform: translateY(-1px) scale(1.002); }
    100% { opacity: 1; transform: translateY(0) scale(1); }
  }
  .layer-item {
    border: 1px solid rgba(255,255,255,.34); background: linear-gradient(180deg, rgba(255,255,255,.18), rgba(255,255,255,.06));
    width: 100%;
    flex-shrink: 0; display: flex; flex-direction: column;
    border-radius: 12px; overflow: hidden;
    box-shadow: inset 0 1px 0 rgba(255,255,255,.35), 0 6px 18px rgba(0,20,60,.35);
    animation: aeroIn .38s cubic-bezier(.2,.7,.3,1) both;
  }
  .layer-header {
    display: flex; align-items: center; gap: 4px; padding: 4px 8px;
    border-bottom: 1px solid rgba(255,255,255,.16);
    background: linear-gradient(90deg, rgba(90,200,255,.25), rgba(255,255,255,.03));
  }
  .layer-title { flex: 1; font-weight: bold; font-size: 11px; color: #eaf7ff; text-shadow: 0 1px 1px rgba(0,40,90,.4); }
  .layer-del { background: linear-gradient(180deg,#ff9c84,#f14020); border-color: #ffc0a8; color:#fff; font-size: 10px; padding: 2px 7px; }
  .layer-move { background: linear-gradient(180deg,#7fd9ff,#2f7ccf); border-color: #bfeaff; color:#fff; font-size: 10px; padding: 2px 7px; }
  .layer-move:disabled { opacity: .35; cursor: default; }
  .layer-body { padding: 10px; display: flex; flex-direction: column; gap: 9px; }
  .effect-row { display: flex; align-items: center; gap: 6px; }
  .effect-type-btn {
    background: linear-gradient(180deg, rgba(255,255,255,.85), rgba(180,230,255,.55));
    border: 1px solid rgba(255,255,255,.7); color: #074a8f; padding: 3px 9px;
    cursor: pointer; font-family: 'TikTokDisplay', monospace; font-size: 11px; font-weight: bold;
    border-radius: 7px; box-shadow: inset 0 1px 0 #fff;
  }
  .effect-type-btn:hover { background: linear-gradient(180deg,#fff, #a9ddff); }
  .trig-active { background: linear-gradient(180deg,#8ee6ff,#27a8e8) !important; border-color: #ffffff !important; color: #fff !important; box-shadow: 0 0 12px var(--glow-blue) !important; }
  .param-group { display: flex; align-items: center; gap: 4px; flex-wrap: wrap; }
  .param-label { font-size: 10px; color: rgba(235,247,255,.75); white-space: nowrap; letter-spacing:.04em; }
  .param-input {
    background: rgba(255,255,255,.10); color: #fff; border: 1px solid rgba(255,255,255,.30);
    width: 58px; padding: 3px 4px;
    font-family: 'TikTokDisplay', monospace; font-size: 11px;
    border-radius: 6px; transition: border-color .15s, box-shadow .15s, background .15s;
  }
  .param-input:focus { outline: none; border-color: #8ee6ff; background: rgba(255,255,255,.16); box-shadow: 0 0 10px rgba(90,220,255,.5); }
  @media (max-width: 768px) { .param-input, .pitch-semitones-input, .pitch-volume-input, #repeat-bar input[type=number], #durationInput { font-size: 16px; } }
  .toggle-row { display: flex; align-items: center; gap: 6px; margin-top: 2px; }
  .toggle-label { display: flex; align-items: center; gap: 5px; cursor: pointer; font-size: 11px; color: rgba(235,247,255,.8); }
  .toggle-label input[type=checkbox] { accent-color: var(--glow-blue); width: 15px; height: 15px; cursor: pointer; }

  .kf-section {
    border-top: 1px dashed rgba(255,255,255,.2); margin-top: 4px; padding-top: 6px;
    display: flex; flex-direction: column; gap: 4px;
  }
  .gm-preview { height: 18px; border: 1px solid rgba(255,255,255,.35); width: 100%; border-radius: 5px; }
  .gm-swatch { width: 16px; height: 16px; border: 1px solid rgba(255,255,255,.4); display: inline-block; border-radius: 4px; }
  .gm-color { width: 34px; height: 22px; background: rgba(255,255,255,.1); border: 1px solid rgba(255,255,255,.3); padding: 0; cursor: pointer; border-radius: 5px; }

  .remap-table { border-collapse: collapse; font-size: 10px; }
  .remap-table th, .remap-table td { padding: 2px 7px; text-align: center; }
  .remap-col-label, .remap-row-label {
    color: rgba(235,247,255,.7); font-weight: bold; font-size: 10px; letter-spacing: 1px;
  }
  .remap-radio { accent-color: var(--glow-blue); width: 14px; height: 14px; cursor: pointer; }
  .remap-hint { font-size: 10px; color: rgba(235,247,255,.5); margin-top: 2px; }

  @keyframes dropIn {
    0%   { opacity: 0; transform: translateY(-8px) scale(.96); }
    100% { opacity: 1; transform: translateY(0) scale(1); }
  }
  #effect-dropdown {
    position: fixed; background: linear-gradient(180deg, rgba(20,80,160,.92), rgba(8,45,95,.92));
    backdrop-filter: blur(12px) saturate(1.3);
    border: 1px solid rgba(255,255,255,.35); border-radius: 12px; z-index: 1000; display: none;
    min-width: 150px; padding: 5px; box-shadow: 0 14px 40px rgba(0,20,60,.6), inset 0 1px 0 rgba(255,255,255,.4);
    max-height: 70vh; overflow-y: auto; animation: dropIn .18s ease-out;
  }
  .dd-item {
    padding: 8px 14px; cursor: pointer; font-family: 'TikTokDisplay', monospace; font-size: 12px;
    white-space: nowrap; color: #d9f2ff; letter-spacing: 0.5px;
    border-radius: 8px; transition: background .12s, color .12s, transform .12s;
  }
  .dd-item:last-child { border: none; }
  .dd-item:hover, .dd-item:active { background: rgba(190,240,255,.25); color: #fff; transform: translateX(2px); }
  .dd-item.active { color: #fff; background: linear-gradient(90deg, rgba(90,200,255,.5), rgba(90,200,255,.15)); box-shadow: inset 0 0 0 1px rgba(255,255,255,.4); }

  #chain-mgmt-section {
    flex-shrink: 0; display: flex; flex-direction: column;
    background: rgba(120,90,0,.14); backdrop-filter: blur(8px);
    border-top: 1px solid rgba(255,255,255,.12);
  }
  #chain-mgmt-header {
    padding: 5px 10px; border-bottom: 1px solid rgba(255,255,255,.18);
    background: linear-gradient(180deg, rgba(255,240,150,.16), rgba(255,240,150,.02));
  }
  #chain-mgmt-header span { font-weight: bold; font-size: 12px; letter-spacing: 2px; color: #fff3c8; text-shadow: 0 0 10px rgba(255,220,120,.8); }
  #chain-mgmt-actions { padding: 6px 10px; display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }

  #video-sources-section {
    flex-shrink: 0; display: flex; flex-direction: column;
    background: rgba(120,40,200,.10); backdrop-filter: blur(8px);
    border-top: 1px solid rgba(255,255,255,.12);
  }
  #video-sources-header {
    padding: 5px 10px; border-bottom: 1px solid rgba(255,255,255,.18); display: flex;
    align-items: center; gap: 8px; background: linear-gradient(180deg, rgba(220,160,255,.16), rgba(220,160,255,.02));
  }
  #video-sources-header span { flex: 1; font-weight: bold; font-size: 12px; letter-spacing: 2px; color:#f3e6ff; text-shadow: 0 0 10px rgba(200,140,255,.9); }
  #video-sources-list { padding: 6px 8px; display: flex; flex-direction: column; gap: 6px; }
  .vs-item {
    border: 1px solid rgba(220,170,255,.35); background: linear-gradient(180deg, rgba(210,150,255,.16), rgba(100,40,170,.10));
    padding: 8px 10px; border-radius: 10px;
    display: flex; flex-wrap: wrap; align-items: center; gap: 6px;
    box-shadow: inset 0 1px 0 rgba(255,255,255,.25);
  }
  .vs-title { font-size: 11px; font-weight: bold; color: #f3e6ff; white-space: nowrap; text-shadow: 0 1px 1px rgba(40,0,90,.4); }
  .vs-name { font-size: 10px; color: #e2ccf0; }
  .vs-file { font-size: 10px; color: #e2ccf0; max-width: 180px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .vs-label { font-size: 10px; color: rgba(240,220,255,.65); white-space: nowrap; }
  .vs-input, .vs-select {
    background: rgba(255,255,255,.1); color: #fff; border: 1px solid rgba(220,170,255,.4);
    padding: 2px 4px; border-radius: 6px; font-family: 'TikTokDisplay', monospace; font-size: 12px;
  }
  .vs-input:focus, .vs-select:focus { outline: none; border-color: #d79fff; box-shadow: 0 0 10px rgba(190,120,255,.5); }
  .vs-input { width: 56px; }
  .vs-del { background: linear-gradient(180deg,#ff9c94,#f1403a); border-color: transparent; color: #fff; font-size: 10px; padding: 2px 7px; border-radius: 7px; }
  .vs-hint { font-size: 10px; color: rgba(220,190,240,.5); padding: 0 10px 6px; font-style: italic; }
  video.hidden-src-video {
    position: fixed; left: -99999px; top: 0; width: 2px; height: 2px;
    opacity: 0.01; pointer-events: none;
  }

  #audio-pitch-section {
    flex-shrink: 0; display: flex; flex-direction: column;
    background: rgba(0,120,60,.10); backdrop-filter: blur(8px);
    border-top: 1px solid rgba(255,255,255,.12);
  }
  #audio-pitch-header {
    padding: 5px 10px; border-bottom: 1px solid rgba(255,255,255,.18); display: flex;
    align-items: center; gap: 8px; flex-shrink: 0;
    background: linear-gradient(180deg, rgba(120,255,160,.14), rgba(120,255,160,.02));
  }
  #audio-pitch-header span { flex: 1; font-weight: bold; font-size: 12px; letter-spacing: 2px; color:#e4ffe9; text-shadow: 0 0 10px rgba(120,255,170,.8); }
  #audio-pitch-list {
    padding: 5px 8px;
    display: flex; flex-direction: column; gap: 5px;
  }
  .pitch-engine-label {
    display: inline-flex; align-items: center; gap: 4px;
    font-size: 10px; color: #c8ffd6; font-weight: bold; letter-spacing: .04em;
    white-space: nowrap; cursor: pointer; user-select: none;
  }
  .pitch-engine-label select {
    background: rgba(255,255,255,.1); color: #c8ffd6; border: 1px solid rgba(120,255,160,.4); font-size: 10px;
    font-family: 'TikTokDisplay', monospace; padding: 2px 4px; cursor: pointer; border-radius: 6px;
  }
  .pitch-engine-label select:focus { outline: none; border-color: #7dffc0; }
  .pitch-layer-item {
    border: 1px solid rgba(120,255,160,.32);
    background: linear-gradient(180deg, rgba(120,255,160,.14), rgba(20,120,60,.08));
    display: flex; align-items: center; gap: 6px; padding: 8px 10px; flex-shrink: 0;
    border-radius: 10px; box-shadow: inset 0 1px 0 rgba(255,255,255,.25);
  }
  .pitch-layer-title { font-size: 11px; font-weight: bold; color: #c8ffd6; white-space: nowrap; }
  .pitch-semitones-input {
    background: rgba(255,255,255,.1); color: #c8ffd6; border: 1px solid rgba(120,255,160,.4); width: 54px;
    padding: 2px 3px; border-radius: 6px; font-family: 'TikTokDisplay', monospace; font-size: 12px;
  }
  .pitch-semitones-input:focus { outline: none; border-color: #7fffe0; box-shadow: 0 0 10px rgba(120,255,170,.5); }
  .pitch-volume-input {
    background: rgba(255,255,255,.1); color: #c8ffd6; border: 1px solid rgba(120,255,160,.4); width: 54px;
    padding: 2px 3px; border-radius: 6px; font-family: 'TikTokDisplay', monospace; font-size: 12px;
  }
  .pitch-volume-input:focus { outline: none; border-color: #7fffe0; }
  .pitch-layer-hint { font-size: 10px; color: rgba(180,240,200,.5); flex: 1; }
  .pitch-layer-del { background: linear-gradient(180deg,#ff9a94,#f1403a); border-color: transparent; font-size: 10px; padding: 2px 7px; color: #fff; border-radius: 7px; }
  .pitch-mix-hint { font-size: 10px; color: rgba(160,230,185,.5); padding: 3px 8px; font-style: italic; }

  #audio-effects-section {
    flex-shrink: 0; display: flex; flex-direction: column;
    background: rgba(180,30,10,.10); backdrop-filter: blur(8px);
    border-top: 1px solid rgba(255,255,255,.12);
  }
  #audio-effects-header {
    padding: 5px 10px; border-bottom: 1px solid rgba(255,255,255,.18); display: flex;
    align-items: center; gap: 8px; flex-shrink: 0;
    background: linear-gradient(180deg, rgba(255,170,140,.15), rgba(255,170,140,.02));
  }
  #audio-effects-header span { flex: 1; font-weight: bold; font-size: 12px; letter-spacing: 2px; color:#ffe8dd; text-shadow: 0 0 10px rgba(255,150,110,.8); }
  .ae-select {
    background: rgba(255,255,255,.1); color: #ffc9b8; border: 1px solid rgba(255,150,110,.4);
    font-family: 'TikTokDisplay', monospace; font-size: 11px; padding: 2px 4px; cursor: pointer; border-radius: 6px;
  }
  .ae-select:focus { outline: none; border-color: #ff9a70; }
  #audio-effects-list { padding: 6px 8px; display: flex; flex-direction: column; gap: 8px; }
  .ae-item {
    border: 1px solid rgba(255,150,110,.32);
    background: linear-gradient(180deg, rgba(255,150,110,.12), rgba(120,20,10,.08));
    display: flex; flex-direction: column; flex-shrink: 0;
    border-radius: 12px; overflow: hidden; box-shadow: inset 0 1px 0 rgba(255,255,255,.25);
    animation: aeroIn .38s cubic-bezier(.2,.7,.3,1) both;
  }
  .ae-header {
    display: flex; align-items: center; gap: 6px; padding: 4px 8px;
    border-bottom: 1px solid rgba(255,255,255,.14);
    background: linear-gradient(90deg, rgba(255,175,140,.2), rgba(255,255,255,.02));
  }
  .ae-title { flex: 1; font-weight: bold; font-size: 11px; color: #ffe3d6; }
  .ae-del { background: linear-gradient(180deg,#ff9a94,#f1403a); border-color: transparent; color: #fff; font-size: 10px; padding: 2px 7px; border-radius: 7px; }
  .ae-module {
    border: 1px solid rgba(255,160,120,.2); background: rgba(60,10,0,.18); margin: 6px 7px 0;
    padding: 5px 7px; display: flex; flex-direction: column; gap: 5px; border-radius: 9px;
  }
  .ae-module:last-of-type { margin-bottom: 7px; }
  .ae-module-label { font-size: 11px; font-weight: bold; color: #ffd9cc; letter-spacing: 1px; }
  .ae-row { display: flex; align-items: center; gap: 5px; flex-wrap: wrap; }
  .ae-label { font-size: 10px; color: rgba(255,200,180,.7); white-space: nowrap; }
  .ae-input {
    background: rgba(255,255,255,.1); color: #ffd0c0; border: 1px solid rgba(255,150,110,.4); width: 62px;
    padding: 2px 3px; border-radius: 6px; font-family: 'TikTokDisplay', monospace; font-size: 11px;
  }
  .ae-input:focus { outline: none; border-color: #ff9a70; box-shadow: 0 0 10px rgba(255,150,110,.5); }
  .ae-input-sm { width: 52px; }
  .ae-toggle { display: flex; align-items: center; gap: 4px; cursor: pointer; font-size: 11px; color: rgba(255,210,190,.8); }
  .ae-toggle input[type=checkbox] { accent-color: #ff9a70; width: 15px; height: 15px; cursor: pointer; }
  .ae-graph { border: 1px solid rgba(255,150,120,.4); background: rgba(0,0,0,.25); display: block; width: 100%; touch-action: none; cursor: crosshair; border-radius: 8px; }
  @media (max-width: 768px) { .ae-input, .ae-select { font-size: 16px; } }

  #repeat-bar {
    background: linear-gradient(180deg, rgba(30,120,200,.35), rgba(10,50,110,.25));
    backdrop-filter: blur(8px);
    padding: 6px 10px; font-size: 11px;
    border-top: 1px solid rgba(255,255,255,.16); border-bottom: 1px solid rgba(255,255,255,.2);
    display: flex; align-items: center; gap: 8px; flex-shrink: 0;
  }
  #repeat-bar label { color: #cfeaff; white-space: nowrap; letter-spacing: 1px; font-weight: bold; }
  #repeat-bar input[type=number] {
    background: rgba(255,255,255,.1); color: #fff; border: 1px solid rgba(255,255,255,.3); width: 54px;
    padding: 2px 4px; border-radius: 6px; font-family: 'TikTokDisplay', monospace; font-size: 12px;
  }
  #repeat-bar input[type=number]:focus { outline: none; border-color: var(--glow-blue); box-shadow: 0 0 10px rgba(90,220,255,.5); }
  #repeat-bar .repeat-hint { color: rgba(220,240,255,.6); font-size: 10px; flex: 1; }
  #repeat-bar .repeat-hint .rep-seq { color: var(--glow-blue); text-shadow: 0 0 8px rgba(90,220,255,.8); }

  #status-bar {
    background: linear-gradient(180deg, rgba(20,90,180,.4), rgba(8,40,100,.4));
    backdrop-filter: blur(8px);
    padding: 3px 10px; font-size: 11px; color: #cfeaff;
    flex-shrink: 0;
  }
  #progress-bar { height: 5px; background: rgba(255,255,255,.15); margin-top: 3px; border-radius: 8px; overflow: hidden; }
  #progress-fill {
    height: 5px; border-radius: 8px;
    background: linear-gradient(90deg, #39e6c0, #24c0f0, #5f8bff);
    width: 0%; transition: width 0.15s;
    box-shadow: 0 0 12px rgba(60,220,255,.9);
  }

  #output-strip {
    display: none; backdrop-filter: blur(10px);
    background: rgba(8,50,110,.5);
    border-top: 1px solid rgba(255,255,255,.28);
    padding: 8px 12px; flex-shrink: 0;
    align-items: center; justify-content: center; gap: 14px;
  }
  #output-strip.visible { display: flex; animation: dropIn .25s ease-out; }
  #output-strip-label { font-size: 11px; color: #cfeaff; white-space: nowrap; align-self: flex-start; padding-top: 4px; letter-spacing: 1px; }
  #outputVideo { max-height: 160px; max-width: 55%; border: 1px solid rgba(255,255,255,.4); border-radius: 10px; background: #04131f; display: block; box-shadow: 0 6px 20px rgba(0,120,200,.4); }
  #output-strip-actions { display: flex; flex-direction: column; gap: 6px; align-self: flex-start; }

  video#srcVideo {
    position: fixed;
    left: -99999px;
    top: 0;
    width: 2px;
    height: 2px;
    opacity: 0.01;
    pointer-events: none;
  }
</style>
</head>
<body>

<div id="top-bar">
  <h1>WF2026's IHTX-er</h1>
  <input type="file" id="fileInput" accept="video/*" style="position:absolute;width:0;height:0;opacity:0;overflow:hidden">
  <label for="fileInput" id="chooseBtn" class="toolbar-btn">Choose Video</label>
  <button id="playBtn"   disabled onclick="togglePlay()">Play</button>
  <button id="proExportBtn" disabled onclick="startProExport()" title="Frame-accurate export via WebCodecs (Chrome 94+). Seeks every frame — slower, zero drops.">Process</button>
  <button id="musicBtn" onclick="toggleMusic()" title="Mute / unmute background music">Music: ♪</button>
  <button id="cancelBtn" onclick="cancelExport()">Cancel Export</button>
</div>

<div id="canvas-panel">
  <div id="no-video">No video loaded</div>
  <div id="webgl-error">WebGL not supported in this browser.<br>Try Chrome or Firefox.</div>
  <canvas id="glCanvas" style="display:none"></canvas>
</div>

<div id="layers-section">
  <div id="layers-header">
    <span>EFFECTS LAYERS</span>
    <button id="addLayerBtn" onclick="addLayer()">+ Add Layer</button>
  </div>
  <div id="layers-list"></div>
</div>

<div id="chain-mgmt-section">
  <div id="chain-mgmt-header"><span>EFFECT CHAIN MANAGEMENT</span></div>
  <div id="chain-mgmt-actions">
    <button id="saveChainBtn" onclick="saveEffectChain()">Save Effect Chain</button>
    <input type="file" id="chainFileInput" accept="application/json,.json" style="position:absolute;width:0;height:0;opacity:0;overflow:hidden"
      onchange="loadEffectChainFile(event)">
    <label for="chainFileInput" id="loadChainBtn" class="toolbar-btn">Load Effect Chain</label>
  </div>
</div>

<div id="video-sources-section">
  <div id="video-sources-header">
    <span>VIDEO SOURCES</span>
    <button id="addVideoSourceBtn" onclick="addVideoSource()">+ Add Source</button>
  </div>
  <div id="video-sources-list"></div>
  <div class="vs-hint">Each source overlays the processed video on the export number you set (preview shows export 1).</div>
</div>

<div id="audio-pitch-section">
  <div id="audio-pitch-header">
    <span>AUDIO PITCH LAYERS</span>
    <label class="pitch-engine-label" title="Pitch-shifting engine used for all pitch layers">
      Pitch Engine
      <select id="pitchEngineSelect" onchange="setPitchEngine(this.value)">
        <option value="default">Default (Vegas Pro)</option>
        <option value="capcut">CapCut Pitch</option>
        <option value="a17">A17 Pitch</option>
      </select>
    </label>
    <button id="addPitchLayerBtn" onclick="addPitchLayer()">+ Add Layer</button>
    <label class="toggle-label" style="color:#c8ffd6;margin-left:auto">
      <input type="checkbox" id="reverseAudioChk" onchange="setReverseAudio(this.checked)"
        title="Reverse all audio (main clip and any audio sources) in preview and export">
      <span style="font-weight:bold;letter-spacing:1px">REVERSE AUDIO</span>
    </label>
  </div>
  <div id="audio-pitch-list">
    <span class="pitch-mix-hint">No pitch layers — original audio passes through.</span>
  </div>
</div>

<div id="audio-effects-section">
  <div id="audio-effects-header">
    <span>AUDIO EFFECTS</span>
    <select id="audioEffectTypeSelect" class="ae-select">
      <option value="Wave Hammer">Wave Hammer</option>
      <option value="Vibrato">Vibrato</option>
    </select>
    <button id="addAudioEffectBtn" onclick="addAudioEffectFromSelect()">+ Add Effect</button>
  </div>
  <div id="audio-effects-list"></div>
</div>

<div id="repeat-bar">
  <label>REPETITIONS</label>
  <input type="number" id="repetitionsInput" value="1" min="1" max="999" step="1" onchange="updateRepeatHint()" oninput="updateRepeatHint()">
  <span class="repeat-hint">
    concat: <span class="rep-seq" id="repeatSeqLabel">1</span>
    &nbsp;·&nbsp; effects re-applied per pass
  </span>
  <span style="color:rgba(160,220,255,.4);margin:0 4px">│</span>
  <label>DURATION</label>
  <input type="number" id="durationInput" value="" min="0" step="0.01" placeholder="full" style="width:62px"
    title="Trim: stop each repetition at this many seconds (leave blank for full video)" onchange="updateRepeatHint()" oninput="updateRepeatHint()">
  <span class="repeat-hint">sec &nbsp;·&nbsp; trims end</span>
  <span style="color:rgba(160,220,255,.4);margin:0 4px">│</span>
  <label>FPS</label>
  <input type="number" id="fpsInput" value="30" min="1" max="120" step="1" style="width:52px"
    title="Export frame rate — also used to snap the duration trim to an exact frame boundary" onchange="updateRepeatHint()" oninput="updateRepeatHint()">
  <span class="repeat-hint" id="trimFramesLabel"></span>
  <span style="color:rgba(160,220,255,.4);margin:0 4px">│</span>
  <label style="display:inline-flex;align-items:center;gap:4px;cursor:pointer;user-select:none">
    <input type="checkbox" id="lastRepOnlyChk" onchange="updateRepeatHint()"
      title="Export only the last repetition — effects are still applied N times, but the output is one rep long">
    <span style="font-size:11px;font-weight:bold;color:#aaa;letter-spacing:.04em">LAST REP ONLY</span>
  </label>
</div>

<div id="status-bar">
  <div id="status-text">Ready</div>
  <div id="progress-bar"><div id="progress-fill"></div></div>
</div>

<div id="output-strip">
  <div id="output-strip-label">OUTPUT</div>
  <video id="outputVideo" controls></video>
  <div id="output-strip-actions">
    <button onclick="downloadOutput()">Download</button>
    <button onclick="postToComments()">Post To Comments</button>
    <button onclick="closeOutputStrip()">Close</button>
  </div>
</div><!-- Effect type dropdown -->
<div id="effect-dropdown">
  <div class="dd-item" onclick="selectEffect('Hue')">Hue</div>
  <div class="dd-item" onclick="selectEffect('Wave')">Wave</div>
  <div class="dd-item" onclick="selectEffect('Wave-inner')">Wave-inner</div>
  <div class="dd-item" onclick="selectEffect('Fisheye')">Fisheye</div>
  <div class="dd-item" onclick="selectEffect('Swirl')">Swirl</div>
  <div class="dd-item" onclick="selectEffect('Mirror')">Mirror</div>
  <div class="dd-item" onclick="selectEffect('HFlip')">HFlip</div>
  <div class="dd-item" onclick="selectEffect('VFlip')">VFlip</div>
  <div class="dd-item" onclick="selectEffect('Invert')">Invert</div>
  <div class="dd-item" onclick="selectEffect('Solarize')">Solarize</div>
  <div class="dd-item" onclick="selectEffect('Gradient Map')">Gradient Map</div>
  <div class="dd-item" onclick="selectEffect('Channel Remap')">Channel Remap</div>
  <div class="dd-item" onclick="selectEffect('LUT Stealer')">LUT Stealer</div>
  <div class="dd-item" onclick="selectEffect('Saturation')">Saturation</div>
  <div class="dd-item" onclick="selectEffect('Hue2')">Hue2</div>
  <div class="dd-item" onclick="selectEffect('Brightness')">Brightness</div>
  <div class="dd-item" onclick="selectEffect('LensCorrection')">LensCorrection</div>
  <div class="dd-item" onclick="selectEffect('Offset')">Offset</div>
  <div class="dd-item" onclick="selectEffect('Scroll')">Scroll</div>
  <div class="dd-item" onclick="selectEffect('Rotate')">Rotate</div>
  <div class="dd-item" onclick="selectEffect('Stretch')">Stretch</div>
  <div class="dd-item" onclick="selectEffect('GM91Deform')">GM91Deform</div>
  <div class="dd-item" onclick="selectEffect('Displacement Map')">Displacement Map</div>
  <div class="dd-item" onclick="selectEffect('Ripple')">Ripple</div>
  <div class="dd-item" onclick="selectEffect('Shake')">Shake</div>
  <div class="dd-item" onclick="selectEffect('Split Normal')">Split Normal</div>
  <div class="dd-item" onclick="selectEffect('Zoom Blur')">Zoom Blur</div>
  <div class="dd-item" onclick="selectEffect('Insect Vision')">Insect Vision</div>
  <div class="dd-item" onclick="selectEffect('TV Simulator')">TV Simulator</div>
  <div class="dd-item" onclick="selectEffect('Timecode')">Timecode</div>
</div>

<video id="srcVideo" playsinline></video>

<script>
const canvas = document.getElementById('glCanvas');
const gl     = canvas.getContext('webgl', { preserveDrawingBuffer: true });

if (!gl) {
  document.getElementById('no-video').style.display   = 'none';
  document.getElementById('webgl-error').style.display = 'block';
  document.getElementById('chooseBtn').disabled = true;
}

const video = document.getElementById('srcVideo');

let layers    = [];
let programs  = {};
let framebuffers = [null, null];
let textures     = [null, null, null];
let animFrame    = null;
let videoLoaded  = false;
let activeDropdownLayerIdx = null;
let layerCounter = 0;
let lastOutputBlobUrl = null;
let lastOutputBlob = null;

// How many times the full effects stack is applied per frame.
// 1 during preview and rep 1; N during export rep N.
let currentRepMultiplier = 1;

const tc = { cv: null, tex: null };

function makeTimecodeTexture(layer) {
  const W = canvas.width, H = canvas.height;
  if (!tc.cv || tc.cv.width !== W || tc.cv.height !== H) {
    tc.cv = document.createElement('canvas');
    tc.cv.width = W; tc.cv.height = H;
    if (tc.tex && gl) gl.deleteTexture(tc.tex);
    tc.tex = gl.createTexture();
    gl.bindTexture(gl.TEXTURE_2D, tc.tex);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
    gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
  }
  const ctx = tc.cv.getContext('2d');
  ctx.clearRect(0, 0, W, H);
  const t = video.currentTime || 0;
  const fps = Math.max(1, Math.round(getExportFps()));
  const totalF = Math.floor(t * fps);
  const fr = totalF % fps;
  const totalSec = Math.floor(totalF / fps);
  const ss = totalSec % 60;
  const mm = Math.floor(totalSec / 60) % 60;
  const hh = Math.floor(totalSec / 3600);
  const str = `${String(hh).padStart(2, '0')}:${String(mm).padStart(2, '0')}:${String(ss).padStart(2, '0')}:${String(fr).padStart(2, '0')}`;
  const pos = (layer && layer.params && layer.params.pos) || 'bottom-right';
  let bx, by, bw, bh;
  bw = W * 0.28; bh = H * 0.22;
  if (pos === 'bottom-right') { bx = W - bw - W * 0.02; by = H - bh - H * 0.04; }
  else if (pos === 'bottom-left') { bx = W * 0.02; by = H - bh - H * 0.04; }
  else if (pos === 'top-right') { bx = W - bw - W * 0.02; by = H * 0.04; }
  else { bx = W * 0.02; by = H * 0.04; }
  ctx.fillStyle = '#000000';
  ctx.fillRect(bx, by, bw, bh);
  ctx.strokeStyle = 'rgba(255,255,255,0.5)';
  ctx.lineWidth = 2;
  ctx.strokeRect(bx + 1, by + 1, bw - 2, bh - 2);
  ctx.fillStyle = '#ffffff';
  ctx.font = `bold ${Math.max(12, Math.round(bh * 0.5))}px monospace`;
  ctx.textBaseline = 'middle';
  ctx.textAlign = 'center';
  ctx.fillText(str, bx + bw / 2, by + bh / 2);
  gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, true);
  gl.bindTexture(gl.TEXTURE_2D, tc.tex);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, tc.cv);
  gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false);
}

const VERT_SRC = `
attribute vec2 a_position;
attribute vec2 a_texCoord;
varying vec2 v_texCoord;
void main() {
  gl_Position = vec4(a_position, 0.0, 1.0);
  v_texCoord  = a_texCoord;
}`;

const FRAG_PASSTHROUGH = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
void main() { gl_FragColor = texture2D(u_image, v_texCoord); }`;

const FRAG_OVERLAY = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_alpha;
void main() {
  vec4 c = texture2D(u_image, v_texCoord);
  gl_FragColor = vec4(c.rgb, c.a * u_alpha);
}`;

const FRAG_HUE = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_angle;
vec3 rgb2hsv(vec3 c){
  vec4 K=vec4(0.,-1./3.,2./3.,-1.);
  vec4 p=mix(vec4(c.bg,K.wz),vec4(c.gb,K.xy),step(c.b,c.g));
  vec4 q=mix(vec4(p.xyw,c.r),vec4(c.r,p.yzx),step(p.x,c.r));
  float d=q.x-min(q.w,q.y); float e=1e-10;
  return vec3(abs(q.z+(q.w-q.y)/(6.*d+e)),d/(q.x+e),q.x);
}
vec3 hsv2rgb(vec3 c){
  vec4 K=vec4(1.,2./3.,1./3.,3.);
  vec3 p=abs(fract(c.xxx+K.xyz)*6.-K.www);
  return c.z*mix(K.xxx,clamp(p-K.xxx,0.,1.),c.y);
}
void main(){
  vec4 col=texture2D(u_image,v_texCoord);
  vec3 hsv=rgb2hsv(col.rgb);
  hsv.x=fract(hsv.x+(u_angle/360.));
  gl_FragColor=vec4(hsv2rgb(hsv),col.a);
}`;

const FRAG_WAVE = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_xFreq;  uniform float u_yFreq;
uniform float u_xAmp;   uniform float u_yAmp;
uniform float u_xPhase; uniform float u_yPhase;
uniform float u_xSpeed; uniform float u_ySpeed;
uniform float u_time;
uniform float u_trig;
float trigVal(float a, float fn) {
  float s  = sin(a);
  float c  = cos(a);
  float sv = max(abs(s), 0.0001) * (s < 0.0 ? -1.0 : 1.0);
  float cv = max(abs(c), 0.0001) * (c < 0.0 ? -1.0 : 1.0);
  float t  = clamp(s / cv, -8.0, 8.0);
  float ct = clamp(c / sv, -8.0, 8.0);
  float sc = clamp(1.0 / sv, -8.0, 8.0);
  float se = clamp(1.0 / cv, -8.0, 8.0);
  float r  = s;
  r = mix(r, c,  step(0.5, fn));
  r = mix(r, t,  step(1.5, fn));
  r = mix(r, ct, step(2.5, fn));
  r = mix(r, sc, step(3.5, fn));
  r = mix(r, se, step(4.5, fn));
  return r;
}
void main(){
  vec2 uv = v_texCoord;
  float phaseX = u_xPhase + u_time * u_xSpeed;
  float phaseY = u_yPhase + u_time * u_ySpeed;
  float dx = (u_xAmp * 0.01) * trigVal(uv.y * (u_xFreq * 0.5) * 6.28318 + phaseX, u_trig);
  float dy = (u_yAmp * 0.01) * trigVal(uv.x * (u_yFreq * 0.5) * 6.28318 + phaseY, u_trig);
  uv.x -= dx;
  uv.y -= dy;
  uv = clamp(uv, 0.0, 1.0);
  gl_FragColor = texture2D(u_image, uv);
}`;

const FRAG_WAVE_INNER = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_freq;
uniform float u_amp;
uniform float u_speed;
uniform float u_time;
uniform float u_trig;
float trigVal(float a, float fn) {
  float s  = sin(a);
  float c  = cos(a);
  float sv = max(abs(s), 0.0001) * (s < 0.0 ? -1.0 : 1.0);
  float cv = max(abs(c), 0.0001) * (c < 0.0 ? -1.0 : 1.0);
  float t  = clamp(s / cv, -8.0, 8.0);
  float ct = clamp(c / sv, -8.0, 8.0);
  float sc = clamp(1.0 / sv, -8.0, 8.0);
  float se = clamp(1.0 / cv, -8.0, 8.0);
  float r  = s;
  r = mix(r, c,  step(0.5, fn));
  r = mix(r, t,  step(1.5, fn));
  r = mix(r, ct, step(2.5, fn));
  r = mix(r, sc, step(3.5, fn));
  r = mix(r, se, step(4.5, fn));
  return r;
}
void main(){
  vec2 uv = v_texCoord;
  float dist = length(uv - vec2(0.5));
  float radius = 0.5;
  float falloff = dist < radius ? (cos(dist / radius * 3.14159265) + 1.0) * 0.5 : 0.0;
  float phase = u_time * u_speed;
  float dx = u_amp * (trigVal(uv.y * u_freq * 6.28318 + phase, u_trig)
                    + 0.5 * trigVal(uv.x * u_freq * 3.14159 + phase * 0.7, u_trig)) * falloff;
  float dy = u_amp * (trigVal(uv.x * u_freq * 6.28318 + phase * 1.3, u_trig)
                    + 0.5 * trigVal(uv.y * u_freq * 3.14159 + phase, u_trig)) * falloff;
  uv.x -= dx;
  uv.y -= dy;
  uv = clamp(uv, 0.0, 1.0);
  gl_FragColor = texture2D(u_image, uv);
}`;

const FRAG_FISHEYE = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_amount;
uniform float u_centerX;
uniform float u_centerY;
uniform float u_radius;
void main(){
  vec2 center = vec2(u_centerX, u_centerY);
  vec2 uv = v_texCoord - center;
  float dist = length(uv);
  float radius = max(u_radius, 0.001);
  if(dist > 0.0 && dist < radius){
    float pct = dist / radius;
    float falloff = (cos(pct * 3.14159265) + 1.0) * 0.5;
    uv -= normalize(uv) * (u_amount / 100.0) * falloff * dist;
  }
  gl_FragColor = texture2D(u_image, clamp(uv + center, 0.0, 1.0));
}`;

const FRAG_SWIRL = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_strength;
uniform float u_centerX;
uniform float u_centerY;
uniform float u_radius;
void main(){
  vec2 center = vec2(u_centerX, u_centerY);
  vec2 uv = v_texCoord - center;
  float dist = length(uv);
  float radius = max(u_radius, 0.001);
  if(dist < radius){
    float pct = 1.0 - (dist / radius);
    float angle = (u_strength / 100.0) * pct * pct * 6.28318;
    float s = sin(angle), c = cos(angle);
    uv = mat2(c, -s, s, c) * uv;
  }
  gl_FragColor = texture2D(u_image, clamp(uv + center, 0.0, 1.0));
}`;

const FRAG_MIRROR = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_angle;
uniform float u_aspect;
void main(){
  vec2 uv = v_texCoord - 0.5;
  uv.x *= u_aspect;
  float rad = radians(u_angle);
  float s = sin(rad), c = cos(rad);
  vec2 ruv = vec2(c*uv.x + s*uv.y, -s*uv.x + c*uv.y);
  ruv.x = -abs(ruv.x);
  vec2 back = vec2(c*ruv.x - s*ruv.y, s*ruv.x + c*ruv.y);
  back.x /= u_aspect;
  vec2 finalUv = back + 0.5;
  if (finalUv.x < 0.0 || finalUv.x > 1.0 || finalUv.y < 0.0 || finalUv.y > 1.0) {
    gl_FragColor = vec4(0.0);
  } else {
    gl_FragColor = texture2D(u_image, finalUv);
  }
}`;

const FRAG_HFLIP = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_enabled;
void main(){
  vec2 uv = v_texCoord;
  if(u_enabled > 0.5) uv.x = 1.0 - uv.x;
  gl_FragColor = texture2D(u_image, uv);
}`;

const FRAG_VFLIP = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_enabled;
void main(){
  vec2 uv = v_texCoord;
  if(u_enabled > 0.5) uv.y = 1.0 - uv.y;
  gl_FragColor = texture2D(u_image, uv);
}`;

const FRAG_OFFSET = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_offsetX; uniform float u_offsetY;
void main(){
  vec2 uv = v_texCoord;
  uv.x = fract(uv.x - u_offsetX);
  uv.y = fract(uv.y - u_offsetY);
  gl_FragColor = texture2D(u_image, uv);
}`;

const FRAG_SCROLL = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_speedX; uniform float u_speedY; uniform float u_time;
void main(){
  vec2 uv = v_texCoord;
  uv.x = fract(uv.x - u_speedX * u_time);
  uv.y = fract(uv.y - u_speedY * u_time);
  gl_FragColor = texture2D(u_image, uv);
}`;

const FRAG_STRETCH = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_stretchX;
uniform float u_stretchY;
uniform float u_edgeMode;
void main(){
  vec2 uv = (v_texCoord - 0.5) / max(vec2(u_stretchX, u_stretchY), 0.001) + 0.5;
  if (u_edgeMode > 1.5) {
    uv = fract(uv);
  } else if (u_edgeMode > 0.5) {
    if (uv.x < 0.0 || uv.x > 1.0 || uv.y < 0.0 || uv.y > 1.0) {
      gl_FragColor = vec4(0.0);
      return;
    }
  } else {
    uv = clamp(uv, 0.0, 1.0);
  }
  gl_FragColor = texture2D(u_image, uv);
}`;

const FRAG_ROTATE = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_angle;
uniform float u_aspect;
void main(){
  vec2 uv = v_texCoord - 0.5;
  uv.x *= u_aspect;
  float rad = radians(u_angle);
  float s = sin(rad), c = cos(rad);
  vec2 ruv = vec2(c*uv.x - s*uv.y, s*uv.x + c*uv.y);
  ruv.x /= u_aspect;
  vec2 finalUv = ruv + 0.5;
  if (finalUv.x < 0.0 || finalUv.x > 1.0 || finalUv.y < 0.0 || finalUv.y > 1.0) {
    gl_FragColor = vec4(0.0);
  } else {
    gl_FragColor = texture2D(u_image, finalUv);
  }
}`;

const FRAG_INVERT = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_red; uniform float u_green; uniform float u_blue;
void main(){
  vec4 col = texture2D(u_image, v_texCoord);
  float r = u_red   > 0.5 ? 1.0 - col.r : col.r;
  float g = u_green > 0.5 ? 1.0 - col.g : col.g;
  float b = u_blue  > 0.5 ? 1.0 - col.b : col.b;
  gl_FragColor = vec4(r, g, b, col.a);
}`;

const FRAG_SOLARIZE = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_threshold;
uniform float u_red; uniform float u_green; uniform float u_blue;
void main(){
  vec4 col = texture2D(u_image, v_texCoord);
  float t = clamp(u_threshold, 0.0, 1.0);
  float r = (u_red   > 0.5 && col.r > t) ? 1.0 - col.r : col.r;
  float g = (u_green > 0.5 && col.g > t) ? 1.0 - col.g : col.g;
  float b = (u_blue  > 0.5 && col.b > t) ? 1.0 - col.b : col.b;
  gl_FragColor = vec4(r, g, b, col.a);
}`;

const FRAG_GRADIENTMAP = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform vec3 u_gmColors[8];
uniform float u_gmPos[8];
uniform float u_gmCount;
uniform float u_mix;
void main(){
  vec4 col = texture2D(u_image, v_texCoord);
  float lum = clamp(dot(col.rgb, vec3(0.299, 0.587, 0.114)), 0.0, 1.0);
  int n = int(u_gmCount + 0.5);
  vec3 mapped = u_gmColors[0];
  for (int i = 0; i < 7; i++) {
    if (i + 1 >= n) break;
    float p0 = u_gmPos[i];
    float p1 = u_gmPos[i + 1];
    if (lum >= p1) {
      mapped = u_gmColors[i + 1];
    } else if (lum > p0) {
      float t = (lum - p0) / max(p1 - p0, 0.0001);
      mapped = mix(u_gmColors[i], u_gmColors[i + 1], t);
    }
  }
  float m = clamp(u_mix / 100.0, 0.0, 1.0);
  gl_FragColor = vec4(mix(col.rgb, mapped, m), col.a);
}`;

const FRAG_REMAP = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform vec3 u_rMix;
uniform vec3 u_gMix;
uniform vec3 u_bMix;
void main(){
  vec4 col = texture2D(u_image, v_texCoord);
  float r = dot(col.rgb, u_rMix);
  float g = dot(col.rgb, u_gMix);
  float b = dot(col.rgb, u_bMix);
  gl_FragColor = vec4(r, g, b, col.a);
}`;

const FRAG_LUT = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform sampler2D u_lut;
uniform float u_lutSize;
void main(){
  vec4 col = texture2D(u_image, v_texCoord);
  float size = max(u_lutSize, 2.0);
  float sliceSize = 1.0 / size;
  float slicePixelSize = sliceSize / size;
  float sliceInnerSize = slicePixelSize * (size - 1.0);
  float zSlice0 = min(floor(col.b * (size - 1.0)), size - 1.0);
  float zSlice1 = min(zSlice0 + 1.0, size - 1.0);
  float xOffset = slicePixelSize * 0.5 + col.r * sliceInnerSize;
  float s0 = xOffset + zSlice0 * sliceSize;
  float s1 = xOffset + zSlice1 * sliceSize;
  float yOffset = (0.5 + col.g * (size - 1.0)) / size;
  vec4 c0 = texture2D(u_lut, vec2(s0, yOffset));
  vec4 c1 = texture2D(u_lut, vec2(s1, yOffset));
  float zBlend = fract(col.b * (size - 1.0));
  vec3 result = mix(c0.rgb, c1.rgb, zBlend);
  gl_FragColor = vec4(result, col.a);
}`;

const FRAG_SATURATION = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_amount;
void main(){
  vec4 col = texture2D(u_image, v_texCoord);
  float gray = dot(col.rgb, vec3(0.299, 0.587, 0.114));
  float factor = 1.0 + (u_amount / 100.0);
  vec3 result = mix(vec3(gray), col.rgb, factor);
  gl_FragColor = vec4(clamp(result, 0.0, 1.0), col.a);
}`;

const FRAG_HUE2 = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_angle;
void main(){
  vec4 col = texture2D(u_image, v_texCoord);
  float y = 0.299 * col.r + 0.587 * col.g + 0.114 * col.b;
  float u = -0.147 * col.r - 0.289 * col.g + 0.436 * col.b;
  float v =  0.615 * col.r - 0.515 * col.g - 0.100 * col.b;
  float rad = radians(u_angle);
  float c = cos(rad), s = sin(rad);
  float u2 = u * c - v * s;
  float v2 = u * s + v * c;
  float r = y + 1.140 * v2;
  float g = y - 0.395 * u2 - 0.581 * v2;
  float b = y + 2.032 * u2;
  gl_FragColor = vec4(clamp(vec3(r, g, b), 0.0, 1.0), col.a);
}`;

const FRAG_BRIGHTNESS = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_amount;
void main(){
  vec4 col = texture2D(u_image, v_texCoord);
  vec3 result = col.rgb + (u_amount / 100.0);
  gl_FragColor = vec4(clamp(result, 0.0, 1.0), col.a);
}`;

const FRAG_LENSCORRECTION = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_k1;
uniform float u_k2;
void main(){
  vec2 center = vec2(0.5);
  vec2 uv = v_texCoord - center;
  float r2 = dot(uv, uv) * 4.0;
  float factor = 1.0 + u_k1 * r2 + u_k2 * r2 * r2;
  vec2 newUv = center + uv * factor;
  if (newUv.x < 0.0 || newUv.x > 1.0 || newUv.y < 0.0 || newUv.y > 1.0) {
    gl_FragColor = vec4(0.0, 0.0, 0.0, 1.0);
  } else {
    gl_FragColor = texture2D(u_image, newUv);
  }
}`;

const FRAG_GM91DEFORM = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_aspect;
#define PI 3.14159265358979
void main(){
  vec2 uv   = v_texCoord;
  float u   = uv.x;
  float vf  = 1.0 - uv.y;
  float du  = u  - 0.5;
  float dv  = vf - 0.5;
  float lerpV = 0.836 - 0.164 * vf;
  float lerpU = 0.88 + 0.12 * sin(u * PI);
  float sx = 0.5
           + (du / lerpV) / 1.22
           + dv * (-0.136 / u_aspect)
           + 0.188 * dv * dv
           - 0.025;
  float sy = 0.5
           + (dv / 1.27) / lerpU
           - 0.056 * du * du
           + du * 0.12 * u_aspect;
  vec2 sampleUV = vec2(sx, 1.0 - sy);
  if (sampleUV.x < 0.0 || sampleUV.x > 1.0 ||
      sampleUV.y < 0.0 || sampleUV.y > 1.0) {
    gl_FragColor = vec4(0.0, 0.0, 0.0, 0.0);
  } else {
    gl_FragColor = texture2D(u_image, sampleUV);
  }
}`;

const FRAG_DISPMAP = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform sampler2D u_lut;
uniform float u_scaleX;
uniform float u_scaleY;
uniform float u_edgeMode;
uniform float u_keepCenter;
void main(){
  vec2 uv  = v_texCoord;
  vec4 map = texture2D(u_lut, uv);
  float dx = map.r;
  float dy = map.g;
  if (u_keepCenter > 0.5) { dx -= 0.5; dy -= 0.5; }
  vec2 src = uv + vec2(dx * u_scaleX, dy * u_scaleY);
  if (u_edgeMode > 1.5) {
    src = fract(src);
  } else if (u_edgeMode > 0.5) {
    if (src.x < 0.0 || src.x > 1.0 || src.y < 0.0 || src.y > 1.0) {
      gl_FragColor = vec4(0.0); return;
    }
  } else {
    src = clamp(src, 0.0, 1.0);
  }
  gl_FragColor = texture2D(u_image, src);
}`;
const FRAG_RIPPLE = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_amp;
uniform float u_freq;
uniform float u_phase;
uniform float u_x;
uniform float u_y;
uniform float u_speed;
uniform float u_time;
uniform float u_aspect;
void main(){
  vec2 center = vec2(u_x, u_y);
  vec2 p  = v_texCoord - center;
  vec2 ap = vec2(p.x * u_aspect, p.y);
  float dist = length(ap);
  float wave = sin(dist * u_freq * 6.28318 - u_time * u_speed + u_phase * 6.28318);
  vec2 dir = dist > 1e-5 ? ap / dist : vec2(0.0);
  vec2 displacement = vec2(dir.x / u_aspect, dir.y) * wave * u_amp;
  vec2 uv = v_texCoord + displacement;
  gl_FragColor = texture2D(u_image, clamp(uv, 0.0, 1.0));
}`;

const FRAG_SHAKE = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_strength;
uniform float u_rotate;
uniform float u_shakeX;
uniform float u_shakeY;
uniform float u_time;
float hash(float n){ return fract(sin(n) * 43758.5453123); }
void main(){
  float t = floor(u_time * 40.0);
  vec2 rnd = vec2(hash(t * 1.3), hash(t * 2.7));
  vec2 uv = v_texCoord;
  uv.x += (rnd.x - 0.5) * u_strength * 0.01 * u_shakeX;
  uv.y += (rnd.y - 0.5) * u_strength * 0.01 * u_shakeY;
  vec2 c = vec2(0.5);
  uv -= c;
  float ang = 0.0;
  if (u_rotate > 0.5) ang = (hash(t * 3.1) - 0.5) * u_strength * 0.01;
  float s = sin(ang), co = cos(ang);
  uv = mat2(co, -s, s, co) * uv;
  uv += c;
  gl_FragColor = texture2D(u_image, clamp(uv, 0.0, 1.0));
}`;

const FRAG_SPLIT = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;   // accumulated effect frame (base)
uniform sampler2D u_source;  // normal (unfiltered) video layer
uniform float u_dir;
void main(){
  vec2 uv = v_texCoord;
  bool normalSide;
  if (u_dir < 0.5) {              // Left: normal layer cut on the left 50%
    normalSide = uv.x < 0.5;
  } else if (u_dir < 1.5) {       // Right: normal layer cut on the right 50%
    normalSide = uv.x >= 0.5;
  } else if (u_dir < 2.5) {       // Up: normal layer cut on the top 50%
    normalSide = uv.y < 0.5;
  } else {                        // Down: normal layer cut on the bottom 50%
    normalSide = uv.y >= 0.5;
  }
  // Add the normal video layer on top, cut at the split position; the other
  // half keeps the effect.
  vec3 col = normalSide
    ? texture2D(u_source, uv).rgb
    : texture2D(u_image, uv).rgb;
  gl_FragColor = vec4(col, 1.0);
}`;

const FRAG_ZOOMBLUR = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_strength;
uniform float u_samples;
uniform float u_x;
uniform float u_y;
uniform float u_aspect;
void main(){
  vec2 center = vec2(u_x, u_y);
  vec2 p  = v_texCoord - center;
  vec2 ap = vec2(p.x * u_aspect, p.y);
  float r = length(ap);
  vec2 dir = r > 1e-5 ? vec2(p.x * u_aspect, p.y) / r / vec2(u_aspect, 1.0) : vec2(0.0);
  int N = int(clamp(u_samples, 1.0, 100.0) + 0.5);
  float denom = max(float(N - 1), 1.0);
  float maxR = clamp(u_strength / 100.0, 0.0, 0.95);
  vec4 acc = vec4(0.0);
  for (int i = 0; i < 100; i++) {
    if (i >= N) break;
    float k = float(i) / denom;
    vec2 sUv = center + dir * r * (1.0 - k * maxR);
    acc += texture2D(u_image, sUv);
  }
  gl_FragColor = acc / float(N);
}`;

const FRAG_INSECTVISION = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_rotation; // degrees
uniform float u_lensSize; // hex circumradius (fraction of image)
uniform float u_zoom;     // magnification inside each lens
uniform float u_bulge;    // iris bulge (convex lens curvature)
vec2 rotP(vec2 p, float a){
  float c = cos(a), s = sin(a);
  return vec2(p.x*c - p.y*s, p.x*s + p.y*c);
}
float rnd(float x){ return floor(x + 0.5); }
vec2 hexRound(vec2 h){
  float q = h.x, r = h.y;
  float rx = rnd(q), ry = rnd(r);
  float rz = rnd(-q - r);
  float xd = abs(rx - q), yd = abs(ry - r), zd = abs(rz - (-q - r));
  if (xd > yd && xd > zd) rx = -ry - rz;
  else if (yd > zd) ry = -rx - rz;
  return vec2(rx, ry);
}
void main(){
  float size = max(u_lensSize, 1e-4); // hex circumradius in UV
  float a = radians(u_rotation);
  vec2 p = v_texCoord - 0.5;
  vec2 g = rotP(p, a); // rotate the whole compound-eye grid

  // Axial -> find nearest hexagon center (pointy-top regular hex tiling).
  float r = g.y / (size * 1.5);
  float q = g.x / (size * 1.7320508) - r * 0.5;
  vec2 hr = hexRound(vec2(q, r));
  vec2 c  = vec2(size * 1.7320508 * (hr.x + hr.y * 0.5), size * 1.5 * hr.y);

  vec2 local = g - c;
  float d    = length(local);
  vec2 dir   = d > 1e-6 ? normalize(local) : vec2(0.0);
  float k    = clamp(d / size, 0.0, 1.0); // 1.0 = hex corner

  // Iris bulge: push outward toward the lens rim (hexagonal lens keeps its shape).
  float bl = max(u_bulge, 0.0) * size * k * k;
  vec2 sp  = c + local * max(u_zoom, 0.0) + dir * bl;

  vec2 out_p = rotP(sp, -a);
  vec2 uv    = out_p + 0.5;
  gl_FragColor = texture2D(u_image, uv);
}`;

const FRAG_TVSIM = `
precision mediump float;
varying vec2 v_texCoord;
uniform sampler2D u_image;
uniform float u_amp;        // Line Sync Amp      0.0 - 2.0
uniform float u_octaves;    // Octaves            2 - 10
uniform float u_scanlines;  // 0 or 1 toggle (Scanlines)
uniform float u_time;
uniform float u_height;

float hash(vec2 p){
  return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453123);
}
float vnoise(vec2 p){
  vec2 i = floor(p);
  vec2 f = fract(p);
  vec2 u = f * f * (3.0 - 2.0 * f);
  float a = hash(i);
  float b = hash(i + vec2(1.0, 0.0));
  float c = hash(i + vec2(0.0, 1.0));
  float d = hash(i + vec2(1.0, 1.0));
  return mix(mix(a, b, u.x), mix(c, d, u.x), u.y);
}
float fbm(vec2 p){
  float v = 0.0;
  float amp = 0.5;
  for (int i = 0; i < 5; i++) {
    v += amp * vnoise(p);
    p = p * 2.0 + vec2(13.7, 7.1);
    amp *= 0.5;
  }
  return v;
}
void main(){
  vec2 uv = v_texCoord;
  // --- Line Sync (Vegas Pro TV Simulator) ---
  // A natural, noise-driven tear across the FULL frame — heavy fractal
  // octaves dominate so each scan line distorts ragged and organic, with only
  // a faint sine glide keeping the whole thing from looking random static.
  float cy = uv.y - 0.5;                 // position above/below the frame center
  // Natural line noise: several octaves racing at different scales&speeds.
  // The number of octaves is user-controlled (Octaves slider, 2-10).
  float n = 0.0;
  float scale = 6.0;
  float speed = 16.0;
  float amp   = 0.6;
  for (int i = 0; i < 10; i++) {
    if (float(i) >= u_octaves) break;
    n += amp * (vnoise(vec2(uv.y * scale, u_time * speed + 3.7 * float(i + 1))) - 0.5);
    scale *= 2.0;
    speed  *= 1.4 + 0.4 * vnoise(vec2(3.7, float(i)));
    amp *= 0.62;
  }
  float wave = n;
  float disp = wave * u_amp * 0.16;
  // Keep the tear centered and on-screen: bound the displacement to the
  // margin available on either side so it never samples off the frame.
  float margin = min(uv.x, 1.0 - uv.x);
  disp = clamp(disp, -margin, margin);
  uv.x += disp;
  uv = clamp(uv, 0.0, 1.0);
  vec4 col = texture2D(u_image, uv);
  // --- Scanlines toggle: darken alternate horizontal lines ---
  if (u_scanlines > 0.5) {
    float lines = max(u_height * 0.5, 1.0);
    float scan  = 0.5 + 0.5 * sin(uv.y * 3.14159265 * lines);
    col.rgb *= 0.65 + 0.35 * scan;
  }
  gl_FragColor = col;
}`;

function compileShader(src, type) {
  const s = gl.createShader(type);
  gl.shaderSource(s, src); gl.compileShader(s);
  if (!gl.getShaderParameter(s, gl.COMPILE_STATUS)) {
    console.error('Shader:', gl.getShaderInfoLog(s)); gl.deleteShader(s); return null;
  }
  return s;
}

function createProgram(vSrc, fSrc) {
  const v = compileShader(vSrc, gl.VERTEX_SHADER);
  const f = compileShader(fSrc, gl.FRAGMENT_SHADER);
  if (!v || !f) return null;
  const p = gl.createProgram();
  gl.attachShader(p, v); gl.attachShader(p, f); gl.linkProgram(p);
  if (!gl.getProgramParameter(p, gl.LINK_STATUS)) {
    console.error('Link:', gl.getProgramInfoLog(p)); gl.deleteProgram(p); return null;
  }
  return p;
}

let quadBuffer = null;
function initQuad() {
  quadBuffer = gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER, quadBuffer);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([
    -1,  -1,   0, 0,
     1,  -1,   1, 0,
    -1,   1,   0, 1,
     1,   1,   1, 1,
  ]), gl.STATIC_DRAW);
}

function bindQuad(prog) {
  gl.bindBuffer(gl.ARRAY_BUFFER, quadBuffer);
  const aPos = gl.getAttribLocation(prog, 'a_position');
  const aTex = gl.getAttribLocation(prog, 'a_texCoord');
  gl.enableVertexAttribArray(aPos); gl.vertexAttribPointer(aPos, 2, gl.FLOAT, false, 16, 0);
  gl.enableVertexAttribArray(aTex); gl.vertexAttribPointer(aTex, 2, gl.FLOAT, false, 16, 8);
}

function initWebGL() {
  if (!gl) return;
  programs.passthrough = createProgram(VERT_SRC, FRAG_PASSTHROUGH);
  programs.hue         = createProgram(VERT_SRC, FRAG_HUE);
  programs.wave        = createProgram(VERT_SRC, FRAG_WAVE);
  programs.waveInner   = createProgram(VERT_SRC, FRAG_WAVE_INNER);
  programs.fisheye     = createProgram(VERT_SRC, FRAG_FISHEYE);
  programs.swirl       = createProgram(VERT_SRC, FRAG_SWIRL);
  programs.invert      = createProgram(VERT_SRC, FRAG_INVERT);
  programs.mirror      = createProgram(VERT_SRC, FRAG_MIRROR);
  programs.hflip       = createProgram(VERT_SRC, FRAG_HFLIP);
  programs.vflip       = createProgram(VERT_SRC, FRAG_VFLIP);
  programs.remap       = createProgram(VERT_SRC, FRAG_REMAP);
  programs.solarize    = createProgram(VERT_SRC, FRAG_SOLARIZE);
  programs.gradientMap = createProgram(VERT_SRC, FRAG_GRADIENTMAP);
  programs.lutStealer  = createProgram(VERT_SRC, FRAG_LUT);
  programs.saturation  = createProgram(VERT_SRC, FRAG_SATURATION);
  programs.hue2        = createProgram(VERT_SRC, FRAG_HUE2);
  programs.brightness  = createProgram(VERT_SRC, FRAG_BRIGHTNESS);
  programs.lensCorrection = createProgram(VERT_SRC, FRAG_LENSCORRECTION);
  programs.offset      = createProgram(VERT_SRC, FRAG_OFFSET);
  programs.scroll      = createProgram(VERT_SRC, FRAG_SCROLL);
  programs.stretch     = createProgram(VERT_SRC, FRAG_STRETCH);
  programs.rotate       = createProgram(VERT_SRC, FRAG_ROTATE);
  programs.gm91deform   = createProgram(VERT_SRC, FRAG_GM91DEFORM);
  programs.dispmap      = createProgram(VERT_SRC, FRAG_DISPMAP);
  programs.ripple       = createProgram(VERT_SRC, FRAG_RIPPLE);
  programs.shake        = createProgram(VERT_SRC, FRAG_SHAKE);
  programs.split        = createProgram(VERT_SRC, FRAG_SPLIT);
  programs.zoombur      = createProgram(VERT_SRC, FRAG_ZOOMBLUR);
  programs.insectVision = createProgram(VERT_SRC, FRAG_INSECTVISION);
  programs.tvsim        = createProgram(VERT_SRC, FRAG_TVSIM);
  programs.overlay      = createProgram(VERT_SRC, FRAG_OVERLAY);
  initQuad();
  overlayQuadBuffer = gl.createBuffer();

  textures[0] = gl.createTexture();
  gl.bindTexture(gl.TEXTURE_2D, textures[0]);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
}

function createFBTex(w, h) {
  const tex = gl.createTexture();
  gl.bindTexture(gl.TEXTURE_2D, tex);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, w, h, 0, gl.RGBA, gl.UNSIGNED_BYTE, null);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
  const fb = gl.createFramebuffer();
  gl.bindFramebuffer(gl.FRAMEBUFFER, fb);
  gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.COLOR_ATTACHMENT0, gl.TEXTURE_2D, tex, 0);
  gl.bindFramebuffer(gl.FRAMEBUFFER, null);
  return { fb, tex };
}

function setupFramebuffers(w, h) {
  if (framebuffers[0]) { gl.deleteFramebuffer(framebuffers[0]); gl.deleteFramebuffer(framebuffers[1]); }
  if (textures[1])     { gl.deleteTexture(textures[1]); gl.deleteTexture(textures[2]); }
  const a = createFBTex(w, h), b = createFBTex(w, h);
  framebuffers[0] = a.fb; textures[1] = a.tex;
  framebuffers[1] = b.fb; textures[2] = b.tex;
}

function setUniforms(prog, uniforms) {
  for (const [k, v] of Object.entries(uniforms)) {
    if (v && typeof v === 'object' && v.__fv === 3) {
      gl.uniform3fv(gl.getUniformLocation(prog, k), new Float32Array(v.data));
    } else if (v && typeof v === 'object' && v.__fv === 1) {
      gl.uniform1fv(gl.getUniformLocation(prog, k), new Float32Array(v.data));
    } else if (Array.isArray(v)) {
      gl.uniform3fv(gl.getUniformLocation(prog, k), v);
    } else {
      const n = Number(v);
      gl.uniform1f(gl.getUniformLocation(prog, k), isNaN(n) ? 0 : n);
    }
  }
}

function drawWith(prog, uniforms, srcTex, dstFB, w, h, lutTex, src2Tex) {
  gl.bindFramebuffer(gl.FRAMEBUFFER, dstFB);
  gl.viewport(0, 0, w, h);
  gl.useProgram(prog);
  gl.activeTexture(gl.TEXTURE0);
  gl.bindTexture(gl.TEXTURE_2D, srcTex);
  gl.uniform1i(gl.getUniformLocation(prog, 'u_image'), 0);
  if (lutTex) {
    gl.activeTexture(gl.TEXTURE1);
    gl.bindTexture(gl.TEXTURE_2D, lutTex);
    gl.uniform1i(gl.getUniformLocation(prog, 'u_lut'), 1);
  }
  if (src2Tex) {
    gl.activeTexture(gl.TEXTURE1);
    gl.bindTexture(gl.TEXTURE_2D, src2Tex);
    gl.uniform1i(gl.getUniformLocation(prog, 'u_source'), 1);
  }
  setUniforms(prog, uniforms);
  bindQuad(prog);
  gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
}

let videoSources   = [];
let sourceCounter  = 0;
let overlayQuadBuffer = null;

const SOURCE_POSITIONS = {
  'top-left':     { label: 'Top Left — Size 50%',      rect: [-1,  0,  0,  1], alpha: 1   },
  'top-right':    { label: 'Top Right — Size 50%',     rect: [ 0,  0,  1,  1], alpha: 1   },
  'bottom-left':  { label: 'Bottom Left — Size 50%',   rect: [-1, -1,  0,  0], alpha: 1   },
  'bottom-right': { label: 'Bottom Right — Size 50%',  rect: [ 0, -1,  1,  0], alpha: 1   },
  'cover':        { label: 'Covering The Video — Opacity 50%', rect: [-1, -1, 1, 1], alpha: 0.5 }
};

function addVideoSource() {
  const el = document.createElement('video');
  el.className   = 'hidden-src-video';
  el.playsInline = true;
  el.muted       = true;
  el.loop        = true;
  document.body.appendChild(el);
  videoSources.push({
    id: ++sourceCounter, el, tex: null, url: null,
    fileName: '', exportNum: 1, position: 'top-left', ready: false, muteOthers: false
  });
  renderVideoSourceList();
}

function removeVideoSource(id) {
  const s = videoSources.find(x => x.id === id);
  if (s) {
    if (s.tex && gl) gl.deleteTexture(s.tex);
    if (s.url) URL.revokeObjectURL(s.url);
    s.el.pause(); s.el.src = ''; s.el.remove();
  }
  videoSources = videoSources.filter(x => x.id !== id);
  invalidateProcessedAudio();
  stopPitchSources();
  updateSourceGain();
  renderVideoSourceList();
}

function setVideoSourceFile(id, ev) {
  const file = ev.target.files && ev.target.files[0];
  if (!file) return;
  const s = videoSources.find(x => x.id === id);
  if (!s) return;
  if (s.url) URL.revokeObjectURL(s.url);
  s.url      = URL.createObjectURL(file);
  s.fileName = file.name;
  s.ready    = false;
  s.audioBuffer = null;
  s.el.src   = s.url;
  s.el.load();
  (async () => {
    try {
      ensureAudioCtx();
      if (!audioCtx) return;
      const ab = await file.arrayBuffer();
      s.audioBuffer = await audioCtx.decodeAudioData(ab);
      invalidateProcessedAudio();
      updateSourceGain();
      if (!video.paused && !isExporting) startPitchSources(video.currentTime, currentRepMultiplier);
    } catch (e) { console.warn('Source audio decode failed:', e); }
  })();
  s.el.onloadeddata = () => {
    s.ready = true;
    if (!s.tex && gl) {
      s.tex = gl.createTexture();
      gl.bindTexture(gl.TEXTURE_2D, s.tex);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
      gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
    }
    renderVideoSourceList();
  };
  renderVideoSourceList();
}

function setVideoSourceExport(id, v) {
  const s = videoSources.find(x => x.id === id);
  if (!s) return;
  s.exportNum = Math.max(1, parseInt(v, 10) || 1);
  updateSourceGain();
  if (!video.paused && !isExporting) startPitchSources(video.currentTime, currentRepMultiplier);
}

function setVideoSourcePosition(id, v) {
  const s = videoSources.find(x => x.id === id);
  if (s && SOURCE_POSITIONS[v]) s.position = v;
}

function setVideoSourceMuteOthers(id, val) {
  const s = videoSources.find(x => x.id === id);
  if (!s) return;
  s.muteOthers = !!val;
  invalidateProcessedAudio();
  updateSourceGain();
  stopPitchSources();
  if (!video.paused && !isExporting) startPitchSources(video.currentTime, currentRepMultiplier);
  renderVideoSourceList();
}

function renderVideoSourceList() {
  const box = document.getElementById('video-sources-list');
  if (!box) return;
  box.innerHTML = '';
  videoSources.forEach((s, idx) => {
    const div = document.createElement('div');
    div.className = 'vs-item';
    div.innerHTML = `
      <span class="vs-title">Source ${idx + 1}</span>
      <input type="file" id="vsFile-${s.id}" accept="video/*"
        style="position:absolute;width:0;height:0;opacity:0;overflow:hidden"
        onchange="setVideoSourceFile(${s.id}, event)">
      <label for="vsFile-${s.id}" class="toolbar-btn">Choose Video</label>
      <span class="vs-file">${s.fileName ? s.fileName : 'no video chosen'}</span>
      <span class="vs-label">Appears from export #</span>
      <input type="number" class="vs-input" min="1" step="1" value="${s.exportNum}"
        onchange="setVideoSourceExport(${s.id}, this.value)">
      <span class="vs-label">Position</span>
      <select class="vs-select" onchange="setVideoSourcePosition(${s.id}, this.value)">
        ${Object.entries(SOURCE_POSITIONS).map(([k, v]) =>
          `<option value="${k}"${s.position === k ? ' selected' : ''}>${v.label}</option>`).join('')}
      </select>
      <label class="toggle-label" style="color:#f3e6ff">
        <input type="checkbox" ${s.muteOthers ? 'checked' : ''} onchange="setVideoSourceMuteOthers(${s.id}, this.checked)"
          title="Solo: hear only the sources with this checked — mutes the main video and every unchecked source">
        <span>Mute Others</span>
      </label>
      <button class="vs-del" onclick="removeVideoSource(${s.id})">✕</button>`;
    box.appendChild(div);
  });
}

function activeVideoSources() {
  return videoSources.filter(s => s.ready && s.tex && s.exportNum <= currentRepMultiplier);
}

// Sources that FIRST appear at exactly the given export number (their
// appearance rep). These are the ones to bake into the accumulated frame at
// that rep — once baked they are never re-added.
function sourcesAppearingAt(exportNum) {
  return videoSources.filter(s => s.ready && s.tex && s.exportNum === exportNum);
}

function activeAudioSources() {
  return videoSources.filter(s => s.ready && s.audioBuffer && s.muteOthers && s.exportNum <= currentRepMultiplier);
}

function activeAudioSource() {
  const a = activeAudioSources();
  return a.length ? a[a.length - 1] : null;
}

function currentAudioBases() {
  const solos = activeAudioSources();
  if (solos.length) return solos.map(s => ({ buffer: s.audioBuffer, key: 'src' + s.id, source: s }));
  return [{ buffer: audioBuffer, key: 'main', source: null }];
}

function currentAudioBase() {
  return currentAudioBases()[0];
}

// How many times a video source's audio effects must be re-applied for the
// current rep. A source first appears on the export number equal to its
// exportNum (≥1). From that export onward its pass count RESTARTS at 1 and
// grows on each later rep, so a source scheduled to appear from export N is
// processed ×1 on export N, ×2 on export N+1, … rather than inheriting the
// main clip's higher global count from export 1.
function sourceEffectMultiplier(s) {
  const from = Math.max(1, s.exportNum || 1);
  const glob = Math.max(1, currentRepMultiplier || 1);
  return Math.max(1, glob - from + 1);
}

function syncVideoSourcePlayback() {
  videoSources.forEach(s => {
    if (!s.ready) return;
    s.el.muted = true;
    if (isExporting) { if (!s.el.paused) s.el.pause(); return; }
    if (!video.paused && s.el.paused) s.el.play().catch(() => {});
    if (video.paused && !s.el.paused) s.el.pause();
    if (video.paused) {
      const d = s.el.duration;
      if (d && isFinite(d) && d > 0) {
        const want = (video.currentTime || 0) % d;
        if (Math.abs(s.el.currentTime - want) > 0.05) s.el.currentTime = want;
      }
    }
  });
  if (typeof updateSourceGain === 'function') updateSourceGain();
}

function seekVideoSources(t) {
  const jobs = videoSources.filter(s => s.ready).map(s => new Promise(res => {
    const d = s.el.duration;
    const want = (d && isFinite(d) && d > 0) ? (t % d) : 0;
    if (Math.abs(s.el.currentTime - want) < 1e-4) { res(); return; }
    let done = false;
    const finish = () => { if (done) return; done = true; s.el.removeEventListener('seeked', finish); res(); };
    s.el.addEventListener('seeked', finish);
    setTimeout(finish, 1500);
    try { s.el.currentTime = want; } catch (_) { finish(); }
  }));
  return Promise.all(jobs);
}

function drawVideoSources(targetFB, list) {
  const active = list || activeVideoSources();
  if (!active.length) return false;
  gl.bindFramebuffer(gl.FRAMEBUFFER, targetFB === undefined ? null : targetFB);
  gl.viewport(0, 0, canvas.width, canvas.height);
  gl.enable(gl.BLEND);
  gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA);
  gl.useProgram(programs.overlay);
  active.forEach(s => {
    if (s.el.readyState < 2) return;
    gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, true);
    gl.bindTexture(gl.TEXTURE_2D, s.tex);
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, s.el);
    gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false);
    const cfg = SOURCE_POSITIONS[s.position] || SOURCE_POSITIONS['top-left'];
    const [x0, y0, x1, y1] = cfg.rect;
    gl.bindBuffer(gl.ARRAY_BUFFER, overlayQuadBuffer);
    gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([
      x0, y0, 0, 0,
      x1, y0, 1, 0,
      x0, y1, 0, 1,
      x1, y1, 1, 1,
    ]), gl.DYNAMIC_DRAW);
    const aPos = gl.getAttribLocation(programs.overlay, 'a_position');
    const aTex = gl.getAttribLocation(programs.overlay, 'a_texCoord');
    gl.enableVertexAttribArray(aPos); gl.vertexAttribPointer(aPos, 2, gl.FLOAT, false, 16, 0);
    gl.enableVertexAttribArray(aTex); gl.vertexAttribPointer(aTex, 2, gl.FLOAT, false, 16, 8);
    gl.activeTexture(gl.TEXTURE0);
    gl.bindTexture(gl.TEXTURE_2D, s.tex);
    gl.uniform1i(gl.getUniformLocation(programs.overlay, 'u_image'), 0);
    gl.uniform1f(gl.getUniformLocation(programs.overlay, 'u_alpha'), cfg.alpha);
    gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
  });
  gl.disable(gl.BLEND);
  return true;
}

function defaultRemapMatrix() {
  return [[1,0,0],[0,1,0],[0,0,1]];
}

const KEYFRAMEABLE_PARAMS = {
  'Hue': [['angle','Angle',0,1]],
  'Wave': [['xFreq','X Freq',4,0.1],['xAmp','X Amp',5,0.1],['xPhase','X Phase',0.628,0.1],['xSpeed','X Speed',0,0.1],
           ['yFreq','Y Freq',4,0.1],['yAmp','Y Amp',5,0.1],['yPhase','Y Phase',0.628,0.1],['ySpeed','Y Speed',0,0.1]],
  'Wave-inner': [['freq','Freq',2,0.1],['amp','Amp',0.01,0.001],['speed','Speed',0.5,0.1]],
  'Fisheye': [['amount','Amount',50,1],['radius','Radius',0.5,0.01],['centerX','Center X',0.5,0.01],['centerY','Center Y',0.5,0.01]],
  'Swirl': [['strength','Strength',50,1],['radius','Radius',0.5,0.01],['centerX','Center X',0.5,0.01],['centerY','Center Y',0.5,0.01]],
  'Mirror': [['angle','Angle',90,1]],
  'Saturation': [['amount','Amount',0,1]],
  'Hue2': [['angle','Angle',0,1]],
  'Brightness': [['amount','Amount',0,1]],
  'LensCorrection': [['k1','k1',0,0.01],['k2','k2',0,0.01]],
  'Offset': [['x','X',0,0.01],['y','Y',0,0.01]],
  'Scroll': [['speedX','Speed X',0,0.01],['speedY','Speed Y',0,0.01]],
  'Stretch': [['stretchX','X',1,0.05],['stretchY','Y',1,0.05]],
  'Rotate': [['angle','Angle',0,1]],
  'Displacement Map': [['scaleX','X',1,0.05],['scaleY','Y',1,0.05]],
  'Gradient Map': [['mix','Mix',100,1]],
  'Ripple': [['amp','Amplitude',0.02,0.001],['freq','Frequency',8,0.1],['phase','Phase',0,0.1],
             ['x','X Position',0.5,0.01],['y','Y Position',0.5,0.01],['speed','Speed',1,0.1]],
  'Shake': [['strength','Shake Strength',10,0.1]],
  'Zoom Blur': [['strength','Zoom Blur Strength',30,1],['samples','Samples',15,1],
                ['x','X Position',0.5,0.01],['y','Y Position',0.5,0.01]],
  'Insect Vision': [['rotation','Rotation',0,1],['lensSize','Lens Size',0.1,0.01],
                    ['zoom','Zoom',1.5,0.1],['bulge','Iris Bulge',0.5,0.1]],
  'TV Simulator': [['amp','Line Sync Amp',1.0,0.001],['octaves','Octaves',3,1]]
};

const NO_KEYFRAME_EFFECTS = new Set(['Invert', 'Solarize', 'Timecode']);

function getClipProgress() {
  const trim = getTrimDuration();
  const dur = (trim !== null && trim > 0) ? trim : video.duration;
  if (!dur || !isFinite(dur) || dur <= 0) return 0;
  return Math.min(1, Math.max(0, (video.currentTime || 0) / dur));
}

function resolveKeyframes(layer) {
  if (!layer.kf || NO_KEYFRAME_EFFECTS.has(layer.effect)) return layer;
  const active = Object.keys(layer.kf).filter(k => layer.kf[k] && layer.kf[k].on);
  if (!active.length) return layer;
  const t = getClipProgress();
  const params = { ...layer.params };
  active.forEach(k => {
    const kf = layer.kf[k];
    const a = Number(kf.start), b = Number(kf.end);
    if (!isNaN(a) && !isNaN(b)) params[k] = a + (b - a) * t;
  });
  return { ...layer, params };
}

function ensureKf(layer, key, def) {
  if (!layer.kf) layer.kf = {};
  if (!layer.kf[key]) layer.kf[key] = { on: false, start: def, end: def };
  return layer.kf[key];
}

function setKeyframe(id, key, field, val, def) {
  if (isExporting) return;
  const layer = layers.find(l => l.id === id);
  if (!layer) return;
  const kf = ensureKf(layer, key, def);
  if (field === 'on') {
    kf.on = !!val;
    if (kf.on && layer.params[key] !== undefined) {
      if (kf.start === undefined) kf.start = layer.params[key];
    }
    renderLayerList();
  } else {
    const n = parseFloat(val);
    if (isNaN(n)) return;
    kf[field] = n;
  }
}

function renderKeyframeSection(layer) {
  const specs = KEYFRAMEABLE_PARAMS[layer.effect];
  if (!specs || NO_KEYFRAME_EFFECTS.has(layer.effect)) return '';
  const id = layer.id;
  const rows = specs.map(([key, label, def, step]) => {
    const kf = (layer.kf && layer.kf[key]) || { on: false, start: layer.params[key] ?? def, end: layer.params[key] ?? def };
    const chk = kf.on ? 'checked' : '';
    const inputs = kf.on ? `
      <span class="param-label">Start</span>
      <input class="param-input" type="number" value="${kf.start ?? def}" step="${step}"
        onchange="setKeyframe(${id},'${key}','start',this.value,${def})">
      <span class="param-label">End</span>
      <input class="param-input" type="number" value="${kf.end ?? def}" step="${step}"
        onchange="setKeyframe(${id},'${key}','end',this.value,${def})">` : '';
    return `<div class="param-group">
      <label class="toggle-label">
        <input type="checkbox" ${chk} onchange="setKeyframe(${id},'${key}','on',this.checked,${def})">
        <span>${label}</span>
      </label>${inputs}
    </div>`;
  }).join('');
  return `<div class="kf-section">
    <div class="param-label" style="letter-spacing:1px;font-weight:bold;color:#bbe">KEYFRAMES (start to end over clip)</div>
    ${rows}
  </div>`;
}

function defaultGradientStops() {
  return [{ color: '#000000', pos: 0 }, { color: '#ffffff', pos: 1 }];
}

function getGradientStops(layer) {
  if (!Array.isArray(layer.params.stops) || layer.params.stops.length < 2) {
    layer.params.stops = defaultGradientStops();
  }
  return layer.params.stops;
}

function hexToRgb(hex) {
  const h = /^#?([a-f\d]{6})$/i.exec(String(hex || '').trim());
  if (!h) return [0, 0, 0];
  const int = parseInt(h[1], 16);
  return [((int >> 16) & 255) / 255, ((int >> 8) & 255) / 255, (int & 255) / 255];
}

function addGradientStop(id) {
  if (isExporting) return;
  const layer = layers.find(l => l.id === id);
  if (!layer) return;
  const stops = getGradientStops(layer);
  if (stops.length >= 8) return;
  stops.push({ color: '#ff0080', pos: 1 });
  renderLayerList();
}

function removeGradientStop(id, idx) {
  if (isExporting) return;
  const layer = layers.find(l => l.id === id);
  if (!layer) return;
  const stops = getGradientStops(layer);
  if (stops.length <= 2) return;
  stops.splice(idx, 1);
  renderLayerList();
}

function setGradientStop(id, idx, field, val) {
  if (isExporting) return;
  const layer = layers.find(l => l.id === id);
  if (!layer) return;
  const stops = getGradientStops(layer);
  if (!stops[idx]) return;
  if (field === 'color') stops[idx].color = String(val);
  else {
    const n = parseFloat(val);
    if (isNaN(n)) return;
    stops[idx].pos = Math.min(1, Math.max(0, n));
  }
  if (field === 'color') { const sw = document.getElementById(`gm-sw-${id}-${idx}`); if (sw) sw.style.background = stops[idx].color; }
}

function applyLayerUniforms(layer) {
  layer = resolveKeyframes(layer);
  let prog = programs.passthrough, uniforms = {}, lutTex = null, srcTex = null;
  switch (layer.effect) {
    case 'Hue':
      prog = programs.hue;
      uniforms.u_angle  = layer.params.angle  ?? 0;
      break;
    case 'Wave':
      prog = programs.wave;
      uniforms.u_xFreq  = layer.params.xFreq  ?? 4;
      uniforms.u_yFreq  = layer.params.yFreq  ?? 4;
      uniforms.u_xAmp   = layer.params.xAmp   ?? 5;
      uniforms.u_yAmp   = layer.params.yAmp   ?? 5;
      uniforms.u_xPhase = layer.params.xPhase ?? 0.628;
      uniforms.u_yPhase = layer.params.yPhase ?? 0.628;
      uniforms.u_xSpeed = layer.params.xSpeed ?? 0;
      uniforms.u_ySpeed = layer.params.ySpeed ?? 0;
      uniforms.u_time   = video.currentTime || 0;
      uniforms.u_trig   = layer.params.trigFunc ?? 0;
      break;
    case 'Wave-inner':
      prog = programs.waveInner;
      uniforms.u_freq  = layer.params.freq  ?? 2;
      uniforms.u_amp   = layer.params.amp   ?? 0.01;
      uniforms.u_speed = layer.params.speed ?? 0.5;
      uniforms.u_time  = video.currentTime || 0;
      uniforms.u_trig  = layer.params.trigFunc ?? 0;
      break;
    case 'Fisheye':
      prog = programs.fisheye;
      uniforms.u_amount  = layer.params.amount  ?? 50;
      uniforms.u_centerX = layer.params.centerX ?? 0.5;
      uniforms.u_centerY = layer.params.centerY ?? 0.5;
      uniforms.u_radius  = layer.params.radius  ?? 0.5;
      break;
    case 'Swirl':
      prog = programs.swirl;
      uniforms.u_strength = layer.params.strength ?? 50;
      uniforms.u_centerX  = layer.params.centerX  ?? 0.5;
      uniforms.u_centerY  = layer.params.centerY  ?? 0.5;
      uniforms.u_radius   = layer.params.radius   ?? 0.5;
      break;
    case 'Mirror':
      prog = programs.mirror;
      uniforms.u_angle  = layer.params.angle ?? 90;
      uniforms.u_aspect = canvas.width / canvas.height;
      break;
    case 'HFlip':
      prog = programs.hflip;
      uniforms.u_enabled = layer.params.enabled !== false ? 1 : 0;
      break;
    case 'VFlip':
      prog = programs.vflip;
      uniforms.u_enabled = layer.params.enabled !== false ? 1 : 0;
      break;
    case 'Invert':
      prog = programs.invert;
      uniforms.u_red   = layer.params.red   !== false ? 1 : 0;
      uniforms.u_green = layer.params.green !== false ? 1 : 0;
      uniforms.u_blue  = layer.params.blue  !== false ? 1 : 0;
      break;
    case 'Solarize':
      prog = programs.solarize;
      uniforms.u_threshold = layer.params.threshold ?? 0.5;
      uniforms.u_red   = layer.params.red   !== false ? 1 : 0;
      uniforms.u_green = layer.params.green !== false ? 1 : 0;
      uniforms.u_blue  = layer.params.blue  !== false ? 1 : 0;
      break;
    case 'Gradient Map': {
      prog = programs.gradientMap;
      const stops = getGradientStops(layer)
        .map(s => ({ color: s.color, pos: Math.min(1, Math.max(0, Number(s.pos) || 0)) }))
        .sort((a, b) => a.pos - b.pos)
        .slice(0, 8);
      const cols = [], pos = [];
      stops.forEach(s => { const c = hexToRgb(s.color); cols.push(c[0], c[1], c[2]); pos.push(s.pos); });
      while (pos.length < 8) { const last = cols.length - 3; cols.push(cols[last], cols[last + 1], cols[last + 2]); pos.push(1); }
      uniforms.u_gmColors = { __fv: 3, data: cols };
      uniforms.u_gmPos    = { __fv: 1, data: pos };
      uniforms.u_gmCount  = stops.length;
      uniforms.u_mix      = layer.params.mix ?? 100;
      break;
    }
    case 'Channel Remap': {
      prog = programs.remap;
      const m = layer.params.matrix || defaultRemapMatrix();
      uniforms.u_rMix = m[0];
      uniforms.u_gMix = m[1];
      uniforms.u_bMix = m[2];
      break;
    }
    case 'LUT Stealer':
      if (layer.lutTex) {
        prog = programs.lutStealer;
        uniforms.u_lutSize = layer.lutSize || 2;
        lutTex = layer.lutTex;
      } else {
        prog = programs.passthrough;
      }
      break;
    case 'Saturation':
      prog = programs.saturation;
      uniforms.u_amount = layer.params.amount ?? 0;
      break;
    case 'Hue2':
      prog = programs.hue2;
      uniforms.u_angle = layer.params.angle ?? 0;
      break;
    case 'Brightness':
      prog = programs.brightness;
      uniforms.u_amount = layer.params.amount ?? 0;
      break;
    case 'LensCorrection':
      prog = programs.lensCorrection;
      uniforms.u_k1 = layer.params.k1 ?? 0;
      uniforms.u_k2 = layer.params.k2 ?? 0;
      break;
    case 'Offset':
      prog = programs.offset;
      uniforms.u_offsetX = layer.params.x ?? 0;
      uniforms.u_offsetY = layer.params.y ?? 0;
      break;
    case 'Scroll':
      prog = programs.scroll;
      uniforms.u_speedX = layer.params.speedX ?? 0;
      uniforms.u_speedY = layer.params.speedY ?? 0;
      uniforms.u_time   = video.currentTime || 0;
      break;
    case 'Stretch':
      prog = programs.stretch;
      uniforms.u_stretchX  = layer.params.stretchX ?? 1;
      uniforms.u_stretchY  = layer.params.stretchY ?? 1;
      uniforms.u_edgeMode  = layer.params.edgeMode === 'transparent' ? 1
                           : layer.params.edgeMode === 'tile'        ? 2 : 0;
      break;
    case 'Rotate':
      prog = programs.rotate;
      uniforms.u_angle  = layer.params.angle ?? 0;
      uniforms.u_aspect = canvas.width / canvas.height;
      break;
    case 'GM91Deform':
      prog = programs.gm91deform;
      uniforms.u_aspect = canvas.width / canvas.height;
      break;
    case 'Displacement Map':
      if (layer.dispTex) {
        prog = programs.dispmap;
        uniforms.u_scaleX      = layer.params.scaleX     ?? 1;
        uniforms.u_scaleY      = layer.params.scaleY     ?? 1;
        uniforms.u_edgeMode    = layer.params.edgeMode === 'transparent' ? 1
                               : layer.params.edgeMode === 'tile'        ? 2 : 0;
        uniforms.u_keepCenter  = layer.params.keepCenter !== false ? 1 : 0;
        lutTex = layer.dispTex;
      } else {
        prog = programs.passthrough;
      }
      break;
    case 'Ripple':
      prog = programs.ripple;
      uniforms.u_amp    = layer.params.amp   ?? 0.02;
      uniforms.u_freq   = layer.params.freq  ?? 8;
      uniforms.u_phase  = layer.params.phase ?? 0;
      uniforms.u_x      = layer.params.x     ?? 0.5;
      uniforms.u_y      = layer.params.y     ?? 0.5;
      uniforms.u_speed  = layer.params.speed ?? 1;
      uniforms.u_time   = video.currentTime || 0;
      uniforms.u_aspect = canvas.width / canvas.height;
      break;
    case 'Shake':
      prog = programs.shake;
      uniforms.u_strength = layer.params.strength ?? 10;
      uniforms.u_rotate   = (layer.params.rotate !== false) ? 1 : 0;
      uniforms.u_shakeX   = (layer.params.shakeX !== false) ? 1 : 0;
      uniforms.u_shakeY   = (layer.params.shakeY !== false) ? 1 : 0;
      uniforms.u_time     = video.currentTime || 0;
      break;
    case 'Split Normal':
      prog = programs.split;
      uniforms.u_dir = layer.params.dir ?? 0;
      srcTex = textures[0];
      break;
    case 'Zoom Blur':
      prog = programs.zoombur;
      uniforms.u_strength = layer.params.strength ?? 30;
      uniforms.u_samples  = layer.params.samples ?? 15;
      uniforms.u_x        = layer.params.x ?? 0.5;
      uniforms.u_y        = layer.params.y ?? 0.5;
      uniforms.u_aspect   = canvas.width / canvas.height;
      break;
    case 'Insect Vision':
      prog = programs.insectVision;
      uniforms.u_rotation = layer.params.rotation ?? 0;
      uniforms.u_lensSize = layer.params.lensSize ?? 0.1;
      uniforms.u_zoom     = layer.params.zoom     ?? 1.5;
      uniforms.u_bulge    = layer.params.bulge    ?? 0.5;
      break;
    case 'TV Simulator':
      prog = programs.tvsim;
      uniforms.u_strength  = 1.0;
      uniforms.u_amp       = layer.params.amp       ?? 1.0;
      uniforms.u_octaves   = layer.params.octaves   ?? 3;
      uniforms.u_scanlines = layer.params.scanlines !== false ? 1 : 0;
      uniforms.u_time      = video.currentTime || 0;
      uniforms.u_height    = canvas.height;
      break;
  }
  return { prog, uniforms, lutTex, srcTex };
}

function renderFrame() {
  if (!videoLoaded || !gl) return;
  if (video.readyState < 2) return;

  gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, true);
  gl.bindTexture(gl.TEXTURE_2D, textures[0]);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, video);
  gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false);

  layers.forEach(l => {
    if (l.effect === 'Displacement Map' && l.dispVideo && l.dispTex &&
        l.dispVideo.readyState >= 2) {
      gl.bindTexture(gl.TEXTURE_2D, l.dispTex);
      gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, true);
      gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, l.dispVideo);
      gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false);
    }
  });

  const W = canvas.width, H = canvas.height;
  const activeLayers = layers.filter(l => l.effect !== null && l.effect !== 'Timecode');
  const timecodeLayer = layers.find(l => l.effect === 'Timecode');
  const reps = currentRepMultiplier;

  syncVideoSourcePlayback();

  // Save-and-reprocess model: we keep an ACCUMULATED frame in one of the two
  // framebuffers (index `acc`; its texture is textures[acc+1]). Each rep
  // applies the effect stack once to the accumulated frame. A source is baked
  // into it RAW (no effect) exactly once, at the export where it first
  // appears; from then on it is part of the frame and never re-added.

  // Init: accumulator = raw video (fb0 / textures[1]).
  drawWith(programs.passthrough, {}, textures[0], framebuffers[0], W, H);
  let acc = 0;   // accumulator framebuffer index (its texture = textures[acc+1])

  for (let r = 1; r <= reps; r++) {
    // 1) Bake any source that FIRST appears this rep, raw, before effects.
    const appearing = sourcesAppearingAt(r);
    if (appearing.length) drawVideoSources(framebuffers[acc], appearing);

    // 2) Apply the effect stack once to the accumulated frame. Ping-pong via
    //    the other framebuffer (never read + write the same buffer). After the
    //    stack the new accumulator is wherever the last write landed.
    if (activeLayers.length > 0) {
      let src = acc;
      for (let i = 0; i < activeLayers.length; i++) {
        const dst = 1 - src;
        const { prog, uniforms, lutTex, srcTex } = applyLayerUniforms(activeLayers[i]);
        drawWith(prog, uniforms, textures[src + 1], framebuffers[dst], W, H, lutTex, srcTex);
        src = dst;
      }
      acc = src;
    }
    // No effect layers: the baked accumulator stays put (acc unchanged).
  }

  // Composite the timecode overlay on top of the final accumulated frame.
  if (timecodeLayer && gl) {
    makeTimecodeTexture(timecodeLayer);
    const dst = 1 - acc;
    drawWith(programs.passthrough, {}, textures[acc + 1], framebuffers[dst], W, H);
    gl.enable(gl.BLEND);
    gl.blendFunc(gl.SRC_ALPHA, gl.ONE_MINUS_SRC_ALPHA);
    drawWith(programs.overlay, { u_image: 0, u_alpha: 1 }, tc.tex, framebuffers[dst], W, H);
    gl.disable(gl.BLEND);
    acc = dst;
  }

  // Present the accumulated frame to the canvas.
  drawWith(programs.passthrough, {}, textures[acc + 1], null, W, H);
}

function renderLoop() {
  if (!isExporting && !video.paused) {
    const trimSecs = getTrimDuration();
    if (trimSecs !== null && video.currentTime >= trimSecs) {
      video.pause();
      video.currentTime = trimSecs;
      document.getElementById('playBtn').textContent = 'Play';
    }
  }
  renderFrame();
  animFrame = requestAnimationFrame(renderLoop);
}

let currentVideoUrl = null;

document.getElementById('fileInput').addEventListener('change', function(e) {
  const file = e.target.files[0];
  if (!file) return;
  if (currentVideoUrl) { URL.revokeObjectURL(currentVideoUrl); }
  currentVideoUrl = URL.createObjectURL(file);
  videoLoaded = false;
  video.src = currentVideoUrl;
  video.load();
  video.onloadedmetadata = function() {
    const w = video.videoWidth, h = video.videoHeight;
    canvas.width = w; canvas.height = h;
    setupFramebuffers(w, h);
    document.getElementById('no-video').style.display = 'none';
    canvas.style.display = 'block';
    document.getElementById('playBtn').disabled     = false;
    document.getElementById('proExportBtn').disabled  = false;
    videoLoaded = true;
    setStatus(`Loaded: ${file.name} (${w}×${h})`);
    if (!animFrame) renderLoop();
    decodeVideoAudio().then(() => {
      if (audioBuffer) setStatus(`Loaded: ${file.name} (${w}×${h}) — audio decoded`);
    });
    if (video.readyState >= 2) {
      renderFrame();
    } else {
      video.addEventListener('loadeddata', () => renderFrame(), { once: true });
    }
    video.currentTime = 0;
  };
});

function togglePlay() {
  if (!videoLoaded || isExporting) return;
  if (video.paused) { video.play();  document.getElementById('playBtn').textContent = 'Pause'; }
  else              { video.pause(); document.getElementById('playBtn').textContent = 'Play'; }
}
video.addEventListener('ended', () => {
  if (!isExporting) document.getElementById('playBtn').textContent = 'Play';
});

function addLayer() {
  layers.push({ id: ++layerCounter, effect: null, params: {} });
  renderLayerList();
}

function removeLayer(id) {
  const layer = layers.find(l => l.id === id);
  if (layer) {
    if (layer.lutTex)   gl.deleteTexture(layer.lutTex);
    if (layer.dispTex)  gl.deleteTexture(layer.dispTex);
    if (layer.dispVideo) { layer.dispVideo.pause(); layer.dispVideo.src = ''; }
    if (layer.dispUrl)   URL.revokeObjectURL(layer.dispUrl);
  }
  layers = layers.filter(l => l.id !== id);
  renderLayerList();
}

function moveLayer(id, dir) {
  const idx = layers.findIndex(l => l.id === id);
  const to = idx + dir;
  if (idx === -1 || to < 0 || to >= layers.length) return;
  const [layer] = layers.splice(idx, 1);
  layers.splice(to, 0, layer);
  renderLayerList();
}

function renderLayerList() {
  const container = document.getElementById('layers-list');
  container.innerHTML = '';
  layers.forEach((layer, idx) => {
    const div = document.createElement('div');
    div.className = 'layer-item';
    div.innerHTML = `
      <div class="layer-header">
        <span class="layer-title">Layer ${idx + 1}</span>
        <button class="layer-move" onclick="moveLayer(${layer.id},-1)" ${idx === 0 ? 'disabled' : ''} title="Move up">▲</button>
        <button class="layer-move" onclick="moveLayer(${layer.id},1)" ${idx === layers.length - 1 ? 'disabled' : ''} title="Move down">▼</button>
        <button class="layer-del" onclick="removeLayer(${layer.id})">✕</button>
      </div>
      <div class="layer-body">${renderLayerBody(layer)}</div>`;
    container.appendChild(div);
  });
}

function renderLayerBody(layer) {
  const id = layer.id;
  const effBtn = `<button class="effect-type-btn" onclick="openEffectDropdown(event,${id})">${layer.effect || 'None ▾'}</button>`;
  let p = '';

  if (layer.effect === 'Hue') {
    p = `<div class="param-group">
      <span class="param-label">Angle</span>
      <input class="param-input" type="number" value="${layer.params.angle ?? 0}" step="1"
        onchange="setParam(${id},'angle',this.value)">
    </div>`;
  } else if (layer.effect === 'Wave') {
    const waveTrigNames = ['sine','cosine','tangent','cotangent','cosecant','secant'];
    const waveTrigCur = layer.params.trigFunc ?? 0;
    p = `
      <div class="param-group">
        <span class="param-label">Trig</span>
        ${waveTrigNames.map((n,i) => `<button class="effect-type-btn${waveTrigCur===i?' trig-active':''}" onclick="setParam(${id},'trigFunc',${i});renderLayerList()">${n}</button>`).join('')}
      </div>
      <div class="param-group">
        <span class="param-label">X Freq</span>
        <input class="param-input" type="number" value="${layer.params.xFreq ?? 4}" step="0.1" onchange="setParam(${id},'xFreq',this.value)">
        <span class="param-label">X Amp</span>
        <input class="param-input" type="number" value="${layer.params.xAmp ?? 5}" step="0.1" onchange="setParam(${id},'xAmp',this.value)">
        <span class="param-label">X Phase</span>
        <input class="param-input" type="number" value="${layer.params.xPhase ?? 0.628}" step="0.1" onchange="setParam(${id},'xPhase',this.value)">
        <span class="param-label">X Speed</span>
        <input class="param-input" type="number" value="${layer.params.xSpeed ?? 0}" step="0.1" onchange="setParam(${id},'xSpeed',this.value)">
      </div>
      <div class="param-group">
        <span class="param-label">Y Freq</span>
        <input class="param-input" type="number" value="${layer.params.yFreq ?? 4}" step="0.1" onchange="setParam(${id},'yFreq',this.value)">
        <span class="param-label">Y Amp</span>
        <input class="param-input" type="number" value="${layer.params.yAmp ?? 5}" step="0.1" onchange="setParam(${id},'yAmp',this.value)">
        <span class="param-label">Y Phase</span>
        <input class="param-input" type="number" value="${layer.params.yPhase ?? 0.628}" step="0.1" onchange="setParam(${id},'yPhase',this.value)">
        <span class="param-label">Y Speed</span>
        <input class="param-input" type="number" value="${layer.params.ySpeed ?? 0}" step="0.1" onchange="setParam(${id},'ySpeed',this.value)">
      </div>`;
  } else if (layer.effect === 'Wave-inner') {
    const innerTrigNames = ['sine','cosine','tangent','cotangent','cosecant','secant'];
    const innerTrigCur = layer.params.trigFunc ?? 0;
    p = `
      <div class="param-group">
        <span class="param-label">Trig</span>
        ${innerTrigNames.map((n,i) => `<button class="effect-type-btn${innerTrigCur===i?' trig-active':''}" onclick="setParam(${id},'trigFunc',${i});renderLayerList()">${n}</button>`).join('')}
      </div>
      <div class="param-group">
        <span class="param-label">Freq</span>
        <input class="param-input" type="number" value="${layer.params.freq ?? 2}" step="0.1" onchange="setParam(${id},'freq',this.value)">
        <span class="param-label">Amp</span>
        <input class="param-input" type="number" value="${layer.params.amp ?? 0.01}" step="0.001" onchange="setParam(${id},'amp',this.value)">
        <span class="param-label">Speed</span>
        <input class="param-input" type="number" value="${layer.params.speed ?? 0.5}" step="0.1" onchange="setParam(${id},'speed',this.value)">
      </div>`;
  } else if (layer.effect === 'Fisheye') {
    p = `
      <div class="param-group">
        <span class="param-label">Amount</span>
        <input class="param-input" type="number" value="${layer.params.amount ?? 50}" step="1" onchange="setParam(${id},'amount',this.value)">
        <span class="param-label">Radius</span>
        <input class="param-input" type="number" value="${layer.params.radius ?? 0.5}" step="0.01" min="0.01" onchange="setParam(${id},'radius',this.value)">
      </div>
      <div class="param-group">
        <span class="param-label">Center X</span>
        <input class="param-input" type="number" value="${layer.params.centerX ?? 0.5}" step="0.01" onchange="setParam(${id},'centerX',this.value)">
        <span class="param-label">Center Y</span>
        <input class="param-input" type="number" value="${layer.params.centerY ?? 0.5}" step="0.01" onchange="setParam(${id},'centerY',this.value)">
      </div>`;
  } else if (layer.effect === 'Swirl') {
    p = `
      <div class="param-group">
        <span class="param-label">Strength</span>
        <input class="param-input" type="number" value="${layer.params.strength ?? 50}" step="1" onchange="setParam(${id},'strength',this.value)">
        <span class="param-label">Radius</span>
        <input class="param-input" type="number" value="${layer.params.radius ?? 0.5}" step="0.01" min="0.01" onchange="setParam(${id},'radius',this.value)">
      </div>
      <div class="param-group">
        <span class="param-label">Center X</span>
        <input class="param-input" type="number" value="${layer.params.centerX ?? 0.5}" step="0.01" onchange="setParam(${id},'centerX',this.value)">
        <span class="param-label">Center Y</span>
        <input class="param-input" type="number" value="${layer.params.centerY ?? 0.5}" step="0.01" onchange="setParam(${id},'centerY',this.value)">
      </div>`;
  } else if (layer.effect === 'Mirror') {
    p = `<div class="param-group">
      <span class="param-label">Angle</span>
      <input class="param-input" type="number" value="${layer.params.angle ?? 90}" step="1" onchange="setParam(${id},'angle',this.value)">
    </div>`;
  } else if (layer.effect === 'HFlip') {
    const chk = layer.params.enabled !== false ? 'checked' : '';
    p = `<div class="toggle-row">
      <label class="toggle-label">
        <input type="checkbox" ${chk} onchange="setParamBool(${id},'enabled',this.checked)">
        <span>Flip horizontal</span>
      </label>
    </div>`;
  } else if (layer.effect === 'VFlip') {
    const chk = layer.params.enabled !== false ? 'checked' : '';
    p = `<div class="toggle-row">
      <label class="toggle-label">
        <input type="checkbox" ${chk} onchange="setParamBool(${id},'enabled',this.checked)">
        <span>Flip vertical</span>
      </label>
    </div>`;
  } else if (layer.effect === 'Invert') {
    const rChk = layer.params.red   !== false ? 'checked' : '';
    const gChk = layer.params.green !== false ? 'checked' : '';
    const bChk = layer.params.blue  !== false ? 'checked' : '';
    p = `<div class="toggle-row">
      <label class="toggle-label"><input type="checkbox" ${rChk} onchange="setParamBool(${id},'red',this.checked)"><span>Red</span></label>
      <label class="toggle-label"><input type="checkbox" ${gChk} onchange="setParamBool(${id},'green',this.checked)"><span>Green</span></label>
      <label class="toggle-label"><input type="checkbox" ${bChk} onchange="setParamBool(${id},'blue',this.checked)"><span>Blue</span></label>
    </div>`;
  } else if (layer.effect === 'Channel Remap') {
    p = renderRemapBody(layer);
  } else if (layer.effect === 'LUT Stealer') {
    const lutLabel = layer.lutName ? layer.lutName : 'No .cube file chosen';
    p = `<div class="param-group">
      <input type="file" id="lutInput-${id}" accept=".cube" style="position:absolute;width:0;height:0;opacity:0;overflow:hidden" onchange="handleLutFile(event,${id})">
      <label for="lutInput-${id}" class="toolbar-btn">Choose .cube file</label>
      <span class="param-label">${lutLabel}</span>
    </div>`;
  } else if (layer.effect === 'Saturation') {
    p = `<div class="param-group">
      <span class="param-label">Amount</span>
      <input class="param-input" type="number" value="${layer.params.amount ?? 0}" step="1" onchange="setParam(${id},'amount',this.value)">
    </div>`;
  } else if (layer.effect === 'Hue2') {
    p = `<div class="param-group">
      <span class="param-label">Angle</span>
      <input class="param-input" type="number" value="${layer.params.angle ?? 0}" step="1" onchange="setParam(${id},'angle',this.value)">
    </div>`;
  } else if (layer.effect === 'Brightness') {
    p = `<div class="param-group">
      <span class="param-label">Amount</span>
      <input class="param-input" type="number" value="${layer.params.amount ?? 0}" step="1" onchange="setParam(${id},'amount',this.value)">
    </div>`;
  } else if (layer.effect === 'LensCorrection') {
    p = `<div class="param-group">
      <span class="param-label">K1</span>
      <input class="param-input" type="number" value="${layer.params.k1 ?? 0}" step="0.05" onchange="setParam(${id},'k1',this.value)">
      <span class="param-label">K2</span>
      <input class="param-input" type="number" value="${layer.params.k2 ?? 0}" step="0.05" onchange="setParam(${id},'k2',this.value)">
    </div>`;
  } else if (layer.effect === 'Offset') {
    p = `<div class="param-group">
      <span class="param-label">X</span>
      <input class="param-input" type="number" value="${layer.params.x ?? 0}" step="0.01" onchange="setParam(${id},'x',this.value)">
      <span class="param-label">Y</span>
      <input class="param-input" type="number" value="${layer.params.y ?? 0}" step="0.01" onchange="setParam(${id},'y',this.value)">
    </div>`;
  } else if (layer.effect === 'Scroll') {
    p = `<div class="param-group">
      <span class="param-label">Speed X</span>
      <input class="param-input" type="number" value="${layer.params.speedX ?? 0}" step="0.01" onchange="setParam(${id},'speedX',this.value)">
      <span class="param-label">Speed Y</span>
      <input class="param-input" type="number" value="${layer.params.speedY ?? 0}" step="0.01" onchange="setParam(${id},'speedY',this.value)">
    </div>`;
  } else if (layer.effect === 'Rotate') {
    p = `<div class="param-group">
      <span class="param-label">Angle</span>
      <input class="param-input" type="number" value="${layer.params.angle ?? 0}" step="1" onchange="setParam(${id},'angle',this.value)">
    </div>`;
  } else if (layer.effect === 'Stretch') {
    const edgeMode = layer.params.edgeMode ?? 'default';
    const edgeBtnStyle = (val) =>
      `style="margin:0 1px;padding:2px 7px;font-family:'TikTokDisplay',Arial,sans-serif;font-weight:bold;font-size:11px;border-radius:4px;cursor:pointer;background:${edgeMode===val?'#448':'#001'};color:#fff;border:2px solid ${edgeMode===val?'#88f':'#000'}"`;
    p = `<div class="param-group">
      <span class="param-label">X</span>
      <input class="param-input" type="number" value="${layer.params.stretchX ?? 1}" step="0.05" min="0.01" onchange="setParam(${id},'stretchX',this.value)">
      <span class="param-label">Y</span>
      <input class="param-input" type="number" value="${layer.params.stretchY ?? 1}" step="0.05" min="0.01" onchange="setParam(${id},'stretchY',this.value)">
    </div>
    <div class="param-group">
      <span class="param-label">Edges</span>
      <button ${edgeBtnStyle('default')}     onclick="setParamBool(${id},'edgeMode','default');     renderLayerList()">Default</button>
      <button ${edgeBtnStyle('transparent')} onclick="setParamBool(${id},'edgeMode','transparent'); renderLayerList()">Transparent</button>
      <button ${edgeBtnStyle('tile')}        onclick="setParamBool(${id},'edgeMode','tile');        renderLayerList()">Tile</button>
    </div>`;
  } else if (layer.effect === 'Solarize') {
    const sRed   = layer.params.red   !== false ? 'checked' : '';
    const sGreen = layer.params.green !== false ? 'checked' : '';
    const sBlue  = layer.params.blue  !== false ? 'checked' : '';
    p = `
      <div class="param-group">
        <span class="param-label">Threshold</span>
        <input class="param-input" type="number" value="${layer.params.threshold ?? 0.5}" step="0.01" min="0" max="1" onchange="setParam(${id},'threshold',this.value)">
      </div>
      <div class="toggle-row">
        <label class="toggle-label"><input type="checkbox" ${sRed}   onchange="setParamBool(${id},'red',this.checked)"><span>R</span></label>
        <label class="toggle-label"><input type="checkbox" ${sGreen} onchange="setParamBool(${id},'green',this.checked)"><span>G</span></label>
        <label class="toggle-label"><input type="checkbox" ${sBlue}  onchange="setParamBool(${id},'blue',this.checked)"><span>B</span></label>
      </div>`;
  } else if (layer.effect === 'Gradient Map') {
    const stops = getGradientStops(layer);
    const sorted = [...stops].sort((a, b) => a.pos - b.pos);
    const preview = `linear-gradient(to right, ${sorted.map(s => `${s.color} ${Math.round(s.pos * 100)}%`).join(', ')})`;
    const rows = stops.map((s, i) => `
      <div class="param-group">
        <span id="gm-sw-${id}-${i}" class="gm-swatch" style="background:${s.color}"></span>
        <input type="color" class="gm-color" value="${s.color}" oninput="setGradientStop(${id},${i},'color',this.value)">
        <span class="param-label">Pos</span>
        <input class="param-input" type="number" value="${s.pos}" step="0.01" min="0" max="1" onchange="setGradientStop(${id},${i},'pos',this.value)">
        <button class="effect-type-btn" ${stops.length <= 2 ? 'disabled' : ''} onclick="removeGradientStop(${id},${i})">✕</button>
      </div>`).join('');
    p = `
      <div class="gm-preview" style="background:${preview}"></div>
      ${rows}
      <div class="param-group">
        <button class="effect-type-btn" ${stops.length >= 8 ? 'disabled' : ''} onclick="addGradientStop(${id})">+ Add colour</button>
        <span class="param-label">Mix</span>
        <input class="param-input" type="number" value="${layer.params.mix ?? 100}" step="1" min="0" max="100" onchange="setParam(${id},'mix',this.value)">
      </div>`;
  } else if (layer.effect === 'Displacement Map') {
    const dispLabel   = layer.dispName ? layer.dispName : 'No file chosen';
    const dmEdge      = layer.params.edgeMode ?? 'default';
    const dmEdgeBtn   = (val) =>
      `style="margin:0 1px;padding:2px 7px;font-family:'TikTokDisplay',Arial,sans-serif;font-weight:bold;font-size:11px;border-radius:4px;cursor:pointer;background:${dmEdge===val?'#448':'#001'};color:#fff;border:2px solid ${dmEdge===val?'#88f':'#000'}"`;
    const kcChk       = layer.params.keepCenter !== false ? 'checked' : '';
    p = `
      <div class="param-group">
        <input type="file" id="dispInput-${id}" accept="image/*,video/*" style="position:absolute;width:0;height:0;opacity:0;overflow:hidden" onchange="handleDispMapFile(event,${id})">
        <label for="dispInput-${id}" class="toolbar-btn">Choose image or video</label>
        <span class="param-label">${dispLabel}</span>
      </div>
      <div class="param-group">
        <span class="param-label">X</span>
        <input class="param-input" type="number" value="${layer.params.scaleX ?? 1}" step="0.05" onchange="setParam(${id},'scaleX',this.value)">
        <span class="param-label">Y</span>
        <input class="param-input" type="number" value="${layer.params.scaleY ?? 1}" step="0.05" onchange="setParam(${id},'scaleY',this.value)">
      </div>
      <div class="param-group">
        <span class="param-label">Edges</span>
        <button ${dmEdgeBtn('default')}     onclick="setParamBool(${id},'edgeMode','default');     renderLayerList()">Default</button>
        <button ${dmEdgeBtn('transparent')} onclick="setParamBool(${id},'edgeMode','transparent'); renderLayerList()">Transparent</button>
        <button ${dmEdgeBtn('tile')}        onclick="setParamBool(${id},'edgeMode','tile');        renderLayerList()">Tile</button>
      </div>
      <div class="toggle-row">
        <label class="toggle-label">
          <input type="checkbox" ${kcChk} onchange="setParamBool(${id},'keepCenter',this.checked)">
          <span>Keep center (0.5 gray = no displacement)</span>
        </label>
      </div>`;
  } else if (layer.effect === 'Ripple') {
    p = `
      <div class="param-group">
        <span class="param-label">Amplitude</span>
        <input class="param-input" type="number" value="${layer.params.amp ?? 0.02}" step="0.001" onchange="setParam(${id},'amp',this.value)">
        <span class="param-label">Frequency</span>
        <input class="param-input" type="number" value="${layer.params.freq ?? 8}" step="0.1" onchange="setParam(${id},'freq',this.value)">
      </div>
      <div class="param-group">
        <span class="param-label">Phase</span>
        <input class="param-input" type="number" value="${layer.params.phase ?? 0}" step="0.1" onchange="setParam(${id},'phase',this.value)">
        <span class="param-label">Speed</span>
        <input class="param-input" type="number" value="${layer.params.speed ?? 1}" step="0.1" onchange="setParam(${id},'speed',this.value)">
      </div>
      <div class="param-group">
        <span class="param-label">X Position</span>
        <input class="param-input" type="number" value="${layer.params.x ?? 0.5}" step="0.01" onchange="setParam(${id},'x',this.value)">
        <span class="param-label">Y Position</span>
        <input class="param-input" type="number" value="${layer.params.y ?? 0.5}" step="0.01" onchange="setParam(${id},'y',this.value)">
      </div>`;
  } else if (layer.effect === 'Shake') {
    const rotChk   = layer.params.rotate !== false ? 'checked' : '';
    const shakeXChk = layer.params.shakeX !== false ? 'checked' : '';
    const shakeYChk = layer.params.shakeY !== false ? 'checked' : '';
    p = `
      <div class="param-group">
        <span class="param-label">Shake Strength</span>
        <input class="param-input" type="number" value="${layer.params.strength ?? 10}" step="0.1" onchange="setParam(${id},'strength',this.value)">
      </div>
      <div class="toggle-row">
        <label class="toggle-label">
          <input type="checkbox" ${shakeXChk} onchange="setParamBool(${id},'shakeX',this.checked)">
          <span>Horizontal shake</span>
        </label>
        <label class="toggle-label">
          <input type="checkbox" ${shakeYChk} onchange="setParamBool(${id},'shakeY',this.checked)">
          <span>Vertical shake</span>
        </label>
      </div>
      <div class="toggle-row">
        <label class="toggle-label">
          <input type="checkbox" ${rotChk} onchange="setParamBool(${id},'rotate',this.checked)">
          <span>Rotate shake</span>
        </label>
      </div>`;
  } else if (layer.effect === 'Split Normal') {
    const dir      = layer.params.dir ?? 0;
    p = `
      <div class="param-group">
        <span class="param-label">Split</span>
        <select class="param-input" onchange="setParam(${id},'dir',parseFloat(this.value))">
          <option value="0" ${dir === 0 ? 'selected' : ''}>Left</option>
          <option value="1" ${dir === 1 ? 'selected' : ''}>Right</option>
          <option value="2" ${dir === 2 ? 'selected' : ''}>Up</option>
          <option value="3" ${dir === 3 ? 'selected' : ''}>Down</option>
        </select>
      </div>`;
  } else if (layer.effect === 'Zoom Blur') {
    p = `
      <div class="param-group">
        <span class="param-label">Zoom Blur Strength</span>
        <input class="param-input" type="number" value="${layer.params.strength ?? 30}" step="1" min="0" onchange="setParam(${id},'strength',this.value)">
        <span class="param-label">Samples</span>
        <input class="param-input" type="number" value="${layer.params.samples ?? 15}" step="1" min="0" max="100" onchange="setParam(${id},'samples',this.value)"><span class="param-label" style="width:auto">(0-100)</span>
      </div>
      <div class="param-group">
        <span class="param-label">X Position</span>
        <input class="param-input" type="number" value="${layer.params.x ?? 0.5}" step="0.01" onchange="setParam(${id},'x',this.value)">
        <span class="param-label">Y Position</span>
        <input class="param-input" type="number" value="${layer.params.y ?? 0.5}" step="0.01" onchange="setParam(${id},'y',this.value)">
      </div>`;
  } else if (layer.effect === 'Insect Vision') {
    p = `
      <div class="param-group">
        <span class="param-label">Rotation</span>
        <input class="param-input" type="number" value="${layer.params.rotation ?? 0}" step="1" onchange="setParam(${id},'rotation',this.value)"><span class="param-label">°</span>
      </div>
      <div class="param-group">
        <span class="param-label">Lens Size</span>
        <input class="param-input" type="number" value="${layer.params.lensSize ?? 0.1}" step="0.01" min="0.001" onchange="setParam(${id},'lensSize',this.value)">
      </div>
      <div class="param-group">
        <span class="param-label">Zoom</span>
        <input class="param-input" type="number" value="${layer.params.zoom ?? 1.5}" step="0.1" min="0" onchange="setParam(${id},'zoom',this.value)">
      </div>
      <div class="param-group">
        <span class="param-label">Iris Bulge</span>
        <input class="param-input" type="number" value="${layer.params.bulge ?? 0.5}" step="0.1" min="0" onchange="setParam(${id},'bulge',this.value)">
      </div>`;
  } else if (layer.effect === 'TV Simulator') {
    const scanChk = layer.params.scanlines !== false ? 'checked' : '';
    p = `
      <div class="param-group">
        <span class="param-label">Line Sync Amp</span>
        <input class="param-input" type="number" value="${layer.params.amp ?? 1.0}" step="0.001" min="0" max="2" onchange="setParam(${id},'amp',this.value)"><span class="param-label">(0.000-2.000)</span>
      </div>
      <div class="param-group">
        <span class="param-label">Octaves</span>
        <input class="param-input" type="number" value="${layer.params.octaves ?? 3}" step="1" min="2" max="10" onchange="setParam(${id},'octaves',this.value)"><span class="param-label">(2-10)</span>
      </div>
      <div class="toggle-row">
        <label class="toggle-label">
          <input type="checkbox" ${scanChk} onchange="setParamBool(${id},'scanlines',this.checked)">
          <span>Scanlines</span>
        </label>
      </div>`;
  } else if (layer.effect === 'Timecode') {
    const pos = layer.params.pos ?? 'bottom-right';
    const posBtn = (val) =>
      `style="margin:0 1px;padding:2px 7px;font-family:'TikTokDisplay',Arial,sans-serif;font-weight:bold;font-size:11px;border-radius:4px;cursor:pointer;background:${pos===val?'#448':'#001'};color:#fff;border:2px solid ${pos===val?'#88f':'#000'}"`;
    p = `
      <div class="param-group">
        <span class="param-label">Position</span>
        <button ${posBtn('bottom-right')} onclick="setParamBool(${id},'pos','bottom-right'); renderLayerList()">Bottom-right</button>
        <button ${posBtn('top-left')}     onclick="setParamBool(${id},'pos','top-left');     renderLayerList()">Top-left</button>
        <button ${posBtn('top-right')}    onclick="setParamBool(${id},'pos','top-right');    renderLayerList()">Top-right</button>
        <button ${posBtn('bottom-left')}  onclick="setParamBool(${id},'pos','bottom-left');  renderLayerList()">Bottom-left</button>
      </div>
      <div class="param-group">
        <span class="param-label">Black box + white HH:MM:SS:FF overlay (uses export FPS).</span>
      </div>`;
  }
  return `<div class="effect-row">${effBtn}</div>${p}${renderKeyframeSection(layer)}`;
}

function renderRemapBody(layer) {
  if (!layer.params.matrix) layer.params.matrix = defaultRemapMatrix();
  const m = layer.params.matrix;
  const labels = ['R', 'G', 'B'];
  let rows = '';
  for (let out = 0; out < 3; out++) {
    let cells = '';
    for (let inp = 0; inp < 3; inp++) {
      const checked = m[out][inp] === 1 ? 'checked' : '';
      cells += `<td><input class="remap-radio" type="radio" name="remap-${layer.id}-${out}" ${checked}
        onchange="setRemapChannel(${layer.id},${out},${inp})"></td>`;
    }
    rows += `<tr><th class="remap-row-label">${labels[out]}</th>${cells}</tr>`;
  }
  return `
    <table class="remap-table">
      <tr><th></th><th class="remap-col-label">R</th><th class="remap-col-label">G</th><th class="remap-col-label">B</th></tr>
      ${rows}
    </table>
    <div class="remap-hint">rows = output channel / columns = source channel</div>`;
}

function setRemapChannel(id, outIdx, inIdx) {
  if (isExporting) return;
  const layer = layers.find(l => l.id === id);
  if (!layer) return;
  if (!layer.params.matrix) layer.params.matrix = defaultRemapMatrix();
  const row = [0, 0, 0];
  row[inIdx] = 1;
  layer.params.matrix[outIdx] = row;
}

function setParam(id, key, val) {
  if (isExporting) return;
  const layer = layers.find(l => l.id === id);
  if (!layer) return;
  const n = parseFloat(val);
  if (isNaN(n)) return;
  layer.params[key] = n;
}

function setParamBool(id, key, val) {
  if (isExporting) return;
  const layer = layers.find(l => l.id === id);
  if (layer) layer.params[key] = val;
}

function parseCubeLUT(text) {
  text = text.replace(/^\uFEFF/, '');
  const lines = text.split(/\r?\n/);
  let size = null;
  const data = [];
  for (const raw of lines) {
    const line = raw.trim();
    if (!line || line.startsWith('#')) continue;
    const upper = line.toUpperCase();
    if (upper.startsWith('LUT_3D_SIZE')) {
      size = parseInt(line.split(/\s+/)[1], 10);
      continue;
    }
    if (upper.startsWith('TITLE') || upper.startsWith('DOMAIN_') || upper.startsWith('LUT_1D_SIZE')) continue;
    const parts = line.split(/\s+/).map(Number);
    if (parts.length >= 3 && parts.every(n => !isNaN(n))) {
      data.push([parts[0], parts[1], parts[2]]);
    }
  }
  if (!size || size < 2) throw new Error('Missing or invalid LUT_3D_SIZE');
  if (data.length < size * size * size) throw new Error('Not enough data rows for declared size');
  return { size, data };
}

function createLutTexture(size, data) {
  const w = size * size, h = size;
  const arr = new Uint8Array(w * h * 4);
  for (let g = 0; g < size; g++) {
    for (let b = 0; b < size; b++) {
      for (let r = 0; r < size; r++) {
        const idx = r + g * size + b * size * size;
        const c = data[idx];
        const x = b * size + r, y = g;
        const off = (y * w + x) * 4;
        arr[off]     = Math.max(0, Math.min(255, Math.round(c[0] * 255)));
        arr[off + 1] = Math.max(0, Math.min(255, Math.round(c[1] * 255)));
        arr[off + 2] = Math.max(0, Math.min(255, Math.round(c[2] * 255)));
        arr[off + 3] = 255;
      }
    }
  }
  const tex = gl.createTexture();
  gl.bindTexture(gl.TEXTURE_2D, tex);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, w, h, 0, gl.RGBA, gl.UNSIGNED_BYTE, arr);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
  gl.bindTexture(gl.TEXTURE_2D, null);
  return tex;
}

function saveEffectChain() {
  const chain = layers.map(layer => {
    const entry = { effect: layer.effect, params: { ...layer.params } };
    if (layer.kf) entry.kf = JSON.parse(JSON.stringify(layer.kf));
    if (layer.effect === 'LUT Stealer' && layer.lutName) entry.lutName = layer.lutName;
    return entry;
  });
  const audio = audioEffects.map(fx => ({ type: fx.type, params: JSON.parse(JSON.stringify(fx.params)) }));
  const payload = { type: 'video-effects-chain', version: 2, layers: chain, audio };
  const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = 'effect_chain.json';
  document.body.appendChild(a); a.click(); document.body.removeChild(a);
  URL.revokeObjectURL(url);
  setStatus(`Saved effect chain (${chain.length} layer${chain.length !== 1 ? 's' : ''}, ${audio.length} audio effect${audio.length !== 1 ? 's' : ''}).`);
}

const KNOWN_EFFECT_NAMES = new Set([
  'Hue', 'Wave', 'Wave-inner', 'Fisheye', 'Swirl', 'Mirror', 'HFlip', 'VFlip',
  'Invert', 'Channel Remap', 'LUT Stealer', 'Saturation', 'Hue2', 'Brightness',
  'LensCorrection', 'Offset', 'Scroll', 'Stretch', 'Rotate', 'GM91Deform', 'Displacement Map',
  'Solarize', 'Gradient Map', 'Ripple', 'Shake', 'Split Normal', 'Zoom Blur', 'Insect Vision',
  'TV Simulator', 'Timecode'
]);

function loadEffectChainFile(event) {
  if (isExporting) return;
  const file = event.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = function(e) {
    let parsed;
    try { parsed = JSON.parse(e.target.result); }
    catch (err) { alert('Could not parse effect chain file: ' + err.message); return; }
    const chainLayers = Array.isArray(parsed) ? parsed : (parsed && Array.isArray(parsed.layers) ? parsed.layers : null);
    if (!chainLayers) { alert('Not a valid effect chain file.'); return; }
    let missingLut = false;
    let newLayers;
    try {
      newLayers = chainLayers.map(entry => {
        if (!entry || typeof entry !== 'object') throw new Error('layer entry is not an object');
        const effectName = (typeof entry.effect === 'string' && KNOWN_EFFECT_NAMES.has(entry.effect)) ? entry.effect : null;
        const layer = {
          id: ++layerCounter,
          effect: effectName,
          params: (entry.params && typeof entry.params === 'object' && !Array.isArray(entry.params)) ? { ...entry.params } : {}
        };
        if (entry.kf && typeof entry.kf === 'object' && !Array.isArray(entry.kf)) {
          layer.kf = {};
          Object.keys(entry.kf).forEach(k => {
            const v = entry.kf[k];
            if (v && typeof v === 'object') {
              layer.kf[k] = { on: !!v.on, start: Number(v.start) || 0, end: Number(v.end) || 0 };
            }
          });
        }
        if (effectName === 'LUT Stealer' && typeof entry.lutName === 'string' && entry.lutName) {
          layer.lutName = entry.lutName;
          missingLut = true;
        }
        return layer;
      });
    } catch (err) {
      alert('Invalid effect chain file: ' + err.message);
      return;
    }
    layers.forEach(l => {
      if (l.lutTex)    gl.deleteTexture(l.lutTex);
      if (l.dispTex)   gl.deleteTexture(l.dispTex);
      if (l.dispVideo) { l.dispVideo.pause(); l.dispVideo.src = ''; }
      if (l.dispUrl)   URL.revokeObjectURL(l.dispUrl);
    });
    layers = newLayers;
    renderLayerList();
    if (parsed && Array.isArray(parsed.audio)) {
      audioEffects = parsed.audio
        .filter(fx => fx && (fx.type === 'Wave Hammer' || fx.type === 'Vibrato') && fx.params && typeof fx.params === 'object')
        .map(fx => ({ id: ++audioEffectCounter, type: fx.type, params: Object.assign(audioEffectDefaults(fx.type), JSON.parse(JSON.stringify(fx.params))) }));
      invalidateProcessedAudio();
      updateSourceGain();
      renderAudioEffectList();
    }
    setStatus(`Loaded effect chain (${layers.length} layer${layers.length !== 1 ? 's' : ''}, ${audioEffects.length} audio effect${audioEffects.length !== 1 ? 's' : ''})`
      + (missingLut ? ' — re-choose .cube file(s) for LUT Stealer layer(s).' : '.'));
  };
  reader.readAsText(file);
  event.target.value = '';
}

function handleLutFile(event, id) {
  if (isExporting) return;
  const file = event.target.files[0];
  if (!file) return;
  const layer = layers.find(l => l.id === id);
  if (!layer) return;
  const reader = new FileReader();
  reader.onload = function(e) {
    try {
      const parsed = parseCubeLUT(e.target.result);
      if (layer.lutTex) gl.deleteTexture(layer.lutTex);
      layer.lutTex  = createLutTexture(parsed.size, parsed.data);
      layer.lutSize = parsed.size;
      layer.lutName = file.name;
    } catch (err) {
      console.error('LUT parse error:', err);
      alert('Could not parse .cube file: ' + err.message);
    }
    renderLayerList();
  };
  reader.readAsText(file);
}

function handleDispMapFile(event, id) {
  if (isExporting) return;
  const file = event.target.files[0];
  if (!file) return;
  const layer = layers.find(l => l.id === id);
  if (!layer) return;
  if (layer.dispTex)   { gl.deleteTexture(layer.dispTex); layer.dispTex = null; }
  if (layer.dispVideo) { layer.dispVideo.pause(); layer.dispVideo.src = ''; layer.dispVideo = null; }
  if (layer.dispUrl)   { URL.revokeObjectURL(layer.dispUrl); layer.dispUrl = null; }
  const url = URL.createObjectURL(file);
  layer.dispUrl  = url;
  layer.dispName = file.name;
  const tex = gl.createTexture();
  gl.bindTexture(gl.TEXTURE_2D, tex);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
  gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
  gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, 1, 1, 0, gl.RGBA, gl.UNSIGNED_BYTE,
                new Uint8Array([128, 128, 0, 255]));
  layer.dispTex = tex;
  if (file.type.startsWith('video/')) {
    const vid = document.createElement('video');
    vid.loop  = true;
    vid.muted = true;
    vid.src   = url;
    vid.load();
    vid.play().catch(() => {});
    layer.dispVideo = vid;
  } else {
    const img = new Image();
    img.onload = () => {
      gl.bindTexture(gl.TEXTURE_2D, layer.dispTex);
      gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, true);
      gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, img);
      gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false);
    };
    img.src = url;
    layer.dispVideo = null;
  }
  renderLayerList();
}
function getRepetitions() {
  const v = parseInt(document.getElementById('repetitionsInput').value, 10);
  return (!isNaN(v) && v >= 1) ? v : 1;
}

function getLastRepOnly() {
  const chk = document.getElementById('lastRepOnlyChk') || { checked: false };
  return chk.checked;
}

function updateRepeatHint() {
  const n = getRepetitions();
  const nums = [];
  for (let i = 1; i <= Math.min(n, 6); i++) nums.push(i);
  const label = nums.join(' … ') + (n > 6 ? ` … ${n}` : '');
  document.getElementById('repeatSeqLabel').textContent = label;
  const trimSecs = getTrimDuration();
  const framesLabel = document.getElementById('trimFramesLabel');
  if (trimSecs !== null) {
    const fps = getExportFps();
    framesLabel.textContent = `= ${Math.round(trimSecs * fps)} frames @ ${fps}fps`;
  } else {
    framesLabel.textContent = '';
  }
}

updateRepeatHint();

function openEffectDropdown(event, layerId) {
  if (isExporting) return;
  event.stopPropagation();
  activeDropdownLayerIdx = layerId;
  const layer = layers.find(l => l.id === layerId);
  const dd = document.getElementById('effect-dropdown');
  dd.querySelectorAll('.dd-item').forEach(item => {
    item.classList.toggle('active', layer && item.textContent.trim() === layer.effect);
  });
  const r = event.target.getBoundingClientRect();
  dd.style.display = 'block';
  const ddW = dd.offsetWidth, ddH = dd.offsetHeight;
  const margin = 4;
  let left = r.left;
  let top  = r.bottom + 2;
  if (left + ddW > window.innerWidth  - margin) left = window.innerWidth  - ddW - margin;
  if (left < margin) left = margin;
  if (top + ddH > window.innerHeight - margin) top = r.top - ddH - 2;
  if (top < margin) top = margin;
  dd.style.left = left + 'px';
  dd.style.top  = top + 'px';
}

function selectEffect(name) {
  const layer = layers.find(l => l.id === activeDropdownLayerIdx);
  if (layer) { layer.effect = name; layer.params = {}; }
  closeDropdown();
  renderLayerList();
}

function closeDropdown() {
  document.getElementById('effect-dropdown').style.display = 'none';
  activeDropdownLayerIdx = null;
}

document.addEventListener('click', e => {
  if (!e.target.classList.contains('effect-type-btn') &&
      !e.target.classList.contains('dd-item'))
    closeDropdown();
});

let isExporting     = false;
let exportSessionId = 0;
let exportCancelled = false;
let captureStream   = null;
let mediaRecorder   = null;
let recordedChunks  = [];
let lastExportMime  = 'video/webm';

// iOS Safari (WebKit) implements MediaStreamTrack.requestFrame() as a no-op,
// so the manual frame-by-frame capture path would record a blank video. On
// those devices we fall back to a real-fps canvas.captureStream() instead,
// which WebKit samples from the continuously-painted canvas.
const isWebkitCaptureBroken = /iPad|iPhone|iPod/.test(navigator.userAgent)
  || (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1)
  || (navigator.vendor && navigator.vendor.indexOf('Apple') > -1 && /Safari/.test(navigator.userAgent));

let pitchLayers = [];
let pitchLayerCounter = 0;
let audioBuffer = null;
let activePitchSrcs = [];
let pitchMixGain = null;
let pitchEngine = 'default';

let audioCtx = null, audioSource = null, sourceGain = null, audioDest = null;
let reverseAudio = false;

function reverseBuffer(buf) {
  const out = audioCtx.createBuffer(buf.numberOfChannels, buf.length, buf.sampleRate);
  for (let c = 0; c < buf.numberOfChannels; c++) {
    const s = buf.getChannelData(c);
    const d = out.getChannelData(c);
    for (let i = 0; i < s.length; i++) d[i] = s[s.length - 1 - i];
  }
  return out;
}

function setReverseAudio(val) {
  reverseAudio = !!val;
  invalidateProcessedAudio();
  stopPitchSources();
  updateSourceGain();
  if (!video.paused && !isExporting && isPitchActive()) startPitchSources(video.currentTime, currentRepMultiplier);
}

function ensureAudioCtx() {
  if (audioCtx) return;
  try {
    audioCtx    = new (window.AudioContext || window.webkitAudioContext)();
    audioSource = audioCtx.createMediaElementSource(video);
    sourceGain  = audioCtx.createGain();
    audioDest   = audioCtx.createMediaStreamDestination();
    audioSource.connect(sourceGain);
    sourceGain.connect(audioDest);
    sourceGain.connect(audioCtx.destination);
  } catch (e) { console.warn('AudioContext failed (silent export):', e); }
}

function updateSourceGain() {
  const srcTakeover = !!activeAudioSource();
  if (sourceGain) sourceGain.gain.value = (pitchLayers.length > 0 || srcTakeover || reverseAudio || anyAudioEffectActive()) ? 0 : 1;
}

async function decodeVideoAudio() {
  audioBuffer = null;
  pitchShiftCache.clear();
  invalidateProcessedAudio();
  if (!currentVideoUrl) return;
  ensureAudioCtx();
  if (!audioCtx) return;
  try {
    const resp = await fetch(currentVideoUrl);
    const ab   = await resp.arrayBuffer();
    audioBuffer = await audioCtx.decodeAudioData(ab);
  } catch(e) { console.warn('Audio decode failed (pitch shift unavailable):', e); }
}

function stopPitchSources() {
  activePitchSrcs.forEach(s => { try { s.stop(); } catch(_) {} s.disconnect(); });
  activePitchSrcs = [];
  if (pitchMixGain) { pitchMixGain.disconnect(); pitchMixGain = null; }
}

const processedAudioCache = new Map();

function pitchLayerSignature() {
  return `${pitchEngine}|${pitchLayers.map(l => `${roundSemi(l.semitones ?? 0)}:${(l.volume ?? 1).toFixed(3)}`).join(',')}`;
}

function invalidateProcessedAudio() { processedAudioCache.clear(); }

function applyPitchPass(srcBuffer) {
  const N  = pitchLayers.length;
  const ch = srcBuffer.numberOfChannels;
  const out = audioCtx.createBuffer(ch, srcBuffer.length, srcBuffer.sampleRate);
  for (let c = 0; c < ch; c++) {
    const src = srcBuffer.getChannelData(c);
    const dst = out.getChannelData(c);
    pitchLayers.forEach(layer => {
      const semi    = roundSemi(layer.semitones ?? 0);
      const shifted = semi === 0 ? src : pitchShiftChannel(src, semi);
      const volPct  = Math.max(0, (layer.volume ?? 1) * 100) + pitchAutoBoost(N);
      const g       = volPct / (100 * N);
      const len     = Math.min(dst.length, shifted.length);
      for (let i = 0; i < len; i++) dst[i] += shifted[i] * g;
    });
    for (let i = 0; i < dst.length; i++) dst[i] = Math.max(-1, Math.min(1, dst[i]));
  }
  return out;
}

async function getProcessedAudio(reps, onProgress, base) {
  const b = base || currentAudioBase();
  if (!b.buffer || !audioCtx || pitchLayers.length === 0) return b.buffer;
  const passes = Math.max(1, reps || 1);
  const sig    = `${b.key}|${pitchLayerSignature()}`;
  const key    = `${passes}|${sig}`;
  if (processedAudioCache.has(key)) return processedAudioCache.get(key);
  let buf = b.buffer, start = 0;
  for (let p = passes - 1; p >= 1; p--) {
    const k = `${p}|${sig}`;
    if (processedAudioCache.has(k)) { buf = processedAudioCache.get(k); start = p; break; }
  }
  for (let p = start; p < passes; p++) {
    if (onProgress) onProgress(p + 1, passes);
    buf = await new Promise(res => setTimeout(() => res(applyPitchPass(buf)), 0));
    processedAudioCache.set(`${p + 1}|${sig}`, buf);
  }
  return buf;
}

const pitchShiftCache = new Map();
const roundSemi = s => Math.round(s * 100) / 100;

const LANCZOS_A = 3;
function lanczosKernel(x) {
  if (x === 0) return 1;
  const ax = Math.abs(x);
  if (ax >= LANCZOS_A) return 0;
  const px = Math.PI * x;
  return (LANCZOS_A * Math.sin(px) * Math.sin(px / LANCZOS_A)) / (px * px);
}
function linearResample(data, ratio) {
  const outLen = Math.max(1, Math.floor(data.length / ratio));
  const out = new Float32Array(outLen);
  const scale = ratio > 1 ? ratio : 1;
  const invScale = 1 / scale;
  const half = Math.ceil(LANCZOS_A * scale);
  for (let i = 0; i < outLen; i++) {
    const srcPos = i * ratio;
    const i0 = Math.floor(srcPos);
    let acc = 0, wsum = 0;
    for (let j = i0 - half + 1; j <= i0 + half; j++) {
      const w = lanczosKernel((srcPos - j) * invScale);
      if (w === 0) continue;
      acc  += (data[j] ?? 0) * w;
      wsum += w;
    }
    out[i] = wsum !== 0 ? acc / wsum : 0;
  }
  return out;
}

const fftTables = new Map();
function getFFTTables(n) {
  let t = fftTables.get(n);
  if (t) return t;
  const cos = new Float32Array(n / 2), sin = new Float32Array(n / 2);
  for (let i = 0; i < n / 2; i++) { cos[i] = Math.cos(-2 * Math.PI * i / n); sin[i] = Math.sin(-2 * Math.PI * i / n); }
  const rev = new Uint32Array(n);
  const bits = Math.log2(n);
  for (let i = 0; i < n; i++) {
    let r = 0;
    for (let b = 0; b < bits; b++) if (i & (1 << b)) r |= 1 << (bits - 1 - b);
    rev[i] = r;
  }
  t = { cos, sin, rev };
  fftTables.set(n, t);
  return t;
}
function fft(re, im, inverse) {
  const n = re.length, { cos, sin, rev } = getFFTTables(n);
  for (let i = 0; i < n; i++) {
    const j = rev[i];
    if (j > i) { let tr = re[i]; re[i] = re[j]; re[j] = tr; let ti = im[i]; im[i] = im[j]; im[j] = ti; }
  }
  for (let size = 2; size <= n; size <<= 1) {
    const half = size >> 1, step = n / size;
    for (let i = 0; i < n; i += size) {
      for (let j = 0, k = 0; j < half; j++, k += step) {
        const wr = cos[k], wi = inverse ? -sin[k] : sin[k];
        const a = i + j, b = a + half;
        const tr = re[b] * wr - im[b] * wi;
        const ti = re[b] * wi + im[b] * wr;
        re[b] = re[a] - tr; im[b] = im[a] - ti;
        re[a] += tr;        im[a] += ti;
      }
    }
  }
  if (inverse) for (let i = 0; i < n; i++) { re[i] /= n; im[i] /= n; }
}

const princarg = p => p - 2 * Math.PI * Math.round(p / (2 * Math.PI));

function wsolaTimeStretch(data, stretch, targetLen = 0, N = 2048, Hs = 256) {
  if (!isFinite(stretch) || stretch <= 0) stretch = 1;
  const outLen = Math.max(1, targetLen || Math.round(data.length * stretch));
  if (outLen === data.length && stretch === 1) return data;
  const Ha     = Math.max(1e-6, Hs * (data.length / outLen));
  const bins   = N / 2 + 1;

  const win = new Float32Array(N);
  for (let i = 0; i < N; i++) win[i] = 0.5 - 0.5 * Math.cos(2 * Math.PI * i / N);

  const out    = new Float32Array(outLen + N);
  const wsum   = new Float32Array(outLen + N);
  const re     = new Float32Array(N), im = new Float32Array(N);
  const lastPh = new Float32Array(bins);
  const sumPh  = new Float32Array(bins);
  const mag    = new Float32Array(bins);
  const ph     = new Float32Array(bins);
  const prevMag= new Float32Array(bins);
  const omega  = new Float32Array(bins);
  for (let k = 0; k < bins; k++) omega[k] = 2 * Math.PI * k / N;

  const inShift = (N / 2) * (data.length / outLen - 1);
  let outPos = 0, frame = 0, first = true, avgFlux = 0, sinceReset = 1e9;
  const minResetGap = Math.max(2, Math.round(N / (2 * Hs)));
  while (outPos < outLen) {
    const inPos = Math.round(frame * Ha + inShift);
    for (let i = 0; i < N; i++) { const s = inPos + i; re[i] = (s >= 0 ? (data[s] ?? 0) : 0) * win[i]; im[i] = 0; }
    fft(re, im, false);

    let flux = 0;
    for (let k = 0; k < bins; k++) {
      const m = Math.hypot(re[k], im[k]);
      mag[k] = m;
      ph[k]  = Math.atan2(im[k], re[k]);
      const d = m - prevMag[k];
      if (d > 0) flux += d;
    }
    let energy = 0;
    for (let k = 0; k < bins; k++) energy += mag[k];
    const fluxRatio = energy > 1e-6 ? flux / energy : 0;
    const transient = !first && sinceReset >= minResetGap &&
      (fluxRatio > 0.32 || (avgFlux > 1e-6 && fluxRatio > 3.2 * avgFlux));
    avgFlux = first ? fluxRatio : avgFlux * 0.85 + fluxRatio * 0.15;

    if (first || transient) {
      const floor = 1e-4 * energy / bins;
      for (let k = 0; k < bins; k++) if (mag[k] > floor) sumPh[k] = ph[k];
      sinceReset = 0;
    } else {
      sinceReset++;
      for (let k = 0; k < bins; k++) {
        const dev  = princarg(ph[k] - lastPh[k] - omega[k] * Ha);
        const freq = omega[k] + dev / Ha;
        sumPh[k] += freq * Hs;
      }
      let peak = 1;
      for (let k = 1; k < bins - 1; k++) {
        if (mag[k] > mag[k - 1] && mag[k] >= mag[k + 1]) {
          let next = k + 1;
          while (next < bins - 1 && mag[next] >= mag[next + 1]) next++;
          for (let j = peak; j < next; j++) {
            if (j === k) continue;
            sumPh[j] = sumPh[k] + (ph[j] - ph[k]);
          }
          peak = next;
        }
      }
    }

    for (let k = 0; k < bins; k++) {
      lastPh[k]  = ph[k];
      prevMag[k] = mag[k];
      const c = Math.cos(sumPh[k]), s = Math.sin(sumPh[k]);
      re[k] = mag[k] * c; im[k] = mag[k] * s;
      if (k > 0 && k < N / 2) { re[N - k] = mag[k] * c; im[N - k] = -mag[k] * s; }
    }
    im[0] = 0; if (N / 2 < bins) im[N / 2] = 0;
    fft(re, im, true);

    for (let i = 0; i < N; i++) {
      const o = outPos + i;
      if (o >= out.length) break;
      out[o]  += re[i] * win[i];
      wsum[o] += win[i] * win[i];
    }

    first = false;
    frame++;
    outPos = Math.round(frame * Hs);
  }

  for (let i = 0; i < outLen; i++) if (wsum[i] > 1e-6) out[i] /= wsum[i];
  return out.subarray(0, outLen);
}

function setPitchEngine(v) {
  pitchEngine = ['capcut', 'a17'].includes(v) ? v : 'default';
  pitchShiftCache.clear();
  invalidateProcessedAudio();
  stopPitchSources();
  if (!video.paused && !isExporting && isPitchActive()) startPitchSources(video.currentTime, currentRepMultiplier);
}

function syncResample(data, ratio, taps) {
  const outLen = Math.max(1, Math.floor(data.length / ratio));
  const out = new Float32Array(outLen);
  const half = taps >> 1;
  for (let i = 0; i < outLen; i++) {
    const srcPos = i * ratio;
    const i0 = Math.floor(srcPos);
    let acc = 0, wsum = 0;
    for (let j = i0 - half + 1; j <= i0 + half; j++) {
      const x = srcPos - j;
      const px = Math.PI * x;
      const w = Math.abs(x) < taps ? (Math.abs(x) < 1e-6 ? 1 : Math.sin(px) / px) * (0.42 - 0.5 * Math.cos(2 * Math.PI * x / (taps - 1)) + 0.08 * Math.cos(4 * Math.PI * x / (taps - 1))) : 0;
      if (w === 0) continue;
      acc  += (data[j] ?? 0) * w;
      wsum += w;
    }
    out[i] = wsum !== 0 ? acc / wsum : 0;
  }
  return out;
}

function pitchShiftChannel(data, semitones) {
  const ratio = Math.pow(2, semitones / 12);
  const resampled = pitchEngine === 'a17'
    ? syncResample(data, ratio, 32)
    : linearResample(data, ratio);
  const stretched = wsolaTimeStretch(resampled, ratio, data.length);
  let out = new Float32Array(data.length);
  out.set(stretched.subarray(0, Math.min(stretched.length, data.length)));
  if (pitchEngine === 'capcut' && semitones !== 0) {
    const rate = audioCtx ? audioCtx.sampleRate : 44100;
    const delay = Math.max(1, Math.round(rate * 0.025));
    const delayed = new Float32Array(data.length);
    delayed.set(out.subarray(0, Math.max(0, data.length - delay)), delay);
    out = delayed;
  }
  return out;
}

function renderPitchShiftedBuffer(srcBuffer, semitones) {
  return new Promise(resolve => {
    setTimeout(() => {
      const outBuf = audioCtx.createBuffer(srcBuffer.numberOfChannels, srcBuffer.length, 44100);
      for (let ch = 0; ch < srcBuffer.numberOfChannels; ch++) {
        outBuf.getChannelData(ch).set(pitchShiftChannel(srcBuffer.getChannelData(ch), semitones));
      }
      resolve(outBuf);
    }, 0);
  });
}

async function getPitchShiftedBuffer(semitones) {
  const key = roundSemi(semitones);
  if (key === 0) return audioBuffer;
  if (pitchShiftCache.has(key)) return pitchShiftCache.get(key);
  const p = renderPitchShiftedBuffer(audioBuffer, key);
  pitchShiftCache.set(key, p);
  return p;
}

let pitchStartToken = 0;

// Play the saved/re-saved audio for the given rep pass count from `offset` seconds.
// When a video source is active its audio replaces the clip's audio, and it goes
// through the exact same pitch stack. For a source, the pass count RESTARTS from 1
// at the export where that source first appears (its exportNum), rather than
// inheriting the main clip's global count from export 1.
async function startPitchSources(offset, repMultiplier) {
  const myToken = ++pitchStartToken;
  stopPitchSources();
  if (!audioCtx) return;
  const bases = currentAudioBases().filter(b => b.buffer);
  if (!bases.length) return;
  const anySource = bases.some(b => b.key !== 'main');
  const hasAudioFx = anyAudioEffectActive();
  if (!anySource && pitchLayers.length === 0 && !reverseAudio && !hasAudioFx) return;

  pitchMixGain = audioCtx.createGain();
  pitchMixGain.gain.value = 1;
  pitchMixGain.connect(audioDest);
  pitchMixGain.connect(audioCtx.destination);

  for (const base of bases) {
    // Main clip uses the global rep multiplier; a video source restarts at 1
    // from its first export.
    let mult = Math.max(1, repMultiplier || 1);
    if (base.source) mult = sourceEffectMultiplier(base.source);

    let buf = pitchLayers.length > 0 ? await getProcessedAudio(mult, null, base) : base.buffer;
    if (reverseAudio && (mult % 2 === 1) && buf) buf = reverseBuffer(buf);
    if (hasAudioFx && buf) buf = applyAudioEffects(buf);
    if (!buf) continue;
    if (myToken !== pitchStartToken) return;

    const safeOffset = Math.max(0, Math.min(offset || 0, buf.duration - 0.001));
    const src = audioCtx.createBufferSource();
    src.buffer = buf;
    src.loop   = true;
    src.connect(pitchMixGain);
    src.start(0, safeOffset % buf.duration);
    activePitchSrcs.push(src);
  }
}

function isPitchActive() {
  const bases = currentAudioBases();
  return bases.some(b => !!b.buffer && (pitchLayers.length > 0 || b.key !== 'main' || reverseAudio)) || anyAudioEffectActive();
}

function pitchAutoBoost(N) {
  if (N <= 1) return 0;
  return 83.333333 + (N - 2) * 33.333333;
}

function addPitchLayer() {
  pitchLayers.push({ id: ++pitchLayerCounter, semitones: 0, volume: 1.0 });
  invalidateProcessedAudio();
  updateSourceGain();
  renderPitchLayerList();
}

function removePitchLayer(id) {
  pitchLayers = pitchLayers.filter(l => l.id !== id);
  invalidateProcessedAudio();
  stopPitchSources();
  updateSourceGain();
  renderPitchLayerList();
}

function setPitchSemitones(id, val) {
  if (isExporting) return;
  const layer = pitchLayers.find(l => l.id === id);
  if (!layer) return;
  const n = parseFloat(val);
  if (!isNaN(n) && n !== layer.semitones) { layer.semitones = n; invalidateProcessedAudio(); }
}

function setPitchVolume(id, val) {
  if (isExporting) return;
  const layer = pitchLayers.find(l => l.id === id);
  if (!layer) return;
  const n = parseFloat(val);
  if (isNaN(n)) return;
  const v = Math.max(0, n) / 100;
  if (v !== layer.volume) { layer.volume = v; invalidateProcessedAudio(); }
}

function renderPitchLayerList() {
  const container = document.getElementById('audio-pitch-list');
  container.innerHTML = '';
  if (pitchLayers.length === 0) {
    container.innerHTML = '<span class="pitch-mix-hint">No pitch layers — original audio passes through.</span>';
    return;
  }
  const N = pitchLayers.length;
  pitchLayers.forEach((layer, idx) => {
    const div = document.createElement('div');
    div.className = 'pitch-layer-item';
    const volPct = Math.round((layer.volume ?? 1) * 100);
    div.innerHTML = `
      <span class="pitch-layer-title">Layer ${idx + 1}</span>
      <span class="param-label" style="color:#7dffb0">Semitones</span>
      <input class="pitch-semitones-input" type="number" value="${layer.semitones ?? 0}" step="1" min="-48" max="48"
        onchange="setPitchSemitones(${layer.id}, this.value)" oninput="setPitchSemitones(${layer.id}, this.value)">
      <span class="param-label" style="color:#7dffb0">Volume %</span>
      <input class="pitch-volume-input" type="number" value="${volPct}" step="5" min="0" max="200"
        onchange="setPitchVolume(${layer.id}, this.value)" oninput="setPitchVolume(${layer.id}, this.value)">
      <span class="pitch-layer-hint">${layer.semitones >= 0 ? '+' : ''}${layer.semitones ?? 0} st (×${Math.pow(2, (layer.semitones ?? 0) / 12).toFixed(3)} pitch) &nbsp;· ${volPct}% vol</span>
      <button class="pitch-layer-del" onclick="removePitchLayer(${layer.id})">✕</button>`;
    container.appendChild(div);
  });
}

video.addEventListener('play', () => {
  if (isExporting) return;
  if (isPitchActive()) {
    ensureAudioCtx();
    if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume().catch(() => {});
    startPitchSources(video.currentTime, currentRepMultiplier);
  }
});

video.addEventListener('pause', () => {
  if (isExporting) return;
  if (isPitchActive()) stopPitchSources();
});

video.addEventListener('seeked', () => {
  if (isExporting) return;
  if (isPitchActive() && !video.paused) startPitchSources(video.currentTime, currentRepMultiplier);
});

function ensureAudioTap() { ensureAudioCtx(); }

function setExportingUI(on) {
  document.getElementById('proExportBtn').disabled    = on;
  document.getElementById('proExportBtn').textContent = on ? 'Processing…' : 'Process';
  document.getElementById('playBtn').disabled      = on || !videoLoaded;
  document.getElementById('cancelBtn').style.display = on ? 'inline-block' : 'none';
  document.getElementById('chooseBtn').classList.toggle('disabled', on);
  document.getElementById('fileInput').disabled = on;
  document.getElementById('addLayerBtn').disabled = on;
  document.getElementById('repetitionsInput').disabled = on;
  document.getElementById('lastRepOnlyChk').disabled   = on;
  document.getElementById('durationInput').disabled = on;
  document.getElementById('fpsInput').disabled = on;
  document.getElementById('addPitchLayerBtn').disabled = on;
  document.getElementById('addAudioEffectBtn').disabled = on;
  document.getElementById('saveChainBtn').disabled = on;
  document.getElementById('chainFileInput').disabled = on;
  document.getElementById('loadChainBtn').classList.toggle('disabled', on);
  document.querySelectorAll('.layer-del, .effect-type-btn, .layer-move, .pitch-layer-del, .pitch-semitones-input, .pitch-volume-input, .remap-radio').forEach(b => b.disabled = on);
  document.querySelectorAll('#audio-effects-section .ae-input, #audio-effects-section .ae-select, #audio-effects-section button, #audio-effects-section .ae-toggle input, #audio-effects-section .ae-graph').forEach(b => b.disabled = on);
  updateMusicState();
}

function resetExportState() {
  isExporting = false; exportCancelled = false;
  currentRepMultiplier = 1;
  stopPitchSources();
  stopManualCapture();
  if (captureStream) { captureStream.getVideoTracks().forEach(t => t.stop()); captureStream = null; }
  mediaRecorder = null; recordedChunks = [];
  setExportingUI(false);
  document.getElementById('progress-fill').style.width = '0%';
}

let manualDriveActive = false;

function driveManualCapture(mySession, videoTrack) {
  manualDriveActive = true;
  const step = () => {
    if (!manualDriveActive || exportSessionId !== mySession) return;
    renderFrame();
    if (!video.paused) {
      try { gl.flush(); } catch (_) {}
      try { videoTrack.requestFrame(); } catch (_) {}
    }
    if (manualDriveActive) video.requestVideoFrameCallback(step);
  };
  video.requestVideoFrameCallback(step);
}

function stopManualCapture() {
  manualDriveActive = false;
}

function cancelExport() {
  if (!isExporting) return;
  exportCancelled = true;
  video.pause();
  document.getElementById('playBtn').textContent = 'Play';
  const cancelledSession = exportSessionId;
  if (mediaRecorder && (mediaRecorder.state === 'recording' || mediaRecorder.state === 'paused')) {
    mediaRecorder.stop();
    setTimeout(() => { if (isExporting && exportSessionId === cancelledSession) finishExport(cancelledSession); }, 3000);
  } else if (mediaRecorder) {
    finishExport(cancelledSession);
  }
}

function seekTo(time, sessionId) {
  return new Promise((resolve, reject) => {
    if (exportSessionId !== sessionId) { reject(new Error('stale')); return; }
    if (Math.abs(video.currentTime - time) < 0.0001) { resolve(); return; }
    const fn = () => {
      video.removeEventListener('seeked', fn);
      exportSessionId !== sessionId ? reject(new Error('stale')) : resolve();
    };
    video.addEventListener('seeked', fn);
    video.currentTime = time;
  });
}

function getExportFps() {
  const v = parseInt(document.getElementById('fpsInput').value, 10);
  return (!isNaN(v) && v >= 1) ? v : 30;
}

function getTrimDuration() {
  const v = parseFloat(document.getElementById('durationInput').value);
  if (isNaN(v) || v <= 0) return null;
  const fps = getExportFps();
  return Math.round(v * fps) / fps;
}

function waitForEndOrTrim(sessionId, trimSecs) {
  return new Promise(resolve => {
    const useTrim = trimSecs !== null && trimSecs < video.duration;
    function cleanup() {
      video.removeEventListener('ended', onEnd);
      video.removeEventListener('timeupdate', onTime);
      clearInterval(poll);
    }
    const onEnd = () => { cleanup(); resolve(true); };
    const onTime = () => {
      if (video.currentTime >= trimSecs) {
        video.pause();
        cleanup();
        resolve(true);
      }
    };
    video.addEventListener('ended', onEnd);
    if (useTrim) video.addEventListener('timeupdate', onTime);
    const poll = setInterval(() => {
      if (exportSessionId !== sessionId || exportCancelled || !isExporting) {
        cleanup();
        resolve(false);
      }
    }, 100);
  });
}

async function startExport() {
  if (!videoLoaded || isExporting) return;
  // On WebKit (iPad Safari), canvas.captureStream() always produces a blank
  // video when recorded with MediaRecorder (WebKit bug 206829 / 229611), so
  // route to the WebCodecs encoder, which reads canvas pixels directly and
  // produces a real, playable MP4.
  if (isWebkitCaptureBroken) { startProExport(); return; }
  const repetitions = getRepetitions();
  isExporting = true; exportCancelled = false; recordedChunks = [];
  const mySession = ++exportSessionId;
  closeOutputStrip();
  setExportingUI(true);
  setStatus('Seeking to start…');
  document.getElementById('progress-fill').style.width = '0%';
  video.pause();
  document.getElementById('playBtn').textContent = 'Play';
  try { await seekTo(0, mySession); }
  catch (_) { resetExportState(); setStatus('Export cancelled.'); return; }
  if (exportCancelled || exportSessionId !== mySession) {
    resetExportState(); setStatus('Export cancelled.'); return;
  }
  ensureAudioTap();
  if (audioCtx && audioCtx.state === 'suspended') await audioCtx.resume().catch(() => {});
  const exportFps = getExportFps();
  // On WebKit the manual requestFrame() path doesn't feed frames to the
  // recorder, so only use it where it actually works (Chromium). Everywhere
  // else we keep a fixed real-time capture that WebKit can sample.
  const supportsManual = !isWebkitCaptureBroken && typeof video.requestVideoFrameCallback === 'function';
  let manualCapture = false;
  try {
    captureStream = canvas.captureStream(supportsManual ? 0 : exportFps);
    if (supportsManual) {
      const vt = captureStream.getVideoTracks()[0];
      manualCapture = !!(vt && typeof vt.requestFrame === 'function');
      if (!manualCapture) captureStream = canvas.captureStream(exportFps);
    }
  }
  catch (e) { resetExportState(); setStatus('Error: captureStream() not supported.'); return; }
  if (audioDest) audioDest.stream.getAudioTracks().forEach(t => captureStream.addTrack(t));
  if (manualCapture) driveManualCapture(mySession, captureStream.getVideoTracks()[0]);
  let mime = 'video/mp4;codecs=avc1.4d002a,mp4a.40.2';
  if (!MediaRecorder.isTypeSupported(mime)) mime = 'video/mp4;codecs=avc1.4d002a';
  if (!MediaRecorder.isTypeSupported(mime)) mime = 'video/mp4;codecs=avc1.42E01E,mp4a.40.2';
  if (!MediaRecorder.isTypeSupported(mime)) mime = 'video/mp4;codecs=avc1.42E01E';
  if (!MediaRecorder.isTypeSupported(mime)) mime = 'video/mp4';
  if (!MediaRecorder.isTypeSupported(mime)) mime = 'video/webm;codecs=vp9,opus';
  if (!MediaRecorder.isTypeSupported(mime)) mime = 'video/webm;codecs=vp8,opus';
  if (!MediaRecorder.isTypeSupported(mime)) mime = 'video/webm';
  const isMP4 = mime.startsWith('video/mp4');
  lastExportMime = mime;
  try { mediaRecorder = new MediaRecorder(captureStream, { mimeType: mime, videoBitsPerSecond: 25_000_000 }); }
  catch (e) { resetExportState(); setStatus('Error: MediaRecorder setup failed.'); return; }
  mediaRecorder.ondataavailable = e => { if (e.data?.size > 0) recordedChunks.push(e.data); };
  mediaRecorder.onstop = () => finishExport(mySession);
  let recorderStarted = false;
  const fullDuration = video.duration;
  const trimSecs     = getTrimDuration();
  const segDuration  = (trimSecs !== null && trimSecs < fullDuration) ? trimSecs : fullDuration;
  const lastRepOnly = getLastRepOnly();
  const repStart    = lastRepOnly ? repetitions - 1 : 0;
  for (let rep = repStart; rep < repetitions; rep++) {
    if (exportCancelled || exportSessionId !== mySession) break;
    currentRepMultiplier = rep + 1;
    if (rep > 0) {
      setStatus(`Repetition ${rep + 1} / ${repetitions} — seeking…`);
      if (mediaRecorder && mediaRecorder.state === 'recording' && typeof mediaRecorder.pause === 'function') {
        try { mediaRecorder.pause(); } catch (_) {}
      }
      try { await seekTo(0, mySession); }
      catch (_) { break; }
    }
    if (exportCancelled || exportSessionId !== mySession) break;
    const trimLabel = trimSecs !== null ? ` trim:${trimSecs}s` : '';
    setStatus(`Exporting… rep ${rep + 1}/${repetitions} — effects ×${rep + 1}${trimLabel} (cancel anytime)`);
    if (isPitchActive()) await startPitchSources(0, rep + 1);
    if (!recorderStarted) {
      mediaRecorder.start(100);
      recorderStarted = true;
    } else if (mediaRecorder.state === 'paused' && typeof mediaRecorder.resume === 'function') {
      try { mediaRecorder.resume(); } catch (_) {}
    }
    video.play().catch(e => {
      console.warn('play() blocked during export:', e);
      cancelExport();
    });
    const iv = setInterval(() => {
      if (!isExporting || exportSessionId !== mySession) { clearInterval(iv); return; }
      const frac    = segDuration > 0 ? Math.min(video.currentTime, segDuration) / segDuration : 0;
      const overall = Math.min(100, Math.round(((rep - repStart + frac) / (repetitions - repStart)) * 100));
      document.getElementById('progress-fill').style.width = overall + '%';
      setStatus(`Exporting… rep ${rep + 1}/${repetitions} — ${overall}% total${trimLabel} (cancel anytime)`);
    }, 200);
    const completed = await waitForEndOrTrim(mySession, trimSecs);
    clearInterval(iv);
    if (isPitchActive()) stopPitchSources();
    if (!completed) break;
  }
  document.getElementById('playBtn').textContent = 'Play';
  if (exportSessionId === mySession && !exportCancelled) {
    document.getElementById('progress-fill').style.width = '100%';
    if (mediaRecorder && (mediaRecorder.state === 'recording' || mediaRecorder.state === 'paused')) {
      mediaRecorder.stop();
      const finalSession = mySession;
      setTimeout(() => { if (isExporting && exportSessionId === finalSession) finishExport(finalSession); }, 3000);
    }
  }
}

function finishExport(sessionId) {
  if (sessionId !== undefined && exportSessionId !== sessionId) return;
  const wasCancelled = exportCancelled;
  const chunks = recordedChunks.slice();
  resetExportState();
  if (chunks.length === 0) { setStatus('Export stopped — nothing recorded.'); return; }
  const blob = new Blob(chunks, { type: lastExportMime });
  lastOutputBlob = blob;
  if (lastOutputBlobUrl) { URL.revokeObjectURL(lastOutputBlobUrl); lastOutputBlobUrl = null; }
  lastOutputBlobUrl = URL.createObjectURL(blob);
  const ov = document.getElementById('outputVideo');
  ov.src = lastOutputBlobUrl; ov.load();
  document.getElementById('output-strip').classList.add('visible');
  updateMusicState();
  if (wasCancelled) {
    downloadOutput();
    setStatus('Export cancelled — partial video downloaded & shown below.');
  } else {
    const reps = getRepetitions();
    const lastOnly = getLastRepOnly();
    const expLabel = lastOnly
      ? `rep ${reps} only (effects ×${reps})`
      : `${reps} repetition${reps !== 1 ? 's' : ''} concatenated`;
    setStatus(`Export complete (${expLabel}) — output shown below.`);
    playTada();
  }
}

// Pro Export — frame-accurate offline export via WebCodecs.
async function startProExport() {
  if (!videoLoaded || isExporting) return;
  if (typeof VideoEncoder === 'undefined') {
    setStatus('Export requires WebCodecs (iOS 16.4+ / Chrome 94+ / Safari 16.4+).');
    return;
  }
  const repetitions  = getRepetitions();
  const lastRepOnly  = getLastRepOnly();
  const repStart     = lastRepOnly ? repetitions - 1 : 0;
  const exportedReps = repetitions - repStart;
  isExporting = true; exportCancelled = false;
  const mySession = ++exportSessionId;
  closeOutputStrip();
  setExportingUI(true);
  document.getElementById('progress-fill').style.width = '0%';
  setStatus('Process: loading muxer…');
  if (typeof Mp4Muxer === 'undefined') {
    try {
      await new Promise((res, rej) => {
        const s = document.createElement('script');
        s.src = 'https://cdn.jsdelivr.net/npm/mp4-muxer@4/build/mp4-muxer.js';
        s.onload = res;
        s.onerror = () => rej(new Error('Could not load mp4-muxer from CDN — check network connection.'));
        document.head.appendChild(s);
      });
    } catch (e) { resetExportState(); setStatus('Export: ' + e.message); return; }
  }
  if (exportCancelled || exportSessionId !== mySession) { resetExportState(); setStatus('Pro Export cancelled.'); return; }
  video.pause();
  document.getElementById('playBtn').textContent = 'Play';
  setStatus('Pro Export: seeking to start…');
  try { await seekTo(0, mySession); }
  catch (_) { resetExportState(); setStatus('Pro Export cancelled.'); return; }
  if (exportCancelled || exportSessionId !== mySession) { resetExportState(); setStatus('Pro Export cancelled.'); return; }
  // Make sure the clip's audio is actually decoded before we decide whether the
  // output gets an audio track. If the async decode from load hasn't finished
  // (or got interrupted), waiting ensures the exported file starts with its audio
  // in sync at t=0 instead of coming out silent / cut from the very beginning.
  if (!audioBuffer && currentVideoUrl) {
    setStatus('Pro Export: decoding audio…');
    await decodeVideoAudio();
    if (exportCancelled || exportSessionId !== mySession) { resetExportState(); setStatus('Pro Export cancelled.'); return; }
  }
  const fps         = getExportFps();
  const trimSecs    = getTrimDuration();
  const segDuration = (trimSecs !== null && trimSecs < video.duration) ? trimSecs : video.duration;
  const totalFrames = Math.max(1, Math.round(segDuration * fps));
  const totalAll    = totalFrames * exportedReps;
  const frameDurUs  = Math.round(1_000_000 / fps);
  const W = canvas.width, H = canvas.height;
  // H.264 requires even dimensions — round the canvas size down to even.
  const vW = W - (W % 2), vH = H - (H % 2);

  // Prefer H.264 (AVC) so the result is a native MP4 that plays anywhere,
  // including iPad Safari. Try a few level/constraint profiles and pick the
  // first one this browser's encoder supports.
  const avcCandidates = [
    'avc1.640028',  // High 4.2 (supports big resolutions)
    'avc1.64001f',  // High 3.1
    'avc1.4d401f',  // Main 3.1
    'avc1.42E01E',  // Baseline 3.0
    'avc1.42001f',  // Baseline 3.1
  ];
  let vCodec = null;
  for (const codec of avcCandidates) {
    const probe = { codec, width: vW, height: vH, bitrate: 20_000_000, framerate: fps };
    let s;
    try { s = await VideoEncoder.isConfigSupported(probe); } catch (_) { s = { supported: false }; }
    if (s && s.supported && s.config) { vCodec = codec; break; }
  }
  if (!vCodec) {
    resetExportState();
    setStatus('Export: H.264 encoding not supported in this browser — try a newer iOS/Chrome.');
    return;
  }
  const vCfg = { codec: vCodec, width: vW, height: vH, bitrate: 20_000_000, framerate: fps };

  const { Muxer, ArrayBufferTarget } = Mp4Muxer;
  const muxTarget = new ArrayBufferTarget();
  currentRepMultiplier = repStart + 1;
  const refBase   = currentAudioBases().find(b => b.buffer) || null;
  const refAudio  = (refBase && refBase.buffer) || null;
  let hasAudio = !!(refAudio && typeof AudioEncoder !== 'undefined');
  // Opus natively runs at 48000 Hz. Standardize the export audio on 48000 so
  // the encoder and muxer agree on sample timing — feeding a non-native rate
  // (e.g. 44100) can make the muxer place audio at the wrong time and drift it
  // out of sync with the video track. The mixing loop below resamples every
  // source to this rate.
  const encSr = 48000;
  if (hasAudio) {
    // Only include an audio track if this browser can actually encode it, so
    // an audio failure can't produce a broken/blank video.
    try {
      const asup = await AudioEncoder.isConfigSupported({
        codec: 'opus', sampleRate: encSr,
        numberOfChannels: refAudio.numberOfChannels, bitrate: 128_000
      });
      hasAudio = !!(asup && asup.supported);
    } catch (_) { hasAudio = false; }
  }
  if (!hasAudio && refAudio) {
    // Guard against silently exporting a file with the audio missing from the
    // start: make it obvious this is an encoder-availability problem, not a
    // clip problem, so nobody thinks the output is broken.
    console.warn('AudioEncoder could not encode opus — exporting without an audio track.');
    setStatus('Note: this browser can’t encode audio — the output will be silent.');
  }
  const muxer = new Muxer({
    target: muxTarget,
    video: { codec: 'avc', width: vW, height: vH, frameRate: fps },
    ...(hasAudio ? { audio: { codec: 'opus', sampleRate: encSr, numberOfChannels: refAudio.numberOfChannels } } : {}),
    fastStart: 'in-memory',
    firstTimestampBehavior: 'offset'
  });

  let encodeError = null;
  const vEnc = new VideoEncoder({
    output: (chunk, meta) => { try { muxer.addVideoChunk(chunk, meta); } catch (e) { encodeError = encodeError || e; } },
    error:  e  => { encodeError = encodeError || e; }
  });
  vEnc.configure(vCfg);

  if (hasAudio) {
    const sr            = encSr;
    const ch            = refAudio.numberOfChannels;
    // Snap the audio length to the EXACT video track duration so the two
    // tracks start and end together with zero drift. The video track spans
    // totalFrames * frameDurUs microseconds (frame timestamps are integer µs),
    // so the audio must hold exactly that many samples at the encoder rate.
    const samplesPerRep = Math.round(totalFrames * frameDurUs * sr / 1_000_000);
    const totalSamples  = samplesPerRep * exportedReps;
    const chanData = Array.from({ length: ch }, () => new Float32Array(totalSamples));

    for (let rep = repStart; rep < repetitions; rep++) {
      if (exportCancelled || exportSessionId !== mySession) break;
      const repOffset = (rep - repStart) * samplesPerRep;
      const mult      = rep + 1;

      currentRepMultiplier = mult;
      const bases = currentAudioBases().filter(b => b.buffer);
      if (!bases.length) continue;

      // Render each active base (main clip + any solo'd sources) and mix them
      // all together into this rep's output.
      let mixed = null;
      for (const base of bases) {
        let srcBuf = base.buffer;
        // A video source restarts its re-processed audio passes from 1 at the
        // export where it first appears (its exportNum); the main clip uses
        // the global mult. The same multiplier drives both the pitch passes
        // and the audio effects so they both duplicate once per export.
        const passCount = base.source ? sourceEffectMultiplier(base.source) : mult;
        if (pitchLayers.length > 0) {
          setStatus(`Pro Export: rendering audio — rep ${rep + 1}/${repetitions}…`);
          srcBuf = await getProcessedAudio(passCount, (p, total) =>
            setStatus(`Pro Export: re-saving audio — pass ${p}/${total} (rep ${rep + 1}/${repetitions})…`), base);
          if (exportCancelled || exportSessionId !== mySession) break;
        }
        if (reverseAudio && (mult % 2 === 1) && srcBuf) srcBuf = reverseBuffer(srcBuf);
        if (anyAudioEffectActive()) {
          // Duplicate the audio effects once per export (matching the pitch
          // passes) so each repetition is progressively re-processed.
          for (let p = 0; p < passCount; p++) {
            setStatus(`Pro Export: rendering audio effects — pass ${p + 1}/${passCount} (rep ${rep + 1}/${repetitions})…`);
            srcBuf = await renderAudioEffectsBuffer(srcBuf);
            if (exportCancelled || exportSessionId !== mySession) break;
          }
        }
        if (!srcBuf) continue;
        const srcSr = srcBuf.sampleRate;
        for (let c = 0; c < ch; c++) {
          const src = srcBuf.getChannelData(Math.min(c, srcBuf.numberOfChannels - 1));
          const dst = mixed ? mixed[c] : chanData[c];
          for (let i = 0; i < samplesPerRep; i++) {
            const pos = srcSr === sr ? i : Math.round(i * srcSr / sr);
            dst[repOffset + i] += src[pos % src.length];
          }
        }
        if (!mixed) mixed = chanData;
      }
    }

    if (exportCancelled || exportSessionId !== mySession) {
      vEnc.close(); resetExportState(); setStatus('Pro Export cancelled.'); return;
    }

    setStatus('Pro Export: encoding audio…');
    const CHUNK = 4096;
    const aEnc = new AudioEncoder({
      output: (chunk, meta) => { try { muxer.addAudioChunk(chunk, meta); } catch (_) {} },
      error:  e  => console.error('AudioEncoder:', e)
    });
    aEnc.configure({ codec: 'opus', sampleRate: sr, numberOfChannels: ch, bitrate: 128_000 });
    for (let off = 0; off < totalSamples; off += CHUNK) {
      const len = Math.min(CHUNK, totalSamples - off);
      const buf = new Float32Array(ch * len);
      for (let c = 0; c < ch; c++) buf.set(chanData[c].subarray(off, off + len), c * len);
      const ad = new AudioData({
        format: 'f32-planar', sampleRate: sr, numberOfChannels: ch,
        numberOfFrames: len, timestamp: Math.round(off * 1_000_000 / sr), data: buf.buffer
      });
      aEnc.encode(ad);
      ad.close();
    }
    await aEnc.flush();
  }

  let gf = 0;
  let oddCopy = null; // temp even-sized canvas for odd-dimension sources
  outer:
  for (let rep = repStart; rep < repetitions; rep++) {
    currentRepMultiplier = rep + 1;
    for (let fi = 0; fi < totalFrames; fi++) {
      if (exportCancelled || exportSessionId !== mySession || encodeError) break outer;
      const t = fi / fps;
      try { await seekTo(t, mySession); }
      catch (_) { break outer; }
      try { await seekVideoSources(t); } catch (_) {}
      renderFrame();
      try { gl.finish(); } catch (_) {}
      const tsUs = gf * frameDurUs;
      // Reads the WebGL canvas' pixels directly (never blank, unlike captureStream).
      // If the source has odd dimensions, copy to an even-sized 2D canvas so the
      // frame always matches the encoder's H.264 configuration.
      let srcForFrame = canvas;
      if (canvas.width !== vW || canvas.height !== vH) {
        if (!oddCopy) { oddCopy = document.createElement('canvas'); oddCopy.width = vW; oddCopy.height = vH; }
        oddCopy.getContext('2d').drawImage(canvas, 0, 0, vW, vH);
        srcForFrame = oddCopy;
      }
      const vf = new VideoFrame(srcForFrame, { timestamp: tsUs, duration: frameDurUs });
      vEnc.encode(vf, { keyFrame: fi === 0 || fi % fps === 0 });
      vf.close();
      gf++;
      const pct = Math.round((gf / totalAll) * 100);
      document.getElementById('progress-fill').style.width = pct + '%';
      const repLabel = lastRepOnly ? `rep ${repetitions} (last only)` : `rep ${rep + 1}/${repetitions}`;
      setStatus(`Pro Export: ${repLabel} · frame ${fi + 1}/${totalFrames} · ${pct}% (cancel anytime)`);
    }
  }

  if (exportCancelled || exportSessionId !== mySession) {
    vEnc.close();
    resetExportState(); setStatus('Pro Export cancelled.'); return;
  }
  if (encodeError) {
    vEnc.close();
    resetExportState(); setStatus('Pro Export encode error: ' + encodeError.message); return;
  }

  setStatus('Pro Export: finalizing…');
  await vEnc.flush();
  muxer.finalize();

  const blob = new Blob([muxTarget.buffer], { type: 'video/mp4' });
  lastExportMime = 'video/mp4';
  lastOutputBlob = blob;
  if (lastOutputBlobUrl) { URL.revokeObjectURL(lastOutputBlobUrl); lastOutputBlobUrl = null; }
  lastOutputBlobUrl = URL.createObjectURL(blob);

  const ov = document.getElementById('outputVideo');
  ov.src = lastOutputBlobUrl; ov.load();
  document.getElementById('output-strip').classList.add('visible');
  document.getElementById('progress-fill').style.width = '100%';
  updateMusicState();

  resetExportState();
  const proLabel = lastRepOnly
    ? `rep ${repetitions} only (effects ×${repetitions})`
    : `${repetitions} rep${repetitions !== 1 ? 's' : ''} concatenated`;
  setStatus(`Pro Export complete — ${gf} frames · ${proLabel} · output shown below.`);
  playTada();
}

function downloadOutput() {
  if (!lastOutputBlobUrl) return;
  const ext = lastExportMime.startsWith('video/mp4') ? 'mp4' : 'webm';
  const a = document.createElement('a');
  a.href = lastOutputBlobUrl; a.download = `processed_video.${ext}`;
  document.body.appendChild(a); a.click(); document.body.removeChild(a);
}

async function postToComments() {
  if (!lastOutputBlob) { setStatus('No output video to post yet.'); return; }
  if (!window.websim) { setStatus('Comment posting unavailable right now.'); return; }
  try {
    setStatus('Posting to comments…');
    const fileName = (lastExportMime || '').startsWith('video/mp4') ? 'ihtx_video.mp4' : 'ihtx_video.webm';
    const file = new File([lastOutputBlob], fileName, { type: lastExportMime || 'video/mp4' });
    const url = await window.websim.upload(file);
    const result = await window.websim.postComment({
      content: "Check out this IHTX video I made!",
      images: [url],
    });
    if (result && result.error) { setStatus(`Post failed: ${result.error}`); return; }
    setStatus('Posted to comments!');
  } catch (e) {
    setStatus(`Post failed: ${e && e.message ? e.message : e}`);
  }
}

function closeOutputStrip() {
  document.getElementById('output-strip').classList.remove('visible');
  const v = document.getElementById('outputVideo');
  v.pause(); v.src = '';
  updateMusicState();
}

function setStatus(msg) { document.getElementById('status-text').textContent = msg; }

// =====================================================================
// AUDIO EFFECTS  (Wave Hammer ~ Vegas Pro compressor / Volume Maximizer,
//                 Vibrato pitch modulation, and their DSP)
// =====================================================================
let audioEffects = [];
let audioEffectCounter = 0;

function defaultWaveHammerParams() {
  return {
    compBypass: false, compThreshold: -20, compRatio: 4, compOutput: 0,
    compScan: 'peak', compAuto: false, compLonger: false, compSmooth: false,
    compAttack: 50, compRelease: 200, compSmart: 0,
    maxBypass: false, maxThreshold: -2, maxOutput: 0, maxLonger: false, maxRelease: 100
  };
}

function defaultVibratoParams() {
  return { gain: 0, semitones: 1, modFreq: 5, blendEdges: false, graph: null };
}

function audioEffectDefaults(type) {
  return type === 'Vibrato' ? defaultVibratoParams() : defaultWaveHammerParams();
}

function anyAudioEffectActive() {
  return audioEffects.some(fx => {
    if (!fx) return false;
    if (fx.type === 'Vibrato') return true;
    if (fx.type === 'Wave Hammer') return !(fx.params.compBypass && fx.params.maxBypass);
    return false;
  });
}

function addAudioEffectFromSelect() {
  if (isExporting) return;
  const sel = document.getElementById('audioEffectTypeSelect');
  addAudioEffect(sel ? sel.value : 'Wave Hammer');
}

function addAudioEffect(type) {
  const t = type || 'Wave Hammer';
  audioEffects.push({ id: ++audioEffectCounter, type: t, params: audioEffectDefaults(t) });
  invalidateProcessedAudio();
  updateSourceGain();
  stopPitchSources();
  if (!video.paused && !isExporting && isPitchActive()) startPitchSources(video.currentTime, currentRepMultiplier);
  renderAudioEffectList();
}

function removeAudioEffect(id) {
  audioEffects = audioEffects.filter(f => f.id !== id);
  invalidateProcessedAudio();
  updateSourceGain();
  stopPitchSources();
  if (!video.paused && !isExporting && isPitchActive()) startPitchSources(video.currentTime, currentRepMultiplier);
  renderAudioEffectList();
}

function setAudioEffectParam(id, key, val) {
  if (isExporting) return;
  const fx = audioEffects.find(f => f.id === id);
  if (!fx) return;
  const n = parseFloat(val);
  if (isNaN(n)) return;
  fx.params[key] = n;
  invalidateProcessedAudio();
  if (!video.paused && !isExporting && isPitchActive()) startPitchSources(video.currentTime, currentRepMultiplier);
}

function setAudioEffectBool(id, key, val) {
  if (isExporting) return;
  const fx = audioEffects.find(f => f.id === id);
  if (!fx) return;
  fx.params[key] = !!val;
  invalidateProcessedAudio();
  if (!video.paused && !isExporting && isPitchActive()) startPitchSources(video.currentTime, currentRepMultiplier);
}

function resetAudioGraph(id) {
  const fx = audioEffects.find(f => f.id === id);
  if (!fx) return;
  fx.params.graph = null;
  invalidateProcessedAudio();
  if (!video.paused && !isExporting && isPitchActive()) startPitchSources(video.currentTime, currentRepMultiplier);
  drawAudioGraph(fx, document.getElementById(`ae-graph-${id}`));
}

const AE_GRAPH_N = 96;

function drawAudioGraph(fx, cv) {
  if (!cv) return;
  const ctx = cv.getContext('2d');
  const W = cv.width, H = cv.height, pad = 6;
  ctx.clearRect(0, 0, W, H);
  ctx.fillStyle = '#000';
  ctx.fillRect(0, 0, W, H);
  ctx.strokeStyle = '#40000a';
  ctx.lineWidth = 1;
  ctx.beginPath();
  ctx.moveTo(pad, H / 2); ctx.lineTo(W - pad, H / 2);
  ctx.moveTo(W / 2, pad); ctx.lineTo(W / 2, H - pad);
  ctx.stroke();
  // sine reference
  ctx.strokeStyle = 'rgba(255,64,32,0.35)';
  ctx.setLineDash([3, 4]);
  ctx.beginPath();
  for (let i = 0; i <= AE_GRAPH_N; i++) {
    const x = pad + ((W - 2 * pad) * i) / AE_GRAPH_N;
    const v = Math.sin(2 * Math.PI * i / AE_GRAPH_N);
    const y = pad + (H - 2 * pad) * (1 - (v + 1) / 2);
    i ? ctx.lineTo(x, y) : ctx.moveTo(x, y);
  }
  ctx.stroke();
  ctx.setLineDash([]);
  // graph
  const g = graphSamples(fx, AE_GRAPH_N);
  ctx.strokeStyle = '#ffd0a0';
  ctx.lineWidth = 2;
  ctx.beginPath();
  for (let i = 0; i < g.length; i++) {
    const x = pad + ((W - 2 * pad) * i) / (g.length - 1);
    const y = pad + (H - 2 * pad) * (1 - (g[i] + 1) / 2);
    i ? ctx.lineTo(x, y) : ctx.moveTo(x, y);
  }
  ctx.stroke();
}

function graphSamples(fx, G) {
  let g = fx.params.graph && fx.params.graph.length === G ? fx.params.graph.slice() : null;
  if (!g) {
    g = [];
    for (let i = 0; i < G; i++) g.push(Math.sin(2 * Math.PI * i / G));
  }
  if (fx.params.blendEdges) {
    const k2 = Math.max(1, Math.floor(G * 0.02));
    if (k2 > 0) {
      for (let i = 0; i < k2; i++) {
        const t = i / (k2 - 1 || 1);
        const a = g[i], b = g[(G - k2 + i) % G];
        const mid = (a + b) / 2;
        g[i] = a + (mid - a) * t;
        g[(G - k2 + i) % G] = b + (mid - b) * t;
      }
    }
  }
  return g;
}

function initAudioGraphArray(fx) {
  const arr = new Array(AE_GRAPH_N);
  for (let i = 0; i < AE_GRAPH_N; i++) arr[i] = Math.sin(2 * Math.PI * i / AE_GRAPH_N);
  return arr;
}

function aeGraphPointer(id, cv, clientX) {
  const fx = audioEffects.find(f => f.id === id);
  if (!fx || isExporting) return;
  const r = cv.getBoundingClientRect();
  const xv = (clientX - r.left) / r.width;
  const idx = Math.max(0, Math.min(AE_GRAPH_N - 1, Math.round(xv * (AE_GRAPH_N - 1))));
  if (!fx.params.graph || fx.params.graph.length !== AE_GRAPH_N || fx.params.graph.some(v => !isFinite(v))) {
    fx.params.graph = initAudioGraphArray(fx);
  }
  return idx;
}

function aeGraphSet(id, cv, clientX, clientY) {
  const fx = audioEffects.find(f => f.id === id);
  if (!fx || isExporting) return;
  const r = cv.getBoundingClientRect();
  const idx = aeGraphPointer(id, cv, clientX);
  if (idx === undefined) return;
  const yv = (clientY - r.top) / Math.max(1, r.height);
  const val = Math.max(-1, Math.min(1, 1 - 2 * yv));
  fx.params.graph[idx] = val;
  drawAudioGraph(fx, cv);
  invalidateProcessedAudio();
  if (!video.paused && !isExporting && isPitchActive()) startPitchSources(video.currentTime, currentRepMultiplier);
}

function renderAudioEffectList() {
  const box = document.getElementById('audio-effects-list');
  if (!box) return;
  box.innerHTML = '';
  audioEffects.forEach((fx, idx) => {
    const div = document.createElement('div');
    div.className = 'ae-item';
    div.innerHTML = (fx.type === 'Wave Hammer')
      ? renderWaveHammerBody(fx, idx)
      : renderVibratoBody(fx, idx);
    box.appendChild(div);
  });
  audioEffects.forEach(fx => {
    if (fx.type === 'Vibrato') drawAudioGraph(fx, document.getElementById(`ae-graph-${fx.id}`));
  });
}

function aeRow(label, ctrl) {
  return `<div class="ae-row"><span class="ae-label">${label}</span>${ctrl}</div>`;
}

function renderWaveHammerBody(fx, idx) {
  const id = fx.id, p = fx.params;
  const compi = (key, step, min, max) => `<input class="ae-input" type="number" value="${p[key]}" step="${step}" min="${min}" max="${max}" onchange="setAudioEffectParam(${id},'${key}',this.value)">`;
  const chk = (key) => `<label class="ae-toggle"><input type="checkbox" ${p[key] ? 'checked' : ''} onchange="setAudioEffectBool(${id},'${key}',this.checked)"><span>Bypass</span></label>`;
  const scanSel = `<select class="ae-select" onchange="setAudioEffectParam(${id},'compScan',(this.value==='rms'?1:0));renderAudioEffectList()">
      <option value="peak" ${p.compScan !== 'rms' ? 'selected' : ''}>Peak</option>
      <option value="rms" ${p.compScan === 'rms' ? 'selected' : ''}>RMS</option>
    </select>`;
  const toggle = (key, label) => `<label class="ae-toggle"><input type="checkbox" ${p[key] ? 'checked' : ''} onchange="setAudioEffectBool(${id},'${key}',this.checked)"><span>${label}</span></label>`;
  return `
    <div class="ae-header">
      <span class="ae-title">Wave Hammer ${idx + 1}</span>
      <button class="ae-del" onclick="removeAudioEffect(${id})">✕</button>
    </div>
    <div class="ae-module">
      <div class="ae-module-label">COMPRESSOR</div>
      <div class="ae-row">${chk('compBypass')}</div>
      ${aeRow('Threshold (dB)', compi('compThreshold', 1, -60, 0))}
      ${aeRow('Ratio (:1)', compi('compRatio', 1, 1, 100))}
      ${aeRow('Output Gain (dB)', compi('compOutput', 1, -30, 30))}
      ${aeRow('Scan Mode', scanSel)}
      <div class="ae-row">
        ${toggle('compAuto', 'Auto Gain Compensate')}
        ${toggle('compLonger', 'Longer Look-ahead')}
        ${toggle('compSmooth', 'Smooth Saturation')}
      </div>
      ${aeRow('Attack (ms)', compi('compAttack', 1, 2, 500))}
      ${aeRow('Release (ms)', compi('compRelease', 1, 0, 1000))}
      ${aeRow('Smart Release (ms)', compi('compSmart', 1, 0, 100))}
    </div>
    <div class="ae-module">
      <div class="ae-module-label">VOLUME MAXIMIZER</div>
      <div class="ae-row">${chk('maxBypass')}</div>
      ${aeRow('Threshold (dB)', compi('maxThreshold', 1, -60, 0))}
      ${aeRow('Output Gain (dB)', compi('maxOutput', 1, -30, 30))}
      <div class="ae-row">${toggle('maxLonger', 'Longer Look-ahead')}</div>
      ${aeRow('Release (ms)', compi('maxRelease', 1, 0, 1000))}
    </div>`;
}

function renderVibratoBody(fx, idx) {
  const id = fx.id, p = fx.params;
  const num = (key, step, min, max, cls) => `<input class="ae-input ${cls || ''}" type="number" value="${p[key]}" step="${step}" min="${min}" max="${max}" onchange="setAudioEffectParam(${id},'${key}',this.value)">`;
  return `
    <div class="ae-header">
      <span class="ae-title">Vibrato ${idx + 1}</span>
      <button class="ae-del" onclick="removeAudioEffect(${id})">✕</button>
    </div>
    <div class="ae-module">
      <div class="ae-module-label">VIBRATO</div>
      ${aeRow('Output Gain (dB)', num('gain', 1, -90, 24))}
      ${aeRow('Semitones', num('semitones', 1, -24, 24))}
      ${aeRow('Modulation Freq (Hz)', num('modFreq', 0.1, 0.001, 1000, 'ae-input-sm'))}
      <div class="ae-row">
        <label class="ae-toggle"><input type="checkbox" ${p.blendEdges ? 'checked' : ''} onchange="setAudioEffectBool(${id},'blendEdges',this.checked)"><span>Blend Graph Edges</span></label>
        <button class="effect-type-btn" onclick="resetAudioGraph(${id})">Reset Graph</button>
      </div>
      <canvas id="ae-graph-${id}" class="ae-graph" width="320" height="100"
        onpointerdown="aeGraphSet(${id},this,event.clientX,event.clientY)"
        onpointermove="if(event.buttons>0)aeGraphSet(${id},this,event.clientX,event.clientY)"
        onpointerup="aeGraphSet(${id},this,event.clientX,event.clientY)"></canvas>
    </div>`;
}

// ---- DSP ----

function applyAudioEffects(buf) {
  if (!audioEffects.length || !buf) return buf;
  let out = buf;
  for (const fx of audioEffects) {
    if (fx.type === 'Wave Hammer') out = applyWaveHammer(out, fx.params);
    else if (fx.type === 'Vibrato') out = applyVibrato(out, fx.params);
  }
  return out;
}

function waveHammerChannel(data, p, sr) {
  const out = new Float32Array(data.length);
  const compBypass = !!p.compBypass, maxBypass = !!p.maxBypass;
  if (compBypass && maxBypass) { out.set(data); return out; }

  const compThreshLin = Math.pow(10, (p.compThreshold ?? -20) / 20);
  const ratio = Math.max(1, p.compRatio ?? 4);
  const attackMs  = Math.max(0.5, p.compAttack ?? 50);
  const releaseMs = Math.max(1, p.compRelease ?? 200);
  const smartMs   = Math.max(0, p.compSmart ?? 0);
  const attackCoef  = 1 - Math.exp(-1 / (sr * attackMs / 1000));
  const releaseCoef = 1 - Math.exp(-1 / (sr * releaseMs / 1000));
  const relCoef = Math.max(releaseCoef, 0.0001);
  const smartCoef = smartMs > 0 ? 1 - Math.exp(-1 / (sr * smartMs / 1000)) : 0;

  let compOutGain = Math.pow(10, (p.compOutput ?? 0) / 20);
  if (p.compAuto) compOutGain *= Math.pow(10, -(p.compThreshold ?? -20) * (1 - 1 / ratio) / 20);

  const lookahead = ((p.compLonger || p.maxLonger) ? 0.010 : 0.002);
  const laSamples = Math.max(0, Math.min(data.length, Math.round(sr * lookahead)));

  const maxThreshLin = Math.pow(10, (p.maxThreshold ?? -2) / 20);
  const maxReleaseMs = Math.max(1, p.maxRelease ?? 100);
  const maxRelCoef = 1 - Math.exp(-1 / (sr * maxReleaseMs / 1000));
  const maxOutGain = Math.pow(10, (p.maxOutput ?? 0) / 20);

  const rmsWin = Math.max(1, Math.round(sr * 0.015));
  const rmsBuf = new Float32Array(rmsWin);
  let rmsAcc = 0, rmsIdx = 0;

  let env = 0, curGain = 1;
  let maxEnv = 0, curMaxGain = 1;

  for (let i = 0; i < data.length; i++) {
    const x = data[i];
    let level = Math.abs(x);
    if (p.compScan === 'rms') {
      rmsAcc -= rmsBuf[rmsIdx];
      rmsBuf[rmsIdx] = x * x;
      rmsAcc += x * x;
      rmsIdx = (rmsIdx + 1) % rmsWin;
      level = Math.sqrt(rmsAcc / rmsWin);
    }
    if (level > env) env += (level - env) * attackCoef;
    else env += (level - env) * relCoef;

    let g = 1;
    if (!compBypass && env > compThreshLin) {
      const overDb = 20 * Math.log10(env / compThreshLin);
      const redDb = Math.max(0, overDb) * (1 - 1 / ratio);
      g = 1 / Math.pow(10, redDb / 20);
    }
    if (g < curGain) curGain += (g - curGain) * attackCoef;
    else {
      const coef = (!compBypass && smartMs > 0 && (env - level) > 0.03) ? smartCoef : relCoef;
      curGain += (g - curGain) * Math.max(coef, relCoef * 0.001);
    }

    const inIdx = i >= laSamples ? data[i - laSamples] : x;
    let y = inIdx;
    if (!compBypass) {
      y *= curGain;
      if (p.compSmooth) y = Math.tanh(y * 1.35) / 1.35;
      y *= compOutGain;
    }

    if (!maxBypass) {
      let m = Math.abs(y);
      let maxG = 1;
      if (m > maxThreshLin) maxG = maxThreshLin / Math.max(m, 1e-9);
      if (maxG < curMaxGain) curMaxGain = maxG;
      else curMaxGain += (maxG - curMaxGain) * maxRelCoef;
      y *= curMaxGain * maxOutGain;
    }

    out[i] = y;
  }
  return out;
}

function applyWaveHammer(buf, p) {
  const ch = buf.numberOfChannels;
  const out = audioCtx.createBuffer(ch, buf.length, buf.sampleRate);
  for (let c = 0; c < ch; c++) out.getChannelData(c).set(waveHammerChannel(buf.getChannelData(c), p, buf.sampleRate));
  return out;
}

function vibratoShapeValue(fx, phi) {
  const g = graphSamples(fx, AE_GRAPH_N);
  const x = phi * g.length;
  const i0 = Math.floor(x) % g.length;
  const f = x - Math.floor(x);
  return g[i0] * (1 - f) + g[(i0 + 1) % g.length] * f;
}

function applyVibrato(buf, p) {
  const sr = buf.sampleRate;
  const ch = buf.numberOfChannels;
  const fxProxy = { params: { ...p } };
  const gainLin = Math.pow(10, Math.min(24, (p.gain ?? 0)) / 20);
  if (gainLin <= 0) {
    const silent = audioCtx.createBuffer(ch, buf.length, sr);
    return silent;
  }
  const depth = Math.max(0, Math.min(24, Math.abs(Number(p.semitones) || 0)));
  const lfoHz = Math.max(0.001, Number(p.modFreq) || 5);
  const D0 = Math.round(sr * 0.006) + 64;
  const ringLen = Math.max(D0 * 2 + 1024, Math.round(sr * 0.06));
  const ring = new Float32Array(ringLen);
  let wp = 0;
  let delayAcc = 0;
  let leak = 0.0001;
  let phi = 0;
  const phStep = lfoHz / sr;
  const out = audioCtx.createBuffer(ch, buf.length, sr);

  for (let c = 0; c < ch; c++) {
    const src = buf.getChannelData(c);
    const dst = out.getChannelData(c);
    wp = 0; delayAcc = 0; phi = 0;
    const fill0 = src.length ? src[0] : 0;
    ring.fill(fill0);
    for (let i = 0; i < buf.length; i++) {
      ring[wp] = src[i];
      wp = (wp + 1) % ringLen;
      const shape = vibratoShapeValue(fxProxy, phi);
      const semi = depth * shape;
      const ratio = Math.pow(2, semi / 12);
      delayAcc += (1 - ratio);
      delayAcc -= delayAcc * leak;
      let delay = D0 + delayAcc;
      delay = Math.max(2, Math.min(ringLen - 4, delay));
      let rp = (wp - delay) % ringLen;
      if (rp < 0) rp += ringLen;
      const i1 = Math.floor(rp);
      const i2 = (i1 + 1) % ringLen;
      const frac = rp - i1;
      const s = ring[i1] + (ring[i2] - ring[i1]) * frac;
      dst[i] = s * gainLin;
      phi += phStep;
      if (phi >= 1) phi -= 1;
    }
  }
  return out;
}

// Render audio effects (async, async-friendly) for offline/export use.
async function renderAudioEffectsBuffer(buf) {
  if (!anyAudioEffectActive() || !buf) return buf;
  return await new Promise(res => setTimeout(() => { res(applyAudioEffects(buf)); }, 0));
}

// =====================================================================
// BACKGROUND MUSIC + UI SOUNDS
// =====================================================================
const bgmAudio   = new Audio(encodeURI('Roblox 3008 OST - Friday Theme.mp3'));
const clickSfx   = new Audio(encodeURI('mouse-click-290204.mp3'));
const tadaSfx    = new Audio(encodeURI('tada.wav'));
bgmAudio.loop    = true;
bgmAudio.volume  = 0.55;
bgmAudio.preload = 'auto';
clickSfx.volume  = 0.6;  clickSfx.preload = 'auto';
tadaSfx.volume   = 0.85; tadaSfx.preload = 'auto';

let musicUserMuted  = false;
let bgmUnlocked     = false;

function musicBlocked() {
  return isExporting || document.getElementById('output-strip').classList.contains('visible');
}

function setMusicBtn() {
  const btn = document.getElementById('musicBtn');
  if (!btn) return;
  btn.textContent = musicUserMuted ? 'Music: ✕' : 'Music: ♪';
  btn.disabled = musicBlocked();
}

function updateMusicState() {
  const blocked = musicBlocked();
  setMusicBtn();
  if (blocked) {
    bgmAudio.pause();
  } else {
    bgmAudio.muted = musicUserMuted;
    if (!musicUserMuted && bgmUnlocked && bgmAudio.paused) bgmAudio.play().catch(() => {});
  }
}

function unlockBgm() {
  if (bgmUnlocked) return;
  bgmUnlocked = true;
  if (!musicBlocked() && !musicUserMuted && bgmAudio.paused) bgmAudio.play().catch(() => {});
}

function toggleMusic() {
  musicUserMuted = !musicUserMuted;
  updateMusicState();
}

document.addEventListener('click', () => {
  if (clickSfx.paused) { try { clickSfx.currentTime = 0; } catch (_) {} clickSfx.play().catch(() => {}); }
  unlockBgm();
}, { capture: true });

function playTada() {
  try { tadaSfx.currentTime = 0; } catch (_) {}
  tadaSfx.play().catch(() => {});
}

if (gl) initWebGL();
</script>
</body>
</html>
