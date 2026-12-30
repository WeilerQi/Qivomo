# Changelog

Release history for Qivomo, newest first. Each entry describes what changed from a user's point of view — what you can see or feel, not how it was implemented.

**How versions are numbered**: the last digit always moves one step at a time (1.2.3 → 1.2.4 → … → 1.2.9 → 1.3.0). The middle digit only bumps once the last digit reaches 9, and the first digit is reserved for architectural changes.

---

## v1.5.3 — 2026-12-31

**Added**

- **Profiles now carry the full feel**: share codes and JSON exports can include mouse, keyboard, gamepad and safety-mode settings. When importing, pick exactly which groups and fields to take — mouse / keyboard / gamepad / safety mode — so someone else's tuning never overwrites yours wholesale.
- **Tuning ownership and copying**: Settings shows which profile owns the current tuning and saves changes back automatically; you can copy the current feel to other profiles, and new profiles inherit the last feel used for that game.
- **Choose a layout before launch**: when a game has several layouts, pick one before it starts, grouped into My layouts / Downloaded layouts. Edit and delete pickers use the same grouping.
- **Rebuilt joystick curves**: six presets — Default, Delayed input, Instant response, High performance, Balanced and Custom — with a draggable curve grid, centre / edge sliders and hover readouts; dragging any point switches to Custom.
- **Joystick sprint key**: alongside Hold to sprint, a new Tap to latch mode: tap the sprint key once to keep sprinting, tap again to stop. Empty-hand start lets you tap sprint with no direction held to run straight ahead.
- **Cycle items with keys**: mouse-wheel actions gain separate Previous / Next item bindings; swipe-control item bars support direct per-slot keys, one slot per press, up to 20 slots.
- **Tap / hold split on one key**: the same key can do one thing on a tap and another on a hold (e.g. right-click tap to aim, hold for over-the-shoulder aim). Works for both tap and hold controls; the threshold defaults to 100 ms and can go down to 50 ms, so holding doesn't fire the tap action first.
- **Swipe control upgrades**: combo-key triggers, A→B endpoint snap (to a control or free coordinates), and optional hold at the start / pause at the end for charging, dragging or precise drops.
- **Continuous camera overscroll and smoother camera**: touch points can extend beyond the screen edge after hitting it, reducing re-anchors and centring stutters; new exponential acceleration and wheel easing options; edge re-anchor is on by default and the refresh camera key defaults to the left mouse button.
- **Rebuilt keyboard settings**: data-driven boards for 104 / 87 / 75 / 65 / 60 layouts, live key testing and calibration, usage / conflict stats and per-device calibration. You can capture raw keys without calibrating first; calibration uses only the keys you actually press, with no built-in brand assumptions.
- **Gamepad axis auto-detection and calibration wizard**: axes are identified by physical traits (centre-resting sticks vs. triggers), so non-standard pads no longer assume LT = Z / RT = RZ. If auto-detection fails, follow the wizard: push the two sticks and pull the two triggers; the result can be reverted in Settings.
- **Read-only mouse overview**: a top-down diagram of a real mouse with side buttons in their proper places; hovering the mouse highlights the matching button.
- **Floating-ball settings match the main app**: keyboard, gamepad and general settings inside the floating ball use the same content and state as the main app. Edit panels and sub-layout dialogs now fit landscape phones better, with a two-column layout.
- **Touch output mode switch**: Auto, Mouse only, and Finger + mouse, for devices that behave differently; while the keyboard is exclusively captured, the system IME takes over when it appears and gives control back when dismissed, so typing doesn't fire mapped keys.
- **Visual awareness engine (experimental, off by default)**: load screens, ultimate camera-lock recovery and automatic pointer show / hide are gathered into one group with a master switch. Everything is off by default; turning the master switch off keeps child values and greys them out. Once enabled, local calibration presets (centre / right / left / full screen) help record a baseline from familiar screens. It is tuned mostly on Genshin Impact so far and may misfire in other games — turn the master switch off if it does. Leaving it off doesn't affect manually tuned settings.
- **Clearer import errors**: an incomplete share code, missing prefix or damaged content marks the field red with a specific reason; the red message shakes once with a system haptic tick, and no redundant toast is shown.

**Improved**

