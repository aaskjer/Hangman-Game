# ❓ Hangman Game — FAQ

---

## 🛠️ Setup & Configuration

**Q: Where are the config files stored?**

Under your Streamer.bot base directory:
```
Chat Games/Hangman Game/configs.json                        ← settings and every chat message
Chat Games/Hangman Game/UIFramework/uiframework.layout.json ← your layout of the window: theme, language, renamed or hidden pages and fields
Chat Games/Hangman Game/Hangman-Wordlist.json               ← word pool
Chat Games/Logs/HM-log-YYYY-MM-DD.txt                       ← action log, one file per day
Chat Games/Hangman Game/Import Cache/                       ← OdeNet download for the word importer
UIFramework/lib/<version>/UIFramework.dll                   ← the settings window, downloaded on first open
```
A `configs.json` from before v13 keeps working: the window reads its old names and writes the new ones on the first save. Older installs also have a `messages.json` next to it; since v13.1.0 its messages move into `configs.json` on the first run of the game or of the settings window, and the file stays as `messages.json.migrated`. Editing any of this by hand is never necessary — the settings window writes all of it.

---

**Q: What is UIFramework.dll, and why does the window want to download something?**

The settings window is no longer part of the import. It lives in [UIFramework for streamer.bot](https://github.com/aaskjer/UIFramework-Streamer.bot), one window shared by all of these chat games, so a fix or a new feature there reaches every game at once. The `[HM] - Settings` action only loads that DLL and hands it the game's settings table.

The first open asks before fetching anything. `Yes` downloads the file from the UIFramework releases, checks it against the SHA-256 published next to it and puts it in `UIFramework\lib\<version>\` under your Streamer.bot folder. `No` opens that folder so you can place the file yourself. Later releases are offered in a dialog of their own: `Yes` takes one, `No` skips it, `Cancel` asks again at the next open, and the dialog says whether Streamer.bot has to be restarted for it. A `UIFramework\loader.json` under your Streamer.bot folder holding `{ "autoUpdate": false }` stops the check for every game.

**Q: The Settings GUI won't open. What do I do?**

If the log says `UIFramework.dll was not found`, the download was declined or did not finish: open the window again and answer `Yes`, or put the DLL from the [UIFramework releases](https://github.com/aaskjer/UIFramework-Streamer.bot/releases) into `UIFramework\lib\<version>\` by hand.

If `configs.json` is damaged, the window opens on the defaults and says so in its banner; Save writes a healthy file again (the replaced file is kept as `configs.json.bak`). The game logs the same and plays on the defaults until then.

Anything else is worth a look in the Streamer.bot log, and worth [reporting](https://github.com/aaskjer/Hangman-Game/issues).

**Q: Can the window be in German?**

Yes: the pencil at the bottom left, then the language. Every setting, section, page and message reads in German; the help and about pages stay English for now. Spanish, French and Brazilian Portuguese are there too, in part: the window's own texts and the settings all chat games share are translated, Hangman's own settings and messages stay English.

---

**Q: How do I reset all settings to defaults?**

The ↺ button at the bottom left of the settings window. It asks first, then rewrites `configs.json` with factory values and reopens.

---

**Q: I saved settings but nothing changed in-game. Why?**

Save writes the file immediately, and the game reads its config fresh on every command, so the next round already runs on the new values. No restart needed.

---

## 🎮 Starting & Stopping the Game

**Q: Only moderators can start the game — how do I allow everyone?**

Settings → **Access** → turn off **Require Mod To Start**. The broadcaster can always start, whatever this is set to.

**Q: How do I start with Channel Points instead of a chat command?**

1. Turn on **Use Channel Points To Start** on the **Access** page.
2. Paste your **Reward ID** into the field — the button beside it opens a reward lookup.

The import already gives the `Hangman Game` action a *Reward Redemption* trigger for any reward, from v13.4.0. The game answers only the IDs you saved and leaves every other reward alone, so there is no trigger to add or pick.

On Twitch the chat command then starts a round for moderators and the broadcaster only; everyone still guesses with `!g` as before. Viewers on the **Blocked users** list cannot start a round either way, and with **Rounds only during ads** on, a redemption outside an ad break is refunded like any other that cannot start a round.

**Q: How much does a redemption stake?**

The stake is read from the redemption, in this order:

| Where it comes from | When |
|------|-----------|
| What the viewer typed | The reward asks for text and the viewer entered a number no higher than the reward's cost (a higher one is refused and refunded) |
| The reward's cost | No input, but the reward costs channel points |
| Nothing | Neither applies — the round is free to play |

**Fixed Stake Override** overrules all three. Left at `0` the detection above applies; set to anything higher, every redemption stakes exactly that. Which route was taken is written to the action log on every redemption.

Older setups that used the removed Bet Mode dropdown are migrated on first load: *Fixed* keeps its amount, *Cost*, *Input* and *Free* switch to automatic detection.

**Q: A round is stuck as active after Streamer.bot restarted. How do I clear it?**

It already is clear — the round lives in memory only, so a restart ends it, and the overlay drops the old round as Streamer.bot starts. Just start a new one. During a session, `!killhm` ends a round.

---

## 💬 Commands & Guessing

**Q: What are the in-chat commands?**

| Command | Who | What it does |
|---------|-----|--------------|
| `!hm` / `!hangman` | Mod / Broadcaster | Start a new round |
| `!hm blitz` | Mod / Broadcaster | Start a [blitz round](#-blitz-rounds) |
| `!hm 3` / `!hm blitz 3` | Mod / Broadcaster | Start [three rounds in a row](#-several-rounds--jackpot) |
| `!killhm` / `!killhangman` | Mod / Broadcaster | Stop the current round |
| `!g` / `!guess` `<letter or word>` | Everyone | Guess a letter or the full word |
| `!hmr` / `!hangmanrepeat` | Everyone | Repeat the current word state |
| `!hmp` / `!hangmanpersonal` | Everyone | Your own stats, with your streak |
| `!hml` / `!hmlookup` `<user>` | Everyone | Someone else's stats |
| `!hms` / `!hangmanscoreboard` | Everyone | The scoreboard for this platform |
| `!hma` / `!hangmanaddict` `add <user>` | Mod / Broadcaster | Add a user to the addicted list |
| `!hma` / `!hangmanaddict` `remove <user>` | Mod / Broadcaster | Remove a user from the addicted list |

These are the commands as they come in the import. You can rename them in Streamer.bot's `Commands` tab.

**Q: How does guessing a full word work? Does it cost lives?**

- **Correct word** → round is won immediately.
- **Wrong word, same length as the hidden word** → costs **2 lives**.
- **Wrong word, shorter than the hidden word** (partial guess) → costs **1 life**.
- Guessing the same wrong word twice sends a duplicate-spam message but does not cost lives again, and does not count toward the rate limit.
- Spaces, hyphens and apostrophes don't matter: `pac man`, `pac-man` and `pacman` all solve *Pac-Man*.

**Q: Can the same letter be guessed twice?**

No. A duplicate letter guess sends `MsgAlreadyGuessed` and is ignored — it does not cost lives or count toward the rate limit.

**Q: What about words with a hyphen or a digit in them?**

Only letters are hidden. Hyphens, digits and other signs in a word show from the start, so *R2-D2* is played as `R 2 - D 2` with the two letters to find. A guess that is not a letter or a word is answered with `MsgInvalidGuess` and does not make you a player of the round.

**Q: And apostrophes?**

They are left out: neither shown nor masked, and nobody has to guess them, so *don't* plays as `_ _ _ _`. **Symbols left out** on the **Words** page holds them from the start, and takes any other character the same way: type it and press Enter, and it is listed by its name, a comma as *Comma*. Take *Apostrophe* off the list to show apostrophes from the start like the other signs. A word guess ignores them either way.

---

## 💰 Points & Currency

**Q: What points system does the game use?**

The game auto-detects your currency in this priority order:
1. **StreamUP Currency Core** — reads `currency_ProductSettings` global.
2. **tawmae Loyalty Points** — reads `tawmae_Settings_LOYALTY POINTS` global.
3. **Config fallback** — uses `PointsVar` / `PointsName` from `configs.json`.

For a custom currency under a different variable name, set **Points Variable** and **Points Name** on the **Access** page.

**Q: How are win points calculated?**

In three steps:

```
base   = RewardWinPoints × (1 + wordBonus%) × blitz × (1 + streakBonus%)
stake  = redeemed stake × ChannelPointPayoutMultiplier
paid   = (base + stake) × roleMultiplier
```

`wordBonus%` is `DifficultyBonusPercent` per difficulty level above 1, plus `LengthBonusPercent` per letter beyond `LengthBonusFromLetters`, capped at `MaxWordBonusPercent` — set that cap to `0` to lift it. Turning off **Scale Win By Word** drops the bonus to zero, so every word pays the base.

`blitz` is the **Blitz Payout Multiplier** in a [blitz round](#-blitz-rounds) and 1 otherwise. `streakBonus%` comes from the winner's [streak](#-streaks) and is 0 while streaks are off.

`roleMultiplier` starts at 1.0 and takes the subscriber boost, the VIP boost and the addicted penalty.

**Q: What does "Reward Per Letter" do?**

Every revealed letter pays **Points Per Letter** on the spot, on top of the win reward that lands when the round ends. In a blitz round it is multiplied too.

---

## 👥 Role Management

**Q: How do Subscriber / VIP boosts work?**

Turn the boost on under **Game → Role Boosts** and set the percentage. They stack additively:
```
multiplier = 1.0 + (SubBoost%) + (VipBoost%)  →  then clamped to ≥ 0
```
Example: 10% sub boost + 20% VIP boost on a 500-pt win = `500 × 1.30 = 650 pts`.

**Q: What is the "Addicted" system?**

For the regulars who play every round. They keep playing, with two strings attached:
- **Points penalty** — their win multiplier drops by `AddictedPointsPenaltyPercent`, so 50 means they earn half.
- **Guess interval** — they wait `AddictedGuessIntervalSeconds` between their own guesses.

Manage the list with `!hma add/remove <user>` (mods only) or edit **Addicted Users** on the **Access** page.

---

## 🧠 Hints

**Q: When does the game send a hint?**

When all four hold:
1. `HintEnabled` is on.
2. The word has a hint.
3. Wrong guesses have reached `HintAfterWrongGuesses`.
4. Less of the word is revealed than `HintStopRevealPercent` allows.

The hint fires once per wrong guess check, not repeatedly. Keep `HintAfterWrongGuesses` below your lives — otherwise the round is over before the hint can fire, and the settings window warns you about exactly that on save.

**Q: How do I set hints per word?**

Fill the **Hint** column on the **Words** page. A word without a hint never triggers the hint message, even with hints switched on.

---

## ⚡ Blitz Rounds

**Q: What is a blitz round?**

A short, sharp round. It runs on **Blitz Duration** and **Blitz Lives** instead of the normal round settings, and every point it pays — the letter rewards and the win — is multiplied by **Blitz Payout Multiplier**. The channel point stake is not multiplied. The overlay shows a pulsing ⚡ BLITZ badge while it runs.

**Q: How does a round become a blitz?**

Turn on **Enable Blitz** under **Game → Blitz Round**. Every round started from then on, by chat command or channel points, has **Blitz Chance** percent to be a blitz, and moderators can call one with `!hm blitz` while **Allow '!hangman blitz'** is on. Set the chance to `0` to have blitz rounds only on command.

---

## 👾 Evil Hangman

**Q: What does Evil Hangman do?**

Once chat has used up **Glitch At** percent of the round's lives — 50 with 6 lives fires on the 3rd wrong guess — the overlay glitches and the word is swapped for another. Every guess is wiped except one randomly picked letter that was already revealed, and the new word always contains it. It happens at most once per round, and **Evil Chance** decides how many rounds are evil at all.

**Q: Do lives refill after the swap?**

Your choice. **Refill Lives On Swap** gives the new word full lives; with it off, lives already lost stay lost.

**Q: Which word does it swap to?**

One from the same category when **Prefer Same Category** is on and a word fits, otherwise from any category in play — always within your difficulty range and always containing the surviving letter. If no other word contains that letter, nothing survives.

**Q: Why is chat quiet while the overlay glitches?**

The swap message waits until the glitch has played out on the overlay (**Glitch Duration** plus half a second), and guesses, `!hmr` and the "already running" reply are ignored until then — any reply would show the new word before the overlay does. If the round ends during the glitch, the message is dropped. With the duration at `0`, or the overlay switched off, the swap is announced at once.

**Q: Does the glitch eat into the round's time?**

No. From v13.4.0 the round's clock stands still while the glitch plays, on the overlay and in the game, and runs on from where it stopped once chat can guess the new word. The time reminder waits for the glitch as well.

**Q: Can wrong guesses cost points?**

With **Wrong guesses cost points** on, and only while Evil Hangman is on: a wrong guess takes what a right letter would have paid, **Penalty** percent of **Points per letter** (100 = exactly that), once for every life it costs, so twice for a wrong whole word, and times the blitz multiplier in a blitz round. Nobody loses more than they have, and nothing is taken in Free mode or while letters pay nothing.

---

## 🔁 Several Rounds & Jackpot

**Q: How do I play several rounds in a row?**

Add the number to the start command: `!hm 3` plays three rounds one after the other, `!hm blitz 3` three blitz rounds. **Max per command** caps the number (a higher one plays the maximum and says so), and **Pause between rounds** is the gap between them. Chat gets a line as the run starts, `Round 2 of 3` before each round and one more at the end. Switch **Allow several rounds in a row** off on the **Game** page and every start plays one round.

**Q: What ends a run early?**

`!killhm`, during a round or in the pause between two; a round that runs out without a single guess, since nobody seems to be playing; and running out of words. Chat hears how many rounds were dropped.

**Q: Can a channel point reward start several rounds?**

Yes, a second reward beside the one for single rounds: paste its ID into **Reward ID (several rounds)** on the **Access** page. With *Require Viewer to Enter Text* on the Twitch reward, viewers type the number of rounds, capped by **Max per redeem**; without it every redemption plays that maximum. Its stake is the fixed stake or the reward's cost, spread over the rounds. `StartRound` from your own action takes the number as `hangmanRounds`.

**Q: How does the jackpot work?**

Every round chat loses or lets run out, with at least one guess in it, adds **Grows per lost round by** percent of what its win would have paid (word scaling, blitz and stake included) to a pot. Keep that below 100, so losing on purpose fills the pot more slowly than winning pays. The pot is only won at the end of a run of at least **Only from this many rounds**, by whoever found the most letters or solved the most words in it, as **The pot goes to** says; a tie shares it, and what does not split evenly stays in. A single round never wins it, Free mode neither fills nor pays it, and each platform has its own pot, kept across restarts. The overlay shows it during a run that can win it.

---

## 🛡️ Anti-Cheat & Cooldowns

**Q: What does the rate limit do?**

It caps how many guesses one user may make inside a rolling window. Past `AntiCheatMaxGuesses` within `AntiCheatWindowSeconds` the guess is blocked and `MsgAntiCheat` goes out. Duplicate letters, a wrong word the same user already tried and guesses that are no letter or word do not count toward it, and broadcasters are exempt. Setting the maximum to `0` switches the limit off.

**Q: What is the difference between Global Cooldown and User Cooldown?**

- **Global Cooldown** — everyone waits before the game can be started again.
- **User Cooldown** — only the person who just started waits.

Both sit on the **Access** page and are written straight into the Streamer.bot command when you save, through `CPH.CommandSetGlobalCooldownDuration` and `CPH.CommandSetUserCooldownDuration`.

---

## 📋 Wordlist

**Q: How do I add or edit words?**

On the **Words** page: one row per word, `Add row` adds one, `×` takes one out, `Restore defaults` brings the built-in list back. Changes stay in the window until you hit Save or Save & Exit.

**Q: What does Difficulty control?**

Each word carries a `Difficulty` of at least 1. Only words within `MinDifficulty … MaxDifficulty` are drawn. Set both to the same number to pin one tier.

**Q: What happens when all words in the difficulty range have been used?**

The used-word pool for that range is cleared and every word becomes eligible again. The log records it as `"All N word(s) in current difficulty range exhausted — resetting used-word pool."`, and the next pick happens right away.

**Q: The wordlist file is missing or corrupt. Will the game break?**

No. Every round start checks `Hangman-Wordlist.json`. Missing or empty, and the built-in default list of 15 words is written to disk — the same list *Restore defaults* on the Words page hands out. A file that is not valid JSON (a typo after editing it by hand) is first kept as `Hangman-Wordlist.json.<date-time>.broken`, so nothing you typed is lost; a file another program holds open is left alone.

---

## 📥 Importing Words

**Q: Where can the importer get words from?**

*Import words* on the **Words** page fetches from four free sources:

| Source | What | Language | License |
|--------|------|----------|---------|
| [Wikidata](https://www.wikidata.org) | Countries, capitals, big cities, rivers, mountains, chemical elements, musical instruments, sports, dog breeds — or any Wikidata class by its Q-ID | German, English | CC0 |
| [OdeNet](https://github.com/hdaSprachtechnologie/odenet) | German nouns by topic — animals, plants, food, objects, people & jobs, body, places, materials, nature, feelings — with their meaning as the hint | German | CC BY-SA 4.0 |
| [PokéAPI](https://pokeapi.co) | Pokémon by generation, with their category as the hint | German, English | — |
| [IGDB](https://www.igdb.com) | Video games, best-rated first, with year and genre as the hint | English titles | IGDB terms |

Pick the source, the topic and the limits, then *Import now*: words the list already holds are skipped (*Österreich* and *oesterreich* count as the same word), the rest lands in `Hangman-Wordlist.json` in the category you named, or the topic's name in the import's language, and the answer under the button says what came in. An import that would take longer than the window waits for its answer (about half a minute) adds nothing and says so; ask for fewer words then. Reopen the window to see them in the list and fix a hint there if you like; a Save before reopening writes the list as the window shows it.

**Q: What does the importer leave out?**

Answers with digits or symbols, more letters than **Max. Letters** or more words than **Max. Words Per Answer**, and words already in your list. Accents are folded (é → e). Umlauts stay letters to guess, unless **Write umlauts out** turns them into ae, oe, ue and ss. A hint that names its own answer is swapped for another one or masked with `___`.

**Q: How is the difficulty picked?**

*Auto* rates every word from its length, rare letters (j, q, x, y, z) and how well known it is — the rank in the result for Wikidata and IGDB, the generation for Pokémon. Or pick one fixed difficulty for the whole import; above your **Highest difficulty** the answer says those words are not drawn until you raise it.

**Q: What does IGDB need?**

The Client ID and Client Secret of a free Twitch developer app. Create one at [dev.twitch.tv/console/apps](https://dev.twitch.tv/console/apps) with any name, `http://localhost` as the redirect URL and *Confidential* as the client type. Type both into the import fields once; after the first import they are kept in Streamer.bot's global variables (`hm_IgdbClientId`, `hm_IgdbClientSecret`), never in `configs.json`, and the fields may stay empty.

**Q: Some OdeNet hints don't match the word.**

OdeNet groups synonyms, and a few groups mix two meanings. The importer picks the word whose meanings fit the topic best, but read the list before you add it. The OdeNet file (about 29 MB) is downloaded once and kept in `Chat Games/Hangman Game/Import Cache` for a month. On a slow line the first download goes on in the background; press *Import now* again a minute later.

---

## 🆓 Free mode

**Q: How do I let people play without points changing hands?**

Switch on **Free mode** on the Game page: letters and wins pay nothing, the overlay and everything else runs as usual. A moderator can switch it from chat with `!SetFreeHangman` and `!EndFreeHangman`; the two commands come with the import, disabled and for Moderators, enable them in Streamer.bot's Commands tab. The switch is written into `configs.json`, so the window's pill shows it, chat gets the **Started** or **Ended** message, and your own actions can listen to `Hangman: Free Game Start` and `Hangman: Free Game End`. An action of your own can do the same with an Execute C# Method on `StartFreeGame` or `EndFreeGame` of the game action.

---

## 🔔 Your own actions

**Q: Which custom triggers are there?**

Custom > Chat Game > Hangman Game: `Hangman: Game Start`, `Game Win`, `Game Loss`, `Game Stopped`, `Timeout`, `Free Game Start` and `Free Game End`. A settled round carries `roundOutcome` (WIN, BLITZ-WIN, LOSS, TIMEOUT, STOPPED), `roundWord`, `roundCategory`, `roundDifficulty`, `roundLetters`, `roundPlatform`, `roundWinner`, `roundWinnerId`, `roundPoints`, `roundWrongGuesses`, `roundMaxWrong`, `roundBlitz`, `roundFree`, `roundCurrency` and `roundParticipants`; the same values sit in the globals `hm_last…`, and `GetLastRoundResult`, run with an Execute C# Method sub-action on the game action, hands them to any other action. From v13.3.0 the Help page of the settings lists the triggers and their arguments too, and **Fire with sample values** under each fires it once with made-up values, so an action of yours runs without a round being played.

**Q: Can one of my own actions start a round?**

Yes, from v13.3.0: add an **Execute C# Method** sub-action to any action, pick the `Hangman Game` action's code and the method `StartRound`. A hotkey, a Stream Deck button, a raid or a channel point reward of your own then starts a round, with no cooldown and no moderator check. Optional arguments, set before it: `hangmanPlatform` (`twitch`, `youtube`, `kick` or `all`), `hangmanBlitz` (`true` forces a blitz round while blitz rounds are on) and, from v13.4.0, `hangmanRounds` (a number of rounds to play in a row). Without `hangmanPlatform` the round goes to the chat the event came from, or, when the event came from no chat, to every platform with an account in Streamer.bot. Afterwards `hangmanStarted` says whether a round began and `hangmanStartedOn` where. A round already running is left alone, and the method then returns false, which stops the rest of your action.

**Q: Can a round start when Twitch runs ads?**

Yes, from v13.3.0, under **Ad breaks** on the Automation page. Viewers cannot see the stream while ads run, but chat works as ever, so that is a good moment for a round. **Start a round when ads start** starts one with the ad break, as a blitz round with **Make it a blitz round** (blitz rounds have to be on). **Announce it before the ads** sends one line ahead of the break, 1 to 5 **Minutes before**. **Bonus during ads** makes the letters and the win of a Twitch round started during an ad break pay that much more. **Rounds only during ads** lets viewers start a round only while ads run; moderators and the broadcaster always can. It is Twitch only and needs the two triggers the import brings on the game action (Twitch, Ads: *Ad Run* and *Upcoming Ad*), so import the new file once when updating. Streamer.bot tells when ads start and how long they run but not when they end; the game takes the break as over once that time has passed. Your own actions can listen to `Hangman: Ad Break Started` and `Hangman: Ad Break Ended`.

**Q: Can rounds start by themselves?**

Yes, from v13.3.0, under **Rounds that start themselves** on the Automation page. The timed action `[HM] - Auto Hangman Timer` that comes with the import starts a round **Every** so many minutes; **Random time** draws every wait anew between **Every** and **At most**; **Only after chat lines** holds a round back until a platform's chat has written that many lines since its last automatic round. These are the three ways a Streamer.bot timer can run; leave the timed action itself to the settings window. For the lines, the import sends every chat message to the game action, which only counts it. A round only goes to a platform you are live on: Twitch is asked through its API, YouTube by the broadcasts Streamer.bot monitors, Kick through its channel page. Where that cannot be told, a chat that has written something since the last automatic round stands in. The live check needs UIFramework 1.6.0; open the settings once to get it. Updating from an older version, import the new file once so the timed action and the chat triggers exist.

---

## 🏆 Scoreboard

**Q: How is the leaderboard built?**

From the players' stats, read fresh every time someone asks with `!hms`. Everyone who has played on that platform is on it, ranked by wins, then by points, then by letters found, and by name when all of that is even. A board of more than 10 places comes as a few longer messages instead of one per place, so the chat's rate limit is not hit.

**Q: How do I exclude the broadcaster or bot from the scoreboard?**

On the **Board** page, turn off **Include Broadcaster** or **Include Bot**. **Blocked From Board** takes a comma-separated list for anything else you want hidden, other bots for instance; it hides them whatever **Include Bot** is set to. Hiding someone there does not stop them playing — that list is on the **Access** page.

**Q: How does the monthly auto-reset work?**

Turn on **Reset All (Monthly)**, or per platform **reset monthly** or a **reset on day**. Monthly clears the board as a new month begins; a reset day (1 to 31, the last day in a shorter month) clears it every month on that day, with or without the monthly switch. The check runs with the first round, guess or scoreboard command of each day, so the reset happens before anyone plays into the new month. Every player's stats on that platform are zeroed, not just the winners'. A chat message goes out and the month is stored, so it runs once a month.

---

## 🔥 Streaks

**Q: How do streaks work?**

Turn on **Track Streaks** on the **Board** page. Every word a player solves adds one to their streak. It only breaks when a round they guessed in is lost — game over or time up, both of which also count as a loss in their stats. A round a moderator stops breaks nothing.

**Q: Do streaks pay?**

**Streak Bonus** adds a percentage to the win for every win in a row after the first — 10 means the third win in a row pays +20 % — up to **Max. Streak Bonus**. Streaks from **Announce From** on are cheered after a win and called out when they end.

**Q: Where do players see their streak?**

`!hmp` adds a line with the current and the best streak. `{streak}` and `{beststreak}` also work in the board and stats messages. The monthly reset clears streaks along with the rest of the stats.

---

## 🌐 Multi-Platform

**Q: Which platforms are supported?**

Twitch, YouTube and Kick, all three at once and without a setting to switch them on. The platform comes from the incoming event. To keep the game off one of them, disable the trigger for it in Streamer.bot.

**Q: Can the game run on multiple platforms at the same time?**

Yes. Each platform has its own `GameState` in memory, so a Twitch round and a YouTube round run side by side without touching each other. Points, stats and leaderboards are kept per platform as well. The OBS overlay shows one round at a time: the one that started first keeps it until it ends, then the other round takes over with its next guess.

---

## 📺 OBS Overlay

**Q: What does the overlay show?**

A local HTML file that OBS loads as a browser source and that repaints itself while the round runs: the gallows filling in with every wrong guess, the masked word, and whichever of category, lives, guessed letters, wrong letters, wrong words, hint, time left, round of a run and jackpot you switch on. The time left runs as a bar that turns red for the last seconds and stands still while Evil Hangman's glitch plays.

**Q: Which designs are there?**

**Design** on the **Overlay** page: *Classic* puts the gallows beside the word; *Lower third* lays a bar along the bottom edge of the source, in the background colour (85 % opaque while the background opacity is 0); *Minimal* sets the letters on lines with nothing behind them. Lower third and Minimal leave the figure out, the hearts count the lives. Colours, scale and the switches under *Show on overlay* apply to all three. When the round ends it shows the answer and fades out after the delay you set — `0` makes it disappear at once. A round that has faded out stays gone when OBS reloads the page or you save the settings.

**Q: How do I get it into OBS?**

*Setup Overlay in OBS* on the **Overlay** page creates the scene and the browser source over the Streamer.bot OBS connection you already have. By hand works too: the folder button opens the directory, and `hangman_overlay.html` is a plain local file.

**Q: How do I see the overlay without starting a round?**

*Try the demo* on the **Overlay** page opens it in your browser, playing made-up rounds with your saved colours and sizes. To place it in OBS, add `&demo=1` to the end of the browser source's address (or `?demo=1` if the address has no `?` yet) and remove it again afterwards. *Show a sample round* plays one made-up round on the overlay that is already open, the one in OBS included, and then puts the overlay back; it does nothing while a real round runs.

**Q: What does the overlay show when a round ends?**

| Ending | Banner |
|--------|--------|
| Solved | `SOLVED - <word>` in green |
| Last life gone | `GAME OVER - <word>` in red |
| Time up | `TIME UP - <word>` in red |
| `!killhm` | `GAME OVER - MODERATOR STOPPED` in orange |

The answer is spelled out above the banner either way.

**Q: After an update the overlay looks the same. Why?**

OBS keeps running the page it loaded, even when the file on disk is replaced. The game therefore refreshes every browser source that shows `hangman_overlay.html` by itself — after an update and once per Streamer.bot session — over the OBS connection set on the **Overlay** page. If OBS is not connected through Streamer.bot, press **Refresh Overlay in OBS**, or right-click the browser source in OBS and choose *Refresh*. From then on the page also reloads itself whenever a newer version lands on disk.

**Q: Does the overlay give the hint away?**

No. It follows the same rules as chat — *Use Hints*, *Hint After Wrong Guesses* and *Hints Stop Reveal* — so it never shows a hint chat has not earned. Showing it at all is a separate toggle.

---

## 🔔 Update Notifications

**Q: How do I know when a new version is available?**

Opening the settings window checks GitHub for the latest release in the background. If there is a newer one, a red pill appears in the window header; clicking it opens the releases page. The check never holds the window shut — if GitHub is slow or unreachable, the pill simply does not appear.

---

# Is Hangman Game an AI Slop?
Partially it is. This script has been developed with input from the streamer.bot community and is support by AI.
But i spend a lot of time putting heart and soul in it and my goal was to create a robust and valid moderation tool for everyone and easy to use.
I understand that people, especially IT savvy people, will dislike the project because of the use of AI and i absolutely understand and support their point of view.
But i had a lot of fun making it as with all my other projects, so i used it to "learn" coding and used AI for something valuable. 

AI can create bugs and i am not a developer in classical terms. But i spend a reasonable amount of time fixing any bugs that occured while testing.
If you still find bugs or have something to say, please let me hear it :)
