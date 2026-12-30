# Changelog

What changed in each version of Filament Ctrl, newest first. Versions are x-numbers while Filament Ctrl is a public beta.

## x0.0.13 — 2026-12-29

- The All WOODWERD tools menu lists Know 3D Printing under Know it, in place of the Support-free library.

## x0.0.12 — 2026-12-29

- Know Tools moved to Know it, a new group in the All WOODWERD tools menu.

## x0.0.11 — 2026-12-28

- The page's title says what the tool is for, so searches can find it.

## x0.0.10 — 2026-12-27

- The All WOODWERD tools menu lists Know Tools, guides to using hand tools correctly.

## x0.0.9 — 2026-12-27

- The All WOODWERD tools menu lists Tool Profiles, the shared library of tool profiles.

## x0.0.8 — 2026-12-27

- The guide calls the shared how-to site by its new name, the WOODWERD Toolkit site. The link is the same.

## x0.0.7 — 2026-12-27

- The All WOODWERD tools menu now sorts the tools by what you want to do: track, label, print, review, control or plan. It's in larger type, and it adds Trace Ctrl, Grid Ctrl, WOODWERD Loop, Redline Ctrl and the Support-free library.

## x0.0.6 — 2026-12-22

- **Delete a spool** added by mistake, on a computer or a phone. It asks first, then removes the spool and its history. Mark empty stays for a spool you've used up.
- **Its number is free again.** The next spool added takes the lowest number a deleted spool gave back, unless something waiting in Review still names it.

## x0.0.5 — 2026-12-22

- **Issue.** Mark a spool that needs attention: Needs respooling, Needs drying, Damaged or Other issue. It works on a sealed or an open spool, on a computer or a phone, and when adding spools. Choose Fixed when it's sorted.
- **On the shelf.** Issue has its own count beside Low; choose it to see only those filaments. The spool still counts as sealed or open, with its grams.
- **Planning a print** leaves out a spool with an issue, and says which and why.

## x0.0.4 — 2026-11-23

- **Data repo.** Choose the Repo light at the top, or Data repo at the foot, to see your connection: the repo, that it's private, when it was last read and saved, and what this device can do. From there you can read again, paste a new token when the old one runs out, or disconnect. Works the same way as Tool Ctrl.
- **Disconnect asks first,** and says the token goes from this device only, while your record stays on GitHub.
- **Connecting** now has Make a token on GitHub and How to set it up buttons, and a link to Set up GitHub.
- **Publishing** uses GitHub's current Pages steps, after the older ones failed to publish this version.

## x0.0.3 — 2026-11-06

The first public beta, at [woodwerd.github.io/filament-ctrl](https://woodwerd.github.io/filament-ctrl/).

- **Published.** The app and user guide are on the web, and the code and the filament skill are on GitHub.
- **Setting up GitHub.** The guide now points to Set up GitHub in the WOODWERD Toolkit Guides, and says Filament Ctrl has a private repo of its own.

## x0.0.2 — 2026-11-06

From the first real-use check on Drew's shelf.

- **Reading the printer places more spools.** When no spool of a line is open, Bambu Studio's AMS list now offers a sealed one, as a Guess for you to tick, if all your sealed spools of that line are the same colour. If they're different colours, it says which and leaves the slot to you.
- **Orders before the printer.** The skill now reads the printer only after your orders are reviewed, since there's nothing to place until then. It stops and says so.
- **No more blank page on opening.** The app shows Reading your repo, or your shelf as last seen, while it reads. Changes wait until the read is done.

## x0.0.1 — 2026-11-06

The first build, kept on this computer. Not yet published.

- **The app.** Printer, Shelf, Materials and Review views, with Add spools and Ask Claude. Your record lives in your own private GitHub repo; the app talks only to that repo. Undo after every change. On a phone: review-only, with Opened, Empty and Move to slot.
- **Materials.** Bambu Lab's lines and colours, built from Bambu Studio's own files, with plain guides to choosing a material. The guides are an aid only; Bambu Lab is the source.
- **The filament skill** for your own Claude: read your filament orders, read Bambu Studio's AMS list, plan a print and take off what it used, and update the materials list. It never edits your record; it writes proposals you review.
- **User guide** page.
- **Safe saving.** An order can't be added twice, even if Accept is pressed again while saving. And a page that's out of date can't write over a newer record: it reads the record again and says so.
