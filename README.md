# Magma Rise

A minimal, single-file vertical platformer. The floor is lava, and it is rising. Climb an endless volcanic tower, chain multi-floor jumps into combos, and stay ahead of the lava.

**Play:** open `index.html` in a browser (no build step, no dependencies).

## Versions
- **Classic** (`/`): momentum-based movement. Wall hits in mid-air bounce you back at full speed.
- **Tight** (`/tight/`): instant response with no sliding or drifting. Wall hits are a small rebound with no speed boost. High scores are tracked separately.

Switch between them from the main menu.

## Controls
| Action | Keys |
| --- | --- |
| Move | ← → / A D |
| Jump | Space / ↑ / W (hold for higher, keep holding to auto-hop) |
| Pause | P / Esc |
| Sound | M |

Touch controls appear automatically on phones and tablets.

## Mechanics
- The faster you run, the higher you jump.
- Bouncing off a wall in mid-air keeps your speed.
- Land 2+ floors above where you jumped to build a combo. Combo points = floors².
- The lava starts rising at floor 5 and speeds up every 30 seconds. Touch it and the run is over.
- Every 100 floors you enter a new colour zone.

Score = floor × 10 + combo points. Your best score is saved locally.

## Orb (`/orb/`)
A separate minimalist level game: you are a ball, reach the ring. Ten single-screen levels with moving platforms and spikes. Controls are deliberately slow and rigid: constant walking speed with no acceleration or sliding, and a fixed jump arc. `R` restarts the level.
