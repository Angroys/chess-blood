# chess-blood: a port of the Python library chess in Blood

chess-blood is an independent port of part of the Python library [chess](https://github.com/niklasf/python-chess) 2.1.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: the rules of chess: legal moves, check and checkmate. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/algorithms.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Board` from a FEN with `legal_moves`, `push`, `push_uci`, `fen`, `is_check`, `is_checkmate` and `is_stalemate`

**Limits:** No SAN, PGN, engines, opening books, Chess960 or variants, no `pop` and no draw rules. `push` accepts only legal moves, and a side may have only one king. `perft` is an extra; the original needs a loop in Python for it.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/chess-blood.git
cd chess-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("chess")
```

## Tests

4 tests in Blood, and 3111 cases with the same result as the original. The port refused 2 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Legal moves of 120 positions | 5.87 | 2.19 | 2.7 times faster |
| Play a game of 80 moves | 1.17 | 0.305 | 3.8 times faster |
| Count the 2,039 positions after two moves | 3.03 | 0.0308 | 98 times faster |
| Read one FEN | 0.0667 | 0.00468 | 14 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can chess-blood replace the Python library chess?

Only for the part it covers: `Board` from a FEN with `legal_moves`, `push`, `push_uci`, `fen`, `is_check`, `is_checkmate` and `is_stalemate`. No SAN, PGN, engines, opening books, Chess960 or variants, no `pop` and no draw rules. `push` accepts only legal moves, and a side may have only one king. `perft` is an extra; the original needs a loop in Python for it. For input it does not cover it stops with an error. You build it yourself, and importing chess still loads the original.

### Is chess-blood faster than chess?

In the main task (Legal moves of 120 positions) this project measured 5.87 ms for the original and 2.19 ms for the Blood version, which is 2.7 times faster. No measured task was slower.

### Does chess-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under GPL-3.0-or-later, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
