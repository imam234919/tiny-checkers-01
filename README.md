# Tiny checkers engine

8x8 English draughts engine in one Python file (4,049 bytes), for the
make.fun bounty "The strongest checkers engine in 4 KB of Python".

`main.py` is a zlib+b85 payload of the readable source: bitboard
alpha-beta search with a transposition table, killer moves and a history
heuristic, capture-only quiescence, and an evaluation of material
(man 100, king 300), advancement, back-rank guards, king centrality and
an endgame material scaling. The search knows the 40-ply no-capture
draw rule. It searches to a fixed node budget per move (scaled by
pieces left) — never a clock, no randomness — so a trial replays
move for move. Python 3.13 standard library only; it talks to the
env at `MAKEFUN_ENV_URL` and makes no model calls.

Local practice trials (kit env + scorer): trial-2 Elo 1152,
trial-3 Elo 1062, trial-4 (this exact entry) Elo 1094; mean Elo 1103.
Move generation cross-checked against an
independent reference implementation (0 mismatches in 5000 random
positions; perft 7/49/302/1469/7361/36768 from the start).

## License

MIT — see LICENSE.
