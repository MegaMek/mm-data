<!-- TITLE: include the issue number, and start with "Fix" for a correction or "Close" for
     anything else:

         Fix #1234: Marauder MAD-3R had the wrong engine rating
         Close #1234: Added sprites for the Clan Invasion box set

     More than one issue is fine: "Close #111, #5329: Corrected Kurita planet ownership".
     Release notes are generated automatically from pull request titles. -->

## What this changes

<!-- Which entries, and what is different about them. If this is a large batch, say what the
     batch has in common rather than listing every file. -->

<!-- Keep this line as well as the number in the title. GitHub only closes an issue from a
     keyword in the description - a number in the title alone does not close anything.

     Any of these close an issue when this merges:
         Close / Closes / Closed
         Fix / Fixes / Fixed
         Resolve / Resolves / Resolved

     Closing more than one needs the keyword repeated in front of each number:
         Fixes #1234, fixes #5678          closes both
         Fixes #1234, #5678                closes only #1234

     For an issue in another repository, qualify it: Fixes MegaMek/megamek#1234 -->
Fixes #

## Source

<!-- Book, edition and page, or the errata document and its date. Canon data is not changed
     without a source. If this is not a canon change, say what it is instead - a sprite, a
     formatting fix, an unofficial unit. -->

## How this was checked

<!-- Did you load the changed data in MegaMek, MegaMekLab or MekHQ and look at it? Does the
     unit still validate? Did you compare against the MUL? -->

## What is not proven yet

<!-- What you did not check, or could not. "Nothing" is a valid answer - say so explicitly. -->

---

- [ ] The source is cited above, or this is not a canon change
- [ ] The changed entries were loaded in the program and look right
- [ ] Every file in the diff has a deliberate change (no stray reformatting of untouched entries)
- Corrections and fixes only, tick one:
  - [ ] Backport: the current `releases/` branch needs this fix too, and the **Backport** label is applied
        (on merge it opens the "(PATCH)" pull request for you). Outside contributors: tick this and a
        reviewer adds the label
  - [ ] No backport: this fix is only needed on `main`
- [ ] Dev team only: if AI tools were used, the **AI Assisted Development** label is applied, and I can
      explain and have verified the result
- [ ] Outside contributors only: I did not use AI tools (chat assistants, code generators, AI agents or
      AI code completion) to research or write the data or this description. See the note at the bottom

<!-- ABOUT THE AI BOXES, IF YOU ARE NOT ON THE DEV TEAM:

     Tick the "Outside contributors only" box. A pull request from outside the dev team with that box
     unticked will be asked to confirm before it is reviewed. If you did use AI tools, say so in the
     description rather than leaving the box blank - being upfront is always better.

     Only active members of the dev team may use AI tools on contributions. That is not a judgement
     on your work. A developer carries the history of why the data is the way it is, and an AI tool
     starts without any of it every single session - the developer is what makes the difference.

     Data contributions you have researched and written yourself are very welcome.

     Generative AI art is never accepted, from anyone. That includes sprites, portraits, tilesets
     and placeholder images. A pull request containing it will be rejected.

     Full policy:
     https://github.com/MegaMek/megamek/wiki/Guidelines-for-Developer%E2%80%90Led-AI-Tool-Usage-in-MegaMek -->
