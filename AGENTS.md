# Working in this repository

- Graphical runs go through `tools/run-flycast.sh` (starts muted; a background
  window is best effort). Prefer the headless build and the host tests where
  they answer the question.
- Never commit the ROM, extracted game assets, generated game code or disc
  images. Everything derived from the ROM stays under `build/` or `dist/`.

# Where things are explained

- Enhanced graphics (replacement art, its keys, per-round loading, the art
  pipeline and its memory budgets): `docs/REMASTER.md`. Read it before changing
  the renderer's sprite path, the art tools or the package format.
- Performance measurement and its pitfalls: `docs/OPTIMIZATION_LOG.md`,
  `tools/bench-flycast.sh`, `tools/flycast-speed.py`.
- Fidelity against the original: `docs/FIDELITY_GATE.md`, `docs/REFERENCE.md`.

# Quality bar

The repository is public, so it should hold up to an experienced reviewer.

- Outside this file, no docs or comments addressed to an agent, a session or a
  prompt, and no "this Mac" notes or personal handles in build products.
- No hedging prose in tool output (JSON "notes" or "limitations" fields). State
  limits once, in the docs.
- No dead code, debug hooks in the console build, or hard-coded investigation
  frame windows.
- Shared helpers and constants live in one place: `tools/patching.py`,
  `rom.LOCKED_SHA256`, `tools/sor_ram.py`. Host tests run through
  `tools/test-host.sh [name...]`.
