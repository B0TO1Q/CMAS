# CMAS

Two Christmas party games for the TV.

- **Jingle brains** (`quiz/`): everybody plays on their own phone with a 4-letter room code.
- **Santa's got gas** (`index.html`): one button, kids vs grown-ups.

## Jingle brains

Play it at https://b0to1q.github.io/CMAS/quiz/ (needs GitHub Pages: Settings, Pages, deploy from `main`, root folder).

1. Open the link on the laptop or TV and press **This is the TV**.
2. Everybody else opens the same link and types the code, or scans the QR code.
3. The first person in is the boss and starts the game from their phone.
4. With three or more players, somebody ate Santa's cookies. Check your phone, and keep it hidden.

Phones and the TV talk through free public MQTT relays (EMQX, HiveMQ, Mosquitto, shiftr.io, Eclipse). Nothing is stored there, but it isn't private, so use nicknames. Libraries in the folder: MQTT.js and qrcode-generator, both MIT.

## Santa's got gas

A one-button Christmas party game for the TV. Kids vs grown-ups.

### Play

Open `index.html` in any browser. Tap, click, or press Space or Enter. That's the only control.

Each side takes a turn at the same silly game, and the losers do something dumb. Five games, then somebody rules Christmas.

- **Fart flight:** tap to fart, don't crash
- **Bombs away:** poop down the chimneys
- **Pull my finger:** tap like crazy
- **Don't wake Grandma:** toot while she sleeps, stop when she wakes up
- **Nutcracker:** aim for the walnuts
- **Chug the nog:** stop before he pukes (always the last game)

The home screen has switches for the teams, swearing and sound.

### Notes

- It's one file with no build step. Fonts come from Google Fonts, with fallbacks offline.
- Santa's voice uses the browser's own text to speech, where there is one.
