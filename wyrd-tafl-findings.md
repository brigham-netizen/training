# Wyrd Tafl balance findings

**Bottom line:** Under current rules defenders win 85.5% of bot-vs-bot games and attackers win 0.2%. The cause is the King winning the race to a corner, not morale and not the attacker Gothi. The best setup tested raises attacker wins to 37%: four Jarls at the front of their troops, an unarmed King, and the King taken by 2 attackers when he is off the throne.

Dashboard: https://claude.ai/artifact/6zbLaLiAZUW8ih9sSJbBh3
Simulated 2026-12-21. 7,500 games across 15 rule sets.

---

## 1. Method

- **Engine.** I used the live rules files served at `tafl.brighamredd.com/js/engine.js` and `bot.js`. Each variant changes one or two lines of `engine.js`.
- **Players.** The same "plain-spoken" bot plays both sides of every game, with real dice. It looks one move ahead and checks the opponent's worst reply.
- **Draw.** A game with no result by ply 400 (200 moves a side) counts as a draw.
- **Game counts.** Current rules, the attacker-Gothi variant and the plain-Tafl control ran 1,000 games each. Every lever test ran 500.
- **Main limit.** Attacking in Tafl takes long-range planning (closing off the corners), and this bot doesn't do that. Even in plain Hnefatafl it wins only **0.1%** as attacker. **Compare variants to each other rather than reading raw win rates as what humans would get.** A setup that gives this bot 30%+ as attacker could favour the attacker with human players.

---

## 2. Current rules (1,000 games)

| Result | Count | % |
|---|---|---|
| Defender win (all by King escape) | 855 | 85.5% |
| Attacker win (King surrounded) | 2 | 0.2% |
| Draw (400-ply cap) | 143 | 14.3% |

**Game shape**
- **King escapes come early.** The median escape is at ply 37, about 18 attacker moves. 69% of escapes happen before ply 50.
- **Captures are rare.** 38% of games end with no captures, and the average is 1.6 per game.

Escapes by game length:

| Plies | 0–24 | 25–49 | 50–74 | 75–99 | 100–124 | 125–149 | 150–174 | 175–199 | 200+ |
|---|---|---|---|---|---|---|---|---|---|
| Escapes | 220 | 366 | 122 | 62 | 30 | 14 | 11 | 10 | 20 |

### Kill types (1,639 captures)

"Anvil" means the piece on the far side of the trap.

| Kill type | Count |
|---|---|
| Defender trap, **King as anvil** | **652** |
| Defender trap, Warrior anvil | 411 |
| Attacker trap, Warrior anvil | 365 |
| Defender trap, Huscarl anvil | 100 |
| Defender throne trap | 43 |
| Defender corner trap | 33 |
| Attacker trap, Huscarl anvil | 18 |
| Attacker trap, Jarl anvil | 12 |
| Defender bloodlust friendly fire | 3 |
| Attacker surrounds King | 2 |

- **Who kills:** attackers made 397 captures and defenders made 1,242.
- **The King is in 63% of defender kills,** either as the anvil or as the piece that moves in. Kings never roll for feelings, so he kills with no risk.
- **Who dies:**
  - Attackers: 1,195 Warriors, 30 Huscarls, 8 Jarls, 6 Gothi.
  - Defenders: 334 Warriors, 47 Huscarls, 17 Gothi, 2 Kings.
  - Attackers lose 3.6× as many pieces as defenders.

### Feelings, shame and conversion

| Event | Attacker side | Defender side |
|---|---|---|
| Enemy shamed into guilt by this side's Gothi | 2,148 | 1,518 |
| Enemy shamed from guilt to devastated by this side's Gothi | 629 | 505 |
| Enemy pieces converted by this side | 521 | 475 |
| Rallied by own Jarl / King | 1,013 | **1,888** |
| Self-capture after being devastated too long | **57** | 8 |
| Absolved by own Gothi | 11 | 33 |
| Huscarl free first kills | 28 | 231 |

- **Conversions (996) happen almost as often as kills (1,639),** and attackers convert slightly more.
- **Dice rolls:**
  - Defenders: 251 unaffected, 252 guilt, 116 devastated, 116 berserk.
  - Attackers: 97 unaffected, 114 guilt, 68 devastated, 48 berserk.

### What the data points at

1. **The King runs before the net closes.** Attackers lose the race to block the corners rather than the fights.
2. **Rally favours defenders 1.9 to 1.** Defenders crowd around the King. The single Jarl starts on one edge and can't reach most of the attackers.
3. **Attackers die by their own grief:** 57 self-captures vs 8 for defenders, because no Jarl or Gothi is nearby to save them.
4. **The King is a free weapon.** He is in 63% of defender kills and never rolls.

---

## 3. Your hypothesis: attacker Gothi in traps (1,000 games)

The test let attacker Gothi count as capable fighters: they can move in to capture, act as the anvil, and help surround the King.

| Rules | Attacker | Defender | Draw |
|---|---|---|---|
| Current | 0.2% | 85.5% | 14.3% |
| Attacker Gothi can trap | 0.3% | 74.9% | 24.8% |

