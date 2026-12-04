# Tiny Checkers engine

Bitboard alpha-beta checkers engine in one `main.py` (<=4,096 bytes):
iterative deepening with a fixed node budget, transposition table,
killer/history move ordering, capture quiescence, incremental
material + piece-square evaluation.
Plays the env at `MAKEFUN_ENV_URL`; deterministic (no clock, no
unseeded randomness), so a replay plays the same moves.
