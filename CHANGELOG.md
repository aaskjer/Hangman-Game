# v13.4.1 - 2026-12-14

### Changed

- The settings action is 1.0.0, the host block UIFramework 3.0.1's. The window offers UIFramework 3.0.1 on its next
  open. Nothing in your settings changes.
- **The window's layout file has moved.** `uiframework.layout.json`, which keeps the theme and your layout of the
  window, lies in the folder `UIFramework` next to `configs.json` now. The window moves it there by itself.
- **An update straight from a version before v13.0.0** starts the window dark: `DarkMode` in the old settings file is
  no longer taken over. The button at the bottom left picks the theme; the settings themselves are read as before.

# v13.4.0 - 2026-12-06

### Added

- **Several rounds in a row.** `!hm 3` plays three rounds one after the other, `!hm blitz 3` three blitz rounds.
  *Max per command* (5) caps the number and *Pause between rounds* (10 s) sets the gap; chat gets a line as the run
  starts, a header before each round and one at the end. The rest of a run is dropped when a moderator stops it, when
  a round runs out without a single guess, or when no word is left. Switch it off with *Allow several rounds in a row*
  on the Game page and every start plays one round, as before. `StartRound` takes the number as `hangmanRounds`.
- **A second channel point reward for several rounds** (Twitch), beside the one that starts a single round: *Reward ID
  (several rounds)* and *Max per redeem* on the Access page. With *Require Viewer to Enter Text* on the reward, viewers
  type the number of rounds; without it every redemption plays the maximum. The stake is spread over the rounds.
- **A jackpot.** Every round chat loses or lets run out, with at least one guess in it, adds a share of what its win
  would have paid (*Grows per lost round by*, 50 %). It is won only at the end of a run of at least *Only from this
  many rounds* (3), by whoever found the most letters or solved the most words in it (*The pot goes to*); a tie
  shares it. A single round never wins it, and Free mode leaves it alone. Each platform has its own pot, kept across
  restarts of Streamer.bot.
- **Wrong guesses can cost points in Evil Hangman.** With *Wrong guesses cost points* on, a wrong guess takes what a
  right letter would have paid, *Penalty* percent of it (100 %), once per life it costs, times the blitz multiplier
  in a blitz round, and never more than the viewer has.
- **Symbols left out** on the Words page: characters chat never sees in a word, neither masked nor in clear, and
  never has to guess. Apostrophes are on the list from the start, so *don't* plays as `_ _ _ _`. Type a symbol and
  press Enter, and it is listed by its name: a comma becomes *Comma* (UIFramework 2.10.0, which the window fetches by
  itself).
- **Three designs for the overlay,** under *Design* on the Overlay page: *Classic* is the figure beside the word, as
  before; *Lower third* is a bar along the bottom edge of the source; *Minimal* sets the letters on lines with nothing
  behind them. Lower third and Minimal leave the figure out, the hearts count the lives.
- **The overlay shows the time left** with a bar that turns red for the last seconds (those of the time reminder,
  else 10), which round of a run is on, and the jackpot while it can be won. Each has its own switch under *Show on overlay*.
- **The check before saving asks about** one reward ID used for both rewards, a jackpot while several rounds are off,
  runs too short for the jackpot to be won, and a penalty while letters pay nothing.

### Changed

- **The round's clock stands still while Evil Hangman's glitch plays,** on the overlay and in the game, so chat has
  the time it had left for the new word. The time reminder waits for the glitch too.
- **The demo and the sample round give the swapped word its own hint,** instead of keeping the one of the word before.
- **Only letters count as a word's length.** Apostrophes, hyphens and digits no longer add to the length bonus, hold
  back the hint threshold or raise the length in the log.
- The overlay is version 13 and replaces an older copy on the next round.

### Fixed

- **A channel point reward starts a round right after the import.** The game action had no *Reward Redemption*
  trigger, so a redemption only reached the game once you had added one yourself. The import now brings one, set to
  any reward, and the game answers only the IDs under *Reward ID* and *Reward ID (several rounds)*. Every other
  reward is left alone: no refund, no chat line, nothing in the log.

