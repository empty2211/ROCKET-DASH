# ROCKET DASH — Movement that actually feels good

A Roblox movement script with double jump, a 3D dash you can steer, mobile support, and enough polish that it doesn't feel like a tech demo. I built it because most movement scripts either work only on PC or fall apart on mobile — this one tries to be good on both.

> Version 10.1

---

## What it does

### Double Jump
- Press jump again while airborne — you get a second one.
- Small green particle puff so you can tell it actually fired.
- Hooked into `Humanoid.StateChanged`, so it knows when you're in freefall.
- Race condition fixed in 10.1 — works from the first spawn, not just after a respawn.

### 3D Dash
- Press `Q` and you launch in the direction you're aiming.
- Hold `W/A/S/D` while dashing to steer — it blends your camera look direction with your input.
- Visible trail + particle emitter, so it *looks* like a rocket, not just a velocity change.
- Cooldown bar on desktop, cooldown sweep on the mobile DASH button.
- `LinearVelocity` under the hood — works in any game.

### Mobile
- Touch buttons: `DASH`, `JUMP`, and `✎ Edit position`.
- The `JUMP` button is an overlay on Roblox's own jump button — no second button cluttering the screen.
- It glows green when double jump is available.
- Edit mode lets you drag buttons anywhere; they turn yellow while editing.
- On PC with a touchscreen, it correctly treats you as a PC user (this was a bug in 10.0).

### PC hint panel
- Small panel in the bottom-right corner showing the controls.
- Press `Y` to hide it, `Y` again to bring it back.
- Created only on the desktop branch, so real mobile players don't get it.

### Debug menu
- Tap `Q` five times within 3 seconds → full diagnostic dump to console.
- Includes state, character, camera, input, last dash, GUI, and deduplicated errors.
- 3-minute cooldown so you don't accidentally spam it.
- Toast notification confirms when the dump is sent (or tells you how long is left on cooldown).

### Toast notifications
- Clean pop-ups in the top-right corner.
- Used for debug feedback, cooldown warnings, and anything else worth saying.
- Auto-dismiss with a progress bar.
- Capped at 3 visible at once.

### Kill old instance
- Re-running the script cleans up the previous copy first.
- Uses a token (`__ROCKET_DASH__`) plus a full GUI scan — no double dashes, no ghost GUIs.
- Old `StateChanged` and input connections are disconnected before the new ones attach.

### Error logging
- Everything runs inside `xpcall` wrappers.
- If something breaks, you get `[ROCKET DASH ERROR]` in the console with the context and a stack trace.
- Deduplicated and rate-limited, so a repeating error doesn't flood the output.

---

## Installation

1. Make sure your executor can run standard Roblox Lua scripts (no special APIs needed — no `Drawing`, no `writefile`, none of that).
2. Paste the script into your executor and run it.
3. That's it. No config files, no first-run setup, no "run this second" nonsense.

Works on PC and mobile. On a PC with a touchscreen, it correctly detects you as a PC user.

---

## Controls

### PC

| Action | Default key | Where to change |
|---|---|---|
| Dash | `Q` | `CONFIG.DashKey` |
| Double Jump | `Space` (in air) | — |
| Steer dash | `W` / `A` / `S` / `D` while dashing | — |
| Show / hide hint panel | `Y` | Keyboard handler |
| Debug dump | `Q` × 5 in 3 seconds | `CONFIG.DebugTapCount`, `CONFIG.DebugTapWindow` |

### Mobile

| Action | Button | Notes |
|---|---|---|
| Dash | `DASH` | Cooldown shown as a dark sweep |
| Double Jump | `JUMP` | Overlay on the native jump button, glows when available |
| Move buttons | `✎ Edit position` | Turns buttons yellow; drag them anywhere |

---

## Config

Everything lives in one `CONFIG` table near the top. No magic numbers scattered through the file.

```lua
local CONFIG = {
    DoubleJumpPower  = 55,      -- how hard the second jump pushes
    DashSpeed        = 150,     -- dash velocity in studs/s
    DashDuration     = 0.20,    -- how long the dash lasts
    DashCooldown     = 1.5,     -- seconds between dashes
    DashKey          = Enum.KeyCode.Q,
    DashColor        = Color3.fromRGB(100, 200, 255),
    JumpColor        = Color3.fromRGB(79, 255, 152),
    ButtonSize       = 70,
    DebugTapCount    = 5,
    DebugTapWindow   = 3.0,
    DebugCooldown    = 180,
    ...
}
