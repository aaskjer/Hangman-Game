<p align="center">
  <img src="https://github.com/aaskjer/Hangman-Game/blob/main/Assets/HM/Hangman-Game-Full_blank.png?raw=true" alt="Hangman Game" width="380" height="400">
</p>

<h1 align="center">Hangman Game</h1>

<p align="center">
  <b>Hangman for your chat.</b><br>
  One word, a row of blanks, and everyone guessing at once — on Twitch, YouTube and Kick.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platforms-Twitch%20%7C%20YouTube%20%7C%20Kick-9146FF" alt="Platforms">
  <img src="https://img.shields.io/badge/tool-streamer.bot-0b73ff" alt="Streamer.bot">
  <img src="https://img.shields.io/github/license/aaskjer/Hangman-Game" alt="License">
  <img src="https://img.shields.io/github/v/release/aaskjer/Hangman-Game" alt="Release">
  <img src="https://img.shields.io/github/downloads/aaskjer/Hangman-Game/total" alt="Downloads">
</p>

<p align="center">
  <a href="https://github.com/aaskjer/Hangman-Game/releases"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="Setup-Guide.md"><b>Setup Guide</b></a> &nbsp;·&nbsp;
  <a href="FAQ.md"><b>FAQ</b></a> &nbsp;·&nbsp;
  <a href="Import-String.md"><b>Import String</b></a>
</p>

---

## 📖 Overview

Hangman Game is a chat game for Streamer.bot. A round draws a word from the wordlist and shows it masked.
Chat guesses a letter or the whole word with `!g`: a wrong letter costs one life, a wrong word two. The
round ends when someone solves it, the lives run out or the clock does.

## ✨ Highlights

- ⚡ **Twists to switch on.** Blitz rounds bring less time, fewer lives and multiplied points. Evil Hangman
  swaps the word mid-round and keeps one revealed letter, and can make wrong guesses cost points. Win streaks can
  pay a bonus.
- 🔁 **Several rounds in a row.** `!hm 3` plays three rounds back to back, from chat or from a channel point reward
  of their own. A jackpot fed by every lost round goes to the best letter finder or word solver of a run.
- 📺 **An overlay that plays along.** Three designs: the classic gallows that fills in with every wrong guess, a
  lower third, or letters on lines with nothing behind them. A clock shows how long the round has left, and stands
  still while Evil Hangman's swap plays as a glitch; chat only hears about the swap once the glitch is over. After
  an update the game refreshes the browser source in OBS by itself, and a demo or a sample round shows it in place
  before you go live.
- 📚 **Wordlists from free sources.** The importer fills the wordlist with hints and difficulty: countries,
  capitals and rivers from Wikidata, German nouns from OdeNet, Pokémon from PokéAPI, video games from IGDB.
  Apostrophes and any other symbol you list are left out of the puzzle.
- 💰 **Payouts with a ceiling.** A base reward for the word, optional points per letter, and a bonus for harder
  and longer words, capped so a twenty-letter answer cannot drain your currency playing Evil Hangman. Subscribers and VIPs can
  earn a boost.
- 🎫 **Channel Points on Twitch.** A redemption can start the round, with the stake taken from what the viewer
  typed or from the reward's cost. Wins pay out in your custom currency.
- 💬 **Control over chat.** Every line is editable with a preview. A rate limit catches guess spam, blocked
  users are ignored, and a per-platform scoreboard can reset monthly.
- 🆓 **Free mode.** A switch, or `!SetFreeHangman` / `!EndFreeHangman` from chat (moderators): rounds pay nothing,
  with a message to chat and a custom trigger each.
- 🔔 **Hooks for your own actions.** Custom triggers for every round that starts, is won, lost, stopped or times
  out, with the round as arguments, and `GetLastRoundResult` for an Execute C# Method.
- ⚙️ **One settings window.** Built on [UIFramework for streamer.bot](https://github.com/aaskjer/UIFramework-Streamer.bot),
  shared with the other chat games: it downloads itself on the first open and keeps itself current, reads English or
  German, and in part Spanish, French or Brazilian Portuguese, and lets you rename, move or hide pages and fields.

<p align="center">
  <img src="https://github.com/aaskjer/Hangman-Game/blob/main/Assets/overlay/round.png?raw=true" alt="A round on the overlay, classic design" width="620">
</p>

<p align="center">
  <img src="https://github.com/aaskjer/Hangman-Game/blob/main/Assets/overlay/lower-third.png?raw=true" alt="The same round as a lower third" width="760"><br>
  <img src="https://github.com/aaskjer/Hangman-Game/blob/main/Assets/overlay/minimal.png?raw=true" alt="The same round, minimal" width="440">
</p>

---

## Credits

- **Author:** [aaskjer on Twitch](https://twitch.tv/aaskjer) · [aaskjer.github.io](https://aaskjer.github.io/)
- **Built for:** [Streamer.bot](https://streamer.bot) by [nate1280](https://www.patreon.com/c/nate1280/home)
- **Works with:** [Currency Core by StreamUP](https://streamup.tips/product/currency-core) · [LOYALTY POINTS by tawmae](https://tawmae.xyz/loyalty-points)
- **Data & services:**
  - [Wikidata](https://www.wikidata.org) (CC0): countries, capitals, rivers and more
  - [OdeNet](https://github.com/hdaSprachtechnologie/odenet) (CC BY-SA 4.0): German nouns
  - [PokéAPI](https://pokeapi.co): Pokémon
  - [IGDB](https://www.igdb.com): video games
- **Community:** [Hangman Game on the Streamer.bot Discord](https://discord.com/channels/834650675224248362/1448251872744837203/1448251872744837203)
- **Thanks:** YOU ♡
