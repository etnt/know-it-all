# Know-It-All

A local trivia game for 2 to 6 players or teams. It uses one HTML file.
You do not need to install anything.

## Run

Open `index.html` in a modern browser. The core game works offline.

Or try it [here](https://etnt.github.io/know-it-all)

## Play

1. Choose the player count, names, avatars, and winning score.
2. Select `Start game`.
3. Choose a topic and answer the question.
4. Score one point for each correct answer. The first player or team to reach the target score wins.

English is the default language. The interface also supports Swedish, Spanish,
German, and French. Use the language selector to change it.

## Online questions

Online questions are enabled by default. This mode uses only OpenTDB questions.
It fetches a batch of 20 when fewer than 10 unasked questions remain.

Turn off `Online questions` in setup to use only the 112 built-in questions.
If OpenTDB fails, turn off this mode to play offline.

## Optional question translation

Select the globe button to translate questions and answers. The game uses the
browser translator when available and MyMemory otherwise. Original English text
stays in small print. Player names do not change.

Browser translation can download a language pack on first use. MyMemory needs
internet and has daily usage limits. If both methods fail, the game shows the
original English text.

## Saved data

The browser stores settings, the current game, and a list of asked questions on
this device. New games exclude asked questions.

Use `Reset question history` in setup to allow repeats.
Clearing browser data removes these saves.

## Credits

The built-in bank contains 112 questions across 14 topics, written for this
project from general knowledge. Online mode retrieves questions from [Open Trivia DB](https://opentdb.com/).
Offline mode uses the built-in bank.
Translation fallback is provided by [MyMemory](https://mymemory.translated.net/).

