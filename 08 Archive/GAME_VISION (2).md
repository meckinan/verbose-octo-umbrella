---
status: archived
---

# Game Vision

A fast 3D roguelike platformer and shooter built around a hookshot. You swing, shoot and build speed with no limit, collecting upgrade cards along the way. Good movement is always rewarded, and nothing ever stops you dead.

**The feeling:** chaotic, flashy, stylish and smooth.

---

## Instructions for the AI

Build the whole game described in this file, from start to finish, in one continuous run. **Do not stop until everything is done.** I will go over mistakes afterwards, not during.

### Keep going
- **Do not ask me questions, wait for approval or pause for feedback.** Finishing a step is not a reason to stop. Go straight to the next one.
- **If something is unclear or undecided, choose.** Pick the option that best fits the core rules in section 1, write it down and continue. This includes everything in section 11.
- **If something breaks, fix it yourself.** Find the actual cause, repair it and carry on.
- **If a fix is not working after several real attempts,** build the simplest version that works, write it down and move on. Come back to it at the end.
- **If small things are rough, leave them.** Note them and keep building. Only stop to fix what breaks the game or blocks the next step.
- **If you run out of room partway through,** use `PROGRESS.md` to pick up where you left off without asking me.

### Build order
Each step builds on the one before it. Run the game after every step and make sure it still works before continuing.

1. **Movement:** running, jumping, hookshot, perfect landing, E dash and stomp.
2. **Speed:** uncapped speed, speedometer, FOV, momentum meter, multiplier and endless rank.
3. **Maps:** open, long and very vertical levels made for swinging.
4. **Weapons:** shotgun, sniper rifle and switching guns in the Escape menu.
5. **Enemies:** basic enemies, the laser enemy, crowd control and player death.
6. **EXP and cards:** EXP bar, level-up alert, Q to cash out, card choice and every card in section 6.
7. **Full run:** time limits, continuous levels, bosses, boss rewards and starting over on death.
8. **Look and feel:** effects, animations, menus and the PS2-like style. Simple models are fine.
9. **Final pass:** play through a full run, return to anything you skipped and fix what you find.

### How to build it
- **The core rules in section 1 always win.** If a feature conflicts with them, change the feature.
- **Build what is written.** Do not cut, shrink or replace an idea because it is difficult. Extra ideas go in the review notes, not in the game.
- **No empty placeholders.** A feature counts as done when it works in the game, not when the code for it exists.
- **Keep gameplay numbers in one place,** such as speeds, timings, damage and multipliers, so they are easy to adjust later.
- **Use the engine and tools already in the project.** If there are none, choose what suits a fast 3D game and continue.
- **Save a version after every step** with git, so any mistake can be traced and undone.
- **Stay inside the project folder.** Do not delete or change anything outside it.

### Keep notes for my review
Update `PROGRESS.md` after every step with what is finished and what comes next. When everything is done, write `REVIEW.md` with:

- How to start the game, and the controls
- Every decision you made for me, and where to change it
- Anything broken, unfinished, simplified or untested, stated honestly
- What I should playtest first, especially how the movement feels

### When you are done
You are finished when a full run can be played from the first level through a boss, dying starts a new run, every feature in sections 2 to 10 is in the game or listed in `REVIEW.md` with the reason it is missing, and `REVIEW.md` is written. Only then stop and report back to me.

---

## 1. Core rules

- **Movement is the core of the game.** Everything else supports it.
- **Reward, never punish.** Correct movement gives you more. Incorrect movement takes nothing away.
- **Momentum is never killed.** Not by landing, getting hit, crowd control or stomping.
- **Speed has no cap.** Like the numbers in Balatro, it gets more rewarding the higher it climbs.
- **You always have what you need.** Every level can be cleared without upgrades. Double jump is never required.
- **Upgrades unlock creativity.** They open new ways to clear a level and gain speed.
- **Creativity is always faster.** Holding W works, but it is the slowest option.
- **Level design matters as much as movement.** Without thoughtful levels, the game does not work.

