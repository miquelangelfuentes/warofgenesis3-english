# The War of Genesis III
### English fan translations · Part I & Part II

Two Korean PC games, two Windows installers. Each patch keeps the original audio. You need your own game files or discs. Back up your saves before installing or updating.

**Neither game requires changing the Windows system locale or installing Locale Emulator.** Both English launchers handle Korean text automatically, without affecting other applications.

## Downloads · Part I v0.9.12 and Part II v0.9.10

In **Releases**, choose a ZIP for the setup guide or download just the Windows installer.

| Game | ZIP with setup guide | Installer only |
| --- | --- | --- |
| Part I · Shivan Scimitar, Crimson Crusade & Apocalypse | `G3P1-English-v0.9.12.zip` | `G3P1-English-v0.9.12.exe` |
| Part II · Sword of the Soul & The Möbius Universe | `G3P2-English-v0.9.10.zip` | `G3P2-English-v0.9.10.exe` |

**Both patches in one ZIP** · `War-of-Genesis-III-English-Parts-I-0.9.12-II-0.9.10.zip`

Extract your ZIP and open `START HERE.txt`. Each ZIP includes the same installer you can download separately, plus setup instructions, checksums, licences and a screenshot collage. The combined ZIP includes both installers. You supply the original games and Korean updates.

The [checksum list](SHA256SUMS.txt) covers both installers and all three ZIPs. If you already have Part II v0.9.10, you only need the new Part I download.

## What changed in Part I v0.9.12

- Eight chapter names now fit the **Save**, **Load** and **Quick Load** menus. For example, **Storm Isle Battle** now leaves the play time clear.
- Chapter selection follows your progress again. If you see fewer chapters after updating, your saves are still intact. To browse all 57 chapters, select **Show all chapters for the next game** before pressing **Play**. The option lasts for one session.

If you already play in English, run the new installer and choose **Update English patch…** to apply the menu fixes.

Part I keeps the chapter menu corrections, the **Shadowless Tomb** subtitle and F9 safeguards for scripted events. Part II retains the Party menu fix and the earlier `bgr/0028.bgr` installer fix. If a much older patch left you stuck in Core Hunter training, load a save from before the skipped battle and replay it with this version.

## Screenshots

[Part I gallery](screenshots/part-1/) · [Part II gallery](screenshots/part-2/) · [Full-resolution collage](screenshots/collage.png)

[![Twelve screenshots from The War of Genesis III, with Part I in the top two rows and Part II in the bottom two rows](screenshots/collage.png)](screenshots/collage.png)

## Installing either game on Windows

For a fresh installation from disc images, **both parts need the same three things**. Use your own four Korean discs (including Disc 0), the matching Korean update below and the English installer for that part. Each game is independent. You can install either one without the other.

