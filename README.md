# Word Shooter

Word Shooter is a C++ letter-bubble arcade game. Players aim and fire bubbles; the program checks horizontal and vertical runs against the bundled `words_alpha.txt` word list, updates the score, and records found words in `Wordsfound.txt`.

## Build and run

The Makefile targets a Unix-like desktop with a C++ compiler, FreeGLUT, OpenGL/GLU, X11, FreeImage, SDL2, and SDL2_mixer. Package names vary by distribution. The checked-in Makefile has legacy library search paths, so you may need to edit `LIBS` for your system.

```bash
make
./word-shooter
```

Run from the repository root: the game reads `words_alpha.txt`, `image-data.bin`, and `spinning-head-271171.mp3` using relative paths. `make clean` removes the executable and object files.

## Implementation

- `wordshooter.cpp` — game loop, input, bubble handling, and word checks.
- `util.cpp` / `util.h` — shared graphics and dictionary loading helpers.
- `Board.cpp` / `Board.h` — board helper implementation.
- `words_alpha.txt` — bundled word data; gameplay now builds an in-memory hash set for word membership checks instead of scanning the full list for each candidate.

The hash set makes exact membership lookup average O(1) after the dictionary is loaded. It does not change the game's word-selection or scoring rules. This is an academic game prototype and requires a local graphical session.