---

## 2. Movement

### Hookshot
The core ability. The player swings across the map, and its speed can be upgraded.

### Perfect landing
Landing with the right timing gives a boost of speed. Missing the timing does not slow the player down.

### E dash
A directional dash. It also works during a stomp to change the stomp's speed and direction.

### Stomp (C or Ctrl)
A fast way back down, especially after swinging too high.

- Makes the player fall faster.
- **Never cancels momentum.** Once a stomp starts, the player can influence it but not stop it.
- **Movement keys steer it.** W pushes it further forward and down, and the other directions work the same way.
- **Holding C or Ctrl makes the angle steeper,** from about 30 degrees to about 50 degrees.
- **E dash** changes its speed and direction partway through.
- It should make movement more fluid, turning an overshot swing into another way to keep flowing.

---

## 3. Speed

- The player builds speed for as long as they keep moving.
- A speedometer shows the current speed.
- FOV widens as speed rises. The *perception* of speed changes more than the speed itself.
- Speed changes should always feel smooth, never like a sudden stop.
- Speed returns to 0 at the end of a level. A multiplier carries over to build speed faster in the next one, and comes mostly from upgrades.

### Momentum meter
- Rises for as long as the player keeps their momentum.
- Goes down slowly when they slow down or stop, and drops when they are hit.
- Controls the multiplier. Losing some multiplier feels better than losing raw speed.
- Kills give a temporary multiplier.

### Endless rank
- Inspired by the style ranks in Devil May Cry, but with **no highest rank**. A speed of 10,000 should never look the same as 100.
- S's keep being added, spreading **horizontally** until they fill the screen.
- It needs a creative presentation that keeps the action visible.

---

## 4. Maps

- **One big, open, connected space.** Not separate columns or lanes.
- **Long and wide,** with plenty of distance to cover. The longer maps already feel good.
- **Much more vertical.** The player is fast enough to go very, very high.
- **Height comes from more things to swing from, not more platforms.**
- **The map is the player's jungle:** a place to experiment, be creative and have fun.
- **Falling changes your route,** as in Sonic. It does not stop you.
- **Fewer, longer levels** are better than many short ones, because they leave more time to play with cards.

---

## 5. EXP and leveling up

- Killing enemies gives EXP, shown as a bar at the bottom of the screen.
- Filling the bar triggers a **very flashy alert** that a level-up is ready.
- The next bar starts immediately, and level-ups stack.
- **Press Q to cash out** when ready. The game pauses, including the time limit.
- The player picks **one of three cards**.
- Cashing out is quick, and choosing the best moment to do it is part of the strategy.

---

## 6. Cards

Upgrades are cards, and the cards you collect are your deck. The game is real-time, not turn-based.

- Every level-up offers **one card from each class**: Destruction, Speed and Weapon.
- Cards have a rarity: **Tier 3, Tier 2 or Tier 1**.
- Some cards can be expendable.
- Cards should be fun and chaotic. Plain damage increases are too simple.

| Class | What it does |
|---|---|
| **Destruction** | Adds abilities to your weapon |
| **Speed** | Improves agility and movement |
| **Weapon** | Gives you weapons |

### Card ideas so far

**Echo (Destruction):** one second after a shot, it fires again from the place the original bullet came from.

**Swing Dash (Speed, Tier 1):** shooting while swinging dashes the player in the direction they are holding. Looking west and holding right dashes north.

**One-handed Pump Shotgun (Weapon)** and **Sniper Rifle (Weapon):** described below.

**Other upgrades mentioned:** attacking twice at once, double jump and faster hookshot.

---

## 7. Weapons

Guns can be changed from the Escape menu. The test build starts with the shotgun.

### One-handed pump shotgun
- Very accurate, with little spread and long range, but best up close.
- Short time between shots. Animations are smooth and never look sped up.
- Holds 3 shots.
- **Spin reload:** hold left click to pump the gun by spinning it, reloading after each shot.
- **Manual reload:** after using 2 or 3 shots, the gun drops down and is pumped once for each missing shot.
- The player adapts by choosing between reloading every shot or firing freely and reloading later.

