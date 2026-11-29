# Frostclimb

A minimal, single-file vertical platformer. Climb an endless icy tower, chain multi-floor jumps into combos, and stay ahead of the rising screen.

**Play:** open `index.html` in a browser (no build step, no dependencies).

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
- The tower starts scrolling at floor 5 and speeds up every 30 seconds.
- Every 100 floors you enter a new colour zone.

Score = floor × 10 + combo points. Your best score is saved locally.
