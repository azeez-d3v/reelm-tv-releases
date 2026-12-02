# Reelm TV

A film and series player for Android TV, made for the remote.

**Download:** [tv.azeez.app](https://tv.azeez.app) · or the newest APK directly: [reelm-tv.apk](https://github.com/azeez-d3v/reelm-tv-releases/releases/latest/download/reelm-tv.apk)

![Home on the television: the highlighted title across the top, rows of posters under it](site/img/home.jpg)

## What it does

- **Everything by remote.** One highlight, moved with the D-pad. No pointer, no keyboard to pair, and Back always has an answer.
- **Picks up where you left it.** Open a title you have started and it is already playing from your place. Leave the player and the page waits on the frame you left.
- **Sources and qualities, side by side.** Each source a title can play from is listed with what it offers, up to 4K.
- **Subtitles by language.** Pick a language, then the version that fits your copy. Size and timing can be set while the film plays.
- **The television's own player.** Films are decoded by the set, so 4K and surround sound play as the television plays anything else.
- **No ads, and it keeps itself current.** A new version is fetched and installed when the app starts.

## Putting it on a television

1. On the television, open a browser or the Downloader app and go to `tv.azeez.app/apk`. The APK downloads.
2. Open it. The television asks once whether that app may install others; allow it, then choose Install.
3. Start Reelm TV and sign in with Google. It plays from your own FebBox account, so it asks for that sign-in and nothing else.

Android 7 or later, on 32-bit or 64-bit ARM.

## Updates

The app asks this repository for its latest release each time it starts. When there is a newer one it downloads `reelm-tv.apk` from that release and installs it; the television asks you to confirm the first time. Settings, at the foot of the app's menu, shows the version installed and checks by hand.

Every version is on the [releases page](https://github.com/azeez-d3v/reelm-tv-releases/releases).

## What is in this repository

- Releases: one per version, tagged `v<version>`, each with the APK attached as `reelm-tv.apk`.
- `site/`: the download page served at tv.azeez.app (static files, deployed with `npx wrangler deploy`).

Reelm TV is a player. It is not affiliated with FebBox or with any film, series or studio shown here.
