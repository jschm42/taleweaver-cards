# TaleWeaver Cards

Decks and card packs for **Talewyrd**, the card and dice game of
[TaleWeaver](https://github.com/jschm42/taleweaver). This repository is the built-in card source of
every TaleWeaver server.

## Install a package

Open **My cards** or **My decks** in TaleWeaver, choose **Browse library** and install the package
you want. Nothing has to be downloaded by hand.

## Layout

```
decks/<slug>/            one folder per deck
cards/<slug>/            one folder per card pack
  talewyrd.json          content, credits, license and age rating
  assets/                cover and card artwork
card-library.json        index the app reads (generated, do not edit)
```

## Add or update a package

1. Export the deck (`.deckz`) or cards (`.cardz`) from TaleWeaver. Fill in author, license and age
   rating.
2. Unpack the file with the build script of the TaleWeaver repository. Run it there:

   ```bash
   poetry run python scripts/build_card_library.py unpack /path/to/taleweaver-cards my-deck.deckz
   ```

   For a new version of a package that is already here, raise the release when exporting and add
   `--overwrite`.
3. Check the result and commit the changed files:

   ```bash
   poetry run python scripts/build_card_library.py check /path/to/taleweaver-cards --strict
   ```

Commit the unpacked folders, not the `.deckz` and `.cardz` files.

## Content rules

- Age rating `0`, `6` or `12`. Unrated packages and packages rated `16` or `18` are not accepted.
- No explicit sexual content, gore, hate speech or depiction of self-harm, in text or images.
- Only share content that you made yourself or may publish under the license below.

For content with a higher rating you can host a repository of your own with the same layout. Server
admins add it under *Admin → Catalogs → Card sources*.

## License

All decks, cards and artwork here are licensed under [CC BY 4.0](LICENSE). Credit the author named
in the package.
