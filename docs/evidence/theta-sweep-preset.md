# Evidence - theta-sweep-preset

Task: make the theta sweep a preset with a pinned angle list, and let
`?scene=rod&sweep=theta` select it. Date: 2026-11-30. Branch:
`plan/theta-sweep-preset`.

## What changed

`turbulence.html`:

- `THETA_SWEEP = [0, 15, 30, 45, 60, 75, 90]` (degrees) and a new rod preset,
  `Theta sweep (0-90 deg)`, whose third element is
  `{ sweep: "theta", theta: THETA_SWEEP }`. Its apply function turns on the
  banded drive (`bandAmp = 0.25`), so the rod readout's reference axis is the
  imposed 45-degree shear - the theta the predicted `cos(2*theta)` sign change
  is written in - and starts at `THETA_SWEEP[0]`.
- `thetaSweepOptions(meta)` is the one place the list becomes `<option>` HTML;
  `buildSweep()` renders the `#sweep` selector from it. Options and preset
  cannot drift because there is no second copy.
- `applyPreset(i, thetaIndex)` restarts from a fresh solver at the selected
  angle, so every step of the sweep starts from the same deterministic state.
  `setSweepTheta(i)` is the selector's change handler; a hand-set rod angle
  slider clears the selector, so it never shows a step the rod is not at.
- `resolveDeepLink(search)` (scene-setup section) returns
  `{ scene, preset, warm }`; `sweepPresetIndex(sweep, sc)` finds the preset by
  its `sweep` tag. The boot block calls it and applies `preset` when `>= 0`.
- Unknown scene still falls back to `cascade`; a sweep the scene does not carry
  is ignored (`preset = -1`). The `warm` clamp is unchanged (20,000).

`test/turbulence.test.mjs` now also extracts the `knobs .. rendering` section
(`KNOBS`, `PRESETS`, `applyPreset`, `switchScene`) and the field guide, so the
test can drive the real preset path.

## The test

`the theta sweep is a preset, and a deep link selects it` asserts, in order:

1. `sweepPresetIndex('theta', 'rod')` is found and is not preset 0 (the scene
   default);
2. the preset's list is exactly `[0, 15, 30, 45, 60, 75, 90]`;
3. the options rendered by `thetaSweepOptions(meta)` parse back to exactly that
   same list;
4. `applyPreset(idx, 3)` puts the rod at 45 deg with `bandOn` true;
5. `resolveDeepLink('?scene=rod&sweep=theta')` gives scene `rod` and the
   sweep's index, whose meta tag is `"theta"`;
6. `?scene=mhd&sweep=theta` -> `preset = -1`; `?scene=nope&sweep=theta` ->
   scene `cascade`, `preset = -1`.

## Measured

New test alone (post-change):

```
$ node --test --test-name-pattern="theta sweep" test/turbulence.test.mjs
✔ the theta sweep is a preset, and a deep link selects it (7.5134ms)
ℹ tests 1  pass 1  fail 0
```

Fails without the change - the new test file run against `HEAD`'s page
(`git show HEAD:turbulence.html` in a temp dir with `test/` copied in):

```
$ node --test --test-name-pattern="theta sweep" test/turbulence.test.mjs
ReferenceError: sweepPresetIndex is not defined
  ... (extraction return object)
✖ test\turbulence.test.mjs
ℹ tests 1  pass 0  fail 1
```

The old page also has no third element on any `PRESETS.rod` entry, which is the
same absence the assertions above look for.

Full suite, uncontended, after the last edit:

```
$ node --test
﹣ turb2d --selftest reproduces the published dual cascade (0.33ms) # target/release/turb2d.exe is not built
✔ ... (11 lab tests)
ℹ tests 12  pass 11  fail 0  cancelled 0  skipped 1  todo 0
ℹ duration_ms 67728.22   (wall 68 s; node_exit=0)
```

The 12th test is the native `--selftest`; it skips because
`target/release/turb2d.exe` is not built in this worktree, exactly as its own
skip message says. The lab tests stand at **10 before, 11 after** - the total
RESUME.md's Tests row records.

## In a real browser (headless Chrome, no window)

`file:///.../turbulence.html?scene=rod&sweep=theta`, driven over CDP in
headless Chrome (`--headless=new`, temp profile), evaluated on the live page:

```
link: {"scene":"rod","preset":"6","presetName":"Theta sweep (0-90 deg)","sweepShown":true,
       "sweepValue":"0","options":["0 deg","15 deg","30 deg","45 deg","60 deg","75 deg","90 deg"],
       "rodDeg":0,"bandOn":true}
step to 45: {"rodDeg":45,"selected":"3","scene":"rod"}
after scene switch: {"sweepShown":false,"scene":"cascade"}
```

So the deep link opens the rod on preset 6 (named), the selector renders exactly
the seven preset angles, stepping it to 45 deg moves the rod to 45 deg, and
switching to a scene without the preset hides the selector.

## Not run, and why

- No theta sweep was executed (no simulation per angle, no new flux numbers).
  This row is the preset and its pinned list; a 512^2 theta sweep is about an
  hour of single-core CPU per the README, and no published number moves.
- The boot block is not executed by `node --test` (the repo's convention: the
  test evaluates the solver, scene and preset sections only). The deep-link
  decision is tested in `resolveDeepLink`; the two lines that consume it set
  the preset dropdown and call `applyPreset`. No browser window was opened on
  the person's desktop.
