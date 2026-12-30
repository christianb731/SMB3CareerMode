# Alpha notes

An early test version of Career Mode. It has been played for many hours on one Linux computer, and never on Windows. Expect mistakes, and help find them.

## Before you start

- **Back up your save.** Close the game and copy this folder somewhere safe:
  - Windows: `%LOCALAPPDATA%\Metalhead\Super Mega Baseball 3`
  - Linux: `steamapps/compatdata/988910/pfx/drive_c/users/steamuser/AppData/Local/Metalhead/Super Mega Baseball 3` in your Steam folder
- **The game has no online play while the mod is installed.** The mod refuses every connection of the game's that would leave your computer, and tells the game that Steam isn't logged on. Remove the mod to play online. We tried this with Steam online: the game showed "Offline", its online menus were switched off, and the mod refused each connection. In whole games played that way, we saw no connection leave the computer. That was on one Linux computer, so **putting Steam in Offline Mode** is still the safest choice. Steam itself, a separate program, still handles achievements and cloud saves.
- **It is unofficial.** It has nothing to do with Metalhead or EA, and they haven't approved it. EA's User Agreement doesn't allow changes to its games without permission, so you use the mod at your own risk.
- It works with one version of the game only: Steam build 7929432. With any other, it only keeps the game offline.

## New in 0.33.1

**Fixed**

- **The trait list couldn't be moved in 0.33.0:** each step went back to the trait you had, so no other trait could be chosen. Now you move freely, A takes a trait, and B or moving away keeps the one you had.
- **Moving to a new team still swapped players in 0.33.0.** The player whose place you take was meant to become a free agent, but the game has no free agents ready at the moment the new season starts, so the two players still changed teams. Now your old team signs its free agent as soon as there is one. Seen in a game: the replaced pitcher became a free agent, your old team signed one, and every team stayed within its budget.

## New in 0.33

**New**

- **An arrow to the ball.** While the ball is outside the picture, a little see-through arrow beside your fielder points to it. For a ball in the air it points where the ball will come down. The career's options can switch it off.
- **5 skill points for a great catch:** a ball caught for an out with a dive, slide or jump.
- **The hub's last pop-ups are lists,** as in 0.31 (not yet seen in a game).
- **For testing, a Debug row on the player card** gives you skill points or money.

**Fixed**

- **Your fielder was taken from you after you threw.** The game no longer takes your player back until the play is over.
- **Your team made no lineup changes,** so hurt and tired players kept playing, and it signed no free agents during the season. Now its manager does both, as for the other teams. You always play. 0.32's healing of hurt team-mates, which only covered this up, is gone.
- **Your Ego counted against the batters behind you** when you were on base (not yet seen in a game).
- **Tutorials in a career:** the franchise tutorial came up at the start, and the game's lessons for first-time players interrupted games about things you weren't doing. Neither shows in Career Mode any more.
- **"View Career" showed the player who had your place before** instead of your new player.
- **Starting skill points lost their price** if you saved a new player before spending them: they then cost 5 a step. They now keep creation prices until you spend them. A fielder starts with 75 again, a pitcher with 60. Careers that already exist keep what they have (not yet seen in a game).
- **The slow motion also slowed the throw meter.** It now ends as soon as you order a throw, and it is milder: half speed for at most 1.6 s, instead of about a third for up to 2.3 s.
- **The skip music could go on into your at-bats.**
- **The skip screen:**
  - On fast computers it went away in the middle of a play, the play could be seen, and then it was wound back. The game now goes on behind the screen, and skipping is held to 2,400 game steps a second. Only a fast computer can show that it's gone.
  - It went away for each skill point message and came back. Now it stays, and the points are shown when it goes (not yet seen in a game).
  - After a message, the next pitch could come before it was back.
  - Its first picture could come up to 2 s late.
- **The end of a game was abrupt.** The celebration rushed by, because fast-forwarding went on after the last out; it now stops as soon as the game has a winner.
- **My Plays showed plays that weren't yours:** a catcher got every toss after a strikeout or walk, and an infielder the same toss with a runner on. A play shown to you was also lost when the pitcher first threw to a base; now it goes on.
- **A great catch in a play that was taken back** could still be paid afterwards.
- **The trait list gave you a trait you only moved past.** It is now yours, and paid for, only when you press A on it; B or moving away keeps the trait you had.
- **Moving to a new team broke your old team's budget.** The player whose place you took moved to your old team, with their salary, in exchange for you. Your old team could go far over its budget, and the next winter it could only offer you the smallest contract. Now that player becomes a free agent. Your old team signs the best free agent for your old position that it can afford, or another one if none fits its budget. Only when there is no free agent for that position at all do the two players still change teams.

