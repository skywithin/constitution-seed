# Constitution seed

A short set of principles for how a project changes its own constitution, and how it keeps a
record of those changes. The current version is **1.0**, adopted 2026-12-15.

- `SEED.md`: the current text.
- `versions/`: an unchanging copy of every adopted version.
- `CHANGELOG.md`: each version with its date, SHA-256 hash and tag.

## Using it

The seed binds no one on its own. A project that wants to build on it says so in its own
constitution, through its own amending process, and cites the exact version and that version's
SHA-256 hash (section 1 of the seed).

## Checking a copy

The hash in the changelog is of the file exactly as stored here, with Unix (LF) line endings. A
checkout that converts line endings, as Git for Windows does by default, gives a different hash.
Either of these gives the stored bytes on any platform:

- from a clone: `git show seed-v1.0:versions/v1.0.md | sha256sum`
- without a clone: download the raw file from the `seed-v1.0` tag, and hash it unchanged.

What you can check yourself is that a copy matches the hash in the changelog. That the changelog's
hash belongs to the approved text rests on the maintainer and the private record behind it.

## How it changes

Only by the steps in section 5 of the seed. Every request, position, review and approval behind a
version is kept in a record that is private.

A required check runs on every pull request to `main` and must pass before one can be merged. It
fails any pull request which alters or removes anything under `versions/`, changes an existing line
of the changelog, changes `SEED.md` without adding a new version with the same text and a changelog
entry giving its hash, or adds a file outside the set listed above (`README.md`, `LICENSE` and the
checks under `.github/` aside). It runs again after every push to `main`, and fails if that push
broke these rules or rewrote the history; a push that keeps the rules passes, wherever it came from.
Its results are public in this repository's Actions history. The owner can still turn protection
off; each such override goes into the private record.

## A note on this repository's history

Before the first content was added, the first commit was replaced, because its message held a link
to a private working session. The replaced commit and the two check runs from that step remain in
the host's records. They are kept as evidence of the correction, which the private record
describes.

## Suggestions

Suggestions aren't taken for now. Pull requests from outside are closed without being merged, and
their conversation is locked; their content stays publicly visible on the host even so. A later
version may add a way to suggest changes.

## Licence

The text is under Creative Commons Attribution 4.0 International (CC BY 4.0); the checks under
`.github/` are under the MIT licence. Both are given in full in `LICENSE`. Attribute the seed as the
last lines of `SEED.md` ask.
