# Alpha notes

An early test version of Career Mode. It has been played for many hours on one Linux computer, and never on Windows. Expect mistakes, and help find them.

## Before you start

- **Back up your save.** Close the game and copy this folder somewhere safe:
  - Windows: `%LOCALAPPDATA%\Metalhead\Super Mega Baseball 3`
  - Linux: `steamapps/compatdata/988910/pfx/drive_c/users/steamuser/AppData/Local/Metalhead/Super Mega Baseball 3` in your Steam folder
- **The game has no online play while the mod is installed.** The mod refuses every connection of the game's that would leave your computer, and tells the game that Steam isn't logged on. Remove the mod to play online. We tried this with Steam online: the game showed "Offline", its online menus were switched off, and the mod refused each connection. In whole games played that way, we saw no connection leave the computer. That was on one Linux computer, so **putting Steam in Offline Mode** is still the safest choice. Steam itself, a separate program, still handles achievements and cloud saves.
- **It is unofficial.** It has nothing to do with Metalhead or EA, and they haven't approved it. EA's User Agreement doesn't allow changes to its games without permission, so you use the mod at your own risk.
- It works with one version of the game only: Steam build 7929432. With any other, it only keeps the game offline.

## New in 0.36.1

**Fixed**

- **After a foul ball the batting view still stayed wrong** in 0.36.0 (the user's game, 1 January 2027). The fix in 0.36.0 never ran while you batted: the mod noticed a foul only when it was speeding the game up, and your at-bats run at normal speed. It now notices every foul, keeps the baserunning view from being drawn over the batting view while you walk back to the plate, and puts the batting view back whenever anything has moved it until the next pitch, also after a long foul fly, which the game calls as it lands and moves straight on to the next pitch. The same fault kept the view before the pitch on your fielder from staying through a foul at normal speed. Seen in a test game: the view went back after a foul, and the user found it worked.

## New in 0.36

**0.36 has everything in 0.35 too.** "Not yet seen in a game" marks what was only tested outside the game.

**New**

- **Camera checks in development builds.** Each camera the mod places is judged every play against your player and the ball (too fast a turn, a jump, the player out of the picture or too small, a behind view that isn't behind), and a trace is written for drawing what the camera saw. Not in the player build.
- **A new player's second position is one position.** The groups (Infield, Outfield, 1B/OF, IF/OF) are gone from the list: they mean little for one player you play yourself. A career that has one keeps it. Not yet seen in a game.
- **Skill points for a complete game:** +5 when your pitcher pitches the whole game, +10 in all for a complete-game shutout. Paid as the game ends, and shown in the recap. Not yet seen in a game.
- **A pitcher's points come once the play is over, added up**, as a batter's do. A strikeout is one message of +2 (it came as "+1 STRIKEOUT" and then "+1 OUT"), and a double play your pitcher induces is worth +3 in all, one more than its two outs. Not yet seen in a game.
- **The camera on your fielder zooms out less on a pop-up.** It used to rise and back off until the ball was at the top of the picture and your fielder small at the bottom. With the arrow to the ball and the ring where it comes down switched on (as they are by default), the ball may now leave the picture at the top and the arrow points to it; your fielder stays big. With either switched off it keeps the ball in the picture as before. Not yet seen in a game.
- **A baserunning camera.** With "Your player" or "Behind your player" chosen in the career's options, the view goes behind your runner as soon as you hit the ball, facing the base you run to, and keeps the ball in the picture while it fits; the arrow points to it when it doesn't. It ends when the ball is dead. Not yet seen in a game.
- **Sim to Next Start.** For a starting pitcher who doesn't start the next game, the career hub's menu has "Sim to Next Start" (in the place of Economy). It simulates up to your next start in one go, like the schedule's own Simulate: the other teams' games and your team's games without you, on one simulation screen, answering the hub's question and pressing Skip All and Proceed for you (pressing them yourself is fine). It stops at your start, or at the end of the regular season, and never starts the playoffs. A on the hub or B stops it early.
- **Move your fielder before the pitch.** In the field, push the stick before the pitch and your fielder is yours from then on, also during the pitch: walk them where you want them, let go to stand. With "Behind your player" the view is behind them from before the pitch and carries on through the hit without a jump. If you don't touch the stick, the game places them as before.
- **The skipping screen gives the batter's place in the order:** "At bat: 1. B. Macaroni". Seen in a test game.

**Fixed**

- **A fielder's card over the batter's card after the skipping screen.** When a play was wound back for you to field, the game picked your fielder before the pitch and showed his card (mojo, fitness, speed, fielding, arm) in the bottom left, over the new batter's card. Your fielder is now picked at the hit, or as soon as you push the stick. Not yet seen in a game.
- **Your fielder is back in his place for the next pitch.** Since the game stopped running your fielder, he stayed wherever the last play had taken him, as near second base after a walk, pitch after pitch, leaving a gap. The game now walks him back to his place while the pitcher holds the ball, as long as you haven't moved him yourself since the last dead ball. From the pitch on he stays yours alone. Not yet seen in a game.
- **A game's result never changes any more at its end.** When the game was decided behind the skip screen, the mod wound the last play back to show it, and the replay could come out differently: in a test game, a won final out became an error and a loss. Now nothing is wound back once the game is decided: the game goes on behind the skip screen for half a second after the final out or run, then the screen goes.
- **On base, the camera follows you as you lead off** instead of staying centred on the bag. The game keeps your runner's place on the base while he leads off and draws him off it; the camera now follows where he is drawn. Seen in a test game: centred on the player.
- **Team-mates no longer follow your baserunning buttons.** While you bat or run, your advance and return presses moved every runner, which led to double and triple plays. Now they move only your player; team-mates run as the computer runs them.
- **Baserunning camera:** on the whole time you are on base, also between pitches, from behind you facing the ball, and it turns smoothly instead of jerking.
- **The game never takes over your fielder.** Without a push of the stick it used to run your fielder by himself: to cover a base on a ball that wasn't yours, and for the first moment of the play even on a ball hit to you. Your fielder now only moves when you move him. Found in a test game; not yet checked in the game.
- **After a foul ball the batting view could stay wrong for the rest of the at-bat** (found in test games of this version, not in 0.35): the baserunning camera that comes on at contact left its last picture on screen, because the batting camera doesn't place itself again after a foul. The batting view is now put back as soon as the ball is called foul; not yet seen in a game. A first try of this crashed the game at the first foul of the next game (found in a test, never released); fixed, and checked with two games in a row.
- **No jump into the baserunning camera at the hit:** it now starts exactly where the batting view is and eases into its own place over 0.9 s. A first try still jumped in the game (the ease was used up in its first frame); fixed, and the user found it "a lot better" in a test game.
- **Baserunning camera after your hit:** it no longer starts facing sideways. It used to look towards third base whichever way the ball went, and a ball to the right side stayed out of the picture for about a second. It now starts facing out to second base, where it takes in nearly all of fair ground, and turns to the ball. Checked in test plays; not yet in the game.
- **"Your player" starts before the pitch and no longer flies in after the hit.** The view is on your fielder from before the pitch, and it carries on through the play without the jump back to the far view. Before the pitch the pitcher and batter are behind the camera, so use "Behind your player" if you want to see them. Seen in test games.
- **The view before the pitch is on your fielder, not on where the position usually stands.** It used to look at the usual spot when the game had placed your fielder elsewhere, and then slid across after the hit. It also keeps up with your fielder during the windup. Seen in test games.
- **Baserunning camera:** when you are put out, it stays on you until the play is over instead of the game's camera swooping away. Smoother turns and zoom (no more stutter at their speed limits).
- **"Behind your player" no longer switches to the view from home plate** when the ball gets past your fielder. The view now swings round behind them so the ball stays ahead. It comes in closer while it swings and never moves fast. It also zooms more gently when they get the ball. Seen in test games.
- **Your team screen shows the manager's lineup** once the manager has changed it at the start of a game. The save was already right; the screen showed one of the game's own copies in memory, which kept the old lineup until you opened the career again. The mod now changes those copies too. Not yet seen in a game.
- **Slow motion went on through a dive and the getting up.** It now ends as your fielder dives, jumps or slides for the ball, whether you pressed the button or the game did it for you, as it already did at a throw. Not yet seen in a game.
- **The skipping screen's scoring list said "1 run without a hit"** for a run on a fielder's choice. It now names the batter and the play, as for hits: "Top 5: J. Smith, fielder's choice, 1 run, 5-2"; also for a sacrifice fly, a sacrifice bunt, a batter who reached on an error and other outs. Runs on a wild pitch, a passed ball or a steal still read "without a hit". Not yet seen in a game.
- **A tiring career pitcher was kept in late in a game** although the game's manager wanted to take them out (a tester's starter gave up two runs in the 9th at 74% tired). From the 7th inning on, the game's manager now decides too; before that the mod's own rule keeps a start from being cut short. Not yet seen in a game.

**Known problems**

- **Steering your shortstop to second for a double play** doesn't yet make the team-mate throw there.
- The rest are under "Known problems" at the end.

## New in 0.35

A release of fixes and polish. **0.35 has everything in 0.34 too.** "Not yet seen in a game" marks what was only tested outside the game.

**New**

- **The manager's goals are on the "Press A" card,** in a strip above the button with what each one pays, and stay there before each turn; one already met says DONE. They were only a message at the top of the screen, easy to miss. The button itself is bigger and yellow with the controller's A on it, and it pulses gently while it waits for you. Seen in a game: the goals on the card, and the button pulsing.
- **"Press A when you're ready" before your plays in the field too.** With My Plays, when the game goes back to show you a ball coming your way, it now waits behind a "YOUR PLAY" card until you press A, as it already did before your at-bats. Seen in a tester's games: 25 times, each let go with A.

- **Our screens look like the game's.** The "Press A" cards, the skipping screen, the lists (career card, options, creation, offers, traits) and the skip hint had flat boxes in single colours. They now have the game's style: each button and bar in two tones, lighter above and darker below, soft shadows under raised parts, thin light edges, and sweeps of light across the background. Seen in a game on the career card and the game recap.

**Fixed**

- **Your team's lineup never changed before the games you play.** Tired and hurt team-mates stayed in (a catcher in the red played on) and the batting order stayed as it was; the computer chose a new lineup only for simulated games, because the game skips any team a human plays on. Now it chooses before every new game you play, as for the other teams, and you still start at your position. The batting order is the computer's too. Seen in a game: a team-mate at 9% fitness went to the bench.
- **A crash 30 seconds into a game, before the first pitch.** A report the mod writes when nothing happens for a while asked the game about the ball, and before the first pitch there is none. Seen in test games: the report came without a crash.
- **Before the pitch the view behind you could sit behind second base without you in it** (seen on steals, after covering second and after fouls). The view began where the last play's view ended and never moved. It now starts behind you at your spot. Seen in test plays: 5 of 5.
- **The manager's goals were missing from the first "Press A" card on My Plays**, when your first at-bat came only seconds into the game. They are picked for the card now. Seen in a test game.
- **The double play at second when you steer your shortstop there.** A team-mate fielding a ground ball only threw to a fielder the game had sent to the base itself, never to one you moved with the stick, so running over late meant no throw. Now, while you steer your player toward a base and the game reckons you get there first, the team-mate counts you as the one to throw to. Seen in test plays: 3 throws to second in 6, none before. **But in a later test (31 December) the team-mate threw to first in 3 of 3 tries, so this isn't shown to work yet.**
- **Leave the stick alone and the game runs your fielder to cover a base.** Since 0.32 the mod kept your fielder yours whenever a team-mate had the ball, even untouched, so the game never sent you to cover second and the double play went to first every time. Now your fielder is yours once you move the stick in that play, or once the ball has been yours (so a throw you make still leaves you in control). Seen in test plays: 2 throws to a covering shortstop in 6, none in 8 before.
- **The camera behind a shortstop was turned too far to the left,** to keep second base in the picture. It faces in at the ball again, still from the wider distance of 0.34; the right stick turns it towards second base. Not yet seen in a game.
- **The end of a game no longer comes out of nowhere.** When a game you skip is decided behind the "Skipping" screen, the mod goes back to that pitch and shows the last play at the game's own speed, then the win or loss. Seen in ten whole games without a crash. If the replayed play turns out differently, the game goes on and the play that really ends it is shown the same way.
- **The camera behind a fielder stayed on after the last out,** and the game's end was shown from where the fielder stood, once looking into a dugout roof. It goes back to the game's own cameras as soon as the game is won. Not yet seen in a game.
- **After a play where you ran to cover a base, the view for the next pitch could sit behind that base without you in it.** If your fielder's place reads far from where your position stands, the view uses the usual spot. Not yet seen in a game.
- **The view behind you before the pitch could face the wrong way,** toward where the last throw went (seen as a turn to second base after a play was shown again). Until the pitch is on its way it now faces home plate. Not yet seen in a game.
- **On a steal or a pickoff you could run out of the picture.** Without a hit, the view kept to your usual spot while you covered second. From the pitch until the play is over it now stays behind you wherever you go and follows the ball. Not yet seen in a game.
- **After a foul ball the game's own pitching camera came back for a few seconds.** The view behind you stays. Not yet seen in a game.
- **A new career player showed the salary of the player they replaced** (a tester saw $10.1M for a rookie paid $1.6M) until the career was loaded again, and the team's payroll counted it too. The mod already put the right salary in the save; it now also corrects what the game holds while you play, at the latest after your first game. Not yet seen in a game.
- **A tired pitcher could be left in to the end of an inning.** When the computer manager changed pitchers by a double switch that would also have taken you out of the field, the mod blocked the whole change, the new pitcher with it. It tried again before each batter, and the worn-out pitcher kept pitching (a tester lost 1-15 that way). Now the new pitcher still comes in and you stay where you are. Not yet seen in a game.
- **Your team signed free agents who play your position,** like a shortstop on a 10 million contract behind a career shortstop. The mod hides you from the list of players your team may release, and that made your position look empty to the computer. Your team no longer signs anyone whose first position is yours, during the season or between seasons. A career pitcher's team still signs pitchers. Not yet seen in a game.

**Known problems**

- **Team-mates on base can be doubled off on a pop-up or a line drive while you bat:** nothing tells them to go back, and your own baserunning presses don't reach them. The cause is found; the fix (real computer baserunning for them) is planned for 0.36.
- **Your team screen shows the old lineup** although the manager changes it at the start of each game. Planned for 0.36.
- **Steering your shortstop to second for a double play** still doesn't make the team-mate throw there (see above).

## New in 0.34

Kept up to date while 0.34 is built, with every change: what is new and what was fixed. **0.34 has everything in 0.33 and 0.33.1 too: all their new things and fixes, listed under "New in 0.33.1" and "New in 0.33" below.** "Not yet seen in a game" marks what was only tested outside the game.

**New**

- **SMB4's traits as a mod of its own** (`smb3mods/traits.dll`, in the same download as Career Mode for now; delete that file to play without them). It adds four more good traits (Dive Wizard, Bad Ball Hitter, Bunter, Metal Head) and SMB4's 15 bad ones. Other players can gain and lose them through the game's own development, at the same rate as SMB3's. Your player never gets a bad one. It works without Career Mode too. As its own file it has only been seen starting together with Career Mode; the traits themselves were tested in games while they were part of Career Mode.
- **A camera behind your fielder:** "Behind your player" in the career's options looks in over your shoulder, so the bases and the batter are ahead. The right stick moves it: left and right swing it round your player, up pulls it back, down brings it in (the stick is not yet seen in a game).
- **A ring on the grass where a fly ball comes down.** A better fielder sees it sooner and more clearly. The career's options can switch it off.
- **Manager's goals:** one or two for each game, shown when you first bat or pitch, with bonus skill points if you meet them.
- **A recap after each game** in the career hub: the score, your line and the points you earned. One press of A closes it.

**Fixed since the first 0.34 test build**

- **The camera behind a shortstop didn't show second base.** It now starts a little farther back and higher behind infielders, and keeps second base in the picture until you have the ball (not yet seen in a game).
- **The camera behind your fielder switched to the view behind the pitcher for each pitch.** It now stays behind your fielder during the pitch too, except for a pitcher or catcher.
- **The recap appeared for a split second and vanished,** and came back only at the next button press. It now stays.
- **The fixes made to 0.33 meanwhile** are in too: the skip screen staying up through skill point messages, the arrow pointing where a ball in the air comes down, fast-forwarding stopping at the end of a game, starting skill points keeping their price, the trait list, the Debug row, and the player you replace becoming a free agent (each listed under 0.33).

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
- Four of SMB4's traits are still missing from the traits mod: Sign Stealer and the three Two Way traits.
- **The deciding play of a game is still skipped** when it happens behind the skip screen, so the result can come suddenly. Showing it again crashed the game in our test, so that is left out of 0.33.
- The game keeps only about ten franchises and careers at a time. "Too many active franchises!" means that one has to be deleted first.
- Once in many starts the game has stopped at the Metalhead logo. Close it and start it again.
- Not tested: a career catcher in My Plays, leagues with nine-inning games over a full season, and other screens than 16:9 and 16:10.

## Reporting a problem

Write down what you did, what you expected and what happened, with a picture if it helps. Add these files from the folder `smb3career` in the game's folder:

- `loader.log` is the last session, `loader-1.log` the one before it, up to `loader-4.log`. If the game crashed, send the log **before** starting it again, or pick the right one by the date in its first line.
- `careers.txt` holds your careers' settings and points.

The logs hold what happened in the game, with the names of players and teams. They also list the server names the game tried to reach. They don't hold your name, your Steam account or your files. If you named a player after yourself, that name is in there.
