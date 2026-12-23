# Shedly

Shedly shows every app installed on your computer, sorts them into categories, and removes the ones you don't want, safely.

Shedly doesn't delete what it removes. Files go to the Recycle Bin on Windows or the Trash on a Mac, and are listed in History, so you can put them back.

This repository holds Shedly's downloads, release notes and problem reports. Shedly's source code is kept separately.

![Shedly on a Mac: the Apps screen](screenshots/mac-apps.png)

## Downloads

| Platform | Availability |
| --- | --- |
| macOS | **Free beta** ([Shedly 0.1.0 Mac beta 3](https://github.com/iamanwaralam/shedly-releases/releases/tag/mac-beta-3)) |
| Windows | First release in testing |
| Linux | Planned, free |

Installers, release notes and checksums will appear on the [Releases page](https://github.com/iamanwaralam/shedly-releases/releases).

**Mac requirements:** macOS 12 Monterey or later, on Apple silicon or Intel. The beta has been tested on macOS 27.

**Windows requirements:** 64-bit Windows 10 (version 1809 or later) or Windows 11.

### Installing the Mac beta

![The Shedly DMG window, with install steps](screenshots/mac-install.png)

The Mac beta isn't signed with an Apple Developer ID yet, so the first time you open it, macOS says Shedly "can't be verified". That's expected, and you only need to allow it once:

1. Open the DMG and drag **Shedly** onto **Applications**.
2. Open Shedly. When macOS warns you, click **Done** (not Move to Trash).
3. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to Shedly.
4. Enter your Mac password, then click **Open Anyway** once more.

To check a download, run `shasum -a 256 ~/Downloads/Shedly-*.dmg` in Terminal and compare the result with the checksum in the release notes. If they don't match, delete the file and don't open it.

### Before you install a Windows test build

- Test builds aren't code-signed yet, so Windows SmartScreen may say "Windows protected your PC". Choose **More info**, then **Run anyway**.
- If Smart App Control is on, Windows blocks unsigned apps completely. Signed builds will fix this before the full release.
- Each release includes `SHA256SUMS.txt`. To check a download, run `Get-FileHash .\<file name>` in PowerShell and compare the result with the matching line.

## What Shedly does

**Apps**
- Lists desktop, Microsoft Store and portable apps in one place, with size, version, publisher and install date.
- Sorts them into categories such as Browsers, Dev tools, Games, Media and Vendor bloat.
- Runs each app's own uninstaller first, then shows the files and settings it left behind. You choose what goes.
- Shows what belongs to each app: its folders, startup entries and scheduled tasks.
- Finds apps you haven't opened in a while, and removes several apps in one go.

**Cleaner**
- Temporary files, browser caches, app caches and crash reports.
- Asks you to close an app before cleaning its cache. It never force-closes apps.
- Can clean weekly or monthly on its own, even while Shedly is closed.

**Space**
- **Storage:** what's using your disk, large and old files, and a review of your Downloads folder. You can add your own folders on other drives inside the PC.
- **Duplicates:** identical copies of the same file. One copy is always kept.
- **Developer cleaner:** package caches (npm, Gradle, pip, Flutter, Electron and more) and old build folders, each with a risk label.
- **Leftovers:** files from apps you removed long ago.

**More**
- **Updates:** see which apps have a newer version and update them through winget, Windows' own package manager.
- **Startup:** see what starts with Windows, and turn items off.
- **Browser extensions:** see what's installed in each browser.
- **History:** undo any removal or clean.
- **App list:** save a list of your apps and compare it on another PC.

### On a Mac

The Mac beta has the same screens with Mac behaviour:

- Uninstalling moves the app itself to the Trash, then the leftovers you keep ticked, from your Library folders. History can put the app back.
- Some App Store apps belong to macOS, so moving them asks for your Mac password.
- An app's data in Containers needs **Full Disk Access** (choose **Bypass System Protections** when macOS asks). Shedly tells you when that matters; everything else works without it.
- **Updates** checks apps you installed with Homebrew. App Store apps update in the App Store.
- **Startup** lists launch agents and daemons and can turn agents off. Daemons and Apple's own items are changed in System Settings → Login Items.
- **Extensions** covers Chrome, Edge, Brave, Opera, Firefox and Safari.
- There's no "Delete permanently" on a Mac: everything goes to the Trash.

![Shedly on a Mac: Home](screenshots/mac-home.png)

## Safety

- Everything goes to the Recycle Bin (Windows) or the Trash (Mac) first. The one exception: in the Cleaner and the Developer cleaner, you can choose to delete caches, temporary files and old build folders permanently for a single run. The Recycle Bin stays the default.
- A leftover is suggested only when two separate signs link it to the app.
- Shared components, such as runtimes and Visual C++ libraries, are never ticked for you.
- Windows and macOS system folders and Apple's own apps are never touched.
- Files on external, USB or network drives are never moved, because they couldn't be restored if the drive were unplugged.
- Shedly asks for administrator rights only for the step that needs them.

## What Shedly doesn't do

No registry cleaner, RAM booster, driver updater, "health score" or scary warnings. They bring little benefit on modern systems and can break things.

## Privacy

Shedly collects no data about you or your computer. Shedly itself goes online only to check a Pro license key. When you press Check for updates on the Updates screen, it asks winget on Windows or Homebrew on a Mac, which go online to look up newer versions.

## Free and Pro

Free includes the app list, single uninstalls, the Cleaner, Storage, finding duplicates and leftovers, viewing startup items, extensions and available updates, and History for your last 5 removals.

Pro adds removing several apps at once, deeper leftover checks, the unused-apps view, scheduled cleaning, and removing duplicates, old leftovers and developer caches, and installing app updates. It also adds turning startup items off, saving and comparing app lists, and full History.

Pro is a one-time purchase with no subscription. Pricing will be announced at launch.

**During the free Mac beta, every feature is unlocked.** The Linux edition will be free.

## Feedback

Use [GitHub Issues](https://github.com/iamanwaralam/shedly-releases/issues) to report a problem. Include the Shedly version, your Windows or macOS version and the steps to reproduce it. Remove personal information from screenshots and file paths before posting.
