# Ebon Spirits — a mojulo demo

**Play it:** https://zombico.github.io/ebon-spirits-mojulo-demo/

A deliberate dark-fantasy action game in the God of War / Dark Souls vein, made with
[mojulo](https://github.com/zombico/mojulo). You are the Warrior, a knight in a great helm. Four of the Ebon Praetors
hold the land. Each level is one arena and one duel: step in and its Praetor comes for you.

1. **The Fallen Keep** — Svothrir, the First Praetor, in the treasury, his flail dragged sparking on the stone
2. **The Barrow** — Caillus, under the oculus of the king's tomb, his greatsword's point raising grave dust
3. **The Deep Hall** — Volgoth, in the fighting pit under its ring of braziers, spear and shield
4. **The Watchtower** — Horthval, on the lookout at dusk under the tower's bell, his warhammer breaking the floor

## Controls

| Keyboard and mouse | |
| --- | --- |
| W A S D | move in your guard (sword drawn, shield up), relative to the camera |
| F (hold) | run |
| Mouse | turn the camera |
| Left click | light attack (three cuts) |
| Right click | heavy attack: an overhead; back + heavy, a lunging thrust |
| Shift (hold) | raise the shield |
| C | lock on to a foe |
| H | drink a flask |
| Space | roll |
| I | status |
| Esc | pause |

A gamepad works too: the left stick moves, LT runs, the right stick turns the camera. Every blow and every roll spends the one stamina pool, and the shield's guard draws on it too. Three
flasks heal you; a death sends you back to the arena's door with them refilled.

## Sound

Steel and stone: every cut swings and lands by its weight, the shield blocks and parries, the foes shout, grunt and
fall, and the halls are stone underfoot. An orchestral score: each level its own piece (the keep's tension, the barrow's
sorrow, the deep hall's night, the watchtower's dusk), and the Praetor's own when his arena seals. The browser
starts the sound on your first click or key.

## Credits

Derived from the game's recipe (mojulo's credits: who made the game, read from what was recorded):

- **Creative director:** Fulgren
- **World and level, character art, gameplay, foes and bosses supervision:** Fulgren
- **mojulo studio 3.2.0:** worlds and levels; characters, props and vehicles; play modes, animation and sound; foes and
  bosses; game design and production; interface and UX; music
- **The Praetors:** Svothrir, Caillus, Volgoth, Horthval
- **Starring:** the Warrior

The roll is in the game under Credits on the title menu.

## Notes

- It needs a real GPU: it is a 3D game in the browser (three.js), loading about 30 MB per level.
- Everything here is generated from the recipes under `recipe/`: see [EXPORT.md](EXPORT.md).
- A work in progress: the Praetors' arenas and moves are new; feedback welcome.
