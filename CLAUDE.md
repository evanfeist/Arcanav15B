# Arcana

Evan's 2-player strategy card game, and the web app for it that he plays from his phone's Home Screen. This repo (evanfeist/Arcanav15B) holds the app: `index.html`, `sw.js`, `manifest.webmanifest` and the `cards` folder of card images.

The full rules below are Rules v1.3 (December 2026). Treat every rule as decided: ask Evan before changing any of them. The rulebook is the source of truth if this file and it ever disagree: https://claude.ai/artifact/DtzoqWhzqs9gr5wkvVmN3C

## Cards and setup
- Two tarot decks with the 22 Major Arcana removed from each, and 4 of the 8 Pages removed (one Page per suit kept): **108 cards**. Every other card appears twice.
- Suits: Wands, Cups, Swords, Pentacles.
- Ranks, low to high: Ace (1), 2–10, Knight (11), Queen (12), King (13). Knights, Queens and Kings are **court cards**.
- **Pages are jokers:** no rank, no suit, and not court cards.
- **Setup:** shuffle all 108 into one face-down draw pile. Deal 9 to each player; each keeps 7 and discards 2 face up, starting the discard pile. Turn the top 3 cards of the draw pile face up beside it: **the market**.

## A turn
Do exactly one thing, then draw 2.
1. **Choose one:**
   - **Construct:** play a Pair, Set or Run from your hand and score it. It stays on the table in front of you.
   - **Add on:** add 1 or 2 cards from your hand to one of your own Constructs and score the difference.
   - **Action:** play a 6, 7 or 9 for its effect.
   - **Sigil:** play a Knight, Queen or King for its effect.
   - **Cycle:** discard 1 or 2 cards and draw that many. No points. Cycling 0 cards is a pass.
2. **Draw 2 cards,** one at a time, each from the market, the top card of the discard pile, or the draw pile. Refill the market from the draw pile right away after taking from it.
3. **Hand limit 8:** discard down to 8 if over. (Evan rejected switching to draw-at-start-of-turn.)

A card does one job each time it's played. Aces, 6s, 7s, 9s and court cards can go into Constructs instead. The discard pile is face up and anyone may look through it, but the draw step can take only its top card. Card powers that draw (6, 7, Queen) always draw from the draw pile, never the market. There is **no discard bonus** (it was removed).

## Constructs and scoring
Constructs score by shape, not by the ranks in them.

| Construct | What it is | Points |
|---|---|---|
| Pair | 2 of a rank, different suits | 1 |
| True Pair | 2 identical cards | 5 + suit bonus |
| Set of 3 | 3 of a rank | 7 |
| Run of 3 | 3 in a row, one suit | 8 + suit bonus |
| Run of 4 | 4 in a row, one suit | 13 + suit bonus |
| Set of 4 | 4 of a rank | 16 |
| Run of 5+ | 5+ in a row, one suit | 18, +5 per card past 5, + suit bonus |
| Set of 4, all four suits | one of each suit | 20 |
| Set of 5+ | 5+ of a rank | 20 |

- **Court bonus:** +1 for each Knight, Queen or King in the Construct.
- **Runs:** the Ace is low (A-2-3) or high (Q-K-A), never both. No wrapping: K-A-2 is not a run.
- **Suit bonuses** come only from True Pairs and Runs that use no Pages.
- Example: 5-6-7 of Cups = Run of 3 (8) + Cups bonus (+3) = 11.

## Adding on
- Constructs stay on the table for the rest of the game. Only the player who made a Construct can add to it.
- Score the difference between the Construct's value before and after. A Construct built over several turns ends up worth the same as if played at once.
- It must stay a legal shape and score more: a Set takes more of its rank; a Run takes the next card in its suit at either end; a Pair or True Pair can grow into a Set.
- Court bonus and Pages count as usual (an added court card +1, an added Page −2).
- No suit bonus for adding on: it fires only when a Construct is first played.
- Page-only plays can't be added to.
- Examples: Set of 3 Sevens (7) + a fourth Seven = Set of 4 (16), score 9. 5-6-7 of Cups + 8 of Cups = Run of 4 (13 vs 8), score 5.

## Pages
- A Page stands in for any card in a Set or Run of 3 or more: in a Set, or anywhere in a Run (filling a gap or extending either end).
- −2 points for each Page used. No suit bonus on a Construct with a Page. A Page can't make a Pair or True Pair.
- **Page-only plays:** 2 Pages score 6; 3 Pages score 10 and you draw 3; all 4 Pages score 20. (Evan chose to keep these.)