- The pointer resets to the screen centre every time it goes from hidden to visible instead of restoring the last parked position; a pointer already on screen is not pulled back. The gamepad cursor also starts from centre each time.
- Multi-bind and simultaneous rapid-tap dispatch are more stable; taps are staggered, so the pointer, joystick and clicks lag less.
- High-performance pointer dragging feels more responsive on 120 Hz displays, and hotspot drift is fixed.
- Wheel scrolling eases according to the screen refresh rate; dialogs and lists scroll more smoothly and long lists fade at the edges.
- Exclusive keyboard typing: the system IME only takes over while its controls are visible and releases when closed; the in-game "add input method" control and tapping an input field follow the same rule.
- The control detail panel, target picker and two-column sub-layout editor gain proper morph, bounce, fade and smooth scrolling; the breadcrumb header stays fixed and page switches no longer flash.
- Gamepad key testing and calibration are merged; physical keys show even when the mapping service is running but mapping hasn't started; the device list distinguishes Bluetooth mice, keyboards and touchpads, with more accurate connection type and battery.
- The profile card's Edit / Delete hit area spans the full card height; the feel list shows app icons and drops hard-to-read package names.
- The support reminder is a separate explanatory dialog; payment options only appear after you confirm.

**Fixed**

- **Full English localization**: compatibility self-check, control details, settings, keyboard / gamepad test and calibration, tuning import, visual awareness help, service notifications and ADB errors now have English text.
- **Dynamic text is translated**: timers, counters, coordinates, hotzone names and auto-generated names switch to English too.
- **Dynamic labels covered**: enum options, calibration area presets, key names, tuning import groups and fields, and the full Disclaimer.

- Closing a tap hotzone, action area or screen hotzone with the pointer now ends the pointer session on every click path, instead of leaving it open so the next press of the toggle closes and reopens the screen.
- Fixed some gamepads reporting the right stick as triggers (pushing the right stick kept aiming and firing), and mouse movement being misread as the left stick.
- Fixed B on some pages triggering Back, leftover gamepad keys after disconnect, and failed calibration on non-standard axis layouts.
- Fixed occasional freezes where mixing finger and mouse input stopped the camera and WASD joystick; fixed camera lock-ups after tapping on some virtual-touchscreen devices.
- Fixed the visual engine, when enabled, failing to show the pointer if the mouse is moved as a map opens (showing only an "awareness takeover" hint), and occasionally not hiding it when a screen closes.
- Fixed edit-mode clicks landing on the wrong control, hover highlighting the old position, a flash at the bottom when a sub-layout closes, and missing bottom buttons in the detail panel.
- Fixed wheel scrolling bleeding through the import panel, expanding one tree row collapsing another, and dialogs jumping a whole row per wheel notch.
- Fixed the gamepad Menu (≡) key not lighting up in the key overview or working after calibration.
- Fixed false "Root · activated" / mapping-service activation states where the floating ball and pointer never appeared.
- Fixed share-code errors showing only a generic message and Next doing nothing without telling you why.

**Notes**

- Signed with the same key as 1.5.2: **upgrades from 1.4.6 onward install directly and keep your profiles**.
- Old four-step joystick curves fall back to the new **Default** preset after upgrading; the old saved curve values are no longer used and can be re-selected or tuned in Custom.
- The visual awareness engine and all its children are off by default; turning the master switch off keeps child values and greys them out. It is best validated on Genshin Impact only and may misjudge other games — it is optional.
- Since v1.5.2 the old D-pad has been replaced by the Wheel; profiles coming from older builds still need to re-add Wheel controls.
- v1.4.5 remains the oldest rollback target; rolling back requires uninstalling and wipes local profiles.

## v1.5.2 — 2026-12-21

**Added**