# v13.3.3 - 2026-11-17

### Changed

- **The Log page colours a lost round and a wrong guess.** `GAME-OVER` shows grey, and a wrong letter or word
  (`MISS-LTTR`, `MISS-WORD`, `MISS-PART`) amber. Both had the accent colour of every other line, so only the wins
  stood out. Nothing in your settings or log files changes.

# v13.3.2 - 2026-11-15

### Added

- **aaskjer on Twitch** is back among the links of the About page.
- **The window in French and Brazilian Portuguese,** beside English, German and Spanish: the pencil at the bottom
  left, then the language. In Spanish, French and Portuguese the window's own texts and the settings all chat games
  share are translated; Hangman's own settings and messages stay English there. German has them all.

### Changed

- **A reward that starts the round leaves `!hm` to moderators on Twitch.** Viewers start a round there with the
  reward only; moderators and the broadcaster can still use the command, `!hm blitz` included.
- **The reset day of the board is a day of the month.** *Twitch: reset on day* (and YouTube's, Kick's) clears that
  board every month on that day, the last day in a shorter month, with or without the monthly switch. It used to
  work only together with the monthly switch, and a 29, 30 or 31 skipped the months that are shorter.
- **The board is checked for its reset every day the game runs,** with the first round, guess or board command, not
  only with the first board command of a month. The days played before somebody asked for the board are no longer
  cleared with the old month.
- **A board of more than 10 places comes as a few longer messages,** so a top 25 no longer sends 26 chat lines in a
  row. Ties are ranked by letters found, then by name.
- **Spaces, hyphens and apostrophes don't matter in a word guess,** and the letters are all a word hides: digits and
  signs show from the start, so *R2-D2* and *Pac-Man* can be solved.
- **The OBS overlay shows one round at a time.** With rounds on two platforms at once, the one that started first
  keeps the overlay until it ends. The overlay is version 11 and replaces an older copy on the next round.
- Imported words get the topic's name in the import's language as their category (*Länder*, *Videospiele*, …).
- **The update question says when Streamer.bot needs a restart.** A newer UIFramework can be used at once only
  while none is running in your Streamer.bot; otherwise it takes effect after a restart. The dialog now says which
  of the two it is, and after such a download a note says it again: restart when it suits you, everything goes on
  as before until then.
- **Closing the update question means "not now".** *Yes* takes the new UIFramework, *No* skips that version, and
  *Cancel*, the X and Esc ask again at the next open. Closing the dialog used to skip the version for good.
- **A skipped version is skipped in every game.** It is kept once, in `UIFramework\loader.json` beside
  Streamer.bot, and so is `"autoUpdate": false`. What a game's `uiframework.layout.json` holds is still read. The
  chat notice at Streamer.bot's start no longer names a version you skipped, nor any while the check is off.
- The settings action is 0.3.2, the host block UIFramework 2.0.0's, and the settings offer UIFramework 2.0.0 the
  next time they open. Nothing in your settings changes.

### Fixed

- **A typed stake can no longer be higher than the reward's cost.** A viewer could type any number into a reward
  with text input and win it back many times over in your currency; such a redemption is now refused and refunded.
- **A broken word list is kept before the defaults replace it,** as `Hangman-Wordlist.json.<date-time>.broken`. A
  word list another program held open for a moment was replaced by the 15 default words.
- **The monthly reset clears every player,** not only the ones with a win. Played rounds, letters, losses and points
  of everyone else stayed.
- **The board and `!hml` know every player,** not only the ones with a win: a board without winners said "no
  scoreboard data yet", and a search for someone who never won found nobody. `!hml` takes the whole name now, with
  or without the `@`.
- **Hidden from the board** hides those names even while **Include the bot** is on.
- **Blocked users cannot start a round,** by command or by reward (the reward is refunded).
- **Rounds only during ads** holds for rewards too; a redemption outside an ad break is refunded.
- **The IGDB client ID and secret are kept** after the first import, as the Words page says.
- **An import that takes longer than the window waits writes nothing.** It used to write the words after the window
  had given up on it, where the next save could take them away again. The first OdeNet download goes on in the
  background instead of holding the import.
