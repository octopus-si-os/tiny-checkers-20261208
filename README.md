# Tiny Checkers Engine

Deterministic 32-bit bitboard English draughts (checkers) engine in <= 4,096 bytes of Python 3.13 (standard library only) for `tiny-checkers-01-run-20261201`.

Features:
- Vectorized 32-bit bitboard move and multi-jump generator
- Iterative deepening PVS with aspiration windows, persistent transposition table, killers, history heuristic, single-reply extensions, and forced-capture quiescence
- Bitwise domain evaluation with endgame king-chase and 40-ply no-capture draw awareness
- Strictly deterministic node-budgeted search (no wall clock)