### Sniper rifle
- **On foot:** hold left click to zoom, right click to shoot.
- **While swinging:** left click does an automatic quick scope.

---

## 8. Enemies

- Enemies shoot back, and getting hit several times kills the player.
- Each enemy has its own fitting answer: outspeed it, stun it or kill it.
- Enemies could have a deck of their own.

### Laser enemy
- Tracks the player with a laser but can only turn so fast.
- Flickers to warn that it is about to fire a hitscan shot.
- The player can dodge by outrunning its turn.

### Crowd control
- Never stops momentum or directly cuts speed.
- Limits options instead: forcing a fast fall, limiting jumps or disabling dash.
- A hit always lowers the multiplier. If the player owns the ability being disabled, they lose that for a while too. If they do not own it, only the multiplier drops.
- Every effect has to make sense.

---

## 9. Run structure

- Levels have a time limit.
- Finishing a level gives no cards and shows no confirmation screen. The next level is simply ready, keeping things continuous.
- Bosses appear along the way. Only beating one unlocks new, different and more promising cards.
- Boss reward: carry over the multiplier, take a random upgrade or heal.
- Dying means starting over, as in Balatro.

---

## 10. Look and feel

- Flashy, fancy and sexy.
- Chaotic like a boomer shooter, with ULTRAKILL as a reference.
- A pseudo-retro, PS2-like feel, without being too old school.
- Goofy or simple models are fine for now. Better ones will be imported later.

---

## 11. Still undecided

- How the enemy deck works
- What expendable cards do
- What bosses are like, and how they keep the player moving
- Whether Tier 1 or Tier 3 is the rarest
- How many hits the player can take
- How the endless rank stays readable once it fills the screen
- Whether stomping into a perfect landing gives a bigger boost

---

## 12. Changes after the first playtest

Everything above is the original file, unchanged. The game from sections 1 to 10 has been built. This section lists what I asked for after playing it. Where it differs from the text above, this section wins.

### Keep as it is

- The overall feel of the game is right.
- **The strong speed blur.** It is what makes the game feel fast.
- The look and the lighting.

### Blur and visibility

- The blur stays strong, but things that need to be seen must be seen clearly.
- **Enemies get their own blur, separate from the screen blur,** so they stay visible even when the rest of the screen is blurred.
- **The same goes for objects you can hook onto,** such as trees and flying things.

*Status: done. Enemies and their shots are always sharp. Hookable objects are nearly sharp, except trees and buildings that pass right next to you.*

### Enemies in the sky

- There need to be enemies in the sky, and they need to be easy to see.

*Status: done. About half of the enemies fly now. Before, a bug put most of them on the ground.*

### Escape and fullscreen

- Escape must get you out of fullscreen.

*Status: done. Escape opens the menu and leaves fullscreen. P opens the menu and stays in fullscreen.*

### Sound

- Ignore damage and weapon sounds for now.
- **Work on the music first.**

*Status: not started.*

### Still undecided

- Whether the music is made with a dedicated music tool or written in code by the AI

### Added by the AI along the way

I did not ask for these. They came with the changes above and can be changed or removed.

- A thin glowing edge around enemies, red, or icy white in the red level
- Enemies give off a little light of their own and get less haze
- Flying enemies are 35% larger than the same enemy on the ground
- Puffers and hornets fly in flocks, and no long stretch of sky stays empty
- The mouse is captured on the first click on Play, which sometimes failed before

---

## 13. Enemies need to be a challenge

More feedback after playing. Where it differs from the text above, this section wins.

**The game is not supposed to be easy. It is supposed to be fun because it is challenging.**

*Status: built.*

### What is wrong now

- **Enemies are static.** They hang in place and wait to be shot.
- **Enemies are too easy.**
- **Enemies are too squishy.** They die too fast.

*Checked in the game: six of the eight enemy types never leave their spot. Only the chump and the hornet come towards you, and both are slower than a player who is swinging. In level 1, one close shotgun blast kills every enemy type.*

