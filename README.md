<img src="logo.png" width="110" align="right" alt="Logo">

# Injustice 2 Frame Data (test version)

Live frame data on screen in Injustice 2 **practice mode**: who can act first and by how much, what you can punish with, gaps in strings, combo damage and a frame meter.

### [Download the newest version](../../releases/latest)

For the Steam version of the game on Windows 10 or 11. This page has only the download and the guide, not the source code.

![Frame data, punishes, string gaps and the frame meter](panels.png)

![Combo tracker](combo.png)

## Start

1. Download the zip and unpack it into a normal folder. Don't run it from inside the zip.
2. Open `I2FrameData.exe`. A **+9** icon appears next to the clock.
3. In the game, start practice mode. The panels appear once the stage has loaded.

Windows may warn about an unknown program, because it is new and unsigned. An antivirus may also complain, because it reads the game's memory; that is how it gets the frames. Only download it from this page.

No panels? Set the game to borderless or windowed. Fullscreen has not been tested yet.

## Keys

| Key | What it does |
|---|---|
| F6 | Hide or show everything |
| F7 | Next color theme |
| F8 | Stream mode: bigger, fewer words |
| F9 | Frame meter on or off |

Right-click the **+9** icon for more options, including the panel position. The [full guide](READ%20ME%20FIRST.txt) explains everything on the screen.

## Which characters are checked?

The live numbers were compared with the official ones in real matches for these characters so far:

| Status | Characters |
|---|---|
| ✅ Checked | Brainiac, Darkseid |
| 🟡 Started | Black Manta, Dr. Fate, The Flash, Green Arrow, Harley Quinn, Superman |
| ⬜ Not tried yet | The other 33 |

The moves of every character are matched with the game's own table. Since version 0.14.3, those matches are also checked against the game's move scripts, which confirm nearly all normals and strings. Most characters still need a real match to confirm the live numbers. The [character checklist](CHARACTERS.md) has the details and shows how you can help check your character.

## Good to know

- It only reads the game. It never changes the game's memory or files, and it sends nothing over the internet.
- It is for offline practice and hides itself in other modes. Online modes have not been tested, so **close it before you play online**.
- Some moves, mostly traits and gear moves, have no official number. The panel then shows only what was measured.
- An F3 or B3 that bounces the opponent can show without its name.
- Combo damage shows as OF THE BAR instead of points until a hit confirms the fighters' stats, or when you play with gear stats.
- Less sure so far: numbers after hits in the air, Nightwing, mirror matches, the names of forward and back throws, and combo damage with gear stats.

## Updating

Choose Exit from the **+9** icon, then unpack the new zip over the old folder. Your settings and best combos stay.

## Something wrong?

Right-click the **+9** icon, choose **Save a problem report**, and send the file to the person who gave you this link. Found this on X? Reply to that post with the character and the move. The report contains no names or folders.

---

Unofficial fan-made tool. Not affiliated with NetherRealm Studios, Warner Bros. or DC.
