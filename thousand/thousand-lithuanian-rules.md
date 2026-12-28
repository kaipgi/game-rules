# Lithuanian Thousand (Tūkstantis) — Game Rules

Thousand (Lithuanian *Tūkstantis*, Russian: *Tysiacha / Тысяча*, Polish: *Tysiąc*) is a three-player
point-trick card game played with a 24-card pack. The goal is to be the first
player to reach a cumulative score of **1000 points**.

This document describes the **Lithuanian variant** of the game. All three
players remain active throughout, and the dealer also plays. 

---

## 1. Players and cards

- **3 active players**; the dealer also plays. Nobody sits out.
- A 24-card pack: `A K Q J 10 9` in each of the four suits
  (♥ hearts, ♦ diamonds, ♣ clubs, ♠ spades).
- Play, bidding and dealing proceed **clockwise**.

### Card values

| Rank | Points |
|------|--------|
| Ace  | 11     |
| Ten  | 10     |
| King | 4      |
| Queen| 3      |
| Jack | 2      |
| Nine | 0      |

There are **120 card points** in the pack in total. Note that the **ten ranks
above the king**; the ace is the highest card.

### Marriages (king–queen pairs)

Holding the king and queen of the same suit forms a **marriage**. A player may
declare it when he leads a trick, and it is worth bonus points:

| Marriage          | Points |
|-------------------|--------|
| King + Queen ♥    | 100    |
| King + Queen ♦    | 80     |
| King + Queen ♣    | 60     |
| King + Queen ♠    | 40     |

A marriage also **sets the trump suit** to its suit when declared.

---

## 2. Deal

1. The first dealer is chosen at random; the deal passes to the left after
   every hand.
2. Deal **one card at a time**, clockwise:
   - **7 cards** to each of the three players;
   - **3 cards face down** in the center — this is the **talon** ("pirkis").
3. The talon cards are dealt one at a time during the first three rounds,
   usually between the second and third card of each round.

Every player receives seven cards, and the declarer will also play seven after
the exchange. A hand therefore consists of **seven tricks**.

---

## 3. Bidding

- The player to the dealer's **left** bids first and **must bid at least 100**.
- Bids are multiples of **10**: `100, 110, 120, 130, …`
- Each player in turn must either:
  - **bid higher** than the current bid, or
  - **pass**.
- A player who has passed **may not re-enter** the auction.
- Bidding continues until **two players have passed**. The last remaining
  bidder becomes the **declarer** and is bound to the final bid. That final
  bid is the declarer's **contract**.

The declarer undertakes to score at least the contract amount from card points
in tricks **plus** buried-card points **plus** declared marriages.

---

## 4. Talon exchange: bury three, play seven

After the auction:

1. The declarer **exposes the three talon cards** face up for all to see and
   adds them to their hand (10 cards). In a blind hand the talon is not shown;
   see §5.
2. The declarer **buries three cards**: they are placed face down in the
   declarer's own pile, not shown to the opponents.
3. The declarer plays with the remaining **7 cards**.
4. The two opponents keep their original **7 cards** — no cards are passed to
   them.

The buried cards:

- are part of the declarer's scoring pile; their card points are added to the
  declarer's trick points when scoring;
- do not participate in play and **cannot form marriages**;

Because every player has seven cards, a hand consists of **7 tricks**.

After the exchange, the declarer may **raise the contract** to any higher
multiple of 10, or leave it unchanged. The raised amount is the contract that
will be scored. The declarer leads the first trick, and the winner of each
trick leads the next.

| Item | Lithuanian rules |
|---|---|
| Talon | declarer takes 3 cards |
| Exchange | declarer buries 3 cards in own pile |
| Cards in play | 7 per player |
| Tricks per hand | 7 |
| Buried cards | 3; points count for declarer |

### Four nines

After the declarer has buried three cards, if any player holds **all four
nines**, that player may show them and **cancel the hand**. No one scores. The
same dealer reshuffles, cuts and redeals.

---

## 5. Blind bidding (optional variation)

A player may bid **blind** — without looking at their cards.

If the blind bidder wins the auction:

- The talon is taken **without being shown** to the opponents. The declarer
  may then look at their hand and the talon privately.
- The declarer still buries three cards and plays with seven, as in §4.
- **All scores for the hand are doubled for all three players.**
  - Declarer succeeds: `+2 × contract`.
  - Declarer fails: `−2 × contract`.
  - Each opponent's normal hand score is doubled.
  - The doubling applies whether the declarer succeeds or fails.
- A forfeit in a blind hand gives each opponent **120 points** (see §8).

If the blind bidder does not win the auction, the hand is played and scored
normally, without doubling. They may look at their cards once the auction
ends.

Notes:

- If the player looks at their cards before the auction ends, the bid is no
  longer blind and the hand scores normally.
- Once the blind bidder has seen the talon, any further raise follows the
  normal rules: it must be a higher multiple of 10, and no marriage is
  required.
- Contract can't be raised after wining the talon in blind bid.

---

## 6. Play

- The **declarer leads** to the first trick.
- The **winner of each trick leads** to the next.
- **There is no trump suit until a marriage is declared.**

### Following suit

- A player **must follow suit** if able.
- Once a trump suit exists, a player who cannot follow suit **must play a
  trump** if they have one.
- A player who can neither follow suit nor trump may play **any card**.

### Winning a trick