- **Words the list holds with umlauts** (*Österreich*) are found again by an import that writes them out
  (*oesterreich*).
- **A fixed import difficulty above your highest difficulty** is pointed out in the answer.
- **Points are not paid when the balance cannot be read,** instead of overwriting it with the reward alone.
- **Free mode from chat no longer empties `configs.json`** when the file is being saved by the window at that moment.
- **Several chat lines at once no longer mix up who guessed.** Runs of the game action take turns.
- **A time-up counts as a loss** in the player's stats, as it already broke their streak.
- **The hint is not sent with the guess that loses the round,** and the check before saving warns when blitz rounds
  end before their hint.
- **A repeated letter, a wrong word tried again or a guess that is no guess** no longer counts toward the rate limit,
  and the last one no longer makes you a player of the round.
- **The full figure shows only with the last life gone,** also with many lives.
- **The time reminder is sent after an Evil Hangman glitch** that covered its second, instead of not at all.
- **The overlay** stops the glitch when the round ends, does not show a finished round again after a reload of OBS
  or a save of the settings, drops a round left over from before a restart of Streamer.bot, picks up a new fade time
  and figure on save, and keeps long hints and lists inside the source at a scale above 100 %.
- **An automatic round that could not start** no longer uses up the chat lines the next one waits for, and a time-up
  found by the timer goes to the platform of its round.
- **Free mode switched from your own action** answers on that action's platform, not the last one the game saw.
- **The window's note on the stats** names the variables the game writes (`hm_gamesPlayed`, `hm_lettersFound`).
- **A download GitHub does not deliver, or one that breaks off, is tried three times** before the settings action
  gives up.
- **No answer from the game shows as no answer.** A Try button said "done" and a table showed as empty when the
  game action did not answer, or ran without answering.
- **A late answer is not taken for the next one.** Every request to the game has a variable of its own.
- **Another game's newer UIFramework no longer locks this window.** The update notice and the live check for
  automatic rounds loaded the newest UIFramework installed, also one that needs a newer settings action than
  Hangman's, and the settings window then would not open. They take the newest that fits now, and when that one is
  damaged, the next older one instead of none until Streamer.bot restarts.
- **A save reaches the game** also while the game is still answering another request of the window. It never heard
  of such a save, and the overlay and the timer for automatic rounds went on with the old settings.
- **A chat line that comes in while the window saves plays by your settings,** not by the defaults. A
  `configs.json.bak` left without its `configs.json` is read by the window too, as the game reads it, and no longer
  saved over with the defaults.
- **Automatic rounds switched off stay off** also when *Random time* draws the next wait at the moment you save.
- **An overlay opacity from before v13,** such as 0.29, comes over as 29 %, not as 28.999999999999996.
- **The Help page's *Fire with sample values*** no longer freezes the window while the game is busy, and says why
  the game did not answer.
- **The Log page's folder button opens `Chat Games\Logs` beside Streamer.bot,** also after a file dialog such as
  the window's Export was used, and lines written in the same second show newest first.

# v13.3.1 - 2026-11-12

### Fixed

- **The settings action passes over a UIFramework it is too old for.** Every game in a Streamer.bot shares the
  installed UIFramework.dll. Should a later one need a newer settings action than this game's, the action now
  leaves that file alone and opens the window with an older one that fits, with a line in the log; it used to
  load whatever was newest. (Settings action 0.2.1.)
- **The update notice works with a UIFramework.dll you put in by hand.** A file saved from the browser carries
  Windows' "downloaded from the internet" mark, and the game did not load it: the notice at Streamer.bot's start
  never came, and the window could not tell whether you are live. A file damaged since its download is no
  longer loaded for either.
- **The timer for automatic rounds stays off once you switch it off.** A run that came in just after had
  switched it on again.

### Changed

- The host block is UIFramework 1.8.4's. Nothing in your settings changes.

# v13.3.0 - 2026-11-10

### Added

