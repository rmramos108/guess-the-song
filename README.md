# Christmas emoji song quiz

An emoji quiz for a Christmas party with 4 teams (Red, Blue, Green, Yellow), with buzzers. Each Christmas song is shown as a row of emojis (🎵🔔🪨 is Jingle Bell Rock), and teams race to name it. The page runs the timer, shows who buzzed in first, reveals the answer and keeps score.

It is one file, `index.html`, with no build step or install. To change anything, edit that file.

## Three views

- **Host controls:** open `index.html`. Start the timer, see who buzzed, see the answer before anyone else, reveal it, award points (**Correct**, plus − / + for bonuses), move between songs, and undo.
- **Big screen:** open `index.html#display` on the TV or projector. It shows the emojis, the song number and round, the countdown, who buzzed, the revealed answer, the standings and the song progress. Double-click it for full screen.
- **Buzzer pad:** open `index.html#buzzer` on a laptop or tablet the teams share. It shows one big button per team. The first tap wins and a sound plays.

To go back to the host controls from the big screen or the buzzer pad, press **H**.

## Buzzers

- **Keys:** each team has a key on the host's computer, **1–4** by default. The first key pressed wins. Cheap USB game-show buzzers that act as a keyboard work too. Change the keys in *Game settings*: click a team's key box and press the new key or the buzzer.
- **Opening:** buzzers open when the timer starts. You can turn this off in *Game settings*, or open them by hand with **Open buzzers**.
- **Order:** the host sees every team in the order they buzzed, with the gap after the first. **Wrong: next team** passes the answer to the next team in that order.
- **Closing:** buzzers close on **Reveal** and clear on **Next song**. **Clear and reopen** starts a new round of buzzing for the same song.
- **One computer:** buzzes count only on the computer where they happen. Run the host controls, big screen and buzzer pad as windows in one browser on one computer (for example, drag the big screen window onto the TV), or read the result on the buzzer pad itself.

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