### What I want

- **Enemies move.** They should feel alive and go after the player.
- **Enemies are tankier.** They survive more hits.
- **New enemy: the bomb chaser.** It carries a bomb, chases the player and matches the player's speed.
- **Enemies scale with the player's speed,** so the game stays challenging however fast you get.

### How the AI reads this

I did not say these things literally. They are meant to make the points above fit the core rules in section 1.

- **Going fast alone does not shake a bomb chaser, good movement does.** It keeps up in a straight line, but a sharp swing, a dash, a stomp or a tight gap throws it off. That way speed stays rewarding, and holding W is still the worst option.
- **You can always tell it is coming.** It is clearly visible and gives a warning before it explodes, also when it comes from behind.
- **The explosion never costs momentum.** It costs a heart and lowers the multiplier, like other hits.
- **It can be turned against the others.** Shooting it or leading it into a group blows up the enemies around it.
- **Tankier does not mean stopping to shoot.** Enemies take more hits, but you can still beat them while moving at full speed.
- **Each enemy moves in its own way,** so each one still has its own fitting answer, as in section 8.

### Decided while building

- **Every enemy scales with the player's speed,** not only the bomb chaser.
- **A normal enemy survives two or three close shotgun blasts** in level 1, and more in later levels. The bomb chaser and the hornet are softer.
- **Level 1 stays calmer.** Fewer enemies are after you at once, and they attack less often and aim worse. It gets harder with every level.
- **The bomb chaser is a new enemy and the hornet stays.** The hornet now flies next to you, glows, and darts across your path.

---

## 14. Bosses need to be a threat

More feedback after playing. Where it differs from the text above, this section wins.

*Status: built.*

### Both bosses

- **They are too squishy.** They need far more health.

### The Lighthouse

- **Its condition has to matter.** You are supposed to break the eyeball-like lamps around the tower before you can hurt the boss, but it can be killed without ever noticing that.
- **The spinning light is not a threat.** You have so much vertical movement that you are never down on the ground where the light is.
- **Add lights that also cover the height,** so that being up high is no longer safe.
- **Make the lighthouse even taller.**

*Checked in the game: the boss really cannot be hurt before all six lamps are gone. But two close shots break a lamp, and cards break about a third of them by accident, so the condition is met without trying. The light only reaches 95 m up, and bots spend 80% of the fight above it.*

### The Conga Line (the worm with many heads)

- **Every head is tanky.**
- **The last head starts a second phase:** the boss gets all its health back, and it is bigger and faster.
- **New attack in the second phase:** it stops in one place and shakes rapidly, which tells you that it is about to charge. Then it charges at you very fast, and you have to dodge.

### How the AI reads this

I did not say these things literally.

- **Lamps only break when you aim at them.** Cards that hit by themselves no longer break them, and every broken lamp is clearly announced.
- **Every light can be dodged by moving well,** and dodging one is rewarded. A hit costs a heart, never momentum.
- **The charge goes where you were heading when the shaking stops.** Changing direction at the right moment dodges it, just going fast in a straight line does not.
- **After a missed charge the boss is briefly open** and takes extra damage.
- I did not mention the third boss, the Dealer. It gets more health too, so that it stays harder than the first two.

### Decided while building

- **Boss health grows with the number of cards you hold.** With one fixed number, bosses were either too squishy for a strong deck or impossible without upgrades, and section 1 says everything must be possible without upgrades.
- **You start a boss with full hearts, and get one back each time the boss changes:** half the lamps broken, the eye open, the last head waking up, the Dealer playing a card.
- **The Lighthouse has eight lamps,** each with its own beam that swings up and down. Columns of light also shoot up from the ground where you are heading.

---

## 15. Enemies are too small

More feedback after playing. Where it differs from the text above, this section wins.

*Status: built.*

- **Enemies are too hard to see.** The game is so fast and they are so tiny that they barely register.
- **Being tiny also makes them harmless.** They never crash into you, because they are so small that it does not matter where they are.

