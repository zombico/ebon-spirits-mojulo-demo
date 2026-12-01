# Ebon Spirits — a mojulo demo

**Play it:** https://zombico.github.io/ebon-spirits-mojulo-demo/

A deliberate dark-fantasy action game in the God of War / Dark Souls vein, made with
[mojulo](https://github.com/zombico/mojulo). You are the Warrior, a knight in a great helm. Three of the Ebon Praetors
hold the land; each waits at the end of its level, past its rooms of orcs, archers and wights and a shrine to rest at.
Walk the rooms in any order: a room passed by never keeps its Praetor away.

1. **The Fallen Keep** — Svothrir, the First Praetor, in the treasury, his flail dragged sparking on the stone
2. **The Barrow** — Caillus, under the oculus of the king's tomb, his greatsword's point raising grave dust
3. **The Deep Hall** — Volgoth, in the fighting pit under its ring of braziers, spear and shield

## Controls

| Keyboard and mouse | |
| --- | --- |
| W / S | run forward and back |
| A / D | turn |
| Z (hold) | walk |
| Left click | light attack (three cuts) |
| Right click | heavy attack: an overhead; back + heavy, a lunging thrust |
| Shift (hold) | raise the shield |
| C | lock on to a foe |
| H | drink a flask |
| Space | roll |
| I | status |
| Esc | pause |

A gamepad works too. Every blow and every roll spends the one stamina pool, and the shield's guard draws on it too. A shrine refills
your health and your flasks, and a death sends you back to the last one.

## Sound

Steel and stone: every cut swings and lands by its weight, the shield blocks and parries, the foes shout, grunt and
fall, and the halls are stone underfoot. An orchestral score: each level its own piece (the keep's tension, the barrow's
sorrow, the deep hall's night), the battle when a room seals, and the Praetor's own when his arena does. The browser
starts the sound on your first click or key.

## Notes

- It needs a real GPU: it is a 3D game in the browser (three.js), loading about 30 MB per level.
- Everything here is generated from the recipes under `recipe/`: see [EXPORT.md](EXPORT.md).
- A work in progress: the Praetors' arenas and moves are new; feedback welcome.
