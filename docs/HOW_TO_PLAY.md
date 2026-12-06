# How to Play TrashAnimal

TrashAnimal is a push-your-luck card game for **2 to 4 players**. Each turn you roll a die to collect tokens, decide when to stop, and use those tokens to draw and stash cards. Only cards in your stash score at the end, so the game is a balance between greed and playing it safe.

## Contents

- [How to Play TrashAnimal](#how-to-play-trashanimal)
  - [Contents](#contents)
  - [Object of the game](#object-of-the-game)
  - [Start a game](#start-a-game)
    - [Create a lobby (host)](#create-a-lobby-host)
    - [Join a lobby (guest)](#join-a-lobby-guest)
    - [Lobby rules](#lobby-rules)
  - [What you start with](#what-you-start-with)
  - [A turn, step by step](#a-turn-step-by-step)
    - [Roll Phase](#roll-phase)
    - [Resolve Phase](#resolve-phase)
  - [Tokens](#tokens)
    - [Token notes](#token-notes)
  - [Cards](#cards)
    - [Card notes](#card-notes)
  - [Stealing in detail](#stealing-in-detail)
  - [Scoring and winning](#scoring-and-winning)
    - [Ties within a card type](#ties-within-a-card-type)
    - [Winner tiebreakers](#winner-tiebreakers)
  - [Reading the game board](#reading-the-game-board)
    - [Game Log](#game-log)
    - [Opponent Rail](#opponent-rail)
    - [The rest of the board](#the-rest-of-the-board)
  - [Worked example](#worked-example)
  - [Beginner tips](#beginner-tips)

## Object of the game

Stash the most valuable collection of cards.

- Cards in your **hand** do not score. They are tools you can play during the game.
- Cards in your **stash** score at the end. Stashed cards are normally placed face-down, hidden from other players.
- Each card type scores by comparing how many copies you have stashed against everyone else's. The player with the most copies of a type earns the most points for that type.

The game ends when the draw deck runs out, and the player with the highest total score wins.

## Start a game

Every game begins in a lobby.

### Create a lobby (host)

1. Open the TrashAnimal web app.
2. Enter a nickname and choose **Create game**.
3. You land in the lobby as the host. Choose **Copy** next to the share link and send it to your friends.
4. When at least two players are seated, choose **Start game**. Everyone in the lobby is moved to the board.

### Join a lobby (guest)

1. Open the share link the host sent you.
2. Enter a nickname and choose **Join lobby**.
3. Wait for the host to start. The lobby updates automatically as players join.

### Lobby rules

- A game needs **2–4 players**; the host can start once at least two seats are filled.
- Nicknames must be unique within a lobby and can be up to **24 characters**.
- Only the host can start the game.
- Seats fill in join order. The host is seat 0 and takes the first turn.
- Your browser remembers your seat, so refreshing the page keeps you in the game. Clearing browser storage or switching browsers loses that seat.
- Lobbies and games are held in memory by the server. Restarting the API clears them.

## What you start with

The deck contains **52 cards**:

| Card | Copies | Main use |
|---|---:|---|
| Kitteh | 2 | Steal reaction: swap roles |
| Doggo | 2 | Steal reaction: block and draw 2 |
| Shiny | 3 | Steal a card from a stash |
| Nanners | 11 | Bust recovery: clear the bust and stop |
| MmmPie | 9 | Repeat a token during token resolution |
| Feesh | 7 | Take a card from the discard pile |
| Yum Yum | 5 | Force an opponent who stopped to roll again |
| Blammo | 13 | Bust recovery: clear the bust and reroll |

Starting hands are dealt by seat:

| Players | Seat 1 | Seat 2 | Seat 3 | Seat 4 |
|---:|---:|---:|---:|---:|
| 2 | 3 | 4 | — | — |
| 3 | 3 | 4 | 5 | — |
| 4 | 3 | 4 | 5 | 6 |


## A turn, step by step

Turns pass clockwise. Each turn has two phases: the **Roll Phase**, where you collect tokens, and the **Resolve Phase**, where you spend them. On the board, the Rolling / Resolving pill shows which phase you are in.

### Roll Phase

In the Roll Phase, you roll the die and try to collect as many different tokens as you can without rolling a duplicate.

1. **Roll the die.** The die has six faces, one for each token type: **Stash Trash**, **Double Stash**, **Double Trash**, **Bandit**, **Steal**, and **Recycle**. Each new token is added to your tray.

2. **Choose what to do next.**
   - **Roll again** to try for another token. If you roll a token already in your tray, you bust (see step 4).
   - **Play Shiny or Feesh** from your hand. Bust recovery cards are covered in step 4.
   - **Stop** to end the Roll Phase and move to the Resolve Phase. Stopping is not completely safe, because of the Yum Yum window (step 3).

3. **Survive the Yum Yum window (only after a voluntary stop).** Each opponent, in clockwise order, gets one chance to respond:
   - **Play Yum Yum** to discard it and force you to roll again. The window closes immediately, so no later opponent gets to respond, and you return to step 1.
   - **Pass.** Play continues to the next opponent.

   If every opponent passes, your stop stands and you move to the Resolve Phase. If you are forced to roll again and later stop again, a fresh Yum Yum window opens.

4. **Handle a bust.** Rolling a token already in your tray busts you. The duplicate is not added to the tray, and you cannot enter the Resolve Phase while busted. Choose one:

   | Option | Effect |
   |---|---|
   | **Nanners** | Discard a Nanners from your hand. The bust is cleared, your Roll Phase ends, and you move straight to the Resolve Phase. No Yum Yum window opens. |
   | **Blammo** | Discard a Blammo from your hand. The bust is cleared, but you must roll again; return to step 1. |
   | **Abandon** | Draw one card, keep it, then end your turn immediately. All tokens collected this turn are lost, and there is no Resolve Phase. |

   If you have neither Nanners nor Blammo (or choose not to use them), you must abandon. A forced roll from Blammo can bust you again; handle it the same way.

### Resolve Phase

Once you stop safely, or recover from a bust with Nanners, you spend the tokens in your tray.

1. **Choose a token to resolve.** You may resolve your tokens in any order. See [Tokens](#tokens) for what each one does.

2. **Follow the token through.** Some tokens ask you to make a choice or involve opponents:
   - **Stash Trash**, **Double Stash**, and **Recycle** ask you to pick cards or a replacement token.
   - **Bandit** reveals a card and gives each opponent in clockwise order a chance to respond.
   - **Steal** goes to a chosen opponent, who may pass, play Doggo, or play Kitteh.
   - **Double Trash** simply draws 2 cards.

   A token with nothing to do resolves with no effect. For example, Steal does nothing if every opponent's hand is empty, and Bandit does nothing if the draw pile is empty.

3. **Play cards during resolution (optional).** You may play **MmmPie** to repeat the token you are resolving, or the next token if you play it before choosing. You may also play **Shiny** or **Feesh** if their timing allows it. Cards gained during this turn cannot be played until your next turn.

4. **Finish the phase and end your turn.** When no tokens remain, the turn ends and play passes clockwise.

If the draw deck becomes empty at any point during the turn, finish the turn and then score. No new turn begins.

## Tokens

| Token | Effect |
|---|---|
| <img src="docs/media/tokens/stashTrash_token.webp" width="120" alt="Stash Trash token"><br>**Stash Trash** | Choose one: draw 1 card, or stash 1 card from your hand face-down. |
| <img src="docs/media/tokens/doubleStash_token.webp" width="120" alt="Double Stash token"><br>**Double Stash** | Stash up to 2 cards from your hand face-down. You may stash fewer, including none. |
| <img src="docs/media/tokens/doubleTrash_token.webp" width="120" alt="Double Trash token"><br>**Double Trash** | Draw 2 cards. |
| <img src="docs/media/tokens/bandit_token.webp" width="120" alt="Bandit token"><br>**Bandit** | Draw 1 card face-up and add it to your hand. Then each opponent in clockwise order may stash a matching card from their hand face-up. Every opponent who does lets you draw 1 more card. |
| <img src="docs/media/tokens/steal_token.webp" width="120" alt="Steal token"><br>**Steal** | Choose an opponent with at least one card in their hand and try to steal one. The victim may pass, play Doggo, or play Kitteh. See [Stealing in detail](#stealing-in-detail). |
| <img src="docs/media/tokens/recycle_token.webp" width="120" alt="Recycle token"><br>**Recycle** | Swap this token for a token type you have not collected this turn, then resolve that token later in the same token phase. You cannot recycle into another Recycle. |

### Token notes

- **Doggo and Kitteh cannot be stashed** by Stash Trash, Double Stash, or a Bandit response. They are reaction cards; keep them in hand.
- **Face-down vs face-up stash:** normal stashing is face-down and hidden. Opponents who stash a matching card during Bandit place it face-up, so everyone can see it.
- **Bandit reveals are public.** The card you draw is shown to the table before it goes to your hand, and opponents may only respond with a card of that same type.
- **Recycle shrinks as the turn goes on.** Every token type already in your tray is unavailable, including tokens created by earlier Recycle picks.
- **Steal targets hands; Shiny targets stashes.** A stolen card always goes to the thief's hand, not their stash.

## Cards

Cards in your hand give you extra options. Playing a card discards it, so a card only scores if it was already in your stash when the game ended.

| Card | When you can play it | Effect |
|---|---|---|
| <img src="docs/media/cards/shiny.webp" width="120" alt="Shiny card"><br>**Shiny** | Your turn, while rolling or resolving tokens (not while busted) | Start a steal against an opponent's stash. If the victim lets it happen, pick one card and add it to your hand. |
| <img src="docs/media/cards/feesh.webp" width="120" alt="Feesh card"><br>**Feesh** | Your turn, while rolling or resolving tokens (not while busted) | Take any one card from the discard pile and add it to your hand. |
| <img src="docs/media/cards/nanners.webp" width="120" alt="Nanners card"><br>**Nanners** | Only while busted | Clear the bust and stop safely. Your collected tokens are kept and resolved. |
| <img src="docs/media/cards/blammo.webp" width="120" alt="Blammo card"><br>**Blammo** | Only while busted | Clear the bust, but you must roll again. |
| <img src="docs/media/cards/yumYum.webp" width="120" alt="Yum Yum card"><br>**Yum Yum** | Only during an opponent's Yum Yum window | Force that opponent to roll again. |
| <img src="docs/media/cards/mmmPie.webp" width="120" alt="MmmPie card"><br>**MmmPie** | During your token phase | Resolve the token you are working on one extra time. |
| <img src="docs/media/cards/kitteh.webp" width="120" alt="Kitteh card"><br>**Kitteh** | Only when you are the victim of a steal | Swap roles: you become the thief and steal from the original thief. |
| <img src="docs/media/cards/doggo.webp" width="120" alt="Doggo card"><br>**Doggo** | Only when you are the victim of a steal | Block the steal and draw 2 cards. |

### Card notes

- **Cards gained during your own turn cannot be played until your next turn.** This covers cards you draw, pull from the discard pile with Feesh, or steal with Shiny or a Steal token. You can still stash them with a token.
- **Playing Blammo does not score it.** A Blammo that is in your stash at the end is worth 1 point; one you discard to escape a bust is not.
- **Nanners is also a scoring card.** It is worth a lot as a stashed card, but then it is not in your hand to save a bust.
- **MmmPie repeats whatever token you are resolving.** If you play it before choosing the first token, the next token you resolve happens twice. If the repeat has nothing to do, it fizzles.
- **Yum Yum only works on a voluntary stop.** It cannot interrupt a Nanners recovery or an abandoned turn.
- **Kitteh can bounce.** After a Kitteh swap, the original thief becomes the victim and gets the usual pass / Doggo / Kitteh response. Two Kitteh cards can send the steal back and forth.

## Stealing in detail

Shiny and the Steal token use the same response flow, but target different zones:

- **Shiny** steals from the victim's **stash**.
- **The Steal token** steals from the victim's **hand**.

The thief chooses a victim, then the victim chooses one of:

1. **Let it happen.** The thief picks one card from the target zone and adds it to their hand.
2. **Play Doggo.** The steal is blocked, Doggo is discarded, and the victim draws 2 cards.
3. **Play Kitteh.** Kitteh is discarded and the roles swap: the victim becomes the thief, and the original thief becomes the victim of the same steal.

When the thief picks:

- **From a hand**, every card is face-down and indistinguishable. The pick is a blind guess.
- **From a stash**, face-up cards are visible by name and face-down cards are not. The pick is still one card, but you have more information.

If the victim has no cards in the target zone, that steal cannot be started. A Steal token with no valid targets anywhere resolves with no effect.

## Scoring and winning

When the game ends, cards still in hand are discarded and do not score. Only each player's stash is counted.

For each card type, players are ranked by how many copies they have stashed. Only players with at least one copy are ranked, and only the top three distinct counts score.

| Card | 1st place | 2nd place | 3rd place |
|---|---:|---:|---:|
| Yum Yum | 4 | 2 | 0 |
| Shiny | 3 | 0 | 0 |
| Nanners | 7 | 0 | 0 |
| MmmPie | 6 | 2 | 1 |
| Feesh | 5 | 3 | 1 |
| Blammo | 1 per copy | — | — |
| Kitteh | 0 | — | — |
| Doggo | 0 | — | — |

### Ties within a card type

If players tie with the same count, each tied player receives **that place's value minus 1**, never below zero. The next distinct count still scores normally.

For example, if two players tie for the most Yum Yum:

- Both tied players score 3 points (4 − 1).
- The player with the next-highest Yum Yum count still scores 2 points for second place.
- The third distinct count still scores 0.

### Winner tiebreakers

If players are tied on total points, the winner is decided by these keys, in order:

1. Total points.
2. Most different card types in the stash.
3. Most total cards in the stash.
4. Lowest seat index.

If the deck runs out mid-turn, finish the turn before scoring. No new turn begins.

## Reading the game board

### Game Log

The **Game Log** is the running history of the game, shown on the right side of the board on desktop and tablet. Newest entries appear at the top.

- It records rolls, busts, stops, stashes, steals, token results, and turn changes.
- Entries have a player-colored dot and a timestamp so you can follow the table at a glance.
- Private information stays private: draws and hidden cards are not exposed to other players.
- On a phone in landscape, use the log button on the right edge to open the full-screen log.

### Opponent Rail

The **Opponent Rail** runs down the left side of the board and shows one tile per opponent.

- Each tile shows that opponent's hand count, stash count, and the tokens they have collected this turn.
- The animated trash bag marks whose turn it is.
- Select a tile to open the opponent detail view, including their face-up stash grouped by card type.
- On a phone in landscape, opponent tabs replace the rail.

### The rest of the board

| Area | What it shows |
|---|---|
| **Turn indicator** (top center) | Whose turn it is. On your turn, the Rolling / Resolving pill also shows whether you are still rolling or spending tokens. |
| **Token tray** (bottom center) | Your six token slots. Gold slots are active; dimmed slots have already resolved or were lost to a bust. |
| **Deck and discard** (center) | The deck badge shows how many cards remain. Select the discard pile to browse it. |
| **Hand** (bottom) | Your playable cards. Cards that cannot be played right now show the reason. |
| **Your stash** (bottom left) | Select it to inspect your face-down and face-up stashed cards. |
| **Top-right controls** | Switch between day and night themes, or enter fullscreen on touch devices. |

## Worked example

It is your turn and you have no cards stashed yet. You roll **Double Trash** and add it to your tray. You choose to keep rolling and get **Steal**. You could stop, but you roll once more and get **Double Trash** again — a duplicate, so you bust.

You have no Nanners and no Blammo in hand, so you choose **Abandon**. You draw one card, lose the Double Trash and Steal tokens, and your turn ends. Next turn you can try again.

If you had held a **Nanners**, you could have discarded it instead: the bust would clear, you would stop, and you would resolve both the Double Trash and the Steal.

## Beginner tips

- **Decide what each card is for.** A card in hand is an option; the same card in your stash is points. Commit deliberately rather than stashing everything or hoarding everything.
- **Watch the counts, not just your own score.** Scoring is relative. If an opponent is one card away from a majority, denying that card can be worth more than adding a card of your own.
- **Nanners is the biggest single scoring swing.** It is worth 7 points for the most copies, but using it as bust insurance means it never reaches your stash.
- **Kitteh and Doggo belong in hand.** They cannot be stashed, and they are your answers to Shiny and Steal.
- **Save MmmPie for a high-value token.** Repeating a Bandit, Double Trash, or Steal is usually better than repeating Stash Trash.
- **Do not forget the Yum Yum window.** A stop can be undone, so keep a Yum Yum for an opponent who stops with a full tray, and expect one when you do the same.
