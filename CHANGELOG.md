# Changelog

After an upgrade, run `quickast init` once in each project. An index made by a
version before 0.3.3 is then built again from the start.

## 0.3.3

- Functions and classes inside other functions, and inside `if`, `try`, `for`,
  `while`, `with` and `match` blocks, are in the index. Before, they were missing
  and `quickast query` said "No matches".
- `quickast query` and `quickast file` also find JavaScript functions, classes and
  methods. `export class` is recognized.
- JavaScript: a class on one line, such as `class NotFound extends Error {}`, no
  longer hides the rest of the file. Functions and timers inside a class are listed
  too, `static` methods are found, and a brace in a string or comment no longer
  ends a class too early.
- A Python file with a syntax error no longer vanishes without a word.
  `quickast init` names the file and the line each time, and "No matches" names it
  too.
- Signatures show positional-only parameters, the `*` before keyword-only
  parameters and their types.
- Python files that start with a byte order mark, as some Windows editors write
  it, are read.
- A file with a very long expression is read if Python itself can read it. Before,
  the whole file was missing from the index.
- `quickast watch --daemon` returns at once also when a script or an AI agent reads
  its output. Before, the reader waited until the watcher was stopped.
- Building again and saving files is faster in large projects (missing database
  indexes added).
- README: example output is copied from a real run, the text for AI agents can be
  copied without stray backslashes, and the claim "under 1ms" is gone.

## 0.3.2

- README: section about QuickAST Pro. Same program as 0.3.1.
