# Next session: updating the Explorer

Read CURRENT_STATE.md first.

## Before you start

1. Unlock 1Password (commits are signed and the remote is SSH).
2. `cd ~/code/ai-footprint-explorer && git pull`
3. Check whether DSPH PR #2 has been merged:
   https://github.com/aquistbe/DSPH-Faculty-and-Staff-AI-Training/pull/2

## Updating figures

1. Start with the 2026-10-27 "Not resolved" items in CHANGELOG.md, then check any figure more than
   a few months old against its primary source. The README's Sources section lists them all.
2. Edit the data in `index.html`.
   - **Re-key `SOURCE_HTML` after editing any source string.** It is keyed on the exact raw string
     and silently falls back to plain, unlinked text on a miss (see the comment above it).
   - Carbon values are derived as energy × 350 gCO2e/kWh; keep them consistent if energy changes.
3. Add a CHANGELOG.md entry at the top, newest first: the figure, the old value, the new value,
   the source that forced the change, and why the old one was wrong.
4. Update the date everywhere it appears:
   - `index.html` header: "Figures last checked October 27, 2026"
   - `index.html` footer `prepnote`: "Prepared 2026-10-15; figures last checked 2026-10-27"
   - `index.html` `DATA.preparedDate: "2026-10-15"` (if the preparation date changes)
   - `README.md`: "Figures last checked"
5. If sources were added or removed, update the README's Sources list to match the page.
6. Preview: open `index.html` in a browser. Check the Low/Mid/High switch, the
   Energy/Water/Carbon tabs, the table views, and that the footer source list has links.
7. Commit, push to `main`, and check the live site after about a minute.

## DSPH site

No change is needed there for figure updates: the DSPH site links to the live URL, and its
CHANGELOG points here. Only touch the DSPH repo if a link or the track's description of the
Explorer needs to change. If you do, re-render with Quarto and don't hand-edit `docs/`.

## Optional

- Add a `version` and `date-released` to CITATION.cff when you make a release, and consider a
  Zenodo DOI (as for philadelphia-gap).
