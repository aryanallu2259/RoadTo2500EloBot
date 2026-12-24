# RoadTo2500EloBot

A chess engine written from scratch in C++, aiming for 2000 Elo and pushing toward 2500.
This repository documents my journey — every commit, decision, and milestone — as I learn C++ and chess programming from the ground up.

**No AI-generated code. Every line is written by me.**

## About this project

I'm a first-year data science student at Purdue, and this is my self-directed deep dive into low-level systems programming and algorithmic game AI. I'm using it to learn C++ from scratch and to understand chess engine internals — bitboards, alpha-beta search, transposition tables, SPRT testing, and eventually NNUE — by implementing every piece myself.

The repo is public so the full journey is visible: the early mistakes, the refactors, the Elo gains, the commits where things finally click.

## Status

🚧 Phase 0 — Learning C++ and setting up the toolchain.

## Goals

- Reach ~2000 Elo playing strength
- Push toward 2500 Elo with NNUE evaluation
- Deploy as a Lichess bot

## Design decisions

- **Language:** C++ for performance
- **Board representation:** TBD (bitboards vs mailbox)
- **Protocol:** UCI
- **Testing:** SPRT via fast-chess from day one of Phase 3

## Roadmap

| Phase | Focus | Target |
|---|---|---|
| 0 | Learn C++ | Dec 2026 – Jan 2027 |
| 1 | Board + move gen + perft | Jan – Apr 2027 |
| 2 | Eval + alpha-beta + UCI | Apr – Jun 2027 |
| 3a | SPRT testing harness | Jun 2027 |
| 3b | Push to 2000 Elo | Jun – Oct 2027 |
| 4+ | Toward 2500 (NNUE, tuning) | Late 2027+ |

## What I'm learning along the way

- Modern C++ (pointers, RAII, STL, bitwise operations)
- Git and GitHub workflow
- CMake build system
- Debuggers and sanitizers (gdb, ASan, UBSan)
- UCI protocol
- Statistical testing (SPRT)
- Performance profiling
- Reading and understanding open-source engines (Stockfish, Ethereal, Rustic)

## Build

_TBD — build instructions will be added once Phase 2 is underway._

## License

MIT — see [LICENSE](LICENSE).
