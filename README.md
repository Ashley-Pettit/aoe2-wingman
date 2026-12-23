# AoE2 Wingman

A small helper box that sits on top of **Age of Empires II: Definitive Edition** while you play ranked.

It tells you about the map, sizes up your opponent, and gives you a nudge when you forget something.

*90,000 lines that I didn't read. But it's amazing.*

<p align="center"><img src="docs/in-game.png" alt="AoE2 Wingman during a game on Arabia" width="430"></p>

## Get started

You need a Windows PC with Age of Empires II: Definitive Edition.

**1. Get Wingman.** Pick whichever is easier.

- **Ask Claude to do it.** Open the [Claude desktop app](https://claude.ai/download), go to the **Code** tab (any paid Claude plan has it), then paste this in and send it:

  ```
  Install AoE2 Wingman for me from https://github.com/Ashley-Pettit/aoe2-wingman
  Read the README and follow the "Notes for Claude" section.
  ```

- **Or do it yourself.** [Download Wingman.exe](https://github.com/Ashley-Pettit/aoe2-wingman/releases/latest/download/Wingman.exe), put it on your Desktop and double-click it. There's nothing else to install.

If Windows shows a blue "Windows protected your PC" box, click **More info**, then **Run anyway**. It shows that because the app isn't signed.

**2. Look for the little bar.** It shows up in the corner of your screen. That's it running.

<p align="center"><img src="docs/waiting.png" alt="The small Wingman bar you see before a game" width="450"></p>

**3. Add the God Mode mod.** The Town Center alert needs this mod to work.

- Click the cog on the Wingman bar.
- Scroll down to **God Mode mod** and click **Open its mod page**.
- Subscribe to the mod, then switch it on in the game under **Mods**.

**4. Play.** Start a ranked game. The bar opens up into the full panel by itself when the match begins.

## What it does

- **Knows the map.** Shows the sheep, boar and relics on the map, and counts them off as you find them.
- **Sizes up your opponent.** Their civ, their rating, how they started their last few games, and what beats their special unit.
- **Spots the enemy.** Says the colour out loud ("Red found") the first time they show up on your minimap.
- **Nags you, nicely.** A red flash when your Town Center stops making villagers. A blue one when you need a house. A reminder at 18 population to check your two buildings for Feudal Age, and another at 16 minutes to do the same for Castle Age. You can change both numbers in Settings.
- **Tells you when the game looks lost.** If you fall a long way behind on score, it lets you know. It never quits for you.
- **Keeps your record.** Wins and losses by civ and by map, your rating game by game, and which maps you should ban.
- **Rounds up your mates.** One button invites your friends to a ranked party, and can post the invite in Discord. It works from the end-of-game screen too: it takes you back to the main menu first.
- **Pulls you back to the game.** If you're in another window when the match starts, it switches you over.

<p align="center"><img src="docs/alerts.png" alt="The Town Center idle and Build a house alerts" width="211"></p>

<p align="center"><img src="docs/behind.png" alt="The concede available warning" width="430"></p>

### Is it cheating?

No. It only uses things you can already see: the lobby, your own screen, and the public ladder. It never looks inside the game.

## How to use it

- **Move it:** drag it anywhere on your screen.
- **Shrink it:** click the map name to roll it up. Click again to open it.
- **Tuck your opponent away:** click their name and everything under it folds up to one line. Click again to bring it back.
- **Tips on your opponent:** click the line under their name.
- **Your record:** click **W/L** on the bar (between games).
- **Settings:** click the cog.
- **Close it:** click the cross.

<p align="center"><img src="docs/folded.png" alt="The panel with the opponent folded up to one line" width="430"></p>

<p align="center"><img src="docs/record.png" alt="The Record window with win rate, form, rating, best and worst civs, and maps to ban" width="600"></p>

## How to update

- **Wingman.exe:** [download the newest one](https://github.com/Ashley-Pettit/aoe2-wingman/releases/latest/download/Wingman.exe) and swap it for the old one.
- **The .bat version:** click the cog, then **Update from Prod**. More on that [below](#updating-the-bat-version).

Your settings and your record are saved separately, so you won't lose them.

## Not working?

- **Nothing happens when I double-click the .bat.** Python is missing, or the "Add python.exe to PATH" box was not ticked. Install Python again and tick the box, or use Wingman.exe, which doesn't need Python.
- **No Town Center alert.** The God Mode mod is not switched on. Check the game's **Mods** menu.
- **The party invite says the game runs as administrator.** Windows won't let a normal program click a game that runs as admin. Click **Fix it** to stop the game (or Steam) needing admin, then close Steam fully and open it again. In a hurry? Click **Restart Wingman as admin** and it carries on with the invite. **Always** does that without asking next time (you can switch it off in Settings).
- **No "Red found" voice or animal count.** Give it a minute on your first game. It sets itself up the first time.

Still stuck? Ask Claude: "AoE2 Wingman isn't working, here's what I see", and attach a screenshot.

---

# The nerdy bit

Everything below is for people who want to do it by hand or know how it works.

## Notes for Claude

If someone asked you to install this for them, do it in this order:

1. Check they're on Windows. Wingman doesn't run on a Mac.
2. Download `https://github.com/Ashley-Pettit/aoe2-wingman/releases/latest/download/Wingman.exe` to a folder that will stay put, such as `AoE2 Wingman` on their Desktop.
3. Start it. If Windows shows a "Windows protected your PC" box, let them choose **More info**, then **Run anyway** themselves. Don't turn off or work around Windows security.
4. Tell them to look for the small bar in the corner of the screen.
5. Walk them through adding the God Mode mod if they want the Town Center alert.

They don't need Python for `Wingman.exe`. Only the `.bat` version needs it.

## Run the .bat version instead (needs Python)

It's the same Wingman, run by Python instead of packed into an exe. It updates itself from Settings.

**1. Get Python**

Python is the free program Wingman runs on.

- Go to [python.org/downloads](https://www.python.org/downloads/) and click the big yellow download button.
- Open the file you downloaded.
- **Tick the box that says "Add python.exe to PATH"** at the bottom of the first screen. Don't skip this one.
- Click **Install Now**.

**2. Download Wingman**

- At the top of this page, click the green **Code** button, then **Download ZIP**.
- Open the ZIP and drag the folder inside it onto your Desktop.

**3. Start it**

- Open the folder and double-click **AoE2 Wingman.bat**.
- A small bar shows up in the corner of your screen. That's it running.

The first time, give it a minute. It grabs a few extra bits it needs by itself.

## Updating the .bat version

Click the cog, then **Update from Prod**. It gets the newest version and restarts.

<p align="center"><img src="docs/settings-update.png" alt="The Update buttons in Settings" width="490"></p>

If it says it could not download, just download the ZIP again (step 2) and swap the old file for the new one.

**Update from dev** gets the very latest changes before they have been tested much. Stick with Prod unless you like surprises.

## Extras

These are all in Settings:

- **Loading screen cheat sheet.** A quick reminder about your civ and theirs while the game loads. It is off until you switch it on.
- **Example map while loading.** Press Look around an example on the loading screen for a big map of the same type to drag around and zoom into. Nothing opens until you press it. When you have played that map before it is the real one from a past game, painted with the game's own artwork: hills, cliffs, woods and water as they looked, with every gold, stone, berry patch, herd and relic labelled and counted (New example flicks through others). Never the game that is loading. With no past game on that map it makes one up from the map script. A hidden map gets no example. Press Smaller to shrink it. On by default; switch it off in Settings.
- **Map pool while you queue.** On the ranked screen Wingman reads the map pool shown there and shows an Explore maps button on Wingman's panel: press it, then pick any map in the pool and drag or zoom around an example of it (exact from your own past games on that map, otherwise a sketch from its map script). Drag the header to move it; it remembers where you put it. Close hides it until you next open the ranked screen. Switch it off in Settings.
- **Mod clash check.** Finds mods that are getting in each other's way.
