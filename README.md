# PokéRogue Endless Auto-Run

A lightweight browser console script that automates fleeing waves in **PokéRogue Endless mode**. It automatically declines single and double-battle switch-out prompts, tracks waves fled, and stops immediately when it detects a **Neutralizing Gas** popup (ability or passive) or an un-fleeable Boss wave (`XX50`/`XX00`).

---

## Prerequisites

* **Run Away Lead:** Any Pokémon with the **Run Away** ability or passive works—it just needs to be your **active 1st Pokémon (Slot 1)**.
* **Recommended In-Game Settings:**
  * **Game Speed:** `Turbo`
  * **HP Bar Speed:** `Skip`
  * **Exp. Gains Speed:** `Skip`
  * **Show Exp. Party:** `Skip`
  * **Skip Seen Dialogues:** `On`
  * **Always Prompt for Messages:** `Off`

---

## How to Use

1. Start your Endless run with your **Run Away Pokémon active in Slot 1**.
2. Open your browser's Developer Console:
   * **Windows / Linux / ChromeOS:** `F12` or `Ctrl + Shift + J`
   * **Mac:** `Cmd + Option + J`
3. If your browser blocks pasting, type `allow pasting` into the console and press `Enter`.
4. Click the **Copy** button in the top-right corner of the code block below, paste it into the console, and press `Enter`.
5. Press **`\`** (backslash), **`=`**, **`F8`**, or click the top-left **`[PokéRogue RunBot]`** HUD pill to **Start / Pause**.
   * The script halts immediately when a **Neutralizing Gas** banner pops up (in single or double battles) or when a flee fails on a Boss wave so your lead doesn't get KO'd.

---

## Script (Copy & Paste)

```javascript
(() => {
  if (window.prRunBot) {
    window.prRunBot.stop("Reloaded script");
    window.removeEventListener("keydown", window.prRunBotKeyHandler);
  }

  // Restore original fillText if reloading script
  if (window._prOrigFillText) {
    CanvasRenderingContext2D.prototype.fillText = window._prOrigFillText;
  }

  // ================= CONFIGURATION =================
  const CONFIG = {
    toggleKeys: ["\\", "=", "F8"], // Press '\' or '=' (or click HUD) to Start/Stop
    pollMs: 85,                    // Checks screen every 85ms (zero idle delay)
    keyDelayMs: 60,                // Clean spacing for Down -> Right -> Space
    actionCooldownMs: 420,         // Prevents double-firing Run on the same frame
    maxFailedFlees: 1,             // Fallback: stops immediately if Run fails on the same wave
    maxIdleSeconds: 9,             // Safety timeout if frozen on a non-menu screen
  };
  // =================================================

  let running = false;
  let tickTimeout = null;
  let wavesFled = 0;
  let pendingRun = false;
  let lastRunWaveSig = null;
  let failedFleesOnWave = 0;
  let lastProgressTime = Date.now();
  let lastRunTrigger = 0;
  let lastCancelTrigger = 0;

  // Hook Canvas2D fillText (Phaser renders all UI & Ability/Passive popups through this)
  // Catches "Neutralizing Gas" in both Single and Double battle popups immediately!
  window._prOrigFillText = CanvasRenderingContext2D.prototype.fillText;
  CanvasRenderingContext2D.prototype.fillText = function (text, ...args) {
    if (running && typeof text === "string") {
      if (/neutralizing\s*gas/i.test(text)) {
        stop(`STOPPED (Waves fled: ${wavesFled}): Neutralizing Gas detected!`, "#f87171");
      }
    }
    return window._prOrigFillText.apply(this, [text, ...args]);
  };

  let hud = document.getElementById("pr-run-hud");
  if (!hud) {
    hud = document.createElement("div");
    hud.id = "pr-run-hud";
    Object.assign(hud.style, {
      position: "fixed",
      top: "10px",
      left: "10px",
      zIndex: "999999",
      background: "rgba(15, 23, 42, 0.92)",
      color: "#f8fafc",
      padding: "8px 14px",
      borderRadius: "8px",
      fontFamily: "monospace",
      fontSize: "13px",
      border: "1px solid #475569",
      cursor: "pointer",
      userSelect: "none",
      boxShadow: "0 4px 12px rgba(0,0,0,0.5)"
    });
    document.body.appendChild(hud);
  }

  hud.onclick = () => {
    document.querySelector("canvas")?.focus();
    if (running) stop("Paused by click");
    else start();
  };

  function updateHud(status, color = "#38bdf8") {
    hud.innerHTML = `<strong style="color:${color}">[PokéRogue RunBot]</strong> ${status} <span style="opacity:0.75">(Press \\ or click)</span>`;
  }

  function tapKey(key, code, keyCode) {
    return new Promise((resolve) => {
      const canvas = document.querySelector("canvas");
      if (canvas && document.activeElement !== canvas) canvas.focus();
      const opts = { key, code, keyCode, which: keyCode, bubbles: true, cancelable: true };
      window.dispatchEvent(new KeyboardEvent("keydown", opts));
      setTimeout(() => {
        window.dispatchEvent(new KeyboardEvent("keyup", opts));
        resolve();
      }, 24);
    });
  }

  const Keys = {
    DOWN:    () => tapKey("ArrowDown", "ArrowDown", 40),
    RIGHT:   () => tapKey("ArrowRight", "ArrowRight", 39),
    CONFIRM: () => tapKey(" ", "Space", 32),
    CANCEL:  () => tapKey("Backspace", "Backspace", 8),
  };

  function probeBattleState() {
    return new Promise((resolve) => {
      requestAnimationFrame(() => {
        const canvas = document.querySelector("canvas");
        if (!canvas) return resolve({ menuOpen: false, waveSig: "" });
        try {
          const probe = document.createElement("canvas");
          probe.width = 320;
          probe.height = 180;
          const ctx = probe.getContext("2d");
          ctx.drawImage(canvas, 0, 0, 320, 180);

          const borderData = ctx.getImageData(194, 132, 12, 38).data;
          let redBorderPixels = 0;
          for (let i = 0; i < borderData.length; i += 4) {
            const r = borderData[i], g = borderData[i + 1], b = borderData[i + 2];
            if (r > 165 && g < 85 && b < 65) {
              redBorderPixels++;
            }
          }

          const waveData = ctx.getImageData(220, 20, 92, 14).data;
          let sig = 0;
          for (let i = 0; i < waveData.length; i += 4) {
            const r = waveData[i], g = waveData[i + 1], b = waveData[i + 2];
            const isWhiteText = (r > 215 && g > 215 && b > 215) ? 1 : 0;
            sig = (sig * 31 + isWhiteText) >>> 0;
          }

          resolve({
            menuOpen: redBorderPixels >= 35,
            waveSig: String(sig)
          });
        } catch (e) {
          resolve({ menuOpen: false, waveSig: "" });
        }
      });
    });
  }

  const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

  async function tick() {
    if (!running) return;

    const now = Date.now();
    const { menuOpen, waveSig } = await probeBattleState();

    if (pendingRun && !menuOpen) {
      pendingRun = false;
      wavesFled++;
      lastProgressTime = now;
      updateHud(`Running away... (Waves fled: ${wavesFled})`, "#4ade80");
    }

    if ((now - lastProgressTime) / 1000 >= CONFIG.maxIdleSeconds) {
      stop(`STOPPED (Waves fled: ${wavesFled}): Stalled / Boss / Gas!`, "#f87171");
      return;
    }

    if (menuOpen && now - lastRunTrigger >= CONFIG.actionCooldownMs) {
      if (lastRunWaveSig !== null && waveSig === lastRunWaveSig) {
        failedFleesOnWave++;
        if (failedFleesOnWave >= CONFIG.maxFailedFlees) {
          wavesFled = Math.max(0, wavesFled - failedFleesOnWave);
          stop(`STOPPED (Waves fled: ${wavesFled}): Cannot run (Boss / Neutralizing Gas)!`, "#f87171");
          return;
        }
      } else {
        failedFleesOnWave = 0;
      }

      lastRunWaveSig = waveSig;
      lastRunTrigger = now;
      pendingRun = true;

      await Keys.DOWN();
      await sleep(CONFIG.keyDelayMs);
      await Keys.RIGHT();
      await sleep(CONFIG.keyDelayMs);
      await Keys.CONFIRM();
    } else if (!menuOpen && now - lastCancelTrigger >= 120) {
      lastCancelTrigger = now;
      await Keys.CANCEL();
    }

    tickTimeout = setTimeout(tick, CONFIG.pollMs);
  }

  function start() {
    if (running) return;
    running = true;
    wavesFled = 0;
    pendingRun = false;
    lastRunWaveSig = null;
    failedFleesOnWave = 0;
    lastProgressTime = Date.now();
    lastRunTrigger = 0;
    lastCancelTrigger = 0;
    document.querySelector("canvas")?.focus();
    updateHud("Running away... (Waves fled: 0)", "#4ade80");
    tick();
  }

  function stop(reason = "Paused", color = "#94a3b8") {
    running = false;
    clearTimeout(tickTimeout);
    updateHud(reason, color);
  }

  window.prRunBot = { start, stop };

  window.prRunBotKeyHandler = (e) => {
    if (CONFIG.toggleKeys.includes(e.key)) {
      e.preventDefault();
      if (running) stop("Paused by user");
      else start();
    }
  };

  window.addEventListener("keydown", window.prRunBotKeyHandler);
  updateHud("Ready! Press \\ or click here", "#38bdf8");
})();
```

---

## Configuration

| Option | Default | Description |
| :--- | :--- | :--- |
| `toggleKeys` | `["\\", "=", "F8"]` | Keys that start or pause the script. |
| `keyDelayMs` | `60` | Delay (ms) between `Down` → `Right` → `Space`. |
| `maxFailedFlees` | `1` | Fallback failed flee attempts before auto-stopping on Boss waves. |
| `maxIdleSeconds` | `9` | Safety stop if stuck on a non-battle screen. |
