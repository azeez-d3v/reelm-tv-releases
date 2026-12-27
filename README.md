# Reelm TV

A film and series player for Android TV, made for the remote.

[Download Reelm TV 0.5.3](https://tv.azeez.app/apk) · [Install and sign in](https://tv.azeez.app/#install) · [Release notes and SHA-256](https://github.com/azeez-d3v/reelm-tv-releases/releases/tag/v0.5.3-manual)

New in 0.5.3, scan a QR code on your TV and sign in with Google on your phone. The remote sign-in button also works again.

> **Upgrading from 0.5.1 or earlier?** The signing key changed. You must remove the old copy before installing 0.5.3. Removing it erases the local sign-in, saved titles and watch history. If you have 0.5.2, install the new APK over it to keep your data.

![Home on the television: the highlighted title across the top, rows of posters under it](site/img/home.jpg)

## What it does

- **Everything by remote.** One highlight, moved with the D-pad. No pointer, no keyboard to pair, and Back always has an answer.
- **Picks up where you left it.** Open a title you have started and it is already playing from your place. Leave the player and the page waits on the frame you left.
- **Sources and qualities, side by side.** Each source a title can play from is listed with what it offers, up to 4K.
- **Subtitles by language.** Pick a language, then the version that fits your copy. Size and timing can be set while the film plays.
- **The television's own player.** Films are decoded by the set, so 4K and surround sound play as the television plays anything else.
- **No ads.** Nothing plays before or over a film.

## Putting it on a television

1. On the television, open a browser or the Downloader app and go to `tv.azeez.app/apk`. The APK downloads.
2. Open the APK. If asked, allow the browser or Downloader to install apps. Choose **Install** or **Update**.
3. Open Reelm TV and select **Use QR code**. Scan the QR on your TV. For remote sign-in, choose **Sign in with Google** instead.
4. On your phone, check that the page is on `tv.azeez.app`. Enter the six digits shown on your TV and choose **Continue with Google**. If the code expires after five minutes, select **Try again** on the TV.
5. Confirm the FebCloud account name on the TV. Choose **Cancel** if the name is unfamiliar. Keep your QR and code private.

Android 7 or later, on 32-bit or 64-bit ARM.

## Updates

Check your version in **Settings**. Install 0.5.3 manually using the download above. This release uses the tag `v0.5.3-manual` so older TVs can continue to open the app without trying to install an incompatible update.

Every version is on the [releases page](https://github.com/azeez-d3v/reelm-tv-releases/releases).

## What is in this repository

- Each release includes the signed Android package as `reelm-tv.apk`.
- `site/` contains the download page and `/apk` redirect for tv.azeez.app. A separate Worker handles phone sign-in.

Reelm TV is an independent player with no affiliation to FebCloud (formerly FebBox), Google or any film, series or studio shown here.
