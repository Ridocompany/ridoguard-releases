# RidoGuard changelog

What changed in each version, newest first. The downloads are on the
[releases page](https://github.com/Ridocompany/ridoguard-releases/releases).

## 1.3.9 (2026-12)

### Added
- Signed updates. RidoGuard installs an update only when its signature is valid and it is newer
  than the copy you run. Otherwise it says why.
- Roll Back to Last Change lists every change it will undo and asks first. `ridoguard rollback`
  prints the same list.
- Apply all again shows what it sets and asks first.

### Changed
- The undo log, snapshots and saved files are in `%ProgramData%\RidoGuard`, where only an
  administrator can write. Your older changes move there the first time you open this version as
  administrator. Until then the Audit Log shows them as waiting.
- Setup installs under Program Files and no longer asks for a folder.
- The scheduled tasks need the installed version. RidoGuard switches them off for a copy in a
  folder other programs can change, and says so.
- Links and folders open without administrator rights.
- A profile with a setting RidoGuard does not know is refused, with the setting named.
- Security-Focused on the Windows Update page also switches automatic updates on.
- The report names the profile you applied last and its date.
- `ridoguard verify` ends with exit code 2 when there was nothing to check.
- Uninstalling removes the scheduled tasks and the downloaded updates. The undo log stays.

### Fixed
- Performance stayed empty on some PCs without saying why. Your startup programs and power
  plans are listed there again, and a list that can't be read says so.
- A failed check for Windows updates is shown as failed.
- Undoing a startup item that is no longer on the PC says so.
- Reopen my folders now counts only the folders that opened.

## 1.3.8 (2026-12)

### Added
- Reopen my folders now, on Convenience. Opens your saved folders again straight away, no restart needed.
- Lower priority for background programs, on Performance. The program you're using gets the
  processor first while RidoGuard is open. Recording, calls and music keep normal priority.

### Fixed
- Reopen my folders keeps the list when Windows closes your folders as you sign out.

## 1.3.7 (2026-12)

### Added
- Reopen my folders after a restart, on Convenience. RidoGuard notes the File Explorer folders
  you have open every 2 minutes, tabs included. After a crash, an update, a power cut or an
  Explorer crash they open again, each window with its own tabs. Up to 20 windows of 25 tabs,
  60 folders in all.
- Sound keeps cutting out, on Diagnose. Records your sound devices and the USB devices behind
  them while RidoGuard is open, and shows the drops Windows already logged. Each drop says
  which device, when, for how long, and where the sound went. The finding offers the USB power
  fix only where Windows can still switch that device or its hub off.
- Programs that keep growing, on Memory. Shows the memory and handles of Nahimic, Gaming
  Services and Logitech G HUB, and how far they grew. Nahimic and Gaming Services get a Restart
  button. It needs administrator rights and goes in the Audit Log with the counts before and
  after.

### Changed
- Fix this on a finding asks first. It shows what will change, and whether Put it back can undo
  it, and waits for Go ahead or Cancel.
- After a fix, RidoGuard runs that check again and says Fixed, Still there or Not fixed, with
  the reason. The finding shows the new reading.

### Fixed
- Put it back checks the finding again. The row and the counts show the machine as it is now.

## 1.3.6 (2026-11)

### Fixed
- Applying the telemetry blocks a second time is logged as no change. Rolling that second apply
  back leaves the blocks in place.

## 1.3.5 (2026-11)

### Added
- The cooling test shows its own work. While it runs, the graphics card line says how busy the
  card is, how many watts it draws where the card gives that, and its temperature. No other
  program is needed to load the card: RidoGuard does it.
- The cooling test checks that the card is under load. A card that stays under 90% busy gets
  more work. A card that can't be loaded is named with the reason, and its readings at rest are
  never shown as readings under load.
- Cards without NVIDIA's own tool are read through Windows: AMD cards, and any card Windows
  gives a temperature for. Integrated graphics has no temperature in Windows. The test says so
  and judges the processor.
- No fan boost on your device? Press My device has no fan boost and RidoGuard runs the test
  again itself with Windows set to Best performance. Your own power mode goes back after the
  run, or at the next start if RidoGuard was closed in between. On a PC where Windows has no
  power mode to raise, the result says so and judges the first run.
- Changed back by Windows covers the firewall blocks. A block that is gone, switched off or
  letting traffic through is listed, and Apply again blocks again.

### Changed
- My device has no fan boost no longer ends the test with a cooling problem. A device that
  reaches its limit while it uses its power is said to run at its limit, with what to do about
  it. Only a reading of heat that can't get away is called a cooling problem.
- The firewall step blocks what sends telemetry: the Connected User Experiences and Telemetry
  service, CompatTelRunner.exe, DeviceCensus.exe, wsqmcons.exe and Windows Error Reporting.
  It no longer makes rules for addresses. Those change from one lookup to the next. A rule on
  one of them misses the next.
- Applying the telemetry blocks replaces the rules older versions made. Roll Back puts them
  back as they were.
- A firewall row reads Applied only while Windows Firewall holds its rule and the rule blocks.
  Every rule is read back after it is added.

### Fixed
- Firewall blocks are written as block rules, for telemetry and for your apps. After updating from
  an older version, apply the telemetry blocks again and block your apps again.
- Applying the telemetry blocks more than once left the same rule several times over.
- Changed back by Windows could not name a Windows update that had waited for a restart, which
  left out the newest ones.
- A fault inside the cooling test shows as a line on the page. It no longer opens the error box.

## 1.3.4 (2026-11)

### Added
- Changed back by Windows. After a Windows update, RidoGuard checks the settings it set. When
  Windows put one back, a banner says so and the Audit Log lists it: what RidoGuard set it to,
  what it is now, when that was noticed and which update ran. Apply again sets it again, Apply
  all again does them all, and each one is logged like any other change. A setting that changed
  with no Windows update in between is listed apart, and Windows isn't blamed for it.
- Keep a page active. Right-click the RidoGuard icon in Chrome or Edge and pick Keep this page
  active. A page also keeps the pages under it: example.com/docs keeps example.com/docs/intro.
  The list, now called Sites and pages you keep active, shows both and takes either off.

### Changed
- Free RAM leaves pinned tabs, PDFs and tabs another extension keeps running. Chrome keeps those
  running itself, Free RAM didn't. It still can't see typed text in a form, a call or screen share
  with no sound, a camera or mic in use with no sound, USB, Bluetooth, serial or HID devices in
  use, picture-in-picture, or a PDF whose address doesn't end in .pdf. Keep those pages active.
- The Free RAM extension is now version 1.5. Restart Chrome or Edge once after updating RidoGuard
  to load it.

### Fixed
- An update no longer fails while Chrome or Edge is open. Setup closes RidoGuard and stops its
  browser helpers first, and the browser can't start a helper again until Setup is done.
  Uninstall does the same.
- The browser helper (ridoguard.exe) also stops when the browser itself is gone, not only when
  the browser closes the connection.

## 1.3.3 (2026-11)

### Added
- Keep a site active. On a site, right-click the RidoGuard icon in Chrome or Edge and pick Keep
  active. Free RAM and away mode then leave every tab on that site running, subdomains too.
  Sites you keep active, in the same menu, lists them. You can take a site off there, or add one
  by typing it or pasting a link. An incognito window never changes the list.

### Fixed
- Away mode no longer switches off ad blockers, tracker blockers, VPNs, password managers or
  other protection. A page that stayed open while your ad blocker was off kept its ads after
  you came back.
- Extensions away mode switched off always come back on, also after the browser or the
  extension restarted while you were away. If Chrome won't switch one back on, the extension's
  tooltip says so, and it's tried again next time.
- The extension's tooltip no longer reads 0 tabs freed and 0 extensions switched off when the
  screen locks while you're away.

### Changed
- The Free RAM extension is now version 1.4. It asks for two more permissions. One lets it see
  your tabs' addresses, to tell which tabs are on a site you keep active. The other adds its
  right-click menu. The extension doesn't send the addresses anywhere. Restart Chrome or Edge
  once after updating RidoGuard to load the new version.

## 1.3.2 (2026-11)

### Added
- Fix sound on Diagnose Device. One click restarts the Windows sound services, and any sound
  device that still reports a problem. Every restart is logged in the Audit Log.
- Memory screen. Shows how much RAM each app uses, with every process it started counted
  under it: Chrome's tabs under Chrome, Claude sessions under VS Code. Biggest first.
- Free RAM on the Memory screen. Frees every Chrome or Edge tab except the one on screen in each
  window and tabs playing sound, in every profile that has the RidoGuard Free RAM extension, and
  shows what each profile freed and how much less RAM the browser used a few seconds later. A
  freed tab stays in the tab bar and loads again when you click it.
- The RidoGuard Free RAM extension ships in both downloads, in the companion\chrome folder. The
  Memory screen shows how to add it. It also works on its own: click it or press Alt+Shift+D.
  While you are away (10 minutes without input, or the screen locked) it frees your tabs and
  switches your other extensions off, and back on when you return.

### Changed
- The Clean Memory button on the Performance screen is gone. It trimmed every program's memory,
  and the programs took it back within two minutes.

## 1.3.0 (2026-10)

### Added
- Diagnose Device. Checks why your machine stutters, runs hot or loses USB devices: interrupt
  load per core, cooling against the power budget, whether the sensors can be believed, USB
  devices that keep dropping out, drivers still loaded after you switched them off, drive health,
  firmware and boot settings, screens and cables, restore points, and programs that keep their
  own clock. Three findings have a Fix this button: USB power saving, USB devices stuck while
  starting, and a program's saved clock correction. Any fix is logged in the Audit Log, and Put
  it back undoes it where it can be undone. Every other finding tells you what to do yourself.
  The machine's own temperature sensor only shows a temperature once it has been seen moving.
- Cooling test in Diagnose Device. RidoGuard works your graphics card and every processor core
  flat out for about a minute and reads them while it runs. Nothing to install. If it runs too
  hot with normal fans, it asks you to turn on fan boost, or on a desktop to set your fans to
  full speed, and tests again once the card has cooled back down. No fan boost, or can't change
  your fans? Say so and it judges on normal fans. A card that is already near its limit before
  the test starts isn't judged. It stops on its own when the card reaches its temperature limit,
  when the machine's temperature sensor climbs 10 C above its reading at rest, when a reading
  stays missing for 8 seconds, or when the minute is up.
- Recover a file. Copies a file or folder out of a restore point into a folder you pick. The
  live file is never touched.
- About screen: version, build, Windows version, log folder, links to the product page, support
  and release notes, and Check for updates. The About menu opens it, and so does the version in
  the title bar.
- `ridoguard.exe`, the command line tool, ships in both downloads. `ridoguard` with no command
  opens the window. `--help` and the commands that only read run without administrator rights.
  `apply`, `rollback` and `guards` ask for them in a new window that stays open until you press a
  key.
- The Audit Log can Roll Back to Last Change, which will list what it undoes and asks you. If you
  run it again, it'll revert to the session before.
- Third-party notices ship as NOTICE.txt in both downloads and open from the About screen.

### Changed
- Light and dark themes are both readable. In the light theme, Generate PDF Report was dark text
  on a dark button. The first launch follows the Windows theme settings, the toggle preference is
  saved.
- Updates ask first. The startup check only tells you a new version exists. Nothing downloads
  until you click Download and install. You can dismiss the banner, and turn the startup check
  off on the About screen.
- Drift shows what changed. RidoGuard checks every profile you applied: registry values,
  services, startup items and the power plan. The banner lists which settings changed since the
  profile was applied.
- Any modification is logged. Registry, service, startup and power plan changes, and firewall
  blocks RidoGuard added, can be rolled back. DNS, hosts file, per-app firewall, permission and
  policy changes are logged only.
- The Explorer sort fix no longer deletes every saved folder view. It changes the defaults
  Windows falls back to: Windows stops guessing folder types from what is in them, remembers
  10,000 folders instead of 5,000, and stops grouping Downloads by date. The screen lists every
  value before it changes, and Undo puts each one back.
- Resetting every saved folder view is a separate button.

### Fixed
- The Explorer sort fix no longer makes Explorer restart over and over. RidoGuard asks Explorer to
  close and Windows starts it again. If Windows does not, RidoGuard starts it once, as you and not
  as administrator. It never ends Explorer by force.
- With StartAllBack, ExplorerPatcher, Start11 or WindowBlinds installed, RidoGuard does not
  restart Explorer by itself. Changes take effect at the next sign-in, or with Restart Explorer now.
- Importing a saved profile applies the file's settings.
- The scheduled re-apply task runs `ridoguard.exe`. You pick the profile from a list, and older
  tasks are fixed when you open Scheduled Tasks.
- If Windows refuses a restore point, you see it whichever way you apply a profile in the window.
- The Windows Update page buttons say Windows updates.
- PASS and FAIL in the PDF report are darker.
- RidoGuard opens again after an in-app update.
- Launch RidoGuard on the installer's last page opens RidoGuard.
- Exported profiles name the version that wrote them.
- The portable build keeps its log in its own data folder.
- `ridoguard audit list` shows which changes were rolled back, in local time.
- The Automatic Updates, Exclude Drivers and Prevent Automatic Driver Updates switches change the
  setting, and show what Windows has set.
- `ridoguard verify` fails a change you rolled back after saving the file, and `export-policy`
  leaves out changes that were already rolled back.
- If a service isn't installed then it is skipped. A missing NVIDIA or AMD service no longer shows
  as failed.
- Turning the Network Location pop-up back on works. The NCSI switch sets the policy Microsoft
  documents.
- The OneDrive personal sync policy is written where OneDrive reads it.
- Security Audit shows how many startup programs look suspicious. The firewall only shows as on
  for all networks when public networks are covered too.
- A DNS change that needs a restart tells you to restart, instead of showing an error. Hosts file
  errors no longer end in "(Parameter 'domain')".
