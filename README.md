# Christmas emoji song quiz

An emoji quiz for a Christmas party with 4 teams (Red, Blue, Green, Yellow). Each Christmas song is shown as a row of emojis (🎵🔔🪨 is Jingle Bell Rock), and teams race to name it. The page shows a get-ready page before each song, runs the timer and music, reveals the answer and keeps score.

It is one file, `index.html`, with no build step or install. To change anything, edit that file.

## Two views

- **Host controls:** open `index.html`. Start each song, see the answer before anyone else, reveal it, award points (**Correct**, plus − / + for bonuses), move between songs, and undo.
- **Big screen:** open `index.html#display` on the TV or projector. It shows the get-ready page, the emojis, the song number and round, the countdown, the revealed answer, the standings and the song progress. Double-click it for full screen, and press **H** to go back to the host controls.

## How each song goes

1. **Get-ready page:** the big screen shows "Up next: Song 3" (and the round name when a new round starts), but not the emojis yet.
2. **Start the song:** click **Start song** on the host page or the big screen, or press **Space**, **Enter** or **→**. The emojis appear, and the timer and music start.
3. **Reveal:** click **Reveal on big screen** to show the title, then award points.
4. **Next song:** click **Next song** to go to the next get-ready page.

To show the emojis without starting the timer and music, turn off *Start the timer and music when a song appears* in *Game settings*, then use **Start timer** when you're ready.

## Songs

The quiz comes with 10 songs plus a bonus tie-breaker:

| Emojis | Song |
|---|---|
| 🎵🔔🪨 | Jingle Bell Rock |
| 😄✌️🌍 | Joy to the World |
| ❄️❄️❄️ | Let It Snow! Let It Snow! Let It Snow! |
| 🤫🌙 | Silent Night |
| 🎸🔁🎄 | Rockin' Around the Christmas Tree |
| ⬅️🎄 | Last Christmas |
| 👶🥶⛺ | Baby It's Cold Outside |
| 🦉👁️💭4️⃣🎄🫵 | All I Want for Christmas Is You |
| 🔴👃🦌 | Rudolph the Red Nosed Reindeer |
| 🎅🛷🏘️ | Santa Claus Is Coming to Town |
| 🌿💋 | Mistletoe (bonus, tie-breaker) |

To change them, open **Edit the song list** on the page and write one song per line:

```
Emojis | Title | Round
```

Round is optional. **Shuffle within rounds** mixes up the order but keeps each round together, so the bonus stays last.

To change the starting songs for everyone who opens the page, edit the JSON in `<script type="application/json" id="state">` near the bottom of `index.html`. Each song is `{"e":"emojis","t":"Title","r":"Round"}`.

## Music during the countdown

Each song can have a music clip, for example an instrumental or karaoke version. It plays on the host's computer when the timer starts, and fades out when time is up or the answer is revealed. Play it through the TV or a speaker.

There are two ways to add a clip:

- **Choose music file (recommended):** on the host page, go to the song and click **Choose music file**. The file stays in that browser on that computer and survives a refresh. It is not uploaded anywhere, so do this on the computer you'll use at the party.
- **A file in this repository:** put the file in the `audio` folder, then add its path to the song's line in **Edit the song list**, for example `🤫🌙 | Silent Night | Main round | audio/silent-night.mp3 | 12`. The last number is the second to start from. Files here are public: anyone with the link can download them.

**Start at** sets the second the clip starts from, so you can skip an intro. **Preview** plays a clip so you can check it. Turn the music off, or change the volume, in *Game settings*.

Only use music you have the right to use. Most of these songs are copyrighted, so don't put copies of them in this public repository. Use **Choose music file** for those, with a track you bought.

## Saving and syncing

- Everything is saved in the browser (localStorage), so a refresh keeps it.
- Windows of the same browser on the same computer update each other instantly.
- Two **different** computers do not sync when the page is hosted as a plain web page (such as GitHub Pages). Move the game between them with **Export and import**: download or copy the data as JSON, then load it on the other computer.

## Totals for the overall scoreboard

When the game is over, **Copy totals** gives each team's points. Enter them as one game on the Christmas party scoreboard (`rmramos108/christmas-scoreboard`).

## Run it

Open `index.html` in a browser, or turn on GitHub Pages: in this repository go to Settings → Pages, choose deploy from the `main` branch, then open the Pages address.
