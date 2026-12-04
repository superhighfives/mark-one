# To do

Everything left to do for Mark One, in one place. `NOTES.md` has the
research behind each item, and the git history has what's done.

The goal is software that feels like magic: plug in the camera, open a
video call, and it works, with nothing to press on the camera or in
Mark One.

## Next

- [ ] **A gap above "Nothing is saved to the card" (#17).** While the
  camera is live, the panel's bold line reads "In use by QuickTime
  Player", but until Mark One knows the app it's blank, and leaves a gap
  (seen in the issue's first screenshot, while focusing at 21 fps).
  `MenuView.swift` hides the line with `opacity(0)` while
  `pipeline.activeApp` is nil. That's both before the extension reports a
  client (`showClient`, from the "clnt" property) and when macOS gives the
  process no name (`Pipeline.activeApp`). Show a line that's always true
  while live instead, such as "Ready to use" or "In use", and the app's
  name once it's known.
- [ ] **Not on USB until Mark One reopened (1.0.10)** (2026-11-30,
  1.0.9, this Mac, Detailed logging): ready from 16:14, the camera left
  USB at 22:26 with the Mac awake. Until 09:00 the next morning IOKit
  didn't list it on USB, so ImageCaptureCore wasn't the cause.
  Switching the camera off and on didn't bring it back (as remembered),
  but reopening Mark One at 09:00:50 did. A user app shouldn't be able
  to change what's on USB, so this is unexplained. The log after
  reopening had rotated out. 1.0.10 logs the moment the Mac lists the
  camera on USB or stops listing it, and the state at launch, with
  Detailed logging off too. Next time, before each step (switching the
  camera off and on, then reopening Mark One), run
  `ioreg -p IOUSB | grep -i e-m5` and note the time, then save the log
  at once.
- [ ] **Not recording after a night idle** (2026-11-17, 1.0.0, work
  laptop): ready from 20:20, the camera ignored REC at 08:01 though it
  still answered over USB, until it was switched off and on. Not
  reproduced on this Mac:
  - Not the camera's own sleep (0x2f, 6) or auto power off (0xb2, 240
    minutes): with auto power off at 1 minute, it still recorded after 3
    minutes idle, both with Mark One checking the battery and with Mark
    One paused (SIGSTOP), sending nothing.
  - Not a Mac sleep of 10 minutes, or of 3 hours (2026-11-17). In the
    3 hours this Mac only reached dark wake: Mark One kept running and
    the camera answered every 30 s, so the camera was never left alone.

  - Not a night with the display asleep (2026-11-18, 1.0.3, work laptop,
    Detailed logging): ready from 22:57, it recorded at 07:13. Only the
    display slept (23:00 to 07:12); the Mac stayed awake, Mark One logged
    every minute and the camera answered every 30 s all night.

  - Not a short real sleep (2026-11-18, 1.0.3, this Mac): with the
    camera's auto power off at 1 minute, the lid shut and on battery, the
    Mac slept 07:29 to 07:41 (one maintenance wake at 07:39), and it
    recorded 8 s after waking. Auto power off is back at 240.

  Next: a night where the Mac itself sleeps, as it may have the first
  time (lid closed, or nothing keeping it awake), with Detailed logging
  on. The log should show "The Mac is going to sleep". If REC is ignored
  again, don't switch the camera off and on before reading its state.

  - Seen again, maybe not after a night idle (2026-12-04, 1.0.10 Debug,
    this Mac): the Mac slept 21:19 to 07:54. The power board, camera
    included, was switched off and on in the morning, so the camera
    started from no power. It left USB at 07:53:51 and came back at
    08:12:37, while the Mac was asleep again (asleep from 07:54:40,
    woke at 08:14:24). Mark One was ready at 08:12:41, sent REC at
    08:19:40, and 19 s later logged "The camera didn't start recording".
    The camera's screen was black with its own "One Moment" warning
    (Mark One doesn't show it). Switching it off and on fixed it. Not
    known: whether starting from power, rather than the power switch,
    or the setup in the Mac's dark wake, is the cause. Try both.
- [ ] **Extension updates.** Replacing the camera extension can leave no
  camera until the Mac restarts (see "Camera extension updates" in
  `NOTES.md`). The extension has its own build number in `project.yml`
  (4), changed only when the extension changes, and updates that don't
  change it leave it alone (1.0.0 to 1.0.1 kept the running extension,
  2026-11-16). After installing, Mark One checks that the Mark One camera
  appears within 10 s and otherwise asks for a restart, and it retries
  opening the camera's input every 2 s instead of waiting for the camera
  to be reconnected. Seen working (2026-11-18, extension 4 to 5 in a
  Debug build): the new extension was activated and the old one left
  "waiting to uninstall on reboot", the camera didn't appear, and Mark
  One asked for a restart after 10 s. 1.0.4 changes the extension, so
  its notes need the restart line.

## Distribution

Downloads live on superhighfives.com (`~/Development/superhighfives.com`,
Next.js on Cloudflare Workers through OpenNext), next to Pika. `/release`
does the rest.

```
/mark-one                       product page, Download
/mark-one/download              redirects to the latest DMG on GitHub
/mark-one/changelog             release notes, from changelog/mark-one/
/releases/mark-one/feed         Sparkle appcast, from changelog/mark-one/
github.com/superhighfives/mark-one/releases   DMGs and deltas
```

- [ ] **Homebrew cask.** `mark-one` is ready on the `mark-one` branch of
  the local homebrew-cask tap (modelled on Pika's; livecheck reads the
  Sparkle feed). `brew audit --new` passes except for notability: the
  repo needs 75 stars, or 30 forks or watchers. Once it has them, fork
  Homebrew/homebrew-cask, open the PR, and when it's merged change
  `brewInstall` in `superhighfives.com/src/data/markone.ts` to
  `brew install --cask mark-one` and remove the cask from the
  superhighfives/tools tap. Until then the site shows
  `brew install --cask superhighfives/tools/mark-one` (2026-11-14).

## Later

- [ ] **A message after unplugging.** Unplugging mid-call leaves the
  screen dark for up to 10 seconds before the camera goes back to
  normal, which can look frozen. Show the camera's own "One Moment"
  warning (0x11) from `asm/unplug.s` until the camera's back. Found how
  to show it (2026-11-16, "A message after unplugging" in `NOTES.md`);
  next, try `asm/wait.s` on the camera, then add it to the stub as a
  firmware revision and test unplugging mid-call and in Storage and MTP.
- [ ] **More camera controls.** Exposure (Auto, Aperture and Shutter
  priority, Manual, with aperture, shutter speed and ISO) and
  stabilization are in Settings › Picture (1.0.3). Left:
  - Art filters: they're picture mode 0xac 8-18, and switch at once, but
    the camera then stops recording, and Diorama hung it until the
    battery came out ("Movie exposure and art filters" in `NOTES.md`).
    Try them with a recording restart, without Diorama, and check the
    frame rate.
  - Contrast, sharpness, saturation and gradation; metering mode; AE
    lock. Find each ID as for the others (`scripts/ptp.py settings`).
- [ ] **Say when macOS is asking about the card.** When Mark One's
  signature changes (seen 2026-12-03, a Debug build signed with Apple
  Development over the Developer ID release), macOS asks again whether
  Mark One may use removable volumes. Until that's answered, ImageCapture
  doesn't report the camera, so Mark One says "Connect it by USB and
  switch it on" while the camera is on USB. `ptpcamerad` logged "TCC
  Prompt | Prompting for kTCCServiceSystemPolicyRemovableVolumes" at
  11:07:12, and the camera opened 2 ms after "Access has been granted"
  at 11:09:37. When `Camera.onUSB()` is true but `connect` is still
  waiting after a few seconds, say to allow Mark One to use the
  camera's card, and point to System Settings › Privacy & Security ›
  Files & Folders. Check whether a first install from the release build
  asks the same.
- [ ] **A light while recording.** Turn on the camera's front lamp (the
  AF illuminator) while a video app uses the camera, and turn it off
  when the recording stops. Found in stock 2.3 (2026-12-02), not tried:
  - `api_led_Set_LED` (0x7e75417e, named by its log string) takes an
    LED ID in d0 and a 16-bit value in d1. The factory AF LED life test
    (`af_led_life_test`, near 0x7eadfc93) calls it with 18 and 0xffff
    to start, and 18 and 0 on "Stop : AFLEDLifeTest", so 18 is probably
    the AF lamp. `api_led_Set_AutoOff_LED` (0x7e7541a2) and
    `api_led_Set_LED_Enable` (0x7e7541c6) are next to it.
  - `run` (0x9486) can't call it as it is: the caller sets up its frame
    (it ends with `ret [d2,d3],20`), and `run` uses `calls`
    (`asm/usb.s`). Poke a stub into RAM, `call 0x7e75417e,[d2,d3],20`
    then `rets`, and run that. No reflash is needed.
  - First, with Mark One quit, try 18 on and off from `scripts/` and
    check that it's the front lamp. A wrong call can hang the camera
    until the battery comes out.
  - Then switch it on at "Starting to record…" and off at "Stopping the
    recording…" and on quit. Check whether autofocus or the camera's
    auto-off turns it off, and how bright 0xffff is.
- [ ] **A sound when focusing (nice to have).** An optional click when
  Focus or its shortcut focuses the camera, with a checkbox in Settings
  to turn it on. Best would be the E-M5's own focus beep, recorded from
  the camera.