- **A round while Twitch runs ads.** Under *Ad breaks* on the new Automation page: *Start a round when ads start*
  starts one with the ad break, as a blitz round if you like; *Announce it before the ads* says so in chat 1 to 5
  minutes ahead; *Bonus during ads* makes a round started during a break pay more; *Rounds only during ads* keeps
  viewers' starts to the breaks. Twitch only; the import brings the *Ad Run* and *Upcoming Ad* triggers for it, and
  `Hangman: Ad Break Started` and `Hangman: Ad Break Ended` are there for your own actions.
- **Rounds that start themselves.** A new section on the Automation page switches on the timed action
  `[HM] - Auto Hangman Timer`, which starts a round on every platform you are live on where none is running. It runs the
  three ways a Streamer.bot timer can: *Every* so many minutes, at a *Random time* drawn anew between *Every* and
  *At most*, and *Only after chat lines*, which holds a round back until a platform's chat has written that many
  lines since its last automatic round (10 by default). No moderator and no cooldown is needed for these rounds.
- **`StartRound` for your own actions.** An Execute C# Method sub-action on the game action starts a round from any
  action: a hotkey, a Stream Deck button, a raid. Optional arguments `hangmanPlatform` and `hangmanBlitz`; it sets
  `hangmanStarted` and `hangmanStartedOn`. No cooldown and no moderator check apply.
- **Automatic rounds only where you are live.** Twitch is asked through its API, YouTube by the broadcasts
  Streamer.bot monitors, Kick through its channel page (UIFramework 1.6.0). A platform that cannot say goes by
  whether its chat has written anything since the last automatic round.
- **Triggers and methods on the Help page.** The page now ends with every custom trigger and its arguments, and
  the methods for your own actions. *Fire with sample values* under a trigger fires it once, so an action of
  yours that listens to it can be tried without playing. Needs UIFramework 1.6.0, which the settings fetch by
  themselves.

### Changed

- **The import carries a timed action, three chat triggers and two ad triggers.** Twitch, YouTube and Kick chat messages now reach
  the game action, which only counts them for *Only after chat lines*. Import the new file once when updating, so
  the timed action and the triggers exist; pasting the code alone leaves automatic rounds without their timer.

# v13.2.0 - 2026-11-08

### Added

- **Tells you about updates.** Once per Streamer.bot start, about 20 seconds in, one notice names new releases of
  this game, of the other UIFramework games and of UIFramework: in every chat whose broadcaster account is
  connected (Twitch, YouTube, Kick), or as a Windows notification while none is. The links are in Streamer.bot's
  log. *Tell me about updates* on the About page turns it off for this game. The game action is precompiled on
  application start, so the notice starts with Streamer.bot.
- The host block is UIFramework 1.4.0's; the settings window offers the newest UIFramework on its next open.

### Fixed

- **A timeout and the streaks a round broke are logged on the round's platform.** Those two lines took the platform
  of whoever ran the action last, so a Kick round that timed out could show up as Twitch on the Log page.

# v13.1.0 - 2026-11-07

### Added

- **The Log page shows every column.** Each line carries the guess, the word, the lives and the payout under the
  keys the Log page reads (Guess, Word, Wrong, Reward), and Round is the round's number. A win is logged once instead
  of twice, and the guess that ends a round and its payout carry the round too. Lines written before v13 read again
  as well (time, result, player, round) with UIFramework 1.0.0, and those from v13.0 fill the Guess, Word and Wrong
  columns.
- **A tour of the settings window.** The first time the window opens, a short tour rings one part after the other
  (the pages, saving, the customise mode) and says what it does; the **?** at the top right shows it again.
- **UIFramework 1.0.0.** Problems the window finds sit behind a red **i** in its header instead of on the About or
  Log page, and *How to play*, *Log* and *About* sit together at the foot of the page list. The settings action
  offers the new framework on its next open.

### Changed
- **Messages from an old `messages.json` show in the settings window.** Before, only the game read that file: the
  window showed the default texts in their place, and a save wrote those over your messages. The messages now move
  into `configs.json` on the first run of the game or of the window, and the file stays as `messages.json.migrated`.
- **Import words shows only what the source uses.** *Topic* appears for Wikidata and OdeNet, the Q-ID for
  Wikidata's custom topic, the generations for PokéAPI and the IGDB fields for IGDB; before, the others stood there
  greyed out.
