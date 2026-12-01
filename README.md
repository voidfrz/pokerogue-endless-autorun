# PokéRogue Endless Auto-Run

A lightweight browser console script that automates fleeing waves in **PokéRogue Endless mode**. It automatically declines single and double-battle switch-out prompts, tracks your current wave and waves fled, and stops immediately when you hit a **Boss wave (`XX50` / `XX00`)** or **Neutralizing Gas** (ability or passive) before you lose a turn.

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
   * The script automatically halts on every **50th wave** (`XX50` / `XX00` Boss waves) or whenever **Neutralizing Gas** is detected so you can switch out and fight manually.

---

## Script (Copy & Paste)

```javascript
(() => {
  if (window.prRunBot) {
    window.prRunBot.stop("Reloaded script");
    window.removeEventListener("keydown", window.prRunBotKeyHandler);
  }

  if (window._prOrigFillText) {
    CanvasRenderingContext2D.prototype.fillText = window._prOrigFillText;
  }

  // ================= CONFIGURATION =================
  const CONFIG = {
    toggleKeys: ["\\", "=", "F8"], // Press '\' or '=' (or click HUD) to Start/Stop
    pollMs: 85,                    // Checks screen every 85ms (zero idle delay)
    keyDelayMs: 65,                // Clean spacing for Down -> Right -> Space
    actionCooldownMs: 550,         // Prevents double-firing Run during double-battle entry
    maxFailedFlees: 2,             // Stops if Run fails twice on the exact same wave number
    maxIdleSeconds: 15,            // Generous timeout for multi-popup double battles
  };
  // =================================================

  const NEUTRALIZING_GAS_ID = 256; // PokéRogue AbilityIndex.NEUTRALIZING_GAS

  let running = false;
  let tickTimeout = null;
  let wavesFled = 0;
  let currentWave = null;
  let checkedBattleRef = null;
  let capturedScene = null;
  let pendingRun = false;
  let lastRunWave = null;
  let failedFleesOnWave = 0;
  let lastProgressTime = Date.now();
  let lastRunTrigger = 0;
  let lastCancelTrigger = 0;

  const probeCanvas = document.createElement("canvas");
  probeCanvas.width = 320;
  probeCanvas.height = 180;
  const probeCtx = probeCanvas.getContext("2d", { willReadFrequently: true });

  function renderActiveHud() {
    if (!running) return;
    const waveLabel = currentWave ? `Wave ${currentWave} | ` : "";
    updateHud(`${waveLabel}Waves fled:${wavesFled}`, "#4ade80");
  }

  function setWave(wave) {
    if (typeof wave !== "number" || Number.isNaN(wave) || wave === currentWave) return;
    currentWave = wave;
    // Reset stall timer & failed flee counter immediately whenever a new wave loads!
    lastProgressTime = Date.now();
    failedFleesOnWave = 0;
    renderActiveHud();

    if (running && currentWave > 0 && currentWave % 50 === 0) {
      stop(`STOPPED at Wave ${currentWave}: Boss Wave (every 50 waves)!`, "#f87171");
    }
  }

  // Inspects PokéRogue's live BattleScene -> currentBattle -> enemyParty
  function inspectLiveBattle(scene) {
    if (!running || !scene?.currentBattle) return;
    const battle = scene.currentBattle;
    const wave = battle.waveIndex;

    if (typeof wave === "number") {
      setWave(wave);
      if (!running) return;
    }

    if (battle === checkedBattleRef) return;
    const enemies = battle.enemyParty;
    if (!Array.isArray(enemies) || enemies.length === 0) return;
    checkedBattleRef = battle;

    for (const mon of enemies) {
      if (!mon) continue;
      try {
        const abilityId = typeof mon.getAbility === "function" ? mon.getAbility()?.id : mon.abilityIndex;
        const hasPassive = typeof mon.hasPassive === "function" ? mon.hasPassive() : Boolean(mon.passive);
        const passiveId = hasPassive && typeof mon.getPassiveAbility === "function" ? mon.getPassiveAbility()?.id : null;

        if (abilityId === NEUTRALIZING_GAS_ID || passiveId === NEUTRALIZING_GAS_ID) {
          const monName = mon.name || mon.species?.name || "Enemy";
          stop(`STOPPED${currentWave ? ` at Wave ${currentWave}` : ""}: ${monName} has Neutralizing Gas!`, "#f87171");
          return;
        }
      } catch (e) {}
    }
  }

  if (!window._prSceneHooked && window.Phaser?.GameObjects?.Container?.prototype) {
    const origAdd = window.Phaser.GameObjects.Container.prototype.add;
    window.Phaser.GameObjects.Container.prototype.add = function (...args) {
      if (this?.scene?.currentBattle) {
        capturedScene = this.scene;
        inspectLiveBattle(capturedScene);
      }
      return origAdd.apply(this, args);
    };
    window._prSceneHooked = true;
  }

  // Instant text hook via Canvas2D fillText:
  // 1) Catches "Neutralizing Gas" popup
  // 2) Catches "You couldn't get away" / "Can't escape" directly from game text!
  // 3) Tracks exact integer wave from "Biome - XXXX"
  window._prOrigFillText = CanvasRenderingContext2D.prototype.fillText;
  CanvasRenderingContext2D.prototype.fillText = function (text, ...args) {
    if (running && typeof text === "string") {
      if (/neutralizing\s*gas/i.test(text)) {
        stop(`STOPPED${currentWave ? ` at Wave ${currentWave}` : ""}: Neutralizing Gas detected!`, "#f87171");
      } else if (/couldn't get away|can't escape|cannot run/i.test(text)) {
        stop(`STOPPED${currentWave ? ` at Wave ${currentWave}` : ""}: Cannot run away!`, "#f87171");
      }

      const waveMatch = text.match(/^[A-Za-zÀ-ÿ0-9 .'-]+\s-\s(\d+)$/);
      if (waveMatch) {
        setWave(parseInt(waveMatch[1], 10));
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

  // Checks strictly whether the "Fight / Ball / Pokémon / Run" box is open
  function isCommandMenuOpen() {
    return new Promise((resolve) => {
      requestAnimationFrame(() => {
        const canvas = document.querySelector("canvas");
        if (!canvas) return resolve(false);
        try {
          probeCtx.drawImage(canvas, 0, 0, 320, 180);
          const borderData = probeCtx.getImageData(194, 132, 12, 38).data;
          let redBorderPixels = 0;
          for (let i = 0; i < borderData.length; i += 4) {
            const r = borderData[i], g = borderData[i + 1], b = borderData[i + 2];
            if (r > 165 && g < 85 && b < 65) {
              redBorderPixels++;
            }
          }
          resolve(redBorderPixels >= 35);
        } catch (e) {
          resolve(false);
        }
      });
    });
  }

  const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

  async function tick() {
    if (!running) return;

    if (capturedScene) {
      inspectLiveBattle(capturedScene);
      if (!running) return;
    }

    const now = Date.now();
    const menuOpen = await isCommandMenuOpen();

    if (pendingRun && !menuOpen) {
      pendingRun = false;
      wavesFled++;
      lastProgressTime = now;
      renderActiveHud();
    }

    if ((now - lastProgressTime) / 1000 >= CONFIG.maxIdleSeconds) {
      stop(`STOPPED${currentWave ? ` at Wave ${currentWave}` : ""} (Fled: ${wavesFled}): Stalled!`, "#f87171");
      return;
    }

    if (menuOpen && now - lastRunTrigger >= CONFIG.actionCooldownMs) {
      // Only treat as a failed flee if we have a confirmed integer wave number AND it hasn't changed
      if (currentWave !== null && lastRunWave !== null && currentWave === lastRunWave) {
        failedFleesOnWave++;
        if (failedFleesOnWave >= CONFIG.maxFailedFlees) {
          wavesFled = Math.max(0, wavesFled - failedFleesOnWave);
          stop(`STOPPED at Wave ${currentWave}: Cannot run!`, "#f87171");
          return;
        }
      } else {
        failedFleesOnWave = 0;
      }

      lastRunWave = currentWave;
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
    currentWave = null;
    checkedBattleRef = null;
    pendingRun = false;
    lastRunWave = null;
    failedFleesOnWave = 0;
    lastProgressTime = Date.now();
    lastRunTrigger = 0;
    lastCancelTrigger = 0;
    document.querySelector("canvas")?.focus();
    renderActiveHud();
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
| `keyDelayMs` | `65` | Delay (ms) between `Down` → `Right` → `Space`. |
| `maxFailedFlees` | `2` | Fallback failed flee attempts before auto-stopping on non-50 waves. |
| `maxIdleSeconds` | `15` | Safety stop if stuck on a non-battle screen. |
