# Medieval Strategy ASCII Demo

This project simulates a lightweight Age of Empires–style strategy loop with an ASCII renderer that fakes 3D terrain, shadows, and volumetric light.

## Prerequisites
- Python 3.10+

## Quick start
Run the bundled demo (two AI factions, 10 turns, ASCII render):

```bash
python main
```

## Interactive usage
To explore in a Python REPL instead of running the script:

```python
from main import MedievalStrategyGame, Renderer3D

game = MedievalStrategyGame(seed=7)
game.play(turns=10)
renderer = Renderer3D(width=120, height=42)
frame = renderer.render(game.map, game.light, annotations=game.annotations())
print("\n".join(game.logs))
print(frame)
```

Tune `turns`, `width`, `height`, or `seed` to experiment with different timelines, camera sizes, or terrain generation.