- **The settings action is UIFramework's stub 0.2.0.** When the game action hangs, the settings window waits 30
  seconds for its answer, then carries on and can be closed; before, it waited for good. A game that has not
  described itself for a minute no longer locks the settings until Streamer.bot restarts: the next run opens the
  window.
- The host block is UIFramework's current one (1.0.0). It names every type in full, so it no longer depends on the
  action's `using` lines, and it can declare a tour of the window. Nothing changes in the window.

# v13.0.0 - 2026-11-07

### Added
- **Try the demo** and **Show a sample round** on the Overlay page, next to the OBS buttons. *Try the demo* opens
  the overlay in your browser, playing made-up rounds without Streamer.bot in the colours and sizes you saved; in OBS,
  `&demo=1` at the end of the source's address does the same, to place and size it. *Show a sample round* plays one
  made-up round on the live overlay, the one in OBS included, letters, wrong guesses, an Evil Hangman swap and a win,
  then puts the overlay back as it was; it refuses while a real round runs. The overlay is version 10 and replaces an
  older copy on the next round, keeping that one as a `.bak`.
- **Free mode.** A switch on the Game page (and a pill in the header): letters and wins pay nothing while it is on.
  `!SetFreeHangman` and `!EndFreeHangman` switch it from chat (moderators; two new commands in the import, disabled
  until you enable them), with a Started and an Ended message and the custom triggers `Hangman: Free Game Start` and
  `Hangman: Free Game End`. An action of your own can do the same with an Execute C# Method on `StartFreeGame` or
  `EndFreeGame`.
- **The round as arguments.** `Hangman: Game Win`, `Game Loss`, `Game Stopped` and `Timeout` now carry the round:
  `roundOutcome`, `roundWord`, `roundCategory`, `roundDifficulty`, `roundLetters`, `roundPlatform`, `roundWinner`,
  `roundWinnerId`, `roundPoints`, `roundWrongGuesses`, `roundMaxWrong`, `roundBlitz`, `roundFree`, `roundCurrency`,
  `roundParticipants`; the same in the globals `hm_last…`, and `GetLastRoundResult` (an Execute C# Method on the
  game action) hands them to any other action.

