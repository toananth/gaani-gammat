# Gaani Gammat

A Jeopardy-style song-guessing game for Hindi and Marathi Bollywood songs, played on one laptop with a host. Songs play from your own MP3 files, so there are no ads and no internet is needed once the page is open.

## How it works

1. **Load your songs:** in Setup, click **Load MP3 files** and choose your MP3s. They're saved in this browser on this computer only. Nothing is uploaded, and the files aren't part of this repository.
2. **Set up the board:** name 4 categories and fill 20 cards (100–500 points). Each card takes an MP3 file name, a start time, a clip length in seconds and the song title (plus the movie, optionally). Use **Preview** to hear exactly what players will hear.
3. **Play:** enter 2–6 players. On your turn, pick a card; the host plays the clip (replay any time) and marks **Correct** or **Wrong**.
4. **Steal:** on a wrong answer, the next player gets one chance at the same card. No negative points.
5. After each card, the answer is revealed. **Play more** plays the full song.
6. When every card has been played, the final scores and winner are shown.

## Hints

Each card can optionally have:
- **Hint 1:** a second clip. Once it's played, the card is worth half.
- **Giveaway:** an easier clip, offered after Hint 1. Once it's played, the card is worth 50.
- **Full song start and end:** what **Play more** plays after the reveal.

A steal is worth whatever the card is worth at that moment.

## Loading songs from a spreadsheet

In Setup, click **Paste from spreadsheet**. Copy your rows *with the header row* from Excel or Google Sheets and paste them in. Use these columns:

`Category | Movie | Song | File | Clip Start | Duration | Points | Hint 1 Start | Duration | Giveaway Start | Duration | Full Song Start | Full Song End`

- **File** is the MP3 name, e.g. `Jewel Thief (1967).mp3` (the `.mp3` ending is optional). The column can also be called URL.
- Times are positions in that MP3, written m:ss, or h:mm:ss past an hour (`1:05:30`). One MP3 can hold many songs.
- Durations are in seconds.
- Write "None" or leave the cell blank when a card has no hint.
- Up to 4 categories, each with one song at each of 100, 200, 300, 400 and 500 points.
- The screen checks every row before importing.

Cards whose MP3 isn't loaded show **MP3 missing** in Setup. On another computer, load the same files again. Games are saved in this browser; use **Export** to save a game as a file and **Import** to load it elsewhere (the MP3s are not included).