- New **Wheel** control replacing the old D-pad: hold the trigger to open the wheel, move the mouse to pick a sector and release; supports hold / tap, persistent selection and multi-page flipping.
- Wheel inner area supports cancel zone, direct tap and inner touch points; sector count, rotation, radius and inner radius are adjustable, with per-page shapes.
- Sub-layouts become a **page tree** with multi-level pages, shared hotzones inherited from master containers, per-page pointer mode (show / hide / keep) and per-page exit keys.
- New **tap hotzones**: click a region with the pointer to switch pages, with optional delay, tap pass-through and clearing upper pages as the new bottom.
- New **exit hotzones**: tap the region or press the exit key to go up one level in the page tree; long-press the exit key to return to the regular layout.
- New compatibility self-check and full diagnostic bundle covering page switches, hotzone hits, exit keys and pointer sessions.
- New camera options (hold-limit re-anchor, regular cap, joystick hold-limit re-anchor, high-frequency camera subdivision); safety mode adds a pressure simulation toggle.

**Improved**

- Sub-layout editor is now a single-screen split view with an indented page tree, breadcrumb card page picker, nested scrolling and draggable / resizable hotzones.
- Deleting a parent page promotes children one level; pages can be moved under another page with **Move to…** without losing hotzones or settings.
- Exit hotzones only allow valid ancestor or back/home targets, with invalid choices greyed out and explained.
- Joystick gains a lock key that holds the current direction and sprint gear; control detail panels are regrouped with segmented rows.
- Bottom navigation sliders overshoot only once; overlay and list animations, scrolling and hover feedback are smoother.
- Compatibility self-check is colour-coded with fewer false positives; device classification gains a two-column fallback.

**Fixed**

- Fixed sub-layout back order, duplicate switches on rapid taps, lost child levels when deleting a parent, and exit keys skipping pages.
- Fixed editor scroll bleed, sluggish regular/properties switching, missing or bouncing close animations, and panel flicker on open.
- Fixed camera getting stuck after re-anchor, scoped aiming jumping at edges, tap fire jumping sideways, slow camera movement being ignored, and high-performance cursor hotspot drift.
- Fixed wheel selections blocked by the cursor, high-performance cursor stutter while the wheel is open, and same-key pointer close anomalies.
- Fixed mapped keys doing nothing on some ColorOS / Android 17 devices where cursor clicks and drags still worked; touch injection now falls back to the virtual touchscreen when the system rejects it.
- Fixed the combo key control's "Add combo key" accepting only a single key; multi-key combo capture works again.

**Notes**

- Uses the same signing key as 1.5.1; upgrades from 1.4.6 onward install directly and keep profiles.
- Old D-pad controls are dropped on upgrade and need to be re-added as Wheel controls.
- v1.4.5 remains the oldest rollback target; rollback requires uninstalling and wipes local profiles.

## v1.5.1 — 2026-12-09

**Improved**

- The update-notes dialog scrolls now, so long notes can be read in full.
- Updates are checked whenever you come back to the app, no restart needed.
- Update downloads now come from GitHub, so you never get a .zip that needs renaming.
- The gamepad diagram uses a new board, with every key position aligned more accurately.
- Left and right sticks can each be set to four directions.
- L3 / R3 are now their own spots on the small pills beside each stick.
- Tap any empty spot on the diagram to clear the selection.
- Calibrating a key shows a small spinning ring while it waits for your input.
- The gamepad wizard walks through every button instead of demanding four face keys, and it can be finished early.
- Some breathing room above the diagram.

**Fixed**

- Settings no longer jumps to the activation page when you tap an empty spot.
- The mouse section no longer lists an unrecognized device.
- LB / RB light up instantly instead of filling up like a water level.

## v1.5.0 — 2026-12-06

**Added**

- New **horizontal compensation assist**: while a mouse button is held, left-right movement is amplified so pulling the pointer back takes less effort. It does not detect a direction and is not auto-aim.
- New **IME control**: type in-game even while the keyboard and mouse are exclusively captured.
- New **sub-layouts**: several layouts per profile, switched with a key, renameable and deletable.
- New **Chinese / English UI**: pick the language in Settings, effective immediately, no restart.
- **Standard and Lite builds** are packaged separately and can be installed side by side; the Lite build ships separately.
- A weekly **support reminder**: the dialog appears once on Fridays when you open the app, at most once per day, and it also shows for people who have already supported. It has a "Don't remind me again" option that turns it off for good.

**Improved**

