# Wyldspire

A creature card battler set on floating isles. One HTML file, no install, no accounts, no purchases, no timers.

Version 1.0

**[Play it here](https://joelal447.github.io/wyldspire/)** or read the [printable handbook](Wyldspire%20Handbook.pdf).

## Ways to play
- **Adventure:** nine computer rivals on a map, from gentle to clever.
- **Quick battle:** pick the computer's deck and how clever it is.
- **Play together:** one laptop makes a room, the other types the 4-character code. Battle or trade cards.

## Rules in short
- 40-card decks, up to 3 copies of each card, any number of Sparks.
- One active creature, up to 5 on the bench.
- Each turn: draw, attach one Spark, evolve, play helper cards (one Ally a turn), use powers, retreat once, then attack.
- Knock out creatures to take Star Shards. The first player to take 4 wins. Mythic creatures are worth 2.
- Weak spots add 30 damage: Tide > Ember > Forge > Gloom > Grove > Volt > Tide.

## Cards
81 cards: 42 creatures, 33 helpers and 6 Sparks. All creatures, characters and art are original and drawn in code.

## Saving
- Progress is saved in the browser on each device. Settings has a backup file to download and load.
- Add `?slot=2` to the address for a second player on the same computer.
- Battles are saved after every move, including two-player ones.

## Two-player connection
- Uses PeerJS (MIT licence), included in the file. Its free public server introduces the two laptops, then they talk directly.
- Both laptops need internet access and the same version of the game.
- If the link drops, both sides reconnect. If a page is closed, open Play together and choose Reopen or Rejoin.

## Hosting
Put `index.html` in a GitHub repository and turn on GitHub Pages for the main branch.
