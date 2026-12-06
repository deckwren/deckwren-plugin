# Deckwren

Two skills for [Deckwren](https://deckwren.com)'s version of the traditional card game Kings in the Corner, answered
from Deckwren's own rules text and game engine:

- **The rules of Kings in the Corner**: any rule, quoted by its number, and every move the rules allow on a table you
  describe.
- **Score my Kings in the Corner hand**: a finished hand counted by the game's score rule, and the running totals when
  your table plays to 25 or 50.

Try: "How do you score Kings in the Corner?", "I hold the 7 of hearts and the king of spades, and north shows the 8 of
clubs: what can I play?", "Score our hand: I have KH and 3C left, the other player has 9D."

## What it runs, sends and fetches

The plugin is the two skills and a reference to Deckwren's connector, `https://deckwren.com/mcp`. Nothing else runs
and nothing is sent anywhere else. The skills use the connector's two tools:

- `kings_in_the_corner_rules`: the rules as Deckwren's game plays them, in full or one `part` (`table`, `turn`, `end`,
  `score` or `house`).
- `kings_in_the_corner_moves`: every move the rules allow on a table you describe (your `hand` and the `piles`), worked
  out by Deckwren's game engine.

Both only read. There is no sign-in and no account. The connector keeps one line per call and never writes down your
question, your cards or your address (https://deckwren.com/privacy/).

## Install in Claude Code

```
/plugin marketplace add deckwren/deckwren-plugin
/plugin install deckwren@deckwren
```

Help: hello@deckwren.com · https://deckwren.com/contact/ · Privacy: https://deckwren.com/privacy/ · Terms:
https://deckwren.com/terms/

Deckwren is not affiliated with or endorsed by Goliath, which sells a Kings in the Corner board game.
