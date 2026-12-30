# Feather & Field

A bird-learning game for Singapore. Pages in a field notebook ink in as you remember each bird, and fade as you forget.

This is a playable prototype of chapter 1, The Void Deck, with 20 common birds. Recorded calls are included for 14 of them.

## Learning design

- **Spaced repetition:** each bird moves through five levels, from Sketch to Gilded, with longer gaps between reviews.
- **Retrieval practice:** you answer first, then see the field marks.
- **Feedback on mix-ups:** a wrong answer shows the two birds side by side, with the one difference to remember.
- **Honest answers:** "Not sure" is always available, so nobody has to guess.
- **Transfer:** log a real sighting and it counts as a review.

## Run it

Open `index.html` through any web server. There is nothing to build or install.

```
python3 -m http.server
```

Progress is saved in the player's own browser. The game sends no player data anywhere. Fonts load from Google Fonts.

"Next day" and "Skip a week" are prototype controls for previewing how pages fade.

## Credits

Designed by Prem Chandran. Built with help from Claude, an AI assistant.

Photo and sound credits are in [CREDITS.md](CREDITS.md).