- Desktop icons and web links highlight under the pointer again, exactly where the pointer is.
- Hover targets the **arrow tip** instead of the icon's top-left corner, so links no longer light up before the pointer reaches them; fine adjustment is in Settings.
- Importing a profile asks whether to **add a copy** or overwrite, instead of silently replacing what you have.
- Exporting can target all profiles or a single one, and uses the system file picker.
- Joystick gains a **fan-shaped** direction mode, and steppers accept typed values.
- Key hints show only briefly on press, so the overlay no longer affects image quality.
- The Settings page remembers where you left off.

**Fixed**

- Tapping the overlay menu or control details required two taps; now one is enough.
- The left button did nothing at all after entering a game.
- Mouse buttons were consumed by a profile on the desktop, leaving the system UI unresponsive.
- One wireless receiver appeared as two entries in the device list.
- The pointer could not reach the right and bottom screen edges.

**Notes**

- Signed with the same key as 1.4.6, so it installs over the top and your profiles are kept.
- The oldest installable version is still 1.4.5; rolling back requires uninstalling first.


## v1.4.6 — 2026-11-03

**Added**

- New **Support the developer** entry on the About page, with Bilibili, Alipay and WeChat. If the matching app is installed you are asked once before it opens; if not, the browser takes over, so a tap never does nothing.
- The Alipay and WeChat QR codes can be viewed and saved to your gallery inside the app, so you can scan them later.

**Improved**

- The four About page entries are reordered: About the developer → Support the developer → Disclaimer → Check for updates.
- **Check for updates** now takes you straight to the Gitee releases page (recommended in mainland China); the GitHub repository is still being set up.
- The download is much smaller: about 7.2 MB → 1.8 MB, so installing and launching are both faster.

**Notes**

- **This release is signed with a new key, so upgrading from an older version requires uninstalling first.** Android will not install it over a package signed differently. Uninstalling wipes your configuration and the "disclaimer accepted" state — export your configuration under **Settings → General → Export** in the old build, then import it after installing.
- This is a one-time change: from v1.4.6 onward all releases share the same key, and later upgrades install over the top.
- v1.4.5 remains the oldest version you can roll back to.

## v1.4.5 — 2026-11-02

**Improved**

- The disclaimer shown on first launch has clearer footer wording: "Please read the terms" until you reach the bottom, then "Agreeing means you have read them and accept the risk yourself".
- You still have to scroll all the way down before **Agree** lights up.

**Notes**

- As of v1.4.5, **v1.4.5 is the oldest installable version**: rolling back later is only possible to this release, and earlier builds are no longer published.
- A rollback requires **uninstalling** the current version first (Android will not install an older build over a newer one), and uninstalling wipes your configuration and the "disclaimer accepted" state. Export a backup beforehand.

## v1.4.4 — 2026-11-02

**Improved**

- First-launch order changed: the disclaimer comes first, and the overlay permission is only requested after you agree — no permission prompt out of nowhere.

**Fixed**

- The device list no longer shows internal on-board nodes such as "fingerprint" or "power key"; only real keyboards, mice and gamepads are listed.

## v1.4.3 — 2026-11-02

**Improved**

- Rewrote the explanation for **exclusive physical input**: once enabled, Qivomo takes over keyboard and mouse input and simulates touch, so Shizuku must be authorised or mapping will not work.

## v1.4.2 — 2026-11-02

**Removed**

- Removed the accessibility fallback. It could not read mouse movement, only supported single taps, and would abruptly interrupt camera drags — in practice it was barely usable.

**Improved**

- The overlay permission request on first launch is now a "go there?" confirmation, so you can answer no and grant it later instead of being asked repeatedly.
- The bottom button on the Activation & permissions page now guides you in order: it names whichever item is missing, and shows "All permissions granted" once everything is ready.
- The top status line shows "Activated" when everything is ready, or lists exactly what is still missing.
- Profiles now switch automatically when you move to a bound app — faster to detect and easier on the battery.

**Fixed**

- Injection failures now state the actual reason and stay disabled, instead of reporting a fallback that looked like it still worked.

## v1.4.1 — 2026-11-01

**Improved**

- The overlay permission request jumps straight to the system permission page, so you no longer have to dig through Settings.
- Each unfinished item on the Activation & permissions page has a **Go to settings** button on the right that opens the matching system page.

## v1.4.0 — 2026-11-01

**Added**