- The highest **trump** played wins; if no trump was played, the highest card
  of the **suit led** wins.
- Remember: `A > 10 > K > Q > J > 9` within a suit.

### Announcing a marriage

A player may declare a marriage when he leads a trick, and must:

1. still hold **both** the king and queen of that suit, and
2. **lead** one of the two cards to the trick.

The suit of the declared marriage **becomes trump** and stays trump until
another marriage is declared (or until the end of the hand if none is).

Restrictions:

- A marriage cannot be declared if either card was already played — both cards
  must still be in hand at the moment of declaration.
- Trump may change several times during a hand, potentially through all four
  suits.
- Marriage values are: hearts 100, diamonds 80, clubs 60, spades 40.

### Trick piles

Each player keeps the tricks they win in a **separate pile**. Opponents
cooperate to defeat the declarer, but each scores only their **own** tricks
and marriages.

---

## 7. Scoring

At the end of the hand, each player counts their own tricks and marriages:

```
hand total = card points in own tricks + value of own declared marriages
```

The declarer also adds the points of the three buried cards:

```
declarer total = trick points + buried-card points + declared marriages
```

### Declarer

- If the declarer's total is **≥ the final contract**: add the **contract** to
  the declarer's cumulative score.
- If the declarer's total is **< the final contract**: subtract the
  **contract** from the declarer's cumulative score.

The declarer's actual card points are **not** added directly — only the
contract amount is won or lost.
Declarer must reach his contract without rounding.

### Opponents

Regardless of whether the declarer makes the contract, each opponent:

- counts their own card points plus their own declared marriages, and
- **rounds the total to the nearest 10**, with a final digit of 5 rounding down,
  then adds it to their cumulative score.

### Blind hands

In a blind hand, calculate each player's normal hand score first, then double
it:

- declarer succeeds: `+2 × contract`;
- declarer fails: `−2 × contract`;
- each opponent's hand score is doubled and then rounded.

### Winning

The first player to reach **1000 or more** cumulative points wins. The barrel
rules below modify how players approach and pass 1000.

---

## 8. Special scoring rules

### The barrel ('bačkutė')

A player's score is **frozen between 900 and 990**.

- If a players below 900 gains enough points to reach 900-990, their score is
  frozen at the level they reached and are placed **on the barrel**.
- While on the barrel, a player has **three consecutive hands** to win:
  1. If he is the declarer and fulfil a contract, hi **win the game**.
  2. If they are the declarer and **fail** the contract, the contract is
     subtracted as usual and they **fall off the barrel**.
  3. If they are **not** the declarer, their points **do not count**. On the
     first or second such hand they stay at the frozen level; on the **third** 
     consecutive hand on the barrel they are **fined 100 points** (e.g. 950 → 850) 
     and fall off.
- It is possible to win **without** being on the barrel: e.g. a player on 850
  who scores 150 or more wins directly. But player must be declarer to win.

### Forfeit (giving up)

After seeing the talon, or at any later point before the hand is scored, a
declarer who believes they cannot make the contract may declare **Forfeit**:

- The hand ends immediately; any cards already played are discarded. No trick,
  marriage, or buried-card points are scored. The hand is recorded as an
  **R**.
- Each opponent scores **60 points**; their partial trick points are not
  counted.
- In a **blind hand**, each opponent scores **120 points**; this is already
  the doubled amount and is not doubled again.
- The declarer scores nothing for the hand; their cumulative score is
  unchanged.
- Each player may use forfeit **once per game**, when they are the declarer.

---

## 9. Summary of a hand

1. Deal 7 cards each + 3 to the talon.
2. Auction starting at 100 in multiples of 10; two passes end it.
3. Declarer takes the talon (revealed, unless the bid was blind) and buries
   three cards face down.
4. Declarer plays with seven cards; opponents keep their seven.
5. Declarer may raise the contract to a higher multiple of 10.
6. Check for four nines after the declarer buries.
7. Declarer leads; seven tricks are played with follow-suit/trump obligations.
8. Marriages are declared when leading a trick. Marriages set trump.
9. Declarer scores ±contract using tricks + buried cards + marriages;
   opponents score rounded trick points + marriages to the nearest 10.
10. Double all hand scores if the auction was won blind.
11. Check for barrel and forfeit effects.
12. First to 1000 wins.

---

## 10. Example

Auction: p1 bids 100, p2 passes, p3 bids 110, p1 bids 120, p3 bids 130, p1
passes. **p3 is the declarer at 130.**

Talon: `J♦, K♦, T♣`.

p3 takes the talon and buries `J♣, K♣, T♣`, worth `2 + 4 + 10 = 16` points.
p3 plays seven tricks with the seven cards kept; p1 and p2 also play seven
cards each.

Suppose p3 declares the spade (♠) marriage on the first trick and wins tricks
worth 80 card points (the marriage is worth 40). Then:

```
p3 total = 80 (tricks) + 40 (marriage) + 16 (buried) = 136
136 ≥ 130  →  p3 scores +130
```

p1 has 15 points → rounds to 10. p2 has 9 points → rounds to 10.

Normal hand:

```
p3 +130, p1 +20, p2 +10
```

All card points are accounted for:
`16 buried + 80 p3 tricks + 15 p1 + 9 p2 = 120`.

If p3 had bid 130 blind and won:

```
p3 +260, p1 +30, p2 +20
```

If p3 had reached only 120 points in the blind hand, the result would be:

```
p3 −260
```
