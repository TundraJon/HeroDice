# HeroDice Build Log Archive

Older Build Log entries moved out of README.md (newest first, append-only). Search here only when needed.

### v1.38 (2026-12-07)

- [x] Five Attack-mode overkill lines replaced with funnier ones (Jon's picks). `index.html`, `HEROQUEST_COMBAT_OUTCOMES.attack.overkillDefense.verbs` only (hero 0 skulls, monster rolls all black shields). Replaced, in slot order 1, 2, 3, 7, 8: "high-fives its own shield", `whispers "Not today" to a breeze`, "sneaks a peek over the shield to see what happened", "checks to see if anyone saw that heroic block", "drops into a combat crouch to look cool". Slots 4, 5, 6 kept as they were. Version buster `?v=138` on all five references, label v1.38.
- Verification: real app in headless Chromium: 200 draws gave all 8 variants, none over two lines at 320, 360 and 412 wide, 0 JS errors; t19 passes.
- Not changed on purpose: the Defend-mode (hero) overkill list from v1.37.
- Needs a real-device check on the Pixel 7: the new lines read well in the strip.

### v1.37 (2026-12-07)

- [x] Three Defend overkill lines reworded (Jon's picks and own wording). `index.html`, `HEROQUEST_COMBAT_OUTCOMES.defend.overkillDefense.verbs` only (the hero version: monster 0 skulls, hero rolls all white shields): "pirouettes behind a shield, guarding against nothing" became `spins in a tight circle, shield up, yelling "Oh yeah? WHAT NOW?!"`; "blocks an attack that never came" became "blocks nothing, yet takes full credit for it"; "boogies behind the shield with great confidence" became `is muttering, "Ho, ha-ha, guard, turn, parry, dodge, spin, ha, thrust..."`. The two quoted lines are single-quoted JS strings. No new logic, so the template's closing period still follows them (they read `...WHAT NOW?!".` and `...thrust...".`). Version buster `?v=137` on all five references, label v1.37.
- Verification: real app in headless Chromium: 200 draws gave all 8 variants, none over two lines at 320, 360 and 412 wide, 0 JS errors; t19 passes.
- Not changed on purpose: the Attack-mode (monster) overkill bucket shares the same original wording ("pirouettes...", "blocks an attack that never came", "boogies...") and was left alone since you only asked about the hero's.
- Needs a real-device check on the Pixel 7: the two quoted lines read right with the period after the closing quote.

### v1.36 (2026-12-07)

- [x] Move square total chip uses the same pill colors as the Hero and Monster totals pills (your pick of option 1). `index.html`, `.movesquare_total`: text, background gradient and border now use the `--pill-pip`, `--pill-top`, `--pill-mid`, `--pill-low` and `--pill-edge` variables (same fallbacks as `.totals`), so it follows the dice color style. Size, position and shape unchanged. Version buster `?v=136` on all five references, label v1.36.
- Verification: real app in headless Chromium: the chip's background and text color equal the Hero pill's, 0 JS errors, screenshot checked (number reads clearly). Note: my test switched the Move style to Frozen but the pill colors stayed the same, so the variable-follows-style link is only checked by reading the CSS, not by a color change.
- Not changed on purpose: the brown battle math pill, chip size and position.
- Needs a real-device check on the Pixel 7: chip legibility on the move square, and that it looks right after changing the dice style.

### v1.35 (2026-12-07)

- [x] Basic layout: Hero pill and move square hidden (Jon: the pill is built for the Hero and ignores Monster shields, and neither is needed in Basic). `index.html`, `.panel.basic`: `#combattotals` and `#movesquare` added to the `display: none` rule. Full is untouched. Version buster `?v=135` on all five references, label v1.35.
- Verification: real app in headless Chromium after rolling Hero and Move in Basic: both elements `display: none`, spacing unchanged (Hero-to-Move 38px at 412x915), panel fills the screen, bottom buttons on screen at 412x915, 360x640, 800x400, 0 JS errors. t26 and t20 pass. Screenshot checked.
- Not changed on purpose: the pill and square still update behind the scenes; the empty third Move slot keeps the dice in the same columns as Full.
- Needs a real-device check on the Pixel 7: Basic looks clean without the pill and square.

### v1.34 (2026-12-07)

- [x] Basic layout spacing (from v1.32 feedback; your pick of option 2). `index.html`: the Basic overrides of the spread weights are removed, so Basic uses Full's (title to Hero 12%, Hero rows 12%, Hero to Move 22%, Move to buttons 14%) and `fit_screen()`'s extra cap is 40% again (was 150% in Basic). So the two Hero dice rows are tight and Move sits right under Hero. In `fit_screen()`, Basic on a width-limited (tall) screen sets the panel `min-height` to the screen height, so the parchment fills the screen with the dice packed at the top and the spare parchment at the bottom (no black bars); `settings_room()` is now called at the start of `fit_screen()` so the Settings minimum is reset each run. Version buster `?v=134` on all five references, label v1.34. (v1.33 was a work-in-progress commit on the work branch only, never on `main`.)
- Verification: real app in headless Chromium, 0 JS errors. At 412x915 the Hero-to-Move gap is 38px (was over 200px) and the panel fills 0 to 914px; same at 360x640; 800x400 unchanged. t26, t20, t13 pass.
- Not changed on purpose: Full layout and everything else.
- Needs a real-device check on the Pixel 7: Basic looks right on the tall screen (tight Hero rows, Move under Hero, parchment to the bottom).

### v1.32 (2026-12-07)

- [x] #26 Basic roller layout. `index.html`: new Settings option "Layout: Full / Basic" (radios `layout_full`, `layout_basic`) sitting beside Battle text in a new `.settingsblocks` wrapper (no new row). `var layout_mode`; `apply_layout()` toggles a `basic` class on `.panel` and renames the Hero button ROLL / ROLL HERO; `toggle_layout()` clears every die silently (the three `reset_*dice()` calls), saves, and re-fits; `settings_room()` gives the panel a 640px minimum while Settings is open in Basic so CLOSE stays reachable; `save_settings`/`load_settings` carry `layout` (only `"basic"` accepted); `loadpage` calls `apply_layout()`. `fit_screen()` extra cap is 150% in Basic (was 40%). CSS: `.panel.basic` hides the Monster dice, HERO heading, battle strip and ROLL BOTH, and re-weights the spread (Hero 14 / row gap 20 / Move 46 / buttons 20). Version buster `?v=132` on all five references, label v1.32.
- Verification: real app in headless Chromium, 0 JS errors. Full unchanged vs v1.31 at 412x915, 360x640, 320x568, 800x400; Basic hides the right parts, pill and move square work, fills the screen, switching clears everything and restores Full positions, saved/restored, corrupt value falls back to Full. Settings suites t13, t19, t20, t25 pass. Screenshots checked.
- Inconsistency logged, not fixed: at 150% text zoom on 320-wide screens the Battle text and Layout blocks wrap to two lines and the Settings box gets taller (the v1.31 check "Battle text aligned under Monster" already failed at 150% before this build; 100-130% pass).
- Not changed on purpose: Hero name box and Battle text stay in Settings with no visible effect in Basic; Settings box position.
- Needs a real-device check on the Pixel 7: Basic spread on a tall phone, Settings in Basic landscape (CLOSE reachable), Layout radios position, switching clears the dice.

### v1.31 (2026-12-06)

- [x] Fastest move tier: dash cloud tucked in behind the runner (from v1.30 feedback; your pick of mockup B). `index.html`, `.movesquare_icon.two`: font 38px (was 34px), the cloud glyph overlaps the runner by 0.7em (`margin-left: -0.7em`) and is layered behind him (`position: relative`, runner `z-index: 2`, cloud `z-index: 1`), so it almost touches his back foot. The pair is re-centered with `translateX(-0.106em)` (measured with a pixel check, because the cloud's drawing sits toward the right of its glyph box). Faces unchanged. Version buster `?v=131` on all five references, label v1.31.
- Verification: real app in headless Chromium. The pixel check shows the drawing fully inside the square with room on both sides at 412, 360, 320 and 800 wide (margins within 2 device px of each other); all #25 tests re-run and pass, including every tier, alignment with the dice at 0.00px, and the chip; Q13 test passes; 0 JS errors; screenshot compared with mockup B.
- Not changed on purpose: the other four tiers, the chip, the dice.
- Needs a real-device check on the Pixel 7: how close the cloud sits to the runner (the overlap depends on the phone's emoji art), and that the cloud is behind him, not on top.

### v1.30 (2026-12-06)

- [x] Big move emoji in the third Move square (#25). `index.html`: the small pill under ROLL MOVE is gone (`#movetotals` removed). A square (`#movesquare`, in its own `.diebox` like the dice) now sits in the third die slot: the speed emoji big, standing on the bottom edge, with the total in a small brown chip (same brown on every dice style) in the top-right corner. `update_move_total()` fills it; `move_speed_tiers` now holds glyph arrays. Tiers unchanged (1-3 🧎‍♂️, 4-5 🕺, 6-8 🚶‍♂️, 9-10 🏃‍♂️, 11-12 🏃‍♂️💨). Shown only while a die has landed and none is flipping; hidden after CLEAR ALL or a Move style change.
- [x] Fastest tier (two glyphs): `.movesquare_icon.two` is 34px (single figures are 58px) with the dash tucked in (`margin-left: -0.34em`) and nudged left (`translateX(-0.1em)`). A pixel check found the dash glyph's drawing sits toward the right of its box, so a centered pair clipped the cloud on the right edge; 34px with the shift keeps real room on both sides at 412, 360, 320 and 800 wide. That tier is about 60% of the single-figure size, not the half you worried about.
- [x] Layout: the square is the same size as a die (72px) and inside the same wrapper, so it sits exactly where a third die would: top, bottom, width and left all measured 0.00px off the Move dice and the Hero row's third die, and the gap from die 2 equals the gap between the dice. `.griddice2` row is back to a fixed `90px` (the v1.27 `minmax(90px, auto)` was only there for the pill). Version buster `?v=130` on all five references, label v1.30.
- Verification: real app in headless Chromium with forced dice. Every total from 2 to 12 on two dice and 1, 4 and 6 on one die pick the right tier with the right number of glyphs; hidden while flipping; single-die reroll hides then updates; CLEAR ALL and a style change hide it; the Hero pill unaffected; chip inside the square at every tier. At 412x915, 360x640, 320x568 and 800x400: panel fits, ROLL MOVE clear of the bottom buttons, square aligned as above, fastest-tier ink inside the border. 0 JS errors; Q19, Q20, Q13 and Settings-row tests pass; screenshots of every tier checked.
- Not changed on purpose: dice, rolling, Hero and Monster pills.
- Needs a real-device check on the Pixel 7: all five figures draw as one figure each (not a figure plus a separate sign), the chip against the dancer's raised hand and the runner's head (it touches them slightly), and the square lining up under the Hero and Monster third-die column.

### v1.29 (2026-12-06)

- [x] Bug fix: "Battle text:" wrapped to two lines in Settings at larger text sizes (found on the Pixel 7 with v1.28). Cause: since v1.26 it sat in a one-third-width column. `index.html`: `.settingsgrid.soundrow { grid-template-columns: 1fr 2fr }` (Sound under Hero, Battle text starting where the Monster column starts, the rest of the row as room). The first attempt (`.soundrow` alone) did nothing: the rule sat above `.settingsgrid` in the file with equal specificity, so `.settingsgrid` overrode it. Selector now has two classes. The same mistake had also left the old `.soundrow { padding-bottom: 0 }` line dead since v1.26, so the gap under the Sound row never changed; that dead line is removed and the gap stays as you have seen it. Version buster `?v=129` on all five references, label v1.29.
- Verification: reproduced first (headless Chromium at 412, 393, 360 and 320 wide: one line at default text size, two lines from 115% text size up). After the fix it is one line, on the Sound row and aligned under Monster, at 100%, 115% and 130% text size on 412x915, 360x640 and 320x568. At 150% it is one line too, but sits about 8px left of the Monster header above, because that column grows with large text; left as is. 0 JS errors; Q20 and Q13 tests pass; screenshot checked.
- Not changed on purpose: the Settings box position. Since v1.28 moved the content up, the box (still 150px from the panel top) now covers the top Hero row; say if you want it moved up too.
- Needs a real-device check on the Pixel 7: "Battle text:" on one line at your usual text size.

### v1.28 (2026-12-06)

- [x] Top title and credit removed, credit moved to the bottom. `index.html`: removed the "DICE ROLLER" text under the logo and the "Created by Jon B. (version)" line under it; the bottom line now reads "Created by Jon B. (v1.28)" and "A labor of love!" is gone (your call). The logo stays. The freed height goes back into the spread, so the Hero group starts about 56px higher at 412x915. The `.midtitle` class stays (the Settings "Dice Style" title uses it). Version buster `?v=128` on all five references; the label now lives only in the bottom line.
- Verification: real app in headless Chromium against the v1.27 build at 412x915, 360x640, 320x568 and 800x400. Exactly one credit line with the right text, no "DICE ROLLER" or "labor of love" anywhere, the credit fits on one line, the panel fits the screen with no overflow, the Hero group starts higher at every size (173 to 117, 130 to 83, 115 to 74, 81 to 52). 0 JS errors; Q19, Q21 and Q13 tests pass; screenshots checked.
- Not changed on purpose: the logo, dice, pills, buttons, the page tab title and the installed app name.
- Needs a real-device check on the Pixel 7: the spread with the extra height (the gaps may now look generous), and the logo with no title under it.

### v1.27 (2026-12-06)

- [x] Move result pill with speed emoji (Q21). `index.html`: new `<div class="totals" id="movetotals">` under ROLL MOVE (same `.totals` pill, Move-colored through the `--pill-*` variables) showing the speed emoji and the total, e.g. `🏃‍♂️💨 11`. New `move_speed_tiers` table and `update_move_total()`: tiers by total of the landed dice (your picks): 1-3 🧎‍♂️, 4-5 🕺, 6-8 🚶‍♂️, 9-10 🏃‍♂️, 11-12 🏃‍♂️💨. Emoji are written as escapes.
- [x] `resolveDieMove()` now stores the landed face in `image.result` and sets `image.flipping` while it spins (it did neither before); `clear_results("movedice")` clears both and updates the pill. The pill shows only while at least one die has landed and none is flipping, hidden after CLEAR ALL and after a Move style change (both blank the dice). A count change leaves the dice and the pill alone, like Hero and Monster (the Q21 spec said it would hide; that was wrong).
- [x] Layout: `.griddice2` row changed from `90px` to `minmax(90px, auto)`. The Move side cell (heading, count buttons, ROLL MOVE) was already about 16px taller than the 90px row and spilled into the gap below it; with the pill it would have run into the bottom buttons (1.5px overlap at 320x568, found in testing). The Move group is now about 38px taller, so the whole panel scales down a little on small screens and the gaps are a bit smaller. Version buster `?v=127` on all five references, label v1.27.
- Verification: real app in headless Chromium with forced dice. Totals 2 to 12 on two dice and 1, 4 and 6 on one die pick the right tier; hidden while flipping; single-die reroll hides then updates (2+2 shows 🕺 4, rerolling a 6 shows 🚶‍♂️ 8); CLEAR ALL and a style change hide it; Hero pill unaffected. At 412x915, 360x640, 320x568 and 800x400 the pill sits below ROLL MOVE, centered on it, clear of the bottom buttons, panel fits, no overlaps. Move dice stay level with the MOVE heading. 0 JS errors; Q19, Q20 and Q13 tests pass. The v1.26 "Off equals v1.22 positions" check no longer matches by design (Move group is taller); its other checks pass. Screenshots checked.
- Not changed on purpose: dice, rolling, the Hero and Monster pills.
- Needs a real-device check on the Pixel 7: the walking, running and kneeling figures draw as one figure each (not a figure plus a ♂️ sign); whether the pill reads well at 15px next to the other two; the Move group's new height on the stretched layout.

### v1.26 (2026-12-06)

- [x] Name in the HERO heading, Battle text moved, Off hides the whole strip (from v1.25 feedback). `index.html`: the heading over the Hero dice (`#herolabel`) shows the typed name in capitals, or "HERO" when blank. New `fit_hero_label()` (called from `set_hero_name()`, `loadpage()` and once fonts are ready): one line (`white-space: nowrap`), font stepped down 1px at a time to `hero_label_min` (11px), then "..." (CSS ellipsis); the line's height is pinned to the normal heading's, so nothing in the group moves.
- [x] Settings: "Battle text" On/Off now sits in the Monster column on the same row as Sound (`.soundrow`, a 3-column `.settingsgrid`; title shortened from "Battle text and math"). The Hero name row stays below it.
- [x] Battle text Off now hides the whole strip (`.battle.off { display: none }`, class set in `update_battle()`), because the Attacks/Defends switch means nothing without the text. `.battle.off + .monsterdice` gives the Hero-to-Monster gap the whole 28% share, and `toggle_battletext()` calls `fit_screen()` so the spread is re-measured. The chosen mode is still saved. Version buster `?v=126` on all five references, label v1.26.
- Verification: real app in headless Chromium at 412x915, 360x640, 320x568 and 800x400. Blank heading says HERO; "Tundra Jon" becomes TUNDRA JON on one line, not clipped, with the Hero group, Monster and Move positions unchanged (font steps down to 14.6px at 412 wide); 16 W's stop at the 11px floor with "..." and nothing moves; clearing restores HERO; reload keeps the heading. Off: panel height and Monster/Move positions equal v1.22 (no hole), On restores them. Settings: Battle text on the Sound row under Monster, Sound under Hero, name box below, CLOSE inside the box. 0 JS errors; Q20, Q19 and Q13 tests re-run and pass (the Q20 test was updated: the Off check now expects the strip hidden); screenshots checked.
- Not changed on purpose: the sentences, the Attacks/Defends buttons and the ROLL HERO button keep "Hero".
- Needs a real-device check on the Pixel 7: "Tundra Jon" in the heading, the spread with Battle text Off (does the Hero-to-Monster gap look right?), and the Settings row spacing.

### v1.25 (2026-12-06)

- [x] Hero name or class box and Battle text On/Off in Settings (Q20). `index.html`: new Settings rows under Sound: "Battle text and math" radios (`battletext_on` / `battletext_off`, `toggle_battletext()`) and a text box (`#heroname`, `maxlength` 16, placeholder "The Bard, Ragnar...", `set_hero_name()`). New vars `battle_show`, `hero_name`, `hero_name_max`; both saved in `herodice-settings` (`battletext`, `heroname`) and validated on load (only `false` turns the text off; the name must be a string, is trimmed and cut to 16).
- [x] Narrator: 18 templates now begin with `{hero}` (the leading "The" was removed) and `{hero}` becomes exactly what is typed, or "The hero" when blank. "{hero}" is replaced with a function, so a `$` in a typed name is never read as a pattern. The lowercase and strip-"the" step is gone. `allSkullsBlocked` (Hero Defends) reworded to "{hero} stands unbroken against impossible odds and {verb} a full-force onslaught." The Hero Defends `overkillDefense` line stays as written with "the hero" hard-coded. (The Q20 spec said 19 templates; the real count is 18.) The name is part of the sentence cache key.
- [x] Off blanks the sentence and the math pill; the Attacks/Defends switch stays and the strip stays 80px. `.settingsrow`, `.heroname` CSS added (the input re-enables text selection, because `.settings` sets `user-select: none`). Version buster `?v=125` on all five references, label v1.25.
- Verification: real app in headless Chromium. Blank, "The Bard" and "Ragnar" in sentences; `$&` typed literally; typing works and stops at 16; Hero Defends allSkullsBlocked uses the name; overkillDefense keeps "the hero"; Off hides text and pill with the strip height unchanged, stays off across rolls and mode switches, and On redraws; reload restores both; corrupt saved values fall back to blank and On; an over-long saved name is cut to 16. Every sentence with a 16-character name fits two lines at 320px. Settings box fits at 412x915, 360x640, 320x568 and 800x400 with CLOSE inside it. 0 JS errors; Q19 and Q13 tests still pass; screenshots checked.
- Not changed on purpose: the HERO label and the Attacks/Defends buttons; the sentences and verbs otherwise.
- Known edge: a name containing the text `{damage}` would confuse the damage coloring. Not fixed (nobody types that); say if you want it guarded.
- Needs a real-device check on the Pixel 7: the on-screen keyboard over the Settings box (the CLOSE button must stay reachable), the name box feel, and how names read in the sentences.

### v1.24 (2026-12-06)

- [x] Fixed brown pill behind the battle math line (from v1.23 feedback: the white skull was hard to see on the parchment). `.battlemath` in `index.html` is now a pill: `width: max-content`, 20px high with a 1px border, brown gradient (`#8a6038` / `#5a3a1e` / `#3f2813`), cream text, same on every dice style. `.battlemath:empty { display: none }` so no empty pill shows. The strip stays 80px (24 + 36 + 20). Version buster `?v=124` on all five references, label v1.24.
- Verification: real app in headless Chromium. The Q19 behavior tests still pass (0 JS errors), layout at 412x915, 360x640, 320x568 and 800x400 fits with no overlaps, and the 412x915 screenshot shows the skull clearly on the pill.
- Not changed on purpose: the sentence, damage coloring, totals pills and spacing.
- Needs a real-device check on the Pixel 7: the pill's brown against the parchment and the skull's visibility.

### v1.23 (2026-12-06)

- [x] Battle result with combat narration (Q19). New strip between the Hero and Monster dice: a **Hero Attacks** / **Hero Defends** switch (`.button_battle`, selected one red), a two-line sentence area (`#battlesentence`, only the damage figure red via `.damage`) and a math line (`#battlemath`, e.g. `3💀 − 1🛡️ = 2💥`, `💔` when the hero takes it, `⛔` alone for no damage). Fixed 80px strip; the Hero-to-Monster spread is now split 14% above and 14% below it (`.battle` and `.monsterdice` margin-top).
- [x] New "COMBAT NARRATION AND BATTLE RESULT" script block: `HEROQUEST_COMBAT_OUTCOMES`, `formatDamage`, `resolveBucket`, `createCombatNarrator`, `getCombatDescription` (from the Saved Text Data draft, returning the sentence in parts so only the damage is colored), plus `update_battle()` and `select_battle()`. New vars `battle_mode`, `battle_state`, `battle_cache`.
- [x] `update_totals()` also fills `battle_state` (skulls, shields, landed, flipping) and calls `update_battle()`; `resolveDieCombat/Monster` set `image.flipping`; `clear_results()` clears it. The sentence waits while any die is flipping, and when the attacker has skulls it also waits for the defender's first landed die. With zero skulls it shows on its own ("Hero swings and slips" / dodge wording). Wording is cached per set of inputs, so a redraw keeps the sentence and a new roll picks again.
- [x] `battle` mode saved in `herodice-settings`; only `"defend"` is accepted on load, anything else falls back to Hero Attacks. Version buster `?v=123` on all five references, label v1.23.
- Verification: real app in headless Chromium with forced dice. Attack and defend math, zero-skull result with no defender, waiting for the defender, hidden while flipping and during a single-die reroll, CLEAR ALL empties it, mode saved and a corrupt saved value falls back, damage figure red (rgb 168,0,0) and nothing else. All 153+ sentence combinations fit two lines at 320 and 412px wide. Layout at 412x915, 360x640, 320x568 and 800x400: fits the screen, no overlaps. 0 JS errors; settings test (Q13) still passes; screenshots checked.
- Not changed on purpose: dice, rolling and counting rules; the totals pills.
- Needs a real-device check on the Pixel 7: the strip's spacing on the stretched layout, sentence readability at table distance, the 💥 💔 ⛔ emoji look, and that the switch buttons are easy to tap.

### v1.22 (2026-12-06)

- [x] Bug fix: shield count wrapping out of the totals pill (Q18). Found on the Pixel 7 with v1.21. `.totals` in `index.html`: `width: max-content` (was `fit-content`), `white-space: nowrap`, centered with `position: relative; left: 50%; transform: translateX(-50%)` (was `margin: 0 auto`, which cannot center something wider than the 100px side cell), padding 0 6px (was 8px), font 15px (was 16px), gap after each number 4px (was 6px) and none after the last (`.totals span:last-child`). Height stays 22px including the border, so the panel size is unchanged (932px at 412x915, same as v1.21). Comment updated. Version buster `?v=122` on all five references (checked with `grep`), label v1.22.
- Verification: reproduced first. On v1.21 in headless Chromium the numbers sit on one line at normal size but wrap to a second line at 1.3x and 1.5x text size (the test machine's emoji are narrower than the Pixel's, which is why the earlier tests missed it). On v1.22, with the same stress: single line, both numbers inside the pill, pill centered on the side cell, height 22px, for Hero and Monster, all five Move styles at 412x915 (plus Core and Light at 360x640 and 320x568), at text 1x, 1.3x and 1.5x. At normal size the pill is 82px wide in a 98px cell. 0 JS errors. Screenshots checked (snug at normal size; at 1.5x the pill grows past the cell edges but stays one line). The first run flagged a height check that compared a screen-scaled height to 22 (a test slip, fixed).
- Not changed on purpose: colors, placement and the counting rules.
- Needs a real-device check on the Pixel 7: both numbers inside the pill on Hero and Monster. If you use a larger Android font size, check it with that too.

### v1.21 (2026-12-05)

- [x] Spread the layout on tall phones, Move-colored pill behind the totals, Settings spacing (Q17). `fit_screen()` now measures the panel's natural height with `--extra` at 0, keeps the width-based scale, and on width-limited screens sets `--extra` to the spare height (screen height divided by the scale, minus the natural height), capped at 40% of the natural height. CSS shares it out: `.combatdice` 12%, `.monsterdice` 28%, `.movedice` 22%, `.griddice6` row-gap 12% (inside both Hero and Monster), `.dicecontrols` 14%. Height-limited screens (landscape) keep `--extra` 0.
- [x] `.totals` is now a pill (22px including a 2px border, gradient and border from `--pill-*` variables, fallbacks are the Core colors). New `set_pill_colors()`, called by `toggle_dice_move()` (which `loadpage()` already runs), copies the Move style's `moveart` colors into the variables; Light uses the new `pillbrown` (top `#9e7045`, mid `#8a4f10`, low `#5f3509`, edge `#3b2106`, white numbers) instead. New `.symbolsgap` class (14px top margin) on the three "Symbols:" headers in Settings. Comments updated. Version buster `?v=121` on all five references (checked with `grep`), label v1.21.
- Verification: real app in headless Chromium. At 412x915 (Pixel 7 size) `--extra` equals the spare height (254.8px), the panel fills the screen height (it was 665px tall before), dice size unchanged, sections in order with no overlap, and the gaps grew exactly by their weights (Hero to Monster +71.3, Monster to Move +56.0, Move to buttons +35.7 design px). The pill sits inside the side cell, and its color matches the Move style for all five styles (Light shows the brown). Settings: the three Symbols headers have the 14px margin, and the Jungle-to-Symbols gap went from 0 to 13.7px. Portrait to landscape and back restores `--extra`; a 412x1500 screen hits the 40% cap and keeps bars. 360x640 and 320x568 fit; 800x400 is identical to v1.20 with `--extra` 0. 0 JS errors; the Q13 settings and Q16 totals tests re-run: all pass. Screenshots checked (stretched background looks fine, pill readable).
- Not changed on purpose: dice, buttons and text sizes; the Settings box position (it still opens 150px from the panel top).
- Needs a real-device check on the Pixel 7 (installed app and browser): spacing balance, the stretched parchment, pill readability, and Settings spacing. Also try rotating the phone.

### v1.20 (2026-12-05)

- [x] Totals moved under the ROLL buttons, emoji, two counts only (Q16). `index.html`: removed the totals lines under the Hero and Monster dice and the `.totalicon` CSS; added `<div class="totals" id="combattotals">` under ROLL HERO and `monstertotals` under ROLL MONSTER, inside each side cell, showing 💀 and 🛡️ with a count each (`*_skull`, `*_shield`). `update_totals(side)` now counts skulls plus only the faces that matter for that side: Hero counts `"shield"` (white), Monster counts `"monster"` (black). The line shows once any die has landed, whatever its face. `.totals` is 16px bold in a 22px-high box. Comments updated. Version buster `?v=120` on all five references (checked with `grep`), label v1.20.
- [x] Rule basis: in HeroQuest heroes block with white shields only and monsters with black shields only, so a hero die on a black shield or a monster die on a white shield counts for nothing (checked against rules summaries before building).
- Verification: real app in headless Chromium, with the dice forced through a scripted random queue. Hero faces skull, shield, monster gave 1 and 1 (black shield ignored); Monster faces shield, monster gave 0 and 1 (white shield ignored); a single uncounted die still shows the line as 0 and 0; a flipping die is excluded; single-die reroll, CLEAR ALL and a symbol change mid-roll all behave; 0 JS errors. Panel size identical to v1.18 at 360x640, 320x568 and 800x400, and the line sits inside the side cell below the ROLL button, inside the screen. Screenshot checked: emoji render.
- Not changed on purpose: the totals will not always add up to the dice rolled (unused faces are not counted); the unused Classic shield symbols stay in the sheet because the dice faces use them.
- Needs a real-device check: how 💀 and 🛡️ look on Android and iPhone (emoji differ by phone) and whether 16px is big enough at the table.

### v1.19 (2026-12-05)

- [x] Gray out unused dice and skull / shield totals (Q15, Planner #12 and #13). `index.html`: new helpers `mark_unused(side)`, `update_totals(side)` and `clear_results(side)`. Each die `<img>` now records the face it landed on in a `result` property (set when its flip ends, null while flipping or after a reset). `resolveDieCombat`, `resolveDieMonster` and `resolveDieMove` undim the die when it starts; the two combat ones also clear and set `result` and call `update_totals`. Every `reset_*dice()` ends with `clear_results()`, and `select_count()` calls `mark_unused()`.
- [x] HTML and CSS: a totals line under the Hero dice (`combattotals`) and the Monster dice (`monstertotals`), each with skull, hero shield and monster shield icons (Classic symbols from the hidden sheet via `<use>`) and a count; new `.totals`, `.totalicon` and `.dieimg.unused` (35% opacity) rules. The line keeps its 20px of space while hidden. Version buster `?v=119` on all five references (checked with `grep`), label v1.19.
- Verification: real app in headless Chromium. Default dimming (Hero 4-6, Monster 3-6, Move none); totals hidden until a die lands and while dice flip; totals equal the landed faces for Hero and Monster rolls; tapping a dimmed die undims it and adds it to the totals once it lands; single-die reroll recounts; changing the count re-dims (landed totals stay); CLEAR ALL, a style change mid-roll and a symbol change clear results and totals; Move dims by count too. 0 JS errors. Panel fits at 360x640, 320x568 and 800x400. Q13 settings test re-run: all pass. Screenshots checked.
- Not changed on purpose: Move dice have no totals; a die counted in the totals stays counted if the count is lowered afterwards (it dims but keeps its face).
- Needs a real-device check: whether the 18px icons are readable at arm's length (they are small, and the hero and monster shield icons look alike at that size), and whether the dimming is clear but not distracting.

### v1.18 (2026-12-05)

- [x] Housekeeping pass (Q14, Planner #16, #19 and #23), no visible change. Deleted 43 unused files in `images/dice/` (every `*_move_*` file and the non-blank `*_combat_*` faces), leaving the five `*_combat_blank.png` files, and 12 unused gargoyle files in `icons/` (step #6 plain names, the four `-s3` and the four `-s1` files), leaving the four `-hq` files. Before deleting, every filename was searched in `index.html`, `sw.js` and `manifest.webmanifest`: only the five blank PNGs and the four `-hq` icons are referenced. The deleted files stay in git history.
- [x] `index.html` CSS: merged the duplicated `.panel` and `.dieimg` rules into one block each (all properties kept), deleted the empty `.diebox {}` rule (the class stays on the elements) and the unused `.title` rule, and updated the comments that described the duplicates. Version buster `?v=118` on all five references (checked with `grep`), label v1.18.
- Verification: headless Chromium at 360x640, fixed random seed, v1.17 (relabelled v1.18) against v1.18. 12 scenes: default, Settings open, and all 10 style and symbol combinations after ROLL BOTH and ROLL MOVE. 0 JS errors and 0 failed or 404 requests in every scene. The same code run twice against itself already differs by up to 2 out of 255 on a few pixels (render noise), and the new build never differs by more than that (its `tfh_new` scene matched the baseline exactly on a second run). So: identical to the eye, nothing missing.
- Not changed on purpose: the five blank dice PNGs keep their names (renaming touches code). Old icon copies may linger in a phone's service worker cache (under 100 KB, harmless).
- Needs a real-device check: open the installed app once and confirm the icon and the launch splash still look right, and play a few rolls.

### v1.17 (2026-12-05)

- [x] Mute button and remember settings (Q13, Planner #7 and #10). `index.html`: new Sound On / Off radios at the bottom of the Settings box (`sound_on`, `sound_off`), read by the new `toggle_sound()`, which sets the existing `sound` variable (default On). New SETTINGS : SAVE AND RESTORE section with `save_settings()`, `load_settings()` and `toggle_sound()`. Settings are saved as one JSON object under `localStorage` key `herodice-settings`: three die styles, three symbol sets, three dice counts and the sound choice.
- [x] `save_settings()` is called at the end of `toggle_dice_hero/monster/move`, `toggle_symbols_hero/monster/move` and `select_count`. `loadpage()` now calls `load_settings()` first (it only ticks the saved radios and sets `dicecount`) and `toggle_sound()` after the symbol toggles. Every saved value is checked against its allowed list, so a bad save keeps the defaults. All storage access is in try/catch. Updated the comments for `sound`, `loadpage` and the Settings box. Version buster `?v=117` on all five references (checked with `grep`), label v1.17.
- Verification: real app in headless Chromium at 360x640. Defaults on first load; changed every setting, reloaded, and styles, symbols, counts, highlighted count buttons, radios and sound all came back; five corrupt or odd saved values (not JSON, null, array, wrong types, out-of-range counts) all fell back to defaults with 0 JS errors; storage blocked (get and set both throw): settings still change and nothing errors; sound on: shake, roll, single-die tap and clear all play, sound off: zero plays across ROLL HERO, a single-die tap, ROLL MOVE, ROLL BOTH and CLEAR ALL, sound back on: plays again. Screenshot of Settings shows the Sound row fits in the box.
- Not changed on purpose: no reset-to-defaults button, dice faces are not saved. Muting does not cut a sound already playing.
- Needs a real-device check: mute at the table and confirm it is silent; change a few settings, fully close and reopen the installed app, and confirm they stuck. Android and iOS both.

### v1.16 (2026-12-05)

- [x] Comment pass (Q12), comments only, no code changes. `index.html` went from 980 to 1139 lines. Added: what each global in OPTIONS and ARTWORK holds and what changes it; a "how a die face is drawn" overview (blank PNG background, generated SVG on top, hidden symbol sheets, `combatart`, `moveart`, `pippositions`, `svg_source`, `show_combat`, `show_move` including the shadow trick); a "roll flow" overview from the button tap through the 600 ms shake wait, `roll_*dice`, `roll_*die` and `resolveDie*`; why `pendingroll` and each die's `animid` exist; the combat die odds (3 in 6 skull, 2 in 6 hero shield, 1 in 6 monster shield) and the unreachable `blank` branch; the sound, reset, style, symbol, `select_count`, `fit_screen`, `toggle_settings` and `loadpage` functions; the two symbol sheets; the main HTML blocks; and short notes on the CSS rules.
- [x] Version buster bumped to `?v=116` on all five references, checked with `grep`. Updated version label to v1.16.
- Verification: stripped every comment line from the v1.15 file and the new file and diffed them. Identical apart from the five `?v=` numbers and the version label (the only six lines removed from the old file). Real page in headless Chromium: 0 JS errors on load, label reads v1.16, ROLL HERO, ROLL MONSTER, ROLL MOVE, CLEAR ALL and ROLL BOTH all drew faces.
- Noticed, not changed: `.panel` and `.dieimg` each declared twice, an empty `.diebox {}`, and the unused `.title` rule. The comments mention the duplicates. Added as Planner #23. `sound` still has no on/off control in the app (Planner #7).
- Needs a real-device check: none expected, since no code changed. A quick roll and a Settings change is enough.

### v1.15 (2026-12-05)

- [x] Safe code cleanup (Q11), no behavior change. Removed: the dead functions `roll_combatdiejustone`, `roll_monsterdiejustone` and `roll_movediejustone`; the unused CSS rules `.button_small`, `.button_smalldouble` and `.dicetype`; the six dead SVG symbols `pip-1` to `pip-6` (pips are drawn from `pippositions`); the commented-out `<div class="title">` line; the stray `class="dicetypeline"` on the Hero Light, Frozen and Veil radio inputs.
- [x] `roll_combatdie`, `roll_monsterdie` and `roll_movedie`: added `var` to the five leaked globals (`combatdie`, `diescore`, `combatdieimage`, `movedie`, `movedieimage`), which are only used inside those functions. File went from 1016 to 980 lines.
- [x] Each removal was searched for again right before it was made (no other references). Version buster bumped to `?v=115` on all five references, checked with `grep`. Updated version label to v1.15.
- Verification: headless Chromium at 360x640, fixed random seed, v1.14 (relabelled v1.15) against v1.15. Default screen, Settings open, Settings after six changes, after ROLL BOTH and ROLL MOVE, after single-die taps and after CLEAR ALL: pixel-identical (two scenes in one run differ by at most 2 out of 255 on about 1000 pixels, render noise). All 10 style and symbol combinations (five styles, Classic and New) rolled with 6 hero, 5 monster and 2 move dice: pixel-identical (one combination off by 1 pixel). Expected vs actual on the globals: the five names were on `window` in v1.14 and are gone in v1.15. 0 JS errors in both. Test note: the screenshot comparer ignores the logo box (its rendering varies run to run in this headless browser even with no code change).
- Not changed on purpose: `dicesize` (still used in the blank-image path), the page structure (Planner #21) and the duplicated Hero/Monster code (Planner #22).
- Needs a real-device check: a quick play-through of rolls, single-die taps, CLEAR ALL and a few Settings changes. Nothing visible should change.

### v1.14 (2026-12-05)

- [x] Tap the word to select a Settings option (Q10): all 21 option rows (Hero, Monster and Move, style and symbols) now wrap the radio and its word in a `<label>`, so tapping the word or anywhere on the row selects it. Each radio's own `onclick` (`toggle_dice_*`, `toggle_symbols_*`) is unchanged and still fires.
- [x] `index.html` CSS: `.settings` gets `user-select: none` (with the `-webkit-` form) so the words can't be selected, which is what should stop Android's "look this word up" bar; new `.settings label` rule (`display: block` so the whole row is the tap area, `cursor: pointer`, `-webkit-tap-highlight-color: transparent` to match the dice). Row indent and spacing unchanged.
- [x] Version buster bumped to `?v=114` on all five references, checked with `grep`. Updated version label to v1.14.
- Verification: headless Chromium at 360x640. All 21 options selected by tapping the word, the empty space at the right end of the row, and the circle (63 of 63 taps), and each set its matching `dicestyle_*` or `symbols_*` value; every label is wider than its text (21 of 21). Double-tapping "Jungle" selects the text in v1.13 and selects nothing in v1.14. Before and after screenshots of the default screen, Settings open, Settings after changing six options, after rolls, after single-die taps and after CLEAR ALL (fixed random seed): no layout change (identical, or at most 2 out of 255 on a few pixels). Test notes: my first screenshot runs were not repeatable, so I stabilised the browser rendering flags, compared against a v1.13 copy relabelled v1.14, and ignored the logo box because its rendering varies run to run in this headless browser even with no code change. 0 JS errors.
- Not verified here: Android's definition bar itself (it can't be triggered in headless Chromium). The evidence is that the words are no longer selectable.
- Needs a real-device check: tap a word in Settings (selects its option, no definition bar at the bottom), tap the empty space to the right of a word, and look for a gray flash on tap.

### v1.13 (2026-12-05)

- [x] Save all sounds for offline (Q9, from Planner #18): `sw.js` now saves all 8 sounds (`dice_roll1` to `dice_roll6`, `dice_shake`, `dice_reset`, about 180 KB) into its cache during the `install` event, so a sound that was never played online still works offline.
- [x] `sw.js`: new `SOUND_FILES` list and `precacheSounds()`; `install` handler now calls `skipWaiting()` and `event.waitUntil(precacheSounds())`. Each file is fetched and saved on its own inside try/catch so one failure can't stop the worker installing; URLs built from `self.registration.scope` (works under the GitHub Pages subpath). Because `sw.js` changed, phones that already have the app install the new worker on their next visit.
- [x] `index.html` first-visit file list unchanged. No `?v=` on the sounds or on `sw.js`. Version buster bumped to `?v=113` on all five references, checked with `grep`. Updated version label to v1.13.
- [x] Record keeping: Planner #9 (installable PWA) removed, since it was built as Q7 and Q8 (v1.06, v1.07). It should have been removed when those builds were logged.
- Verification: headless Chromium against local servers under `/HeroDice/` with `max-age=600`. Fresh install: all 8 sounds in the cache before any roll. Offline: all 8 sounds load from the saved copies, a roll of 6 hero dice, a move roll and CLEAR ALL run with no failed sound requests. Existing install (scratch copy running the old worker, then the new `sw.js` served and `update()` called): 0 of 8 sounds saved before, 8 of 8 after, with no roll. One sound deleted on the server: the worker still installs and the other 7 are saved. 0 JS errors, no 4xx/5xx.
- Not verified here: iOS. Safari asks for audio in byte ranges and may refuse a whole file served from a service worker, so iOS could still be silent offline; Chromium here loaded the saved files fine. If so, the follow-up is a small range responder in `sw.js`.
- Needs a real-device check: after GitHub Pages publishes, visit once online (the new worker installs), then airplane mode on Android and try 1 to 6 dice, shake and CLEAR ALL; repeat on iOS.

### v1.12 (2026-12-05)

- [x] Catch audio `play()` failures (Planner #20): new helper `sfx_play(sfx)` calls `sfx.play()` and swallows a rejected promise (autoplay blocked, or a sound file that can't be loaded, e.g. never played online and then used offline). It checks that `play()` returned a promise first, so browsers that return nothing don't break.
- [x] `sfx_dice`, `sfx_shake` and `sfx_reset` now call `sfx_play(sfx)` instead of `sfx.play()`. The sounds, their files and the `sound` flag are unchanged.
- [x] Version buster bumped to `?v=112` on all five references, checked with `grep`. Updated version label to v1.12.
- Verification: headless Chromium driving the real page, compared with v1.11. Expected vs actual (unhandled page errors): sound triggered with no user gesture (real autoplay block) went from 1 to 0; sound files blocked from loading, then ROLL HERO, went from 2 to 0; with `play()` mocked to succeed, ROLL HERO and CLEAR ALL still play `dice_shake.mp3`, `dice_roll3.mp3`, `dice_reset.mp3` in the same order; with `play()` mocked to return nothing there are no errors. My first autoplay test was invalid (Playwright's `evaluate` counts as a user gesture), so it was redone with an init script. Rolls drawing dice were checked in earlier builds and the roll code is untouched.
- Still true (Planner #18): a sound never played online is silent offline. It no longer throws an error, but the sound is still missing.
- Needs a real-device check: sounds still play on rolls, shake and CLEAR ALL on the installed app, and the app still works with the phone on silent or with sound blocked.

### v1.11 (2026-12-05)

- [x] No sound on app load (Planner #15): `loadpage()` now calls `reset_combatdice()`, `reset_monsterdice()` and `reset_movedice()` instead of `reset_dice()`, so the clear sound no longer plays at launch. Cause: `reset_dice()` always called `sfx_reset()` first, and an installed Android app is allowed to autoplay, so it played on every launch (a normal browser tab blocked it, leaving only a console error).
- [x] CLEAR ALL still calls `reset_dice()`, so it keeps its sound. Rolls, shake and the other sounds are unchanged.
- [x] Version buster bumped to `?v=111` on all five references, checked with `grep`. Updated version label to v1.11.
- Verification: headless Chromium driving the real page, with a spy on audio playback, compared with v1.10. Expected vs actual: sounds on load went from `dice_reset.mp3` (before) to none (after); CLEAR ALL still plays `dice_reset.mp3`; ROLL HERO still plays `dice_shake.mp3` then `dice_roll3.mp3`; default selectors still set. Without the spy, JS errors on load went from 1 (the autoplay `play()` error) to 0.
- Needs a real-device check: launch the installed Android app and confirm there is no sound at launch, that CLEAR ALL and rolls still make their sounds, and that the iOS Home Screen app is quiet at launch too.
- Logged, not fixed: audio `play()` failures are never caught (Planner #20).

### v1.10 (2026-12-05)

- [x] Install icon changed from the gargoyle (step #1) to the full HeroQuest logo + dice image, as a trial. Option A1 of the previews: art at 100%, full bleed, re-centered on the logo and dice (the art sat about 50 px off center in its frame, so the top strip is filled with the matching dark brown `#211410`; no visible seam).
- [x] New files (new names, because manifest icons can't carry `?v=`): `icons/icon-192-hq.png`, `icons/icon-512-hq.png`, `icons/icon-maskable-512-hq.png`, `icons/apple-touch-icon-180-hq.png`. The gargoyle sets (step #6, #3, #1) are left in place for later cleanup (Planner #19).
- [x] `manifest.webmanifest`: the three icon entries point at the `-hq` files.
- [x] `index.html`: icon and apple-touch-icon links point at the `-hq` files. Version buster bumped to `?v=110` on all five references (manifest, icon, apple-touch-icon, logo, splash), checked with `grep`. Updated version label to v1.10.
- Verification: headless Chromium against a local server under `/HeroDice/`. Manifest parses with no errors, the browser's installability check reports none, all three manifest icons and both page-linked icons return 200 PNG, files are 192, 512, 512 and 180 px, version label shows v1.10, no 4xx/5xx, 0 new JS errors (the load-time `play()` error is the known Planner #15 item). Icon checked by eye at 1024 and 192 px: the wordmark is still readable at 192.
- Known trade-off, chosen by Jon: this art is outside Android's guaranteed-safe zone (the red ring in the previews), by about 50 px at 1024. In a full circle crop it is fine; a tighter launcher mask could clip the ends of the "HeroQuest" lettering. If that happens, the safer options are B1-B3 from the previews.
- Noted, not changed: the launch splash (Q8) shows this same image, so the system splash and the in-app splash now look alike (seamless, but redundant).
- Needs a real-device check: uninstall and reinstall (Android) or remove and re-add to the Home Screen (iOS) to see the new icon; check that the lettering is not clipped in your launcher's mask and that it reads at home-screen size.

### v1.09 (2026-12-05)

- [x] Install icon changed from gargoyle step #3 (art at 114%) to step #1 (art at 108%). Jon found the wing tips barely visible at step #3 on the phone, so this goes back to the fit that keeps the wings inside Android's safe zone.
- [x] New files (new names, because manifest icons can't carry `?v=`): `icons/icon-192-s1.png`, `icons/icon-512-s1.png`, `icons/icon-maskable-512-s1.png`, `icons/apple-touch-icon-180-s1.png`. The step #6 and step #3 files are left in place for later cleanup (Planner #19).
- [x] `manifest.webmanifest`: the three icon entries point at the `-s1` files.
- [x] `index.html`: icon and apple-touch-icon links point at the `-s1` files. Version buster bumped to `?v=109` on all five references (manifest, icon, apple-touch-icon, logo, splash), checked with `grep`. Updated version label to v1.09.
- Verification: headless Chromium against a local server under `/HeroDice/`. Manifest parses with no errors, the browser's installability check reports none, all three manifest icons and both page-linked icons return 200 PNG, files are 192, 512, 512 and 180 px, version label shows v1.09, no 4xx/5xx, 0 new JS errors (the load-time `play()` error is the known Planner #15 item). Icon checked by eye: both wing tips fully visible with margin.
- Needs a real-device check: uninstall and reinstall (Android) or remove and re-add to the Home Screen (iOS) to see the new icon, then confirm the wings are fully visible in the circle crop.

### v1.08 (2026-12-05)

- [x] Install icon changed from gargoyle step #6 (art at 123%) to step #3 (art at 114%): a bit smaller, with more margin around the wings.
- [x] New files (new names, because manifest icons can't carry `?v=`): `icons/icon-192-s3.png`, `icons/icon-512-s3.png`, `icons/icon-maskable-512-s3.png`, `icons/apple-touch-icon-180-s3.png`, cut from the original gargoyle image with the same fit as the mockups. The old step #6 files are left in place for later cleanup (Planner #19).
- [x] `manifest.webmanifest`: the three icon entries point at the `-s3` files.
- [x] `index.html`: icon and apple-touch-icon links point at the `-s3` files. Version buster bumped to `?v=108` on all five references (manifest, icon, apple-touch-icon, logo, splash), checked with `grep`. Updated version label to v1.08.
- Verification: headless Chromium against a local server under `/HeroDice/`. Manifest parses with no errors, the browser's installability check reports none, all three manifest icons and both page-linked icons return 200 PNG, files are 192, 512, 512 and 180 px, version label shows v1.08, no 4xx/5xx, 0 new JS errors (the load-time `play()` error is the known Planner #15 item). Icon checked by eye.
- Needs a real-device check: an app already installed usually keeps its old icon, so uninstall and reinstall (Android) or remove and re-add to the Home Screen (iOS) to see the new one; then check the wings are not clipped in the Android circle crop.

### v1.07 (2026-12-05)

- [x] Launch splash overlay (Q8): when HeroDice is opened from the Home Screen as an installed app, the HeroQuest logo + dice image fills the screen right after the phone's own splash, then fades out. Not shown in a normal browser tab.
- [x] New file: `images/gui/splash.jpg` (1024x1024, 122 KB, the logo + dice image from Jon). The service worker saves it with the other files.
- [x] `index.html`: `#splash` overlay (`position: fixed`, `height: 100dvh`, background `#211410`, same as the manifest `background_color`); CSS shows it only inside `@media (display-mode: standalone)`; `hide_splash()` fades it (0.3 s) and removes it, safe to call repeatedly; hides at page load but not before 0.8 s, and always by 1.5 s; tap anywhere skips it.
- [x] Version buster bumped to `?v=107` on all five references (manifest, icon, apple-touch-icon, logo, splash image), checked with `grep`. Updated version label to v1.07.
- Verification: headless Chromium against a local server under `/HeroDice/`. In a normal tab the splash stays hidden and the app works. Splash behavior was tested on a scratch copy with the standalone media query forced on, because headless Chromium can't be put in real standalone mode: splash covers the 360x640 viewport, image loads, still up at 0.68 s, gone by 1.7 s, tap skips within 0.45 s, and on a deliberately slow load it is still up at 1.2 s and gone by 2.1 s before the page finished loading. Service worker saved `splash.jpg?v=107`. Screenshots checked: the splash edges blend into the background color and the app shows normally behind it. 0 JS errors (the load-time `play()` error is the known Planner #15 item).
- Not verified here: that a real installed app reports `display-mode: standalone` and shows the splash (the media query itself was not exercised).
- Needs a real-device check: installed Android launch (system splash with the gargoyle, then this splash, no visible seam), tap to skip, that it does not appear in a normal Chrome tab, and iOS standalone launch (if the splash never shows on iOS, we add a `navigator.standalone` check).

### v1.06 (2026-12-05)

- [x] Installable PWA (Q7): HeroDice can be installed from the phone's browser (Android Install prompt; iOS Share > Add to Home Screen). Gargoyle icon, step #6 of the fit mockups.
- [x] New files: `icons/icon-192.png`, `icons/icon-512.png`, `icons/icon-maskable-512.png` (same full-bleed art), `icons/apple-touch-icon-180.png`, `manifest.webmanifest` (name/short_name HeroDice, `start_url` and `scope` `./`, standalone, `background_color` and `theme_color` `#211410` sampled from the HeroQuest logo image edge for Q8), `sw.js`.
- [x] `sw.js`: network-first (`cache: 'no-cache'`, 3 s timeout, then saved copy), same-origin GET only, saves good responses, prunes older `?v=` copies of the same path, `skipWaiting` + `clients.claim`, first-visit file list handler, 1-hour "network down" shortcut. Constant `CACHE_NAME` (`herodice-cache-v1`), so no per-release bump.
- [x] `index.html`: theme-color meta, manifest link, icon link (uses `icon-192.png`, no separate favicon file), apple-touch-icon link, inline try/catch script that registers `sw.js` after `load` and sends the first-visit file list. Version buster `?v=106` on the manifest, icon and apple-touch-icon links and `images/gui/logo.png` (all four match, checked with `grep`). No `?v=` on `sw.js`.
- [x] Updated version label to v1.06.
- Verification: local server under a `/HeroDice/` subpath with `Cache-Control: max-age=600` (like GitHub Pages), headless Chromium. Manifest parses with no errors; the browser's own installability check reports none; all four icons return 200 PNG; worker activates with scope covering the app; first visit saves index, logo and dice images; page is controlled after reload; offline reload loads the page, logo and dice rolls work. Update test on a scratch copy: after a `?v=` bump and one normal reload the new page shows, only the newest copy of the logo is saved, and the saved-entry count stays flat across reloads. Icon image checked by eye. 0 new JS errors online (the load-time `play()` error is the known Planner #15 item).
- Inconsistency found, not fixed: offline, a sound that was never played online is missing, so it fails with a console error and stays silent (seen with `dice_roll3.mp3`). Logged as Planner #18.
- Not done on purpose: no iOS-specific meta tags (`apple-mobile-web-app-capable`); add only if iOS Home Screen behaves badly.
- Needs a real-device check: Android Install prompt and installed icon (maskable crop, wings not clipped; if clipped, step down to #3-#5), iOS Add to Home Screen icon and standalone launch (iOS untested in Stratosphere), offline launch in airplane mode, and that a new release shows after one reload.

### v1.05 (2026-12-05)

- [x] Movement dice count selector (Q6): Move 1 and 2 buttons are now selectors with the same red highlight as Hero and Monster. Default 2. Tapping a number only selects it.
- [x] `index.html`: `dicecount` gets `movedice:2`; Move buttons call `select_count('movedice',n)`; ROLL MOVE rolls `dicecount.movedice`; `select_count` loops over 2 buttons for Move (6 for Hero/Monster); `loadpage` highlights the default Move selection.
- [x] Unchanged on purpose: tapping a die rolls just that die, ROLL BOTH stays combat only, CLEAR ALL clears dice but keeps all three selections. `roll_movediejustone()` is no longer called by any button (left in place, not removed).
- [x] Updated version label to v1.05.
- Verification: headless browser at 360x640, driving the real page. Default selection is 2; tapping 1 selects without rolling; ROLL MOVE with 1 rolls die 1 and leaves die 2 blank; with 2 rolls both; CLEAR ALL keeps the selection and blanks dice; tapping die 2 rolls only die 2; ROLL BOTH leaves Move dice blank; Hero/Monster selectors unaffected. Screenshot checked. 0 new JS errors: the one `play() failed ... user didn't interact` error on load is the same on the unmodified v1.04 (the load-time sound, Planner #15).
- Needs a real-device check: red highlight and button size on the Move selector on a phone, and the rolls themselves with real touch.

### v1.04 (2026-12-03)

- New movement numerals (Q5): added a Move symbols switch in Settings: Classic (pips, default) or New (Pirata One numerals) with a sharp top-left shadow. Works with all five movement colors.
- Updated version label to v1.04.
- Testing: headless browser at 360x640. All five colors with both symbol sets loaded with no errors, default was pips, and Clear left movement dice blank. Not tested on a physical phone.

### v1.03 (2026-12-03)

- Code-drawn combat symbols (Q4): skull and shields now come from the embedded symbol sheet, recolored per style over the five blank PNGs.
- Classic/New switches (Q4): separate for Hero and Monster in Settings. Both default to New.
- Code-drawn movement dice (Q4): color gradient, thin edge outline, reduced corner bevel and sharp top-left pip shadows. Added Jungle (green, white pips).
- Images still needed: images/gui/ (logo, background) and images/dice/ hq21_combat_blank.png, fl_combat_blank.png, tfh_combat_blank.png, veil_combat_blank.png, jod_combat_blank.png. All other dice PNGs are no longer used.
- Updated version label to v1.03.
- Testing: headless browser at 360x640 with only the images listed above. All five styles with both symbol sets loaded with no errors, and Clear mid-roll left combat dice blank. Not tested on a physical phone. Audio not listened to.

### v1.02 (2026-12-03)

- Count selectors (Q1): Hero and Monster number buttons now only select a count (highlighted). Starts at Hero 3, Monster 2.
- Roll buttons (Q1): added ROLL HERO, ROLL MONSTER and ROLL MOVE (rolls 2). ROLL BOTH replaces ROLL ALL. CLEAR ALL kept, and Move 1/2 buttons still roll instantly.
- One-screen auto-fit (Q2): added a viewport tag and scaling to fit screen width and height, centered on black.
- Space savers (Q3): tap a die to re-roll it (small Roll buttons removed), style pickers moved into a SETTINGS panel, smaller logo, tighter row spacing.
- Updated version label to v1.02.
- Testing: headless browser at 320x568, 360x640, 412x800 and 800x360. Selectors, roll buttons, die taps, Clear mid-roll and settings behaved as expected. Not tested on a physical phone. Audio not listened to.

### v1.01 (2026-12-03)

- Fixed fast-tap bug: clearing, re-rolling or changing dice style now stops old animations and drops waiting group rolls in that group.
- Added Veil movement dice: restored the commented-out code and option, with its own ID (dice_move_veil).
- Enabled roll sounds 5 and 6: raised the sound cap from 4 to 6.
- Updated version label to v1.01.
- Testing: checked in a headless browser. Clear mid-roll, quick 6-then-1 taps, Veil movement dice and sound file selection for 1-6 dice behaved as expected. Audio not listened to.

### v1.0 (baseline)

- 6 Hero and 6 Monster combat dice, 2 Movement dice
- Group rolls, single-die rolls, Roll All and Clear All
- Combat dice styles: Core, Light, Frozen, Veil, Jungle
- Movement dice styles: Core, Light, Frozen
- Roll animations and sound effects
