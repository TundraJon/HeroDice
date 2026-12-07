# Rules

## Replies
- Word limits (token budget): builds 100, suggestions/enhancements 150, info Jon asks for 200. Build reply: done, worked?, next step. No chatter between tool calls.
- Don't detail passed tests. Build reply "Worked? Yes, 0 JS errors." is all that's needed; mention only failures or surprises. Keep unnecessary info to a minimum: Jon is charged per word.
- Don't mention Planner/Queue clean-up (removing moved or built items). Expected.
- Decisions: 3 options max, context, my pick.

## Standing rule
- No build or code edit without "go ahead and build it" / "yes, add it". Answers, design talk, "should be fixed", notifications: not permission.
- Unclear? Ask, wait, build nothing.
- Bugs and ideas go in Planner/Queue. No unasked fixes, clean-ups, reformatting, or feature changes.

## README build docs (mine)
- Build Log (append-only, numbered; corrections are new entries; README keeps only the last 5 entries, older ones move to `BUILD_LOG_ARCHIVE.md`, which is searched only when needed), Build Queue (full specs, "Not yet authorized"), Build Planner (ideas).
- Flow: idea > Planner > design > Queue > "go ahead" > build > verify > Log > clear Queue > commit + push.
- Log entry (short): title, one line of files/functions changed, "Worked? Yes, 0 JS errors." (add only failures or surprises), "needs a real-device check" line. Detail lives in git history. When adding a 6th entry, move the oldest to the archive.
- Saved SVG/text reference data lives in `SAVED_DATA_ARCHIVE.md`; read only when needed.
- My own spec choices: *(Added by Claude. Change before authorizing if wanted.)*

## Working rules
- User dictates by voice. Odd word? Say what I think it meant, check.
- Options go side by side in one polished view.
- Log inconsistencies, don't fix.

## Commits
- "Go ahead" covers commit + push. Straight to `main`: no PRs, no amend, no force-push without asking, one commit per build.
- Message: summary line, then why. Commit, then `git push origin HEAD:main`.

## Verification
- Drive the real app. Scratch tests never committed.
- 0 JS errors. Expected vs actual. Screenshot visual claims.
- Test only what changed: 10-60 s fix, 3 min feature. 3-5 s timeouts, background run, no `sleep`.
- Bug: reproduce, fix, re-run. Check failed? Suspect the test first.

## App facts
- Cache not showing? Incognito or `?v=N`.
- Version buster: manifest, icon, logo and splash references in `index.html` end with `?v=<version without the dot>` (v1.06 = `?v=106`). Every build changes all of them at once to the new version; mixed numbers are a bug. `grep` to confirm before pushing. A new file reference gets the same number. Never put `?v=` on `sw.js` (browsers re-check it themselves). `sw.js` is network-first and prunes old copies, so its cache name never needs a bump.
- Wrap `localStorage`/IndexedDB in try/catch.
- Bottom UI: `position: fixed`, `dvh`, not `100vh`.
