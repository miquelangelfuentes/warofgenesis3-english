# The War of Genesis III Parts I & II | English fan patches for Windows

![The War of Genesis III box art, Part I on the left and Part II on the right](box-art.jpg)

I’ve released English fan patches for both parts of Softmax’s Korean tactical RPG *The War of Genesis III*. They translate the story dialogue, battle text and menus, right down to the emails you get in Part II. You’ll still hear the original voices and music.

**Neither game requires changing the Windows system locale or installing Locale Emulator.** Just use the English launcher.

## Downloads

You’ll need your own Korean PC copy of whichever game you want to play. Each patch installs independently. I’d start with Part I for the story.

**Both patches in one ZIP** — `War-of-Genesis-III-English-Parts-I-0.9.10-II-0.9.9.zip`

**Part I v0.9.10** separates seven pairs of overlapping chapters and restores the English subtitle for **Shadowless Tomb** in Crimson Crusade. F9 now checks for unfinished story events and special objectives before allowing a battle skip. The opening movie and CPU fixes are included.

**Part II v0.9.9** is unchanged. If you already have it, you only need the new Part I installer. If an older Part II patch left you stuck in Core Hunter training, load a save from before the skipped battle and replay it with v0.9.9.

Part II still reads four ISO files or four matching BIN/CUE pairs directly. It includes the fix for the `bgr/0028.bgr` installation error.

The default **Lower CPU use** setting lets the game rest briefly between frames. On one PC, the player reported smoother audio and quieter fans during training. If you notice timing problems, choose **More → Performance → All processors** and restart the game. Existing custom settings are preserved.

Extract the combined ZIP and open `START HERE.txt`, or choose the individual installer for the game you own.

- **Part I · v0.9.10** — `G3P1-English-v0.9.10.exe`
- **Part II · v0.9.9** — `G3P2-English-v0.9.9.exe`

## From Salisbury to the stars

“Can we take Salisbury with so few men?” Viola asks in one of the screenshots below. It’s the kind of question you’ll face on the battlefield as you decide where to position your troops.

Part I interweaves three campaigns. You follow Saladin in *Shivan Scimitar* and Christian in *Crimson Crusade*. *Apocalypse* rounds out the first game.

Part II takes the story into space in *Sword of the Soul* and *The Möbius Universe*. On the battlefield, the [Legion System](https://www.mobygames.com/game/55375/the-war-of-genesis-iii-part-2/) lets a leader and nearby soldiers act as a single unit.

The screenshots below give you a feel for the portraits by legendary Korean illustrator **Hyung-Tae Kim**, from Saladin’s windblown robes to Embla’s oversized glasses. You can find his artwork for both games in [*OXIDE: The Art of Genesis*](https://www.thevideogamelibrary.org/book/oxide-the-art-of-genesis).

In Korea, [GameMeca reported sales of about 110,000 copies](https://www.gamemeca.com/view.php?gid=5341) for Part II alone. The game went on to win [the grand prize at the 2001 Korea Game Awards](https://www.inews24.com/view/52978).

![English dialogue, battles and menus in both games](collage.jpg)

[All 12 screenshots (ZIP)](screenshots.zip)

## Installing or updating

**First time playing in English?** Put all four disc images, including Disc 0, and the matching Korean update in one folder. Use [1.04a for Part I](https://archive.org/download/pc-the-war-of-genesis-iii-korea/Disc%20Images/PATCHES/G3104a.exe) or [1.005 for Part II](https://archive.org/download/pc-the-war-of-genesis-iii-part-2-first-print-edition-korea/Disc%20Images/PATCHES/G3P21005.exe). For Part I, use BIN/CUE images with audio tracks for CD music. Part II installs music from either format.

For **Part II**, put either four ISO files or four matching BIN/CUE pairs in the same folder as `G3P21005.exe`. For example, Disc 00 needs both `G3P2_DISC00.BIN` and `G3P2_DISC00.CUE`. Repeat for 01, 02 and 03. Each CUE must describe one `MODE2/2352` track starting at `00:00:00`. If both formats are present for a disc, the installer uses its ISO.

Run the English installer and choose **Install English patch**.

**Already using an earlier patch?** Back up your saves and close the game and launcher. Run the new installer, choose **Update English patch…** and select your existing English game folder.

If you want to revisit a scene, choose **Show all chapters for the next game**. **Esc** skips supported scenes. Save before using **F9**. In Part I, tap it at the start of your turn before selecting a unit or moving. It only works in standard elimination battles with no unfinished events. In Part II, tap it at the command menu on your turn. Some objectives require normal play, and you won’t earn EXP or drops for enemies you skip.

## Part I performance and troubleshooting

Part I now lets Windows schedule the game across available processors. When the game checks the clock twice in the same millisecond while waiting for a frame, the launcher gives the CPU a brief rest. The game still sets its own frame deadlines.

On one test PC, the opening played smoothly and the fans were quieter. Battles and normal gameplay also worked. The improvement may vary by PC. You no longer need the separate Part I opening test.

If the new timing causes a problem, close the game, create an empty file named `LegacyTiming.txt` beside `G3Portable.exe` and relaunch. Delete that file to re-enable the brief waits. This switch leaves processor scheduling unchanged.

## Known bugs and save recovery

Kimimi reported several bugs in the original games. Here’s what we’ve tried so far.

- **Part I** — [Casting spells could crash a battle](https://kimimithegameeatingshemonster.com/2026/05/11/war-of-genesis-iii-the-best-game-brought-down-by-the-worst-problems/), even on an enemy’s turn. We added checks to the sound and visual effects used by Fire Arrow, Fireball and Blizzard Storm. We haven’t confirmed that these changes prevent every reported crash.
- **Part II** — [Loading a manual save or the autosave in slot 20 could crash the game](https://kimimithegameeatingshemonster.com/2026/05/11/war-of-genesis-iii-part-2-emails-of-doom/). We added automatic backups and **Save recovery** so you can try an earlier version. The underlying crash remains unresolved.

**Rotate between several manual save slots.** If a save won’t load, open **Save recovery** in the launcher and try an older backup.

## Found a problem?

These are unofficial, AI-assisted translations. Full campaign testing is incomplete. Some graphics and labels may still be in Korean.

Press **F12** to take a screenshot, then report the issue with the screenshot, game version, chapter and what happened. Please mark story spoilers.

Thanks for helping test both games!
