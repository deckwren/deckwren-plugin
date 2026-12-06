---
name: kings-in-the-corner-rules
description: Answers questions about the rules of the traditional card game Kings in the Corner from Deckwren's own rules text, and lists every move the rules allow on a table the person describes, worked out by Deckwren's game engine. Use when someone asks how to play Kings in the Corner, what a rule means, whether a move is allowed, or what they can play on their turn.
---

# The rules of Kings in the Corner

This skill works only through the Deckwren connector that comes with this plugin. Its tools are
`kings_in_the_corner_rules` and `kings_in_the_corner_moves`. Neither needs a sign-in, and both only read: the rules
text and the game engine of Deckwren's version of the game.

## A question about the rules

Call `kings_in_the_corner_rules` once. For a question about one part of the game, give `part`: `table` (the deal),
`turn` (the moves), `end` (the end of a turn and of a hand), `score` or `house` (the house rules). For the whole game,
leave `part` out.

Answer from the tool's text only:

- Quote the rule that settles the question by its number, as the tool wrote it (for example "Rule 5: …").
- Tables often play Kings in the Corner a little differently. When the question is one of those, say which house rule
  the tool's text names for it, and that a table agrees on its house rules before the deal.
- If the rules text does not answer the question, say so. Never make up a rule.

End with the link the tool's answer gives.

## What can I play?

When the person describes their table, call `kings_in_the_corner_moves` with:

- `hand`: the cards in their hand, each as its rank then its suit's first letter (7H, 10S, KD, AC), or as they wrote
  them (7♥, "7 of hearts");
- `piles`: each pile on the table by its place, `north`, `east`, `south`, `west` (the four sides) and `northeast`,
  `southeast`, `southwest`, `northwest` (the four corners), each listed from the first card laid to the top card. Leave
  out an empty pile;
- `kings_at_once`: true only when the table plays the house rule Kings at once.

If a card or a pile's order is unclear, ask before the call; never guess a card the person did not name. Give the moves
as the tool lists them, and the rule its answer quotes. If the tool refuses the table (a card that is not a card, or
one card named twice), give its answer as it is written and ask the person to check that card.

## What this skill does not do

It does not play a hand for the person, read anyone's cards but the ones they type, or keep anything between chats. It
sends nothing anywhere except through the Deckwren connector's tools named above.
