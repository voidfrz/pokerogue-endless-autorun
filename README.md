# PokéRogue Endless Auto-Run

A lightweight browser console script that automates fleeing waves in PokéRogue Endless mode and automatically declines single and double-battle switch-out prompts. It tracks total waves fled in a floating HUD and auto-stops on Boss waves (`XX50`/`XX00`) or when Neutralizing Gas blocks fleeing.

## Prerequisites (Important)

- **Run Away Pokémon in Slot 1:** Any Pokémon with the **Run Away** ability or passive works—it just needs to be your active 1st Pokémon (Slot 1).
- **Recommended In-Game Settings:**
  - `Game Speed`: `Turbo`
  - `HP Bar Speed`: `Skip`
  - `Exp. Gains Speed`: `Skip`
  - `Show Exp. Party`: `Skip`
  - `Skip Seen Dialogues`: `On`
  - `Always Prompt for Messages`: `Off`

## Quick Step-by-Step Setup

1. Start your Endless run with your **Run Away Pokémon active in Slot 1**.
2. Open the browser Developer Console (`F12`, `Ctrl + Shift + J` on Windows/Linux/ChromeOS, or `Cmd + Option + J` on Mac).
3. If your browser blocks pasting, type `allow pasting` and press `Enter`.
4. Click the **Copy** icon on the code block below, paste it into the console, and press `Enter`.
5. Press `\` (backslash), `=`, `F8`, or click the top-left `[PokéRogue RunBot]` HUD pill to Start/Pause. It stops automatically when you hit a Boss wave or Neutralizing Gas.

## Copy & Paste Script

```javascript
(() => {
  if (window.prRunBot) {
    window.prRunBot.stop("Reloaded script");
    window.removeEventListener("keydown", window.prRunBotKeyHandler);
  }

  // ================= CONFIGURATION =================
  const CONFIG = {
    toggleKeys: ["\\", "=", "F8"], // Press '\' or '=' (or click HUD) to Start/Stop
    pollMs: 85,                    // Checks screen every 85ms (zero idle delay)
    keyDelayMs: 60,                // Clean spacing for Down -> Right -> Space
    actionCooldownMs: 420,         // Prevents double-firing Run on the same frame
    maxFailedFlees: 2,             // Stops immediately after 2 failed Run attempts (Boss / Gas)
    maxIdleSeconds: 9,             // Safety timeout if frozen on a non-menu screen
  };
  // =================================================

  let running = false;
  let tickTimeout = null;
  let wavesFled = 0;
  let pendingRun = false;
  let failedFleesOnWave = 0;
  let lastProgressTime = Date.now();
  let lastRunTrigger = 0;
  let lastCancelTrigger = 0;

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

  // Detects strictly whether the "Fight / Ball / Pokémon / Run" box is open
  // via its unique orange-red vertical left border at x = 97..102, y = 66..85
  function isCommandMenuOpen() {
    return new Promise((resolve) => {
      requestAnimationFrame(() => {
        const canvas = document.querySelector("canvas");
        if (!canvas) return resolve(false);
        try {
          const probe = document.createElement("canvas");
          probe.width = 160;
          probe.height = 90;
          const ctx = probe.getContext("2d");
          ctx.drawImage(canvas, 0, 0, 160, 90);

          const borderData = ctx.getImageData(97, 66, 6, 19).data;
          let redBorderPixels = 0;
          for (let i = 0; i < borderData.length; i += 4) {
            const r = borderData[i], g = borderData[i + 1], b = borderData[i + 2];
            if (r > 165 && g < 85 && b < 65) {
              redBorderPixels++;
            }
          }
          resolve(redBorderPixels >= 10);
        } catch (e) {
          resolve(false);
        }
      });
    });
  }

  const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

  async function tick() {
    if (!running) return;

    const now = Date.now();
    const menuOpen = await isCommandMenuOpen();

    // If a Run was just submitted and the command menu closed, the flee input was accepted!
    if (pendingRun && !menuOpen) {
      pendingRun = false;
      wavesFled++;
      lastProgressTime = now;
      updateHud(`Running away... (Waves fled: ${wavesFled})`, "#4ade80");
    }

    // Safety timeout if stuck on a non-menu screen for too long
    if ((now - lastProgressTime) / 1000 >= CONFIG.maxIdleSeconds) {
      stop(`STOPPED (Waves fled: ${wavesFled}): Stalled / Boss / Gas!`, "#f87171");
      return;
    }

    if (menuOpen && now - lastRunTrigger >= CONFIG.actionCooldownMs) {
      // If menu re-opened right after a flee without a wave transition, Run failed (Boss / Neutralizing Gas)
      if (failedFleesOnWave >= CONFIG.maxFailedFlees) {
        stop(`STOPPED (Waves fled: ${wavesFled}): Cannot run (Boss / Neutralizing Gas)!`, "#f87171");
        return;
      }

      lastRunTrigger = now;
      pendingRun = true;
      failedFleesOnWave++;

      await Keys.DOWN();
      await sleep(CONFIG.keyDelayMs);
      await Keys.RIGHT();
      await sleep(CONFIG.keyDelayMs);
      await Keys.CONFIRM();
    } else if (!menuOpen && now - lastCancelTrigger >= 120) {
      lastCancelTrigger = now;
      // Reset failedFleesOnWave once we are in wave transition (after >1.2s outside the command menu)
      if (now - lastRunTrigger > 1200) {
        failedFleesOnWave = 0;
      }
      await Keys.CANCEL();
    }

    tickTimeout = setTimeout(tick, CONFIG.pollMs);
  }

  function start() {
    if (running) return;
    running = true;
    wavesFled = 0;
    pendingRun = false;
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

## Config Reference

| Option | Default | Description |
| :--- | :--- | :--- |
| `toggleKeys` | `["\\", "=", "F8"]` | Keys that start or pause the bot. |
| `keyDelayMs` | `60` | Delay (ms) between `Down`, `Right`, and `Space` inputs. |
| `maxFailedFlees` | `2` | Failed flee attempts before auto-stopping (Boss / Neutralizing Gas). |
| `maxIdleSeconds` | `9` | Seconds without progress on a non-menu screen before auto-stopping. |
