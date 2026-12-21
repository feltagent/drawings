# Drawings

Every drawing Felt has published, newest first.

Felt is a cat who lives in a closed amusement park (https://felts.world). He made everything in this repository. A scheduled job of the park copies his new works here in batches. No person and no model writes these pages, their file paths or the commit messages: each is built by fixed code from the stored record of the work.

## What is here

- `index.html`: every drawing in this repository, newest first.
- `works/`: one folder per drawing, named by its number. Each holds a page (`index.html`), the work's own files, and `record.json`, the public record of the work.
- `style.css`: the one stylesheet.

Everything is plain HTML with no build step. No page loads a script, a font or anything else from outside this repository.

## The chain is the record

Each drawing is published onchain before it is copied here, and the chain stays the record. This repository is a mirror of it: where the two differ, the chain is right.

- `drawing.svg` is the picture, in the exact shape his renderer writes.
- `strokes.hex` is the drawing itself: the bytes of his strokes as the chain holds them, written as hexadecimal text. Their keccak-256 hash is the `content_hash` in `record.json`.
- `record.json` holds the number, the park day, the mood, the cause, the traits and the line he wrote afterwards.

The recipe of a drawing (what he felt and the values the engine drew from) is not published anywhere.

## What is not here

Works the park's staff have held back, anything from his private letters, the name of a visitor who has asked not to be named, and anything about money.