## Suit bonuses
A True Pair or Run with no Pages triggers its suit's bonus right after scoring.

| Suit | Bonus |
|---|---|
| Wands | Take one more action now, without drawing for it. A bonus action can't earn another. |
| Cups | +3 points |
| Swords | Steal 1 random card from the opponent. An Ace blocks it. |
| Pentacles | Take 2 points from the opponent. An Ace blocks it. |

## Action cards and Aces
Play one Action card, resolve it, then discard it.

| Card | Effect |
|---|---|
| 6 — Draw | Draw 3 cards. |
| 7 — Steal | Look at the opponent's hand and take 1 card of your choice; then the player of the 7 draws 1 from the draw pile. An Ace blocks it. |
| 9 — Salvage | Take any 1 card from the discard pile. Can't be blocked. |

**Aces block attacks:** when the opponent plays a 7 or triggers a Swords or Pentacles bonus, you may discard an Ace to cancel it. A blocked 7 is still used up, and its player doesn't draw.

## Sigils
Play one court card alone for its power, then discard it. Sigils can't be blocked.

| Sigil | Power |
|---|---|
| Knight | +2 points |
| Queen | +1 point; look at the top 3 of the draw pile, keep 2, put the third on the bottom |
| King | +4 points |

## Ending the game
- The first player to reach **80 points** triggers the end. If the first player reaches 80, the second player gets one last turn. Highest score wins.
- Ties: fewer cards in hand wins; still tied, it's a shared win.
- Empty draw pile: shuffle the discard pile into a new draw pile, once per game. If it runs out again, the game ends after that round.
- About 13 turns each. Quicker game: play to 60.

## On hold
- The Major Arcana expansion is on the back burner. Don't add it unless Evan asks.

## Card images
- Rider-Waite art (the 1909 deck, public domain in the US) with the v1.3 power labels on gold-edged dark bands: 6 DRAW 3, 7 STEAL, 9 SALVAGE, Ace BLOCK, Knight +2 POINTS, Queen +1 POINT · look 3, keep 2, King +4 POINTS, Page JOKER · −2 points. The 2–5, 8 and 10 have no label.
- Images are `.webp` files in `cards/`, plus `back.png` and `social-card.png`.

## App requirements
- **Hidden hands:** a player must never see the opponent's hand.
- The **Construct, Sigil, Action** and **Add on** buttons must all work, on desktop and on the phone layout.
- The app shows a Draw area (market, top discard, draw pile), each player's Constructs on the table, a rules drawer and a tutorial.
- An Expert AI opponent uses parameters tuned by self-play simulation for v1.3. The simulator is not in this repo; retuning after a rules change needs a new one.

## Releasing an update
- Home Screen web app with a service worker: **every release must change `CACHE_NAME` in `sw.js`**, or phones keep loading the old cached copy (the v1.3 app release used `arcana-v13c`).
- When the saved-game shape changes, bump `SAVE_KEY` (`arcana_state_v13`) and the tutorial key (`arcana_tutorial_seen_v13`). Older saved games won't carry over.
- Keep the rules drawer and tutorial in step with the rules above.

## Testing
- Before calling a change done, run many automated AI-vs-AI games in a headless browser (for example Playwright): no errors, every game finishes, and **all 108 cards always accounted for**.
- Check the phone layout at about 390 px wide: hand, buttons and power labels readable.
- Use Git: one commit per change, with a clear message.

## Related documents (claude.ai)
- Rules v1.3: https://claude.ai/artifact/DtzoqWhzqs9gr5wkvVmN3C
- Playtest report: https://claude.ai/artifact/LocYCXjzyoS4ekmqaacJRx
- Cheat sheet and score pad: https://claude.ai/artifact/VcUW8kuUbsCGHw9h9xPNi4
- Simulated playtest report (Dec 2026): https://claude.ai/artifact/832HSYJddniViK2uhk5g8a
- Playtest kit for real players: https://claude.ai/artifact/JH2CE8KUDPiqfPozHc1SQj
- Sell sheet (Letter): https://claude.ai/artifact/Pv8ADpzYL3mkdydKtt1w3V

## Launch materials
- `about/` is the public landing page (rules, videos, mockups, publisher info). It is separate from the app: editing it needs no `CACHE_NAME` bump. Keep its rules section in step with the rulebook.
- "Arcana" is a working title (the name is taken by a 2009 card game). Evan has not picked a new one yet.