### How the AI reads this

I did not say these things literally.

- **Every enemy gets much bigger,** on the ground and in the sky, so that you can read what it is at full speed and it takes up real space in your path.
- **Enemies can crash into you.** Together with section 13 they now come at you, and touching one costs a heart. As always, it never costs momentum: you go straight through and keep your speed.
- **You can see it coming.** An enemy that is about to ram you shows it first, so a crash is something you could have dodged.
- **Bigger also means easier to hit,** which is fine, because they get a lot more health at the same time.
- Shots stay the size they are. The problem was the enemies, not their bullets.

### Decided while building

- **Only two kinds of crash cost a heart:** an enemy that rams you, which it announces, and you flying into one. An enemy that is just flying along with you only bumps you. Without this, most hits came from enemies drifting into you from behind.

---

## 16. More enemies, slower levels, cards that change how you move

More feedback after playing. Where it differs from the text above, this section wins.

*Status: built.*

### Enemies

- **There are too few enemies.** There need to be more of them on the map. Groups are fine for some types.
- **Every enemy must always match your speed.** It is very important that all of them can at least attack you at whatever speed you are going.

### Leveling up

- **You gain levels too fast.** EXP gain goes down to a third of what it is now.

### Cards

- **Cards feel useless.** They do not have enough impact on the game.
- **A card should generally change your movement in some way.** Not necessarily your speed. It should bring a new way to get around the map.
- **Example:** you are close to an enemy and look at it, and a marker shows that you can dash onto it. Press dash and you headbutt it, which sends you off in a new direction.

### How the AI reads this

I did not say these things literally.

- **All enemies keep up with you, but not all at once and not forever.** A limited number is after you at any time. Each one stays with you for a while, then runs out of breath and drops back, and others take over. Otherwise the whole level would end up behind you in one long queue.
- **Their shots keep up too,** because they fly along with the enemy that fires them. Changing direction dodges them, going fast in a straight line does not. This replaces "fast enough means safe" in section 8.
- **The headbutt is a real card,** built like the example.
- **The other cards get a way to move as well,** also the ones that were only about shooting. Killing and shooting become part of how you travel. Cards that came from my own list keep doing what I wrote and get the movement on top.
- **Because levels come slower, each card has to count for more,** so the effects get much stronger.
- Cards still never slow you down. A new direction always keeps the speed you had.

### Decided while building

- **Four new cards:** Headbutt, Slingshot (dash on the rope to shoot through the hook point), Paper Plane (hold Space to glide) and Free Ride (the hookshot grabs enemies).
- **Explosions carry you.** Every card that makes one also throws you where you look when you are close to it.
- **Some cards leave hook points in the air** for a moment: Echo, Ghost Choir, Air Strike and the Sniper Rifle.
- **EXP is a third per minute, not per kill.** There are far more enemies now, so in later levels each one is worth less.

---

## 17. The stomp: faster, and a curve

More feedback after playing. Where it differs from the text above, this section wins.

*Status: built.*

- **Keep the idea.** You gain height really quickly and the stomp is there to get rid of it. That is good and does not need to change.
- **The stomp has to be faster,** so that it can keep up with how quickly you go up.
- **Stomping while you are going up must be a curve.** Right now your direction changes in an instant, which feels aggressive. It should be smooth, like a slide.

*Checked in the game: rising at 62 degrees, a stomp points you downwards within 0.2 seconds. A dive from 150 m takes 2.8 seconds, or 2 seconds while holding the key.*

### How the AI reads this

I did not say these things literally.

- **You go over the top in an arc,** like the top of a slide, and the turn itself starts and ends gently.
- **The dive gets much quicker,** roughly half the time to reach the ground, and it picks up over the course of the dive instead of jumping to full speed.
- **Landing does not stop the slide.** The extra pace of the dive fades out along the ground instead of ending the moment you touch it.
- The angles stay as in section 2: about 30 degrees, about 50 when you hold the key. Steering and the dash during a stomp stay too.
