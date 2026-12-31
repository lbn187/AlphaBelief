# AlphaBelief

**Superhuman AI for real-world multiplayer poker**

Boning Li · Longbo Huang

Institute for Interdisciplinary Information Sciences, Tsinghua University

[Website](https://www.alphabelief.com) · [Live match](https://www.alphabelief.com/live) · [Paper](https://www.alphabelief.com/#paper)

AlphaBelief is the first artificial intelligence to beat top professionals at multiplayer poker with varying stacks and rules. AlphaBelief uses one model trained solely by self-play on one server without human game data, computing every decision in real time at the table. Over 12,000 hands across three rule variants with stacks redrawn every hand, two top-100 professionals each faced five AlphaBelief copies and together lost an estimated **97 ± 38 milli-big-blinds per hand**.

- **Live match:** all hands broadcast continuously, in sync for every viewer, at [www.alphabelief.com/live](https://www.alphabelief.com/live).
- **Paper:** [www.alphabelief.com/#paper](https://www.alphabelief.com/#paper), arXiv version (main text and appendix).

This repository hosts the paper's figures and match videos. No source code is included.

## Match videos

Four hands from the 12,000-hand match against two GPI top-100 professionals, replayed in real time on the AlphaBelief table viewer. Hole cards are shown face up. Seats are labelled by position — SB (small blind), BB (big blind), LJ (lojack), HJ (hijack), CO (cutoff), BTN (button) — and the professional's seat is marked in gold with a `PRO` badge; the other five seats are copies of AlphaBelief. Amounts are in big blinds (bb). The right-hand panel shows the current action and the most recent actions; at the end, the winner is outlined in green and each player's net result is shown. Each hand is shown below as an inline GIF preview and as an MP4 at 1440×900 in [`videos/`](videos).

### 1. Large ante — a 414 bb pot decided on the flop

Professional 2 (BB) vs. AlphaBelief. On the flop, AlphaBelief (LJ) moves all-in for 146.51 bb, AlphaBelief (HJ) calls all-in, and Professional 2 (BB) calls 134.19 bb. AlphaBelief (HJ) wins the 413.95 bb pot with two pair, aces and jacks.

![Hand 1 — large ante](videos/hand_01_large_ante.gif)

[MP4 file](videos/hand_01_large_ante.mp4) (1440×900, 31 s)

### 2. Large ante — a river all-in call with a full house

Professional 1 (BB) vs. AlphaBelief. Professional 1 (BB) bets 83.76 bb on the river; AlphaBelief (SB) calls all-in with a full house, eights over nines, against three of a kind, eights, and wins 193.86 bb.

![Hand 2 — large ante](videos/hand_02_large_ante.gif)

[MP4 file](videos/hand_02_large_ante.mp4) (1440×900, 32 s)

### 3. Tournament ante — a flush takes a 332 bb pot

Professional 1 (SB) vs. AlphaBelief. Professional 1 (SB) bets 97.93 bb on the flop; AlphaBelief (BB) raises to 99.91 bb and AlphaBelief (BTN) calls 99.91 bb. The queen of spades on the river completes a flush, and AlphaBelief (BTN) wins the 331.75 bb pot.

![Hand 3 — tournament ante](videos/hand_03_tournament.gif)

[MP4 file](videos/hand_03_tournament.mp4) (1440×900, 23 s)

### 4. Cash game — the professional wins with a full house

Professional 2 (LJ) vs. AlphaBelief. Professional 2 (LJ) calls a 139.48 bb river bet and wins 169.03 bb with a full house, threes over twos, against three of a kind, threes.

![Hand 4 — cash game](videos/hand_04_cash.gif)

[MP4 file](videos/hand_04_cash.mp4) (1440×900, 33 s)

## Figures

### Figure 1 — Tables in the human matches and the Pluribus evaluation

![Figure 1 — Tables in the human matches and the Pluribus evaluation](figures/fig1_tables.png)

**Tables in the human matches and the Pluribus evaluation.** (A) Example human-match tables under the three rule variants. Numbers show stacks in big blinds. Chips mark the blinds, which two players post, and the antes, paid into the pot before the deal. D marks the dealer. (B) The 12,000 match tables by average stack and the difference between the largest and smallest stacks. Color gives the number of hands in each bin. The fixed Pluribus evaluation table, with 100 big blinds per player and no ante, is one point on this plane.

### Figure 2 — Two routes to superhuman poker

![Figure 2 — Two routes to superhuman poker](figures/fig2_routes.png)

**Two routes to superhuman poker.** (A) The blueprint route (Libratus, Pluribus) solves one table configuration offline into a blueprint strategy. (B) The belief route (DeepStack, ReBeL, and AlphaBelief) learns a value network that takes the table and the players' hand ranges as inputs. Both routes search in real time during play.

### Figure 3 — Training of AlphaBelief with trajectory harvesting

![Figure 3 — Training of AlphaBelief with trajectory harvesting](figures/fig3_harvest.png)

**Training of AlphaBelief with trajectory harvesting.** Each continuation solve plays two roles: it values the belief states inherited from the preceding solve, and it generates new belief states for the following solve. Circled numbers mark the eight steps. ① The solver builds the subgame from the current belief state and runs CFR. ② The value network evaluates the subgame leaves on every iteration. ③ The iterations are averaged into a strategy. ④ This average strategy is held fixed to value the inherited belief states, with the value network at the leaves. ⑤ Symmetry augmentation multiplies the resulting examples. ⑥ The examples enter the replay buffer, which retains the most recent ones. ⑦ At the selected next situation, the belief states left by every iteration are harvested and passed to the next solve as play advances there. ⑧ The value network trains on the replay buffer.

### Figure 4 — Search at the table

![Figure 4 — Search at the table](figures/fig4_search.png)

**Search at the table.** The example is a 100-big-blind cash game before the flop. The cutoff (seat before the dealer) has raised, the button (the dealer) has called, the small blind has folded, the big blind has reraised, and the cutoff is to act (top left). The small blind and big blind are the two seats to the left of the dealer, and they post the blinds. AlphaBelief solves a game tree of limited depth for this decision. Each box is a situation and shows the beliefs about the hands of the three remaining players. Gray marks hands for which the action was pruned because its estimated value is too low. The value network evaluates the positions where the tree stops.

### Figure 5 — Performance against two top-100 professionals and stack-dependent opening strategies

![Figure 5 — Performance against two top-100 professionals and stack-dependent opening strategies](figures/fig5_results.png)

**Performance against two top-100 professionals and stack-dependent opening strategies.** (A) Cumulative AIVAT-adjusted winnings of AlphaBelief in big blinds over 6,000 hands against each professional in chronological order, equal to the combined winnings of the five copies and the professional's loss. (B) Win rate in mbb/hand overall, by professional, by rule variant, and by starting stack. Pointwise bands and bars show one standard error. The dashed line marks the overall win rate. (C) Cash-game opening strategies by position after earlier folds, with 100 big blinds at every seat (top) versus 10 in the big blind and 100 elsewhere (bottom). Each 13 by 13 grid holds the 169 starting-hand types: pairs on the diagonal, suited hands in the upper-right triangle, and offsuit hands in the lower-left triangle. Each cell is colored proportionally for fold (white), call (light blue), raise (blue), and all-in (red).

## Citation

```bibtex
@misc{li2026alphabelief,
  title  = {Superhuman AI for real-world multiplayer poker},
  author = {Boning Li and Longbo Huang},
  year   = {2026},
  note   = {Manuscript}
}
```

## Contact

We are now recruiting professional players for further testing. AlphaBelief already handles nine-player games and covers tournament, bounty, and other game modes. Contact us at [li-bn22@mails.tsinghua.edu.cn](mailto:li-bn22@mails.tsinghua.edu.cn).

Website mirror: [www.alphabelief.cn](https://www.alphabelief.cn)
