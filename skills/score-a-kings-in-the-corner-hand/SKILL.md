---
name: score-a-kings-in-the-corner-hand
description: Scores a finished hand of the traditional card game Kings in the Corner by the score rule in Deckwren's own rules text, from the cards left in each player's hand, and says who won the hand. Use when someone asks to score my Kings in the Corner hand, who won the hand, or the running totals when their table plays to 25 or 50.
---

# Score my Kings in the Corner hand

This skill works only through the Deckwren connector that comes with this plugin. Its tools are
`kings_in_the_corner_rules` and `kings_in_the_corner_moves`. This skill uses `kings_in_the_corner_rules`, which needs
no sign-in and only reads the rules text of Deckwren's version of the game.

## 1. Read the score rule

Call `kings_in_the_corner_rules` with `part` `score`. If the table plays several hands to a target, call it again with
`part` `house`, which holds that house rule. Count only by the rules the tool returns, never from memory, and quote each
rule you use by its number, as the tool wrote it.

## 2. Ask for the hands

For each player, ask for the cards still in their hand when the hand ended. A player who went out has none. Each card
as its rank then its suit's first letter is enough (KH, 7S, 10D); only a card's rank changes its score. If a card is
unclear, ask; never guess a card the person did not name.

## 3. Count

Show the count as one table: player, the cards left, each card's score by the rule, the player's total. Then name the
winner, the lowest total, and a tie as the score rule says.

When the table plays to a target, add this hand to each player's total so far (ask for those totals; this skill keeps
nothing between chats), and say whether anyone reached the target and who has the lowest total.

End with the link the tool's answer gives.

## What this skill does not do

It counts only the cards the person gives and keeps no totals of its own. It sends nothing anywhere except through the
Deckwren connector's tool named above.