- **It barely moves attacker wins: 2 became 3.** Attacker Gothi made 33 kills across 1,000 games: 16 as the anvil and 17 by moving in.
- **About 10% of games moved from defender wins to draws.** It isn't the main problem.

## 4. Control: plain Hnefatafl (1,000 games)

This run turned off feelings, dice, shame and conversion, and let every piece capture.

| Rules | Attacker | Defender | Draw |
|---|---|---|---|
| Plain Tafl | 0.1% | 68.0% | 31.9% |
| Wyrd Tafl, current | 0.2% | 85.5% | 14.3% |

- **The bot can't win as attacker even in plain Tafl.**
- **The feelings layer adds about 17 points of defender wins,** mostly by turning draws into King escapes.

---

## 5. Balance levers (500 games each)

| Setup | Attacker | Defender | Draw | Median escape ply |
|---|---|---|---|---|
| Current rules (1,000 games) | 0.2% | 85.5% | 14.3% | 37 |
| 4 Jarls (middle of each edge) | 0.0% | 84.4% | 15.6% | 35 |
| Jarl rallies within 2 squares | 0.6% | 81.4% | 18.0% | 37 |
| 4 Jarls + rally within 2 | 0.8% | 80.0% | 19.2% | 37 |
| King moves 3 squares max | 0.6% | 87.2% | 12.2% | 45 |
| 4 Jarls at the front | 0.2% | 78.8% | 21.0% | 41 |
| 4 Jarls, diagonal movement | 1.0% | 87.8% | 11.2% | 37 |
| Unarmed King | 4.2% | 87.8% | 8.0% | 37 |
| 4 Jarls + unarmed King | 4.8% | 81.2% | 14.0% | 43 |
| King taken by 2 attackers off-throne | 8.8% | 76.0% | 15.2% | 37 |
| **The three** (4 Jarls + unarmed King + King taken by 2) | 26.6% | 67.2% | 6.2% | 35 |
| The three + front + diagonal | 17.2% | 76.6% | 6.2% | 37 |
| The three + diagonal | 25.0% | 70.6% | 4.4% | 33 |
| **The three + front Jarls** | **37.0%** | **54.0%** | 9.0% | 35 |

### Definitions
- **4 Jarls:** one Jarl on the middle square of each edge. It replaces the Warrior there.
- **4 Jarls at the front:** the four Jarls stand on the single square that sticks out from each edge group toward the centre: b6, j6, f2 and f10, where `coord()` puts a1 at bottom-left. The Gothi and Huscarls that started there move to the edge middles instead.
- **Diagonal Jarls:** Jarls slide diagonally like a bishop. They still capture in straight lines.
- **Unarmed King:** the King can't capture and can't be the anvil in a trap.
- **King taken by 2:** when the King is off the throne and not on one of its four neighbouring squares, two attackers on opposite sides capture him. On or next to the throne he still needs four.
- **King moves 3 squares max:** the King slides at most 3 squares.

### What each lever does
- **4 Jarls fixes morale but not the race.** Attacker rallies go from 1.0 to 4.6 per game and grief self-captures drop about 80%, but win rates stay flat because the King still escapes around ply 35.
- **Jarl rally within 2 squares has the same problem.** It helps morale and does nothing about the race.
- **King moves 3 squares max backfired.** Escapes slowed, but the King stayed home and kept helping trap, and defender kills rose to 1.9 per game.
- **Unarmed King makes kills even** (0.78 attacker vs 0.77 defender per game) and gives attackers 4.2%.
- **King taken by 2 off-throne is the strongest single change,** at 8.8%.
- **Front Jarls:**
  - **On their own** they turn defender wins into draws. They slow the King (median escape ply 41 instead of 35), but attackers still can't finish him.
  - **Combined with the three** they are the best result tested. A Jarl that never rolls for feelings, standing in the King's path, makes the 2-attacker capture easier to set up.
  - **Cost:** Jarls die about 3× as often (0.09 per game vs 0.03).
- **Diagonal Jarls:**
  - **On their own** they change little.
  - **Inside the combo they hurt:** 25% with diagonal alone, 17% paired with front Jarls.
  - **Likely cause (not tested):** a diagonal Jarl can't slide straight along a row or column to finish a trap or block the King's path.

---

## 6. Recommendation

**Rules to table-test:**
1. Four Jarls, each at the front of its edge group. They keep orthogonal movement.
2. The King is unarmed.
3. The King is taken by 2 attackers when he is off the throne and not next to it. On or next to the throne he still needs 4.

This bot wins 0.1% as attacker in plain Tafl and got 37% under these rules. With human players it could tip toward the attacker.

**If attackers start winning too much:** let the King capture again first. That change alone was worth about 4 points.

**Still open:**
- **A 1,000-game confirmation run of this setup.** All the lever results above come from 500-game runs.
- **The pair of 4 front Jarls + King taken by 2,** with the King keeping his ability to capture. This wasn't tested.
- **A stronger attacker bot.** It would give win rates closer to what human players would see.