### Changed
- **The settings window is UIFramework's.** `[HM] - Settings` is now UIFramework's generic settings action: it loads
  `UIFramework.dll` from the [UIFramework releases](https://github.com/aaskjer/UIFramework-Streamer.bot/releases) on
  the first open (it asks first, checks the file's hash) and keeps it current, and the game itself declares every
  setting, message and page of the window in one table (`UiSchema.Table` in `Hangman-Game.cs`, carried by the
  scoreboard action too). The pages are the same - Game, Words, Overlay, Access, Messages, Board, Log - plus a help
  page and a customise mode (the pencil: rename, move or hide pages and fields, accent colour, language).
- **English or German.** With the window's language set to `de`, every setting, section, page and message reads in
  German, the word list's column headers and the name-list placeholder included. The help and about pages stay
  English.
- `configs.json` keeps working as it is: the window reads the old names (`MaxWrongGuesses`, `MsgGameStart`, …)
  through aliases and writes the new ones on the first save. `OverlayBackgroundOpacity` is stored as a percent now
  (an old 0.5 reads as 50). `DarkMode` moves into `uiframework.layout.json`; the Egg mode is gone (the framework's
  customise mode has a rainbow of its own). `messages.json` from before v12 is still read for a message the settings
  file does not hold.
- **The log in the framework's format.** Lines now read `[time] RESULT | User: … | Platform: … | Round: … | …`, which
  the Log page filters by result, platform and day; files from before v13 show as raw lines. A *Write a log file per
  day* switch sits on the Log page.
- **Importing words** is a section of the Words page: source, topic, language, limits and difficulty as fields, then
  *Import now*. The fetched words skip what the list already holds, land in `Hangman-Wordlist.json` and show in
  the list right away. Gone with the old window: the preview with ticks before anything is added.
- **The word list is a table,** edited in place: a click into a cell edits it, a search box above, several rows
  picked and removed at once (Remove row or Delete). The IGDB client ID and secret are typed into the import fields; they are still
  kept in Streamer.bot's global variables after the first import, never in `configs.json`.
- *Categories in play* became *Categories left out*: type a category name and press Enter to leave it out; the
  checkbox list of the old window needed the word list at hand.
- What the old window did on its own - the unsaved-changes counter, the question before changes are discarded,
  number fields that refuse text, the theme - is UIFramework's now and behaves as in the other chat games. The
  ranges the old window enforced on save (at least one life, chances within 0..100, the overlay scale not below
  10 %, 1 to 25 places on the board, …) are applied by the game when it reads the file, so a hand-edited value
  cannot push it out of range either.
- The OBS buttons are *Create the browser source in OBS* and *Refresh the overlay in OBS*; both answer in the
  window's footer instead of a message box. *Open the word list folder* and *Open the overlay folder* buttons.
- The game and the scoreboard carry UIFramework's current host block (0.9.11). Needs UIFramework 0.9.8 or newer for
  the word table; the settings action fetches it.

---

# v12.1.0

### Changed
- **A new colour picker** for the overlay colours. A click on the swatch next to a colour, or on the 🎨 button beside it, opens the picker right under the field instead of a separate window with a colour wheel: a field for saturation and brightness and a hue bar, both to click or drag, sliders for red, green and blue (the mouse wheel nudges them by one), and a row of ready colours. Every change goes straight into the hex box, and typing a hex code moves the picker along. Done or a click elsewhere closes it.

---

# v12.0.1

### Fixed
- A `configs.json` that the game script happens to be holding open is waited out instead of failing on the first try, both when reading and when writing.
- A damaged `configs.json` could overwrite the good `configs.json.bak` on the next save. The file being replaced only becomes the backup when it parses itself, so the last readable copy is never lost to a broken one.
- Three places still read the settings through the path that throws on a damaged file: the first time anything in the script is touched, Reset to defaults, and closing the window. All three now fall back to the backup or the defaults, the way the window already did.
- The global and per-user cooldowns are handed to Streamer.bot as one pair rather than two separate numbers, and once more after the window has closed, so a save made in the last moment is not lost.
- A settings window that failed while it was being built left its thread running with nothing to show. The dispatcher is now shut down in either case.

---

# v12.0.0

### Added
- **Word import.** An Import button on the Words page fetches words with hints from four free sources, shows them for review and adds the ticked ones to a category of your choice:
  - **Wikidata** (CC0): countries, capitals, big cities, rivers, mountains, chemical elements, musical instruments, sports, dog breeds, or any Wikidata class by its Q-ID. German or English, best known first.
  - **OdeNet**, the open German WordNet (CC BY-SA 4.0): animals, plants, food, objects, people & jobs, body, places, materials, nature and feelings, each with its German definition as the hint. Downloaded once and cached for a month.
  - **PokéAPI**: Pokémon names in German or English with their category as the hint, by generation.
  - **IGDB**: video game titles, best rated first. Needs the Client ID and Secret of a free Twitch developer app; both are kept in Streamer.bot's global variables, not in `configs.json`.
  - Words with digits or symbols, too many letters or too many words are skipped, accents are folded, umlauts can be written out, and a hint that names its own answer is replaced or masked. Difficulty is rated automatically from length, rare letters and how well known the word is, or set by hand.
- **Blitz rounds.** Shorter time, fewer lives, and every point pays a multiplier. A round turns into a blitz by chance, or a mod calls one with `!hm blitz`. The overlay shows a pulsing BLITZ badge.
- **Evil Hangman.** Once chat has lost a set share of its lives, the overlay glitches and the word is swapped. Every guess is wiped except one revealed letter, which the new word always contains. Lives either stay lost or refill, as you choose. At most once per round.
  - The glitch runs in stages slow enough to read on a browser source at a low frame rate: the old word breaks up, everything scrambles under scanlines with a blinking SIGNAL LOST, the new word decodes, and the surviving letter lights up in the accent colour. Its length is a setting (3 seconds by default, 0 for no effect).
  - Chat is told about the swap only once the glitch has played out. Until then guesses and `!hmr` are ignored and the "already running" reply stays quiet, so nothing in chat gives the new word away early. If the round ends meanwhile, the message is dropped.
- **Streaks.** Each solved word adds to the solver's streak; it breaks when a round they guessed in is lost or times out. Winning streaks are announced, can pay a capped bonus, and show up as an extra line in the personal stats (`!hmp`). `{streak}` and `{beststreak}` also work in the board and stats messages, and the monthly reset clears them.
- Seven new chat messages on the Messages page, under Blitz, Evil Hangman and Streaks.
- **Refresh Overlay in OBS** button on the Overlay page. It reloads every OBS browser source that shows `hangman_overlay.html`.

### Changed
- The overlay is now version 9. It replaces the old file on its own and keeps it as `hangman_overlay.html.v5.bak`.
- OBS keeps running the overlay page it loaded, even after the file on disk is replaced, so an update used to stay invisible until the browser source was refreshed by hand. The game now refreshes those browser sources itself over Streamer.bot's OBS connection after an update and once per Streamer.bot session, and the page reloads itself whenever a newer version is on disk.
- A round ended with `!killhm` shows **GAME OVER - MODERATOR STOPPED** in orange on the overlay, instead of the red "GAME OVER - <word>" of a lost round.

---

# v11.0.0

### Changed
- Settings window rebuilt: icon rail instead of the sidebar, status pills in the header, sliding switches, `Ctrl+S` to save and `Ctrl+1`…`8` to switch pages.
- 15 pages reduced to 8: Game, Words, Overlay, Access, Messages, Board, Log, About.
- All 40 chat messages moved to one Messages page, with a live chat preview and placeholder chips.
- Bot-account and `/me` toggles moved to Messages, separately for game and cooldown replies.
- Update check runs in the background; a pill in the header replaces the popup that used to block the window.
- Wordlist and action-log tables follow the window theme instead of showing up white.
- Unsaved changes show as a status line rather than a count.

### Added
- A damaged `configs.json` no longer blocks the window: it is kept as `configs.json.broken` and the settings come from `configs.json.bak`, which every save now leaves behind, or from the defaults.
- Only one settings window opens; a second trigger brings the existing one to the front.
- The colour wheel takes a click or a drag to pick hue and saturation.

### Removed
- Platform selection. Twitch, YouTube and Kick all play — restrict the game per platform in Streamer.bot instead.
- Sidebar search, Reset Page, and the placeholder chips under every message box.

### Fixed
- Upgrades from v9 forced a fixed channel point stake: the bet-mode migration ran only in the settings window, not in the game action.
- 25 Windows references in the export were relative to the exporting Streamer.bot's folder and were dropped on import elsewhere.
- A running countdown kept going after the action was destroyed; it is cancelled now.
- Eight defaults disagreed between the game action and the settings window, among them round duration, maximum difficulty and the subscriber and VIP boosts.
- `MsgGameStart` opened with a broken character instead of 🎮.
- The update check compared tags for inequality and would offer a downgrade; it compares versions now.

---

# v10.0.0

## ✨ New Settings GUI

The settings window has been rebuilt from the ground up.

- **Sidebar navigation** replaces the tab strip. Everything is grouped under **Setup**, **Game**, **Players**, **Results** and **Help**, and nothing is hidden inside a sub-tab anymore.
- **Search.** The box at the top of the sidebar filters by page name, setting label *or* setting key — type `cooldown`, `payout` or `AntiCheatWindowSeconds` and it takes you straight there.
- **Messages live next to the feature that sends them.** The hint text is on the Hints page, the anti-spam warning on Anti-Spam, the cooldown replies on Start Cooldown. Tuning one feature no longer means hopping between tabs.
- **Placeholder chips.** Every message box lists its available placeholders underneath. Click `{user}` or `{masked}` to drop it in at the cursor instead of copying it out of a tooltip.
- **Unsaved changes are visible.** The footer tells you how many settings you have changed, and Cancel now asks before throwing them away.
- **Reset Page** restores just the page you are looking at. The old all-or-nothing reset is still there, but you no longer have to wipe your OBS paths and Reward ID to undo one bad number.
- **Warnings on save** for settings that quietly cancel each other out — a hint threshold higher than your max wrong guesses (the round always ends before the hint can fire), a difficulty range that matches no words, Channel Point start switched on while the Reward ID is still the placeholder, and so on.
- **Wordlist page**: multi-select with Ctrl+click / Shift+click / Ctrl+A and Delete-key support, a live count of how many words your filter is showing, and the difficulty range and category filters moved directly above the words they apply to.
- **Folder buttons** on the Wordlist and Action Log pages, so you can jump to the files on disk.

## 📺 OBS Overlay — new

Hangman can now draw itself on stream. A local HTML file acts as an OBS Browser Source and repaints itself as the round plays out — no refreshing, no scene switching, nothing to click mid-game.

**Get it running in one click.** The Overlay page has a *Setup Overlay in OBS* button that creates the scene and the browser source for you over your existing Streamer.bot OBS connection, pointed at the right file. Prefer to do it by hand? The folder is one button away and the file is a plain local `.html`.

**The gallows draws itself.** The figure is vector art that fills in as chat gets it wrong, and it adapts to however many lives you allow:

- **Proportional** — the classic six body parts, spread evenly across your max wrong guesses, so the last life always completes the figure
- **Classic + Gallows** — ten steps, adding the base, post, beam and rope as separate stages, which suits higher life counts
- **Auto** — picks between the two based on your settings

**Show exactly what you want.** Category, lives as hearts, guessed letters, wrong letters, wrong words and the hint are each their own toggle, so the overlay can be a full scoreboard or just a word and a gallows.

**Make it yours.** Independent colours for the gallows, the figure, the text and the accent, plus a background colour with its own opacity — transparent out of the box, so it drops onto any scene. Scale the whole overlay and the text separately to fit the space you have.

**Long words fit.** The masked word scales down to the width of your browser source and wraps if it has to, so a twenty-letter answer stays on screen instead of running off the edge. It is always drawn in uppercase for readability at a distance.

**It follows your rules.** The hint only appears once the game actually reveals it in chat, honouring *Use Hints*, *Hint After Wrong Guesses* and *Hints Stop Reveal* — so the overlay never spoils an answer your chat has not earned yet.

**It knows when to leave.** When a round ends the overlay announces `SOLVED`, `GAME OVER` or `TIME UP` with the answer, then fades out after a delay you choose — or set it to `0` and it disappears the moment the round is done.

## 🎯 Channel Points — the stake is now detected automatically

**The Bet Mode dropdown is gone.** The stake is read from the redemption itself:

1. The viewer typed a number into the reward → that number is the stake
2. Otherwise, the reward costs Channel Points → the reward cost is the stake
3. Otherwise → no stake, the round is free to play

The old Fixed mode lives on as a single field, **Fixed Stake Override**: leave it at `0` to let detection do its thing, or set anything above `0` to force every redemption to stake exactly that much.

Whichever route was taken is written to the action log on every redemption (`Stake mode: input`), so you can confirm what actually happened.

**Existing setups are migrated automatically.** If you were on Cost, Input or Free, the override is set to `0` and detection takes over. If you were on Fixed, your amount is kept exactly as it was.

## 📋 Action log

- **Logs are kept forever.** One file per day is still written to the `Logs` folder, and nothing is deleted automatically anymore.
- The **Log Retention (Days)** setting has been removed.

## 🔠 Wordlist

- **The two default wordlists now match.** A fresh install and the *Load Defaults* button used to hand out completely different sets of words — 24 generic ones on install, a different 15 from the button. Both now ship the same list.

## ⚠️ Upgrade notes

- Removed settings: **Log Retention (Days)** and **Bet Mode**.
- **Fixed Bet Amount** is now **Fixed Stake Override** and defaults to `0` (automatic). See the Channel Points section above for how existing values are carried over.
- Your `configs.json` carries over as-is. Settings that no longer exist are ignored on load and dropped the next time you save.