## New in 0.32

- **Fewer cheap runs against your team.** We found two causes. In My Plays, your player stood holding throws from the outfield while the game was skipped, and runners scored. The CPU now plays your player until a ball is yours. Also, hurt team-mates kept playing, because your team plays all its games in full; now they start each game about as fit as the other team's players. Your team's pitchers were never worse than others.
- **Your fielder stays yours.** Once you push the stick, or once the ball was yours, the game doesn't take your player back until the play is over.
- **The scoring plays stay on the list** when you leave a game and resume it later.
- **Your first position changes only with a contract.** It can't be changed in the roster table any more; the second position can.
- **For relievers and closers:** the game says that you wait in the bullpen, when you're called in, and when you weren't needed. We haven't seen these messages in a game yet.
- **Skipping is faster again:** about a quarter more game per second on the computer we test on.

## New in 0.31

- **Your team's pitchers get their rest.** They never recovered, because your team plays all its games in full while the others mostly play quick simulations. Now they start each game as rested as the other team's. That was only part of why your team could give up many runs.
- **Offers for your second position.** Choose one when you create your player, or later in the S. POS column of the roster table. After the season, one to three teams may want you there.
- **Lists instead of paging:** positions, traits, options, the player card and the contract offers, all on one screen each.
- **Your career by season:** "Seasons and statistics" on the player card opens the game's own table, with batting average and OPS for each season.
- **A "Skipping" screen that fills the screen,** with larger letters and up to ten scoring plays.
- **In gold:** your player's place, name and numbers when they are among the best three after a game.

## New in 0.30

- **Menu music while skipping.** The game's own menu song plays behind the "Skipping" screen and goes on where it stopped the next time.
- **Skipping is faster:** about a fifth more game per second on the computer we test on.
- **My Plays** slows down like Fast when a ball comes to your player, ground balls too.
- **Careers can't be opened by mistake from the Franchise list.** Such a league reads "In Career Mode" there, and can't be opened, edited or deleted.
- **More skill points:** 20 for hitting for the cycle, 5 for moving up on a passed ball or a wild pitch. We haven't seen these two paid out in a game yet.
- "Click the right stick to skip to your next turn" should no longer stay on the screen after a game.

## What to try

- A new career: drafted, or with a team you pick.
- The paces, above all **My Plays**. Does a play shown to you feel natural?
- Fielding: your player waits for your stick, and the camera stays on them. Do you like both?
- A whole season, with some games played and some simulated, then the contract offers and the next season.

## Known problems

- **Runs against your team:** two causes are fixed in 0.32, but we haven't played enough whole games to show that both teams now allow about as many. Tell us if your team still gets beaten badly most of the time.
- **My Plays:** now and then a throw goes to someone else when the play is shown to you, because the other fielders decide again. Throws from the outfield aren't shown, except to a catcher.
- **The camera on your fielder:** the ball may be out of the picture for about the first second, mostly for outfielders; the arrow then points to it. The career's options have the game's own camera.
- **Relievers and closers** are hardly tested.
- **Prices and points** are first guesses: traits, ratings and salaries may change.
- Four of SMB4's traits are missing: Dive Wizard, Bad Ball Hitter, Bunter and Metal Head. So are its bad traits.
- **The deciding play of a game is still skipped** when it happens behind the skip screen, so the result can come suddenly. Showing it again crashed the game in our test, so that is left out of 0.33.
- The game keeps only about ten franchises and careers at a time. "Too many active franchises!" means that one has to be deleted first.
- Once in many starts the game has stopped at the Metalhead logo. Close it and start it again.
- Not tested: a career catcher in My Plays, leagues with nine-inning games over a full season, and other screens than 16:9 and 16:10.

## Reporting a problem

Write down what you did, what you expected and what happened, with a picture if it helps. Add these files from the folder `smb3career` in the game's folder:

- `loader.log` is the last session, `loader-1.log` the one before it, up to `loader-4.log`. If the game crashed, send the log **before** starting it again, or pick the right one by the date in its first line.
- `careers.txt` holds your careers' settings and points.

The logs hold what happened in the game, with the names of players and teams. They also list the server names the game tried to reach. They don't hold your name, your Steam account or your files. If you named a player after yourself, that name is in there.