- New **About** page in Settings: version, check for updates, about the developer and the disclaimer all live there now.
- First launch now asks you to accept the disclaimer: **Agree** only becomes available at the bottom, and declining exits the app.

**Improved**

- The version number that used to sit in the Settings header has been replaced by the About entry.

---

## v1.3.9 — 2026-11-01

**Improved**

- The bottom navigation bar is more compact: icons and labels sit closer together and the whole strip no longer looks loose.
- The headers of the four secondary pages (New / Edit / Settings / Activation) are now consistent: the back button is icon-only and the title follows it in the top-left corner.
- Removed the caption under the title in the Settings header.
- When editing an existing profile the bottom button reads **Edit** rather than **New**; it still reads **New** for a new profile.

## v1.3.8 — 2026-11-01

**Fixed**

- Fixed a regression from the previous release: tapping **Scenes** in the bottom navigation did nothing.
- Fixed the navigation highlight getting stuck on an invisible page that could not be reached by any tap.

## v1.3.7 — 2026-11-01

**Fixed**

- Returning from a secondary page to Scenes used to leave the bottom navigation highlight waiting for the transition to finish; it now moves as soon as you tap.

**Improved**

- The system back key, **Done / Cancel** on the edit page and the back button in Settings all update the highlight immediately too.

## v1.3.6 — 2026-11-01

**Added**

- The bottom navigation is now a single sliding thumb: tapping **Settings** glides it over from **Scenes**, passing **New** visually without switching to it.
- You can also drag left and right along the capsule; releasing snaps to the nearest entry.

**Improved**

- Icons and labels change colour as the thumb passes over them, so light text never ends up on a light thumb.

## v1.3.5 — 2026-11-01

**Fixed**

- Fixed the path Scenes → New → Settings → tap Scenes landing back on New; the three entries are now equal-level tabs that switch independently.

**Improved**

- The share code prefix changed to **QVM.** to match the app. Share codes you exported earlier still import fine.

## v1.3.4 — 2026-10-31

**Added**

- New app logo in the top-left corner of the home screen.

**Improved**

- New app icon, sharper at every density; the status bar icon is no longer a white square.

**Fixed**

- The bottom navigation bar no longer disappears when you switch to **New**.
- Scrolling down the edit page no longer pushes the back button and title off screen — they stay pinned at the top.

## v1.3.3 — 2026-10-31

**Fixed**

- Fixed the **Settings** button becoming unresponsive, seemingly doing nothing, after switching between pages several times.

**Improved**

- Removed the caption below the scene list on the home screen.
- The import button now reads just **Import**, without the down-arrow icon.

## v1.3.2 — 2026-10-31

**Added**

- Page transitions are now a circular reveal: the new page expands from the button you tapped until it fills the screen, and collapses back to it when you go back.
- **Import** moved from the bottom navigation to a floating button in the bottom-right corner of the Scenes page.

**Improved**

- The bottom navigation is down to three entries: **Scenes / New / Settings**.

## v1.3.1 — 2026-10-31

**Added**

- New capsule-shaped floating navigation bar at the bottom, gathering Import / New / Settings into one strip.
- Settings categories can be swiped left and right, following your finger.

**Fixed**

- Fixed the primary colour set in the theme not matching what was displayed (it used to be blended with a dark base).

## v1.3.0 — 2026-10-29

**Fixed**

- Fixed the leftmost strip of the screen being unreachable in landscape — the mouse pointer could not enter it and mapping circles could not be dragged into it. The editing area now covers the whole screen.

## v1.2.9 — 2026-10-29

**Fixed**

- **Cancel / Done** on the phone's editing panel are no longer clipped off screen: the panel now has a fixed header and footer with a scrolling body.
- Same treatment for the floating ball menu, so **Settings** and **Exit** are no longer clipped on small screens or in landscape.
- The key capture window on tablets is a centred card instead of one extremely wide frame.

## v1.2.8 — 2026-10-29

**Fixed**

- Fixed the page flicker when going back, for good (the previous two releases only patched the symptoms).

## v1.2.7 — 2026-10-29

**Fixed**

- Fixed blank areas of the Settings page letting taps through to the home screen and accidentally starting mapping.
- Fixed a flicker during the back animation.

## v1.2.6 — 2026-10-29

**Fixed**