| Game | Four disc images | Required Korean update |
| --- | --- | --- |
| Part I | `GENESIS3_0.iso` through `GENESIS3_3.iso` or the matching BIN/CUE sets | [1.04a · G3104a.exe](https://archive.org/download/pc-the-war-of-genesis-iii-korea/Disc%20Images/PATCHES/G3104a.exe) |
| Part II | `G3P2_DISC00.iso` through `G3P2_DISC03.iso` or the matching BIN/CUE sets | [1.005 · G3P21005.exe](https://archive.org/download/pc-the-war-of-genesis-iii-part-2-first-print-edition-korea/Disc%20Images/PATCHES/G3P21005.exe) |

For **Part II**, put either four ISO files or four matching BIN/CUE pairs in the same folder as `G3P21005.exe`. For example, Disc 00 needs both `G3P2_DISC00.BIN` and `G3P2_DISC00.CUE`. Repeat for 01, 02 and 03. Each CUE must describe one `MODE2/2352` track starting at `00:00:00`. If both formats are present for a disc, the installer uses its ISO.

1. Put the four images and matching Korean update in one folder per game. Keep their filenames as shown. Leave the Korean update unopened. The English installer reads it for you.
2. Run the matching English installer from outside the game folder. Choose the folder you prepared and a separate writable destination. If prompted, select the Korean update.
3. Choose **Install English patch**. Keep the original files for future repairs.

**Music installs automatically** when the disc images include audio. For Part I, use BIN/CUE sets with audio tracks. Part II installs music from either supported disc format. To check or restore music in either game, choose **Check files and music** or **Set up music**.

<details>
<summary>Check the Korean update downloads (SHA-256)</summary>

The links above point to third-party Internet Archive copies. These hashes identify the files checked for this guide.

```text
38a086e3c55087faae41c46e926b674277e81adfe58ba2fbe981819bccf40628  G3104a.exe
0025f08dbafa4fc0196579ede6ac9a8787937b6051338ba7a9530496a21e3a65  G3P21005.exe
```

</details>

### Updating an English installation

1. Close the game and launcher. Back up your saves.
2. Run the latest English installer for your game from outside the game folder.
3. Choose **Update English patch…**, select your existing English game folder and confirm.

If an older Part II installation needs the original artwork, put `G3P2_DISC00.iso` or the Disc 00 BIN/CUE pair beside the installer and retry.

After updating Part I, keep the new English installer and use it to open the game folder and press **Play**. For Part II, open `G3P2Portable.exe` in the updated game folder.

## Display, sound and dialogue

Choose your settings before pressing **Play**. Each game remembers its own choices. The first launch uses the original window and keeps your current volume.

| Display mode | Picture size |
| --- | --- |
| Windowed 100% | 640 × 480 |
| Windowed 150% | 960 × 720 |
| Windowed 200% | 1280 × 960 |
| Borderless fullscreen | Largest centered 4:3 picture that fits the monitor |

Large windows shrink to fit the available desktop. Black bars on a widescreen monitor preserve the original proportions. Keep the whole window on screen for a complete F12 capture.

**Game volume** sets the Windows audio level for that game on the next launch. Choose **Keep current** or a level from 0% to 100% in 5% steps. The setting leaves Windows master volume and other apps alone. The game’s own sliders and Windows mute still apply.

Choose **Normal**, **Fast** or **Instant** under **Dialogue speed**. Voices keep their original pace. Instant reveals the current page up to the next scripted pause. You still click to advance.

**F11** and **Alt + Enter** resize the opening movie without cropping it. The movie keeps its wider proportions and the title menu returns to 4:3.

## Keyboard shortcuts

Use these keys while the game window is active. You can also find them in the launcher under **Game shortcuts**.

| Key | Game | What it does |
| --- | --- | --- |
| **F11** | Both | Cycle through 100%, 150%, 200% and borderless fullscreen. |
| **Alt + Enter** | Both | Toggle fullscreen and the last window size used this session. |
| **F12** | Both | Take a screenshot. Choose **Open screenshots** in the launcher to find the PNG and its matching JSON report. |
| **F9** | Part I | Save first. Tap once at the start of your turn, before selecting a unit or moving. Only standard elimination battles qualify. If nothing happens, continue playing through any events or special objectives. |
| **F9** | Part II | Save first. Tap once at the command menu on your turn. Some objectives require normal play. Skipped kills give no kill EXP or drops. |
| **Esc** | Both | Skip a supported scene or video. If the game is waiting for a choice, select an answer to continue. |
| **F8** | Part II | Open the extra message reader. |

If **F9** is unavailable in an older Part I installation, look for **Enable F9 battle assist…**.

### Chapter selection and saves

To revisit a scene, choose **Show all chapters for the next game** before pressing **Play**. The chapter menu stays unlocked for that launch only. Your saved progress stays intact.

### Performance and troubleshooting

**Part II** defaults to **Lower CPU use**. If timing or audio problems occur, select **All processors** under **Performance** and restart the game. Existing custom settings are preserved.

In **Part I**, the title music paused once during testing. The music played normally on replay. If this happens again, please mention whether you let the opening finish or skipped it.

Part I uses all available processors. When the game checks the clock twice in the same millisecond while waiting for a frame, the launcher gives the CPU a brief rest. The game still sets its own frame deadlines.

On one test PC, the opening played smoothly and the fans were quieter. Battles and normal gameplay also worked. The improvement may vary by PC.

If the new timing causes a problem, close the game, create an empty file named `LegacyTiming.txt` beside `G3Portable.exe` and relaunch. Delete that file to re-enable the brief waits. This switch leaves processor scheduling unchanged.

## Known bugs and save recovery

Kimimi reported several bugs in the original games. Here’s what we’ve tried so far.

- **Part I** — [Casting spells could crash a battle](https://kimimithegameeatingshemonster.com/2026/05/11/war-of-genesis-iii-the-best-game-brought-down-by-the-worst-problems/), even on an enemy’s turn. We added checks to the sound and visual effects used by Fire Arrow, Fireball and Blizzard Storm. We haven’t confirmed that these changes prevent every reported crash.
- **Part II** — [Loading a manual save or the autosave in slot 20 could crash the game](https://kimimithegameeatingshemonster.com/2026/05/11/war-of-genesis-iii-part-2-emails-of-doom/). We added automatic backups and **Save recovery** so you can try an earlier version. The underlying crash remains unresolved.

**Rotate between several manual save slots.** If a save won’t load, open **Save recovery** in the launcher and try an older backup.

## Share the patches

[Forum post (Markdown)](forum/forum-post.md) · [Collage](forum/collage.png) · [Download all 12 screenshots (ZIP)](forum/screenshots.zip)

## Support

These are unofficial, AI-assisted translations. Full campaign testing is incomplete. Some graphics and labels may still contain Korean.

Report problems with the game, version, chapter, steps and an F12 screenshot. Review diagnostic files for personal information before sharing.

## Licence

The project's original installer, launcher and patch code uses [MIT-0](LICENSES/MIT-0.txt). Original documentation for the patches uses [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Game content, translated game text, screenshots, the collage and third-party components are outside these grants. See the [licence notice](LICENSE.md) for details and an attribution example.
