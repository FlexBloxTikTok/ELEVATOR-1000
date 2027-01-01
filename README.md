# ELEVATOR 1000

A hand-crafted, mobile-first 2D elevator survival game.

## Play
Open index.html in a modern browser, or enable GitHub Pages in Settings → Pages → Deploy from branch → main → root folder.

## Controls
Use the on-screen joystick to move left and right. Tap INTERACT to open a crate when one is present. No up, down or jump controls.

## Opening
The official challenge notice appears on every new session. The close button unlocks after 10 seconds. The game attempts to narrate the notice using browser speech synthesis without requesting microphone or other permissions. Voice availability and voice selection depend on the browser/device; it cannot guarantee a male voice or offline playback on every device. The red blanket is then thrown aside to reveal the Gaming PC.

## Game systems
- Start at floor 1000; aim for floor 0.
- Earn money per floor.
- Crates arrive on the left.
- Manage hunger and thirst.
- Health is shown briefly after damage.
- The Gaming PC contains Emergency Help, Order Food & Drink, Upgrade, and Lift Control.
- Floor 100 contains the special Emergency crate.

## Files
- index.html — game structure
- style.css — original elevator art direction and responsive layout
- game.js — gameplay, joystick, opening, narrator attempt and PC apps

## Important technical note
This is the first playable browser build, not an Android APK yet. A truly bundled, guaranteed male narrator requires a recorded/generated voice asset packaged with the app. Browser speech synthesis uses voices provided by the browser/device, so availability varies. No flashing effects are used.


## Three challenge modes and completion rewards
- **1,000 floors:** complete Floor 0 to earn **$100,000,000** and the **1K Mode Champion** badge.
- **3,000 floors:** choose Next Mode after the first completion to earn **$1,000,000,000** and the **3K Mode Champion** badge.
- **10,000 floors:** choose Next Mode after the second completion to earn **$100,000,000,000,000** and the **10K Mode Champion** badge.
- Each completion displays a unique claim code and a copy button. Send the code to the Game Owner on Discord to request the matching Mode role. Role assignment is manual; the game does not connect to Discord or assign server roles automatically.
- Closing and reopening the game starts a fresh session at Floor 1000.
