# Expression Puppet — desktop integration

Expression Puppet is a single-player face and pose activity with eight
expression challenges and a free-play mode. Look, smile, eyebrow and pose
values have one canonical, clamped model write path shared by sliders and
pointer dragging. Match scoring uses only the application model values.

The app exports synchronous `mount(host)` and owns its Canvas2D presentation,
animation loop, input listeners, synthesized audio and file subscription.
Closing or losing focus pauses the activity, and disposal is idempotent.

Save and Open use the signed-in desktop's My files through
`host.storage.mirrorFileContext()`. Projects contain canonical pose values,
challenge and score state, all six pose slots and RNG state. Loading validates
every range and slot before replacing the current activity, then resumes paused.
Files-route launches restore directly without a second file picker.

## Current limitation

No authored `expression-puppet.riv` is included. The face is an explicitly
labeled procedural development fallback. `src/rive/contract.ts` records the
required `Main` artboard, `Presentation` state machine, five numeric inputs,
`blink`/`celebrate` triggers and authored visual states. The Rive artwork gate
remains open, as does physical-phone testing.

Save captures the encoded project and destination before asynchronous work,
keeps the desktop close guard active while the write is pending, and preserves
newer edits if controls change during the operation. Open verifies a stable
snapshot after confirmation and after the file read. The app pauses when its
window loses focus, is hidden or rolled up, or the browser loses visibility.
The bundled Rive WASM notice is retained in `LICENSE.rive.txt`.

Changing a challenge updates its target values immediately, including while
paused. The displayed score is the last match; press **Match pose** to score
the current expression. Saving or opening pauses the activity and updates the
Resume button. Saving preserves a destination typed while the write was in
progress and refuses to recreate a previously saved file that was deleted.
Local registered-account desktop and phone-sized tests matched a challenge,
saved and reloaded a pose slot, synced and reopened in a fresh browser, and
exercised the changed-destination and deleted-file guards. Physical touch and
authored Rive art remain unverified.

## Verification

```sh
npm run typecheck --prefix apps/games/04-rive-interactives/expression-puppet
npm test --prefix apps/games/04-rive-interactives/expression-puppet
node tests/expression-puppet-browser.test.mjs
CODI_PHONE=1 node tests/expression-puppet-browser.test.mjs
node tests/expression-puppet-account.test.mjs
```

## Design requirements

The original [design brief, controls, save rules, artwork and acceptance plans](design/README.md) are retained as reference. They describe targets; the implementation and qualification status above takes precedence.

## WebOS guest files and rendering

Guests can save Expression Puppet in the current tab. Use the game's Open control
to choose a save in Files. Download **Expression Puppet.game.json** from Files to
keep it after the tab closes. Guest saves do not sync to an account.
Signed-in sessions continue to use account files. Reopen the game after
changing accounts.

In the December 15, 2026 private Chromium preview at 1366 × 810, automated
guest checks saved the initial state, closed the window, reopened the file
through the game and saved it again. The downloads matched byte for byte
within each session. Reopening took 2.8 seconds on the NVIDIA RTX PRO 6000
and 2.8 seconds with SwiftShader. A separate WebGL probe confirmed
the browser renderer. This workflow ran with software rendering. Gameplay
performance, touch controls and signed-in recovery require separate checks.

Run the storage regression tests with Node 24 using
`node --test tests/game-workspace.test.mjs`.

## Desktop gameplay and recovery · December 15, 2026

Drag the eyes or use the sliders to copy the target, then choose **Match pose**. The face now follows the app window size. Resizing the drawing buffer no longer expands the grid row.

The desktop preview tiled the window, maximized it again and checked that the face stayed stable and its center remained visible. It also matched two poses, saved between challenges and reopened the file. To check sizing alone, open `tests/resize.html` in Chromium and look for PASS.

These automated guest checks passed in a private Chromium preview at 1366 × 810 with both an NVIDIA RTX PRO 6000 and SwiftShader software rendering. A separate WebGL probe identified each renderer. The checks cover this workflow and do not measure frame rate or establish phone, XR or signed-in compatibility. Guest saves last only in the current tab. Download a copy from Files before closing it.