- Fixed going back having no animation, with the old page simply covered by the new one.

**Improved**

- Added a transition when switching Settings categories: the highlight fades and the content fades up from below.

## v1.2.5 — 2026-10-29

**Added**

- New **app transition animations** switch in Settings, controlled separately from the floating ball menu's animation switch.
- The **Activate** button in the top-right corner of the home screen is now a status badge: "Activated" when authorised, a red dot when not.
- New overall status bar at the top of the activation page, stating plainly whether the app is activated and what is still missing.
- Reference resolution gained an **Auto (this device)** option that reads the current resolution.
- Scene cards show the icon of the bound app on the left.

**Improved**

- The scene name is filled in with the app name once you pick a bound app; it is not overwritten if you have edited it by hand.
- The custom resolution field can be cleared and retyped properly, and now has a **Save** button with error hints.

## v1.2.4 — 2026-10-29

**Added**

- New **Settings** entry on the home screen, with a redesigned in-app settings page: navigation on the left on wide screens, category tabs on top on narrow ones, grouped cards for content.
- Settings mirror the floating ball menu one-to-one; either place can change them.

**Fixed**

- Fixed the overlapping, crammed content in the previous release's settings page.

**Notes**

- The version number was rolled back from a mistaken 1.3.0 to 1.2.4; devices running the previous build can still upgrade in place.

## v1.2.3 — 2026-10-29

**Improved**

- Colour roles are now separated: the primary colour only paints window backgrounds, the secondary colour only paints buttons and switches. Changing the primary colour no longer changes text with it.
- System widgets such as dropdown menus follow the primary colour instead of showing the default dark grey.

## v1.2.2 — 2026-10-29

**Fixed**

- Fixed the key capture window covering the mouse pointer, so the crosshair was invisible.

## v1.2.1 — 2026-10-28

**Fixed**

- Fixed clicking **Done / Cancel** with the mouse while editing doing nothing and instead opening a new mapping dialog.
- Fixed taps on empty space inside the capture dialog creating a mapping.

## v1.2.0 — 2026-10-28

**Added**

- **Add mapping** no longer opens a full-screen editor; editing happens in place on the floating ball, so only translucent control circles remain and the game stays visible.
- The panel next to the floating ball lists key bindings, changes control types, and saves or cancels.
- Tap an empty spot on screen, press a key, and a bound control appears right there.

**Improved**

- Position first, bind second: picking a type drops a control you can drag into place, and binding happens in the detail panel instead of a modal dialog.

## v1.1.0 — 2026-10-28

**Added**

- New **Settings** entry in the floating ball menu: peripherals, mouse, keyboard, gamepad, general and debugging, all adjustable with immediate effect.
- The device list shows device name, connection type (wired / Bluetooth / 2.4 GHz) and battery level.
- Mouse: sensitivity (global and per-axis), polling rate, smoothing, acceleration curve.
- Keyboard: repeat delay and rate, long-press threshold.
- Gamepad: brand detection, stick dead zone and outer-ring sensitivity, response curve, trigger threshold, rapid-fire interval, vibration strength.
- Theme: primary, secondary, text and outline colours, with colour wheel, HEX and RGB in sync; bold text is optional.
- The floating ball's shape, size, opacity and position lock are adjustable; when hidden it collapses into three dots at the top of the screen.
- New debug overlays: pointer crosshair, key event log, polling-rate statistics.

**Improved**

- The old **right-click to walk** became **combo**: every member key must be held, and releasing any one releases it. Existing profiles are unaffected.

## v1.0.1 — 2026-10-28

**Improved**

- The app was renamed from KeyMap to Qivomo, with a new icon and versioned APK file names.
- Version numbering is centralised, and the home screen shows the current version.

**Notes**

- The app identity changed, so this counts as a different app: **you cannot install it over the old version — uninstall first.** Export your configuration from the old build and import it into the new one.

## v1.0.0 — 2026-10-26

**Added**

- First release (called KeyMap at the time): Shizuku authorisation takes over the physical keyboard and mouse and translates key presses and mouse movement into touch input.
- Scene profiles with per-app auto switching, macro steps, multi-touch and gestures.
- Floating ball entry point and overlay editing: drag controls into place, learn keys.
- Configuration import/export and share codes.
