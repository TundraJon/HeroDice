# HeroDice
HeroQuest Dice Roller

Current version: v1.42

## Build Planner

For later consideration. Not ready to build.

| # | Item | Notes |
|---|------|-------|

## Build Queue

Defined and ready to build.

| # | Item | Definition | Target version |
|---|------|------------|----------------|

## Build Log

Older entries (v1.0 to v1.37) are in BUILD_LOG_ARCHIVE.md.

### v1.42 (2026-12-07)

- [x] #3 Landscape layout (your pick of mockup A) and the Settings [X]. `index.html`: new `@media (min-aspect-ratio: 1/1)` block at the end of the CSS: `.panel` becomes an 820px, four-column grid; the logo is small across the top; row 2 Hero (left half) and Monster (right half); row 3 Move under Hero and the battle strip under Monster; row 4 CLEAR ALL and SETTINGS under the Hero half and ROLL BOTH under the Monster half (`.dicecontrols` is `display: contents`); credit line last. The parchment is the same background image stretched to the panel, as in portrait. Basic uses the same grid with the Monster side hidden (right half empty). Portrait is untouched. New `is_landscape()` (same test as the CSS); `fit_screen()` skips the spread extra in landscape; `settings_room()` no longer grows the panel in landscape.
- [x] Settings box: new `.settingsheader` (title row, pinned with `position: sticky`) holding the new red `.closex` X button (id `closesettings`, same `toggle_settings()`, fixed Core move-die red gradient, 38px square); the CLOSE button is removed. In landscape the box is centered in the panel (600px wide, 300px max height) and its content scrolls under the pinned header.
- Version buster `?v=142` on all five references, label v1.42.
- Verification: real app in headless Chromium, 0 JS errors. Portrait at 412x915, 360x640, 320x568 in plain, rolled and Basic states is pixel-equal to v1.41 (credit-line digit aside). New suite (t27, 90 checks): landscape at 915x412, 800x400, 667x375 and 1024x600 in Full and Basic: Hero left with Move directly under it, Monster right with the strip under it, buttons under the right halves, nothing off screen or overlapping, rolling and the battle sentence work; rotating portrait to landscape and back keeps every die, the sentence and the pill and re-fits; Settings in portrait, Basic, 320 wide and landscape: the X is inside the top-right of the box, red, on screen, does not touch the title, closes it, CLOSE is gone, the header and X stay put while the content scrolls, the name box can be reached; Layout switch works from the landscape box. Dice size at 915x412 is 78px (portrait about 72px). Regression t13, t19, t20, t25 and the roll-timing check pass. Older scratch tests had CLOSE clicks replaced by the X and their 800x400 portrait-stack position checks (t26) now fail by design.
- Found while testing and fixed in this build: the first pinned header let scrolled text show above the title (sticky `top: 0` stuck below the box's padding); it is now `top: -15px`.
- Inconsistency logged, not fixed: in landscape Full, when the screen is width-limited (for example 667x375 or 1024x600) the panel is shorter than the screen, so black bars show above and below it. Basic fills the screen height.
- Not changed on purpose: the Settings layout, Planner, sounds, the Hero/Monster/Move code.
- Needs a real-device check on the Pixel 7: landscape layout (the dice size and spacing), the parchment stretched wide, the Settings box scrolling and the X in both orientations, rotating the phone mid-roll, Basic landscape with the empty right half.

### v1.41 (2026-12-07)

- [x] #22 Shared Hero/Monster code (your pick of option 1). `index.html`: new `side_style(side)`, `side_symbols(side)`, `reset_side(side)`, `roll_side_die(side,n)`, `roll_side_dice(side,count)`, `resolve_side_die(side,image,face)`, `roll_side_multi(side,count)` and `style_from_radios(prefix)`, with `side` being `"combat"` or `"monster"` (also the `pendingroll` key, the die id prefix, and with "dice" added the group name). The old functions `reset_combatdice`, `reset_monsterdice`, `roll_combatdie`, `roll_monsterdie`, `roll_combatdice`, `roll_monsterdice`, `resolveDieCombat`, `resolveDieMonster`, `roll_combatdiemulti`, `roll_monsterdiemulti`, `toggle_dice_hero` and `toggle_dice_monster` keep their names as one-line wrappers; `roll_*diesingle`, `roll_both`, the Move group and all HTML are untouched. Version buster `?v=141` on all five references, label v1.41.
- Verification: real app in headless Chromium, 0 JS errors. Old (v1.40) and new run through the same queued `Math.random` sequences give identical results in every case: ROLL HERO, ROLL MONSTER, ROLL BOTH, single-die taps, a mid-flip CLEAR ALL, a style change during a pending roll (dice states, sentence, math line, both pills, and the new die image all equal). Suites t13, t19, t20, t25, t26 and the roll-timing check pass. Screenshots at 412x915, 360x640, 320x568 and 800x400 in four states match v1.40 except the version digit in the credit line.
- Correction to the estimate: the spec said about 100 fewer lines. Actual is about 17 fewer (122 added, 139 removed) because of the new comments and the kept wrappers; the gain is one place to change each rule, not size.
- Not changed on purpose: the Move group, the single-die and ROLL BOTH functions, behavior.
- Needs a real-device check on the Pixel 7: Hero, Monster, ROLL BOTH and a single-die tap all still work and sound right; changing Hero or Monster style still clears that group.

### v1.40 (2026-12-07)

- [x] #21 Page structure fixes (your pick of option 1, accepting the small shifts). `index.html`: added `<!DOCTYPE html>` and `<html lang="en">`; the `<style>` block (with its `<!-- STYLE -->` comment) moved inside `<head>` (it sat between `</head>` and `<body>`). The page now runs in standards mode (`document.compatMode` was `BackCompat`, now `CSS1Compat`).
- [x] Hero defend overkill line: `is muttering, "Ho, ha-ha, ..."` is now `mutters, "Ho, ha-ha, ..."` (`HEROQUEST_COMBAT_OUTCOMES.defend.overkillDefense.verbs`, from your request).
- Version buster `?v=140` on all five references, label v1.40.
- Verification: real app in headless Chromium, 0 JS errors; before/after screenshots at 412x915, 360x640, 320x568 and 800x400 in four states (plain, rolled, Basic, Settings open). Horizontal positions and die sizes are identical; at 412x915 the Hero row sits about 5px lower, Monster about 3px, Move about 1px, the bottom buttons and credit line did not move; nothing overlaps or clips. Tests t13, t19, t20, t25 and the roll-timing check pass. The t26 "Full unchanged vs v1.31" position checks fail by design (the shifts above); its other checks pass.
- Inconsistency logged, not fixed: t24's 150% text-zoom check (Battle text aligned under Monster) fails as it did before this build.
- Not changed on purpose: no CSS compensation for the shifts, the rest of the page.
- Needs a real-device check on the Pixel 7: the layout looks right (spacing above the Hero row slightly larger), Settings box still lines up, landscape unchanged in feel.

### v1.39 (2026-12-07)

- [x] #17 Decelerating roll timing. `index.html`: new shared `flip_die(image,animid,delays,faces,show,result)` plus `roll_delays_combat` (50, 70, 100, 150, 230ms) and `roll_delays_move` (40, 55, 75, 100, 150, 230ms). `resolveDieCombat`, `resolveDieMonster` and `resolveDieMove` now call it instead of their own chains of `show` / `sleep` / `animid` checks (names and signatures unchanged; each passes its own show function and the same face sequences as before). A random 0 to 100ms is added to the first pause of each die, so dice land one after another. Kept: the `animid` guard (checked after every wait, and again by the caller before it records the result), `result=null` and `flipping=true` set immediately, `unused` removed, the totals updates at start and landing, the dice odds (untouched). Version buster `?v=139` on all five references, label v1.39.
- Verification: real app in headless Chromium, 0 JS errors at 412x915 and 320x568. Frame timestamps: each Hero/Monster die flips for about 600-700ms and each Move die about 650-700ms (was about 500 and 450), step gaps grow as specified, landing times differ between dice, a reset mid-flip leaves no stale face, the battle sentence never shows while a die is still flipping. Regression t13, t19, t20, t25, t26 pass. Test notes: the older tests' fixed waits were too short for the longer roll (t25 waits raised) and their queued `Math.random` now skips the stagger's random call, so the queue still feeds only the dice.
- Not changed on purpose: dice odds, face sequences, tumble or vibration or sound, the shake sound timing.
- Needs a real-device check on the Pixel 7: the slowing-down feel, that six dice landing one after another doesn't feel too slow, and that Move dice still feel right.

### v1.38 (2026-12-07)

- [x] Five Attack-mode overkill lines replaced with funnier ones (Jon's picks). `index.html`, `HEROQUEST_COMBAT_OUTCOMES.attack.overkillDefense.verbs` only (hero 0 skulls, monster rolls all black shields). Replaced, in slot order 1, 2, 3, 7, 8: "high-fives its own shield", `whispers "Not today" to a breeze`, "sneaks a peek over the shield to see what happened", "checks to see if anyone saw that heroic block", "drops into a combat crouch to look cool". Slots 4, 5, 6 kept as they were. Version buster `?v=138` on all five references, label v1.38.
- Verification: real app in headless Chromium: 200 draws gave all 8 variants, none over two lines at 320, 360 and 412 wide, 0 JS errors; t19 passes.
- Not changed on purpose: the Defend-mode (hero) overkill list from v1.37.
- Needs a real-device check on the Pixel 7: the new lines read well in the strip.

Saved SVG and text reference data is in SAVED_DATA_ARCHIVE.md (live copies are in `index.html`).

Dice artwork (SVG sheets, colors, die recipes) for reuse is in SVG_FILES_USED.md.
