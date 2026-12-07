# Say It Right

An iPhone app that plays how English words are said in **American** and **British** English, side by side.

You type a word, tap play, and hear both accents. That's the core. Around it are a few small ways to train your ear. Listening only: no microphone, no account, works offline, collects no data.

> The code is in a private repo. This page shows what the app does, how it looks, and how it was made.

<p align="center">
  <img src="screenshots/01-home-light.png" width="250" alt="Home: word of the day with British and American play buttons">
  &nbsp;
  <img src="screenshots/02-word-tomato-light.png" width="250" alt="Word page for tomato: a British and an American studio recording, an example sentence, and What does it mean?">
  &nbsp;
  <img src="screenshots/15-dictionary-light.png" width="250" alt="What does it mean? opens the iPhone's own dictionary for tomato">
</p>

## Why

Dictionaries show IPA symbols most people can't read, and many only give one accent. But US and UK English often differ (schedule, tomato, garage, vitamin), and it's hard to compare them quickly. Say It Right puts the two next to each other, one tap each.

## What it does

**Look up any word.** About 126,000 words. Search is forgiving: "tomatoe" or "cant" still finds the right word.

**Hear it in both accents.** The 15,000 most used words play as natural studio recordings. Rarer words use the iPhone's own voice. Each word also has an example sentence you can play in both accents.

**What does it mean?** One tap opens the iPhone's own dictionary for the word, so you can check the meaning without leaving the app. It uses the dictionary already on the iPhone, so it works offline and adds nothing to the app's size.

**Word of the day.** A new word each day, picked from words that really sound different in the US and the UK.

**Which accent was that?** A 10-word listening game. You hear a word and guess if it was British or American. The speakers change from word to word (38 voices in all), so the voice gives no hint. Get it wrong and the app plays both versions side by side so you can hear the difference.

**Sound pairs.** 12 sets of words that differ by one sound, like sheep / ship or light / right. Listen to the pairs, then take a short quiz.

**Three word lists**, each with both accents a tap away:

- **Often said wrong.** 40 words people often get wrong, like recipe and Wednesday, each with a short tip on what to listen for.
- **Silent letters.** 63 words like knife, wrist and island, grouped by the silent letter. The letter you don't say is greyed out.
- **Same spelling, two sounds.** 78 words that change their sound with their meaning, like read, record and address. Each one shows both meanings, like address the noun (where you live) and the verb (to speak to).

**Saved and recent words**, light and dark mode, and support for larger text.

<p align="center">
  <img src="screenshots/05-often-wrong-light.png" width="250" alt="Often said wrong list with a tip for each word">
  &nbsp;
  <img src="screenshots/13-silent-letters-light.png" width="250" alt="Silent letters list: knife, knee, know, with the silent k greyed out">
  &nbsp;
  <img src="screenshots/14-same-spelling-light.png" width="250" alt="Same spelling, two sounds list: address as a noun and a verb">
</p>

<p align="center">
  <img src="screenshots/07-accent-result-light.png" width="250" alt="Accent game: after a guess, the app plays both accents side by side">
  &nbsp;
  <img src="screenshots/09-pair-set-light.png" width="250" alt="Sound pairs set ee or i: sheep and ship, feet and fit">
  &nbsp;
  <img src="screenshots/12-studio-voices-light.png" width="250" alt="Studio voices screen, marked Preview">
</p>

### Dark mode

<p align="center">
  <img src="screenshots/01-home-dark.png" width="250" alt="Home in dark mode">
  &nbsp;
  <img src="screenshots/02-word-tomato-dark.png" width="250" alt="Word page in dark mode">
  &nbsp;
  <img src="screenshots/07-accent-result-dark.png" width="250" alt="Accent game result in dark mode">
</p>

## Status

Version 0.4. It works, but it's not on the App Store yet.

The **Studio voices** screen in Settings is a preview. It shows the extra voice pack (about 110,000 rarer words, 870 MB), but the download itself arrives in version 0.6.

| Version | What | |
|---|---|---|
| 0.1 | Search, US and UK side by side, play | done |
| 0.2 | Studio voices, saved and recent words, example sentences | done |
| 0.3 | Word of the day, word lists, sound pairs, accent game | done |
| 0.4 | Full redesign | done |
| 0.5 | This showcase | now |
| 0.6 | Real studio voice download, refining features | next |
| 1.0 | App Store | later |

## Tech

- **SwiftUI**, iOS 18+, Swift 6. No third-party packages.
- **Offline data:** a 126,000-word dictionary with US and UK pronunciations, built by small Python scripts from open sources (see below).
- **Audio:** about 30,000 studio clips (British and American), packed into the app at about 190 MB, under the size where Apple asks for Wi-Fi. Words without a clip use `AVSpeechSynthesizer`, preferring the iPhone's higher-quality voices.
- **Meanings:** the iPhone's built-in dictionary (`UIReferenceLibraryViewController`). The row only shows when the phone has a definition for the word.
- **Fast start:** the app opens with a small word list, so Home shows at once, and loads the full dictionary right behind it.
- **Tests:** about 100 unit tests (Swift Testing). For example, they check that every word in a list has both recordings and that the game never shows a word without a clip.

## How it was made

I'm learning how software gets made: planning, design, testing and shipping. I built Say It Right with **Claude Code**, an AI coding assistant, which wrote the Swift code. My part was the product: what the app does, who it's for, what to cut, how it looks, and checking every screen and every word list by ear.

How we worked:

- **Write it down first.** A short requirements doc with user stories, a roadmap split into small versions, and design rules every screen has to follow.
- **Mockup before code.** Every new screen was drawn on a design canvas first and only built after I said OK.
- **One feature at a time.** Build, test, try it in the simulator, then commit. Each version is tagged.
- **Check the licences.** Every word list and audio source was checked before going in, and some were left out because their licence didn't fit an App Store app.

Some decisions I made along the way:

- **No phonetic symbols on screen.** Early versions showed IPA and an easy spelling like "tuh-MAY-toh". I removed both: people learn this by listening, and the spelling didn't always match what the voices said.
- **Female voices only, for now.** A voice picker made the app more complex for little gain. It can come back if users ask.
- **Listening only.** No microphone and no scoring of your voice. That keeps the app simple and private.

## Data and credits

- US pronunciations: [CMU Pronouncing Dictionary](https://github.com/cmusphinx/cmudict) (BSD-style licence)
- UK pronunciations: [Britfone](https://github.com/JoseLlarena/Britfone) (MIT licence)
- Example sentences: [Tatoeba](https://tatoeba.org), CC BY 2.0 FR
- Studio recordings: made with Microsoft Azure AI Speech neural voices
- Word lists (often said wrong, silent letters, sound pairs, two meanings): written for this app
