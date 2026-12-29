# Rumble Party

A 3D party board game for 2 to 6 players that runs in a web browser. Players run around a 60-space board, win tickets in mini games and trade them for pearls. Most pearls at the end wins.

## What's in it

- Seven maps: Island, Carnival, Farm, Volcano, Melody Mansion, Pinball Paradise and Temple of the Golden Titan
- Forty-seven mini games. Each round plays one of the 39 in the rotation, picked at random; the other eight are short solo games kept for practice and duels
- Items, chance spaces and special spaces that differ on every map
- Three shops on every board, each a little building beside the path with a shopkeeper; everyone who passes is stopped there and can buy
- Computer opponents

## Files

- `index.html` - the whole game: markup, styles and code in one file
- `server.js`, `package.json` - the room server for online play, which also serves the game's files
- `music-board.mp3`, `music-mini1.mp3` to `music-mini3.mp3`, `music-lobby.wav` - looping background tracks
- `minigames.html` - the mini game tester: the same page opened straight on the list of mini games
- `og-image.jpg` - the 1200 x 630 picture shown when a link to the game is shared; `favicon.ico`, `favicon-32.png` - the browser tab icon
- `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` - what makes it installable as a home-screen app

The only outside dependency is three.js r128, loaded from cdnjs, plus two Google Fonts.

All seven boards are 3D toy models built in code by the kit inside index.html, and every mini game is played in a 3D scene built from the same kit (see ART-DIRECTION.md). Eight own-screen puzzle games keep their 2D play areas inside those scenes, and Hedge Maze keeps its dark surround because that is its rule; BUILD-LOG.md has the details under Builds 81 and 82.

Every board opens with an introduction that shows its special rule and where the first pearl is (see INTRO-VIDEOS.md for recorded films).

## Running it

Serve the folder with any static web server and open it in a browser, for example:

    python3 -m http.server 8000

then visit http://localhost:8000. Opening `index.html` directly from disk also works, but the music will not load without a server.

## Online play

One person taps **Host a game** and shares the 4-letter code; everyone else opens the same page, taps **Join a game** and types it. Up to six players, with computer players filling any empty seats.

Online play needs the room server in this repository (`server.js`). It serves the game's files and runs the join-code rooms over a web socket:

    npm install
    npm start

then visit http://localhost:8080. Any host that runs Node works (Railway, Render, Fly and so on): it only needs `npm start` and the `PORT` it is given.

A copy of the page served without that server, such as GitHub Pages, plays solo only unless `RUMBLE_SERVER` near the top of the online code in `index.html` is set to a room server's address (for example `wss://your-app.up.railway.app/ws`).

How it works: the host's phone runs the rules and posts the game state to the room; the other phones post their answers and positions. The server only passes these posts along and keeps nothing. If another player drops out, a computer takes their seat until the same phone comes back. If the host's phone drops, the game waits 30 seconds; if the host leaves on purpose, or does not come back, the game ends for everyone.

## Inviting friends

The host's lobby shows the 4-letter code, a QR code and an **Invite friends** button. All three lead to the same room link, the page's own address with the code on the end (`https://letsrumbleparty.com/?room=ABCD`). Opening it shows the Join screen with the code already filled in. The end-of-game screen has **Play again** (the same room, players and settings), **Share result** and links to TikTok and Discord.

## Things to swap before launch

Three placeholders, all in `index.html`:

- `GA_ID` in the page head (`G-XXXXXXXXXX`): the Google Analytics 4 measurement ID. While it is the placeholder nothing is loaded and nothing is sent.
- `GROW.discord` (search for `const GROW=`): the Discord link on the end-of-game screen. It stays hidden while it is the placeholder. `GROW.tiktok` is set to @afgamedev3.
- `GROW.feedback`: where **Share feedback** on the end-of-game screen is sent. The Mafia server (SaadFaruque/mafia-game, `server/feedback.js`) keeps it for both games; read it at `https://www.mafiagame.io/stats/feedback?key=...`. The button only appears while that server answers.

`GROW.site` in the same line is the address put in shared results, and the address in the `og:` and `twitter:` tags in the head is where link previews point. Change both if the game moves to another domain.

Analytics events: `page_view`, `room_created`, `player_joined` (method: link or code), `game_started` and `game_finished` (mode, players, computers, board, rounds), `invite_clicked` and `share_clicked` (method: share or copy). No names and no room codes are sent. Any `utm_` parameters on the address are left in place when the page opens.

## Credits

Scenery and character models by Kay Lousberg (KayKit, www.kaylousberg.com), CC0.

## Play it as a home-screen app

Once GitHub Pages is switched on for this repository, the game is served at `https://grandemeraldinvestments-eng.github.io/Rumble-Party/`.

- **iPhone:** open the link in Safari, tap Share, then "Add to Home Screen".
- **Android:** open the link in Chrome, tap the menu, then "Add to Home screen" or "Install app".

It opens full screen from its own icon and works offline after the first visit. The copy on GitHub Pages has no room server, so it plays solo against computer players and says so on the home screen; playing with friends needs a copy served by the room server, such as https://letsrumbleparty.com.
