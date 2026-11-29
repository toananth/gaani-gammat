# Gaani Gammat

A Jeopardy-style song-guessing game for Hindi and Marathi Bollywood songs, played on one laptop with a host.

## How it works

1. **Setup:** name 4 categories and fill 20 cards (100–500 points). Each card takes a YouTube link, a start time, a clip length in seconds and the song title (plus the movie, optionally). Use **Preview** to hear exactly what players will hear.
2. **Play:** enter 2–6 players. On your turn, pick a card; the host plays the clip (replay any time) and marks **Correct** or **Wrong**.
3. **Steal:** on a wrong answer, the next player gets one chance at the same card. No negative points.
4. After each card, the answer is revealed. **Play more** keeps the song going.
5. When every card has been played, the final scores and winner are shown.

## Hints

Each card can optionally have:
- **Hint 1:** a second clip. Once it's played, the card is worth half.
- **Giveaway:** an easier clip, offered after Hint 1. Once it's played, the card is worth 50.
- **Full song start and end:** what **Play more** plays after the reveal.

A steal is worth whatever the card is worth at that moment.

## Loading songs from a spreadsheet

In Setup, click **Paste from spreadsheet**. Copy your rows *with the header row* from Excel or Google Sheets and paste them in. Use these columns:

`Category | Movie | Song | URL | Clip Start | Duration | Points | Hint 1 Start | Duration | Giveaway Start | Duration | Full Song Start | Full Song End`

- Times are written as m:ss.
- Durations are in seconds.
- Write "None" or leave the cell blank when a card has no hint.
- Up to 4 categories, each with one song at each of 100, 200, 300, 400 and 500 points.
- The screen checks every row before importing.

Games are saved in this browser. Use **Export** to save a game as a file and **Import** to load it on another computer.

## MP3 songs (no ads)

Each card can use a YouTube link **or** an MP3 file name.

1. In Setup, click **Load MP3 files** and choose your MP3s. They are saved in this browser on this computer only. Nothing is uploaded, and the files are not part of this repository.
2. In your spreadsheet's URL column, write the file name, for example `Jewel Thief (1967).mp3`. The `.mp3` ending is optional.
3. Times are positions in that MP3, so one MP3 can hold many songs. Times past an hour are written as `1:05:30`.

Cards whose MP3 isn't loaded show **MP3 missing** in Setup. On another computer, load the same files again.

## Tips

- Some music labels block their videos from playing on other sites. If a card shows that error, use a different upload of the same song.
- YouTube occasionally plays an ad before a clip.
- Open the game from its web link. Opening `index.html` straight from your disk can stop YouTube from playing.
