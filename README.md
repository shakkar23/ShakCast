# ShakCast

A command-line word-search solver for Discord's SpellCast. It searches a manually entered 5x5 board using a dictionary trie, letter and word bonuses, and a configurable letter-swap budget. It prints word paths and scores; board entry is through local text files.

## Build

Use a recent C++23 compiler and standard library with `std::format` and ranges support.

```sh
g++ -std=c++23 -O3 -march=native main.cpp -o shakcast
```

Alternatively, the included build runner compiles and launches the solver:

```sh
g++ -std=c++23 nob.cpp -o nob
./nob release
```

Any argument selects its optimized build (`main`); no argument selects a sanitizer-enabled debug build (`debug_main`). The runner uses Unix-style flags and launch paths.

## Input files

Run from a working directory containing all four files:

| File | Contents |
| --- | --- |
| `wordlist.txt` | Dictionary words separated by whitespace; use lowercase ASCII letters |
| `board.txt` | Five rows of five space-separated tile tokens |
| `swaps.txt` | An integer swap budget, such as `2` |
| `eco.txt` | `0` for word-score mode or `1` for gem-priority mode |

The repository includes sample board and swap files. Supply your own dictionary and create `eco.txt` before running; it is required by the current parser.

A tile token starts with its lowercase letter and can have these suffixes:

| Suffix | Meaning | Example |
| --- | --- | --- |
| `l` | Double letter | `hl` |
| `t` | Triple letter | `at` |
| `w` | Double word | `aw` |
| `i` | Ice tile marker | `si` |
| `g` | Gem | `eg` |

For example:

```text
e b m y z
x w y w e
u f w r u
i a s hl k
w r x w aw
```

## Run

```sh
./shakcast
```

The program reads the files from the current directory, searches neighboring tiles without reusing a cell, and prints the selected paths, maximum word score, gem score, and timing information. Swaps allow a tile's letter to be replaced during the search.

For a dictionary, the original project suggests [Aspell word lists](http://app.aspell.net/create) and [wordlist-english](https://github.com/jacksonrayhamilton/wordlist-english). Normalize entries to lowercase ASCII before use.

## License

See [LICENSE](LICENSE).
