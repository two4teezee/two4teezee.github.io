---
title: 'Release: Ikemen GO Dojo Mode'
published: 2026-12-31
description: 'Builds off Ikemen GO Trials Mode, now with Tutorials and many new features'
image: 'dojo_splash.webp'
tags: [Ikemen GO, Module, Trials, Tutorials, Dojo]
category: 'Release'
draft: false 
lang: ''
---
::github{repo="two4teezee/Ikemen-GO-Dojo-Mode"}

When I wrote about [what I learned creating Trials Mode](/posts/25-08-23-trials-mode/trials-mode/), I mentioned that it could serve as the basis for other game modes, like a Tutorials Mode.
Well, here we are.

If you think about it, a combo trial is just a list of steps that the module watches the player perform.
A lesson that teaches you how to walk, block low, or punish a blocked kick is really the same thing.
So, Trials Mode is now the **Ikemen GO Dojo**: one module with a common core that runs **Trials**, a **Game Tutorial**, **Character Guides**, and a **Combined Tutorial**.

Don't worry, Trials hasn't gone anywhere.
Your `trials.def` files, your saved clears and best times, and your `config.ini` settings all carry over, and a trial that is just a list of steps still plays the way it did in 1.x.
New feature highlights include the following:
- Four Modes, One Core: **Trials**, the **Game Tutorial** (lessons on your game's systems), **Character Guides** (lessons on a specific character), and the **Combined Tutorial** (both in one list).
- Teaching Aids: instruction pages with portraits and sounds, hints that show up after a set number of failures, textboxes, repetitions, and demos performed by the CPU.
- Recordable Demos and Dummy Routines: write input scripts by hand, or record them in-game and paste the console output into your def file.
- Dummy Control: stance, jumps, guard modes (now including `afterhit` and `random`), button jams, jump attacks, scripted routines, life totals, and start positions that the player can reset to at any time.
- `playerchar`, `dummychar` and `stage`: enables Game Tutorial lessons to specify their own player, dummy, and stage.
- Flexible Steps: blocking, blocked moves, true blockstrings, and the dummy's own state can all be checked now. Condensed steps and the `|` "or" operand are still here, of course.
- Sticky Steps and Step Repeats: lets the player practice steps one at a time, without having to combo them.
- Chapters and Gating: group your trials or lessons into chapters, and optionally make the player clear them in order.
- Demonstrations First or Only: have the CPU demonstrate each lesson before the player tries it, or have the player simply watch.
- Fully Customizable UI: everything lives in one `dojo.def`, with `.trials` and `.tutorial` overrides for anything that should look different between modes.

To go along with this release, the [Wiki](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/wiki) has been rewritten around the Dojo, and the [Sample Trials Definition Files](https://github.com/two4teezee/Ikemen-GO-Sample-Trials-Definition-Files) have been updated with chapters and demos.
As always, I recommend you consult the Wiki to get the best info, but the post below summarizes the biggest new changes.

<iframe width="100%" height="450" src="https://youtu.be/j1O5FPxHkTA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

## The Modes
All four modes do the same basic things: they read in trials or lessons, check the player's actions against the steps, and save progress.
The difference is where the content comes from, and who the player and dummy are.

| Mode              | Content                                                               | P1                                                                | P2 (dummy)                                                                       |
| ----------------- | --------------------------------------------------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Trials            | The character's `trials.def`                                          | Picked on the select screen                                       | `TrialsDummy`, or picked                                                         |
| Game Tutorial     | Game-wide lesson files listed in `SystemTutorial`                     | The lesson's `playerchar`, else `TutorialPlayerChar`, else picked | The lesson's `dummychar`, else `TutorialDummy`, else picked, else a mirror of P1 |
| Character Guides  | The character's `tutorial.def`, plus game-wide lessons narrowed to it | Picked on the select screen                                       | `TutorialDummy`, or picked                                                       |
| Combined Tutorial | Game-wide lessons and the character's own, in one list                | Picked on the select screen                                       | `TutorialDummy`, or picked                                                       |

### Trials
This is the mode you already know.
It still runs as the `trials` game mode, so any character that checks for `gameMode = "trials"` will keep working, and progress is still saved to `save/trials.json`.

### Game Tutorial
This one is for teaching your game's systems and mechanics: movement, offense, defense, or whatever else makes your game unique.
Lessons live in the file (or files) listed under `SystemTutorial` in `config.ini`.
The module ships with a sample `gametutorial.def` that has nine lessons in three chapters (Movement, Defence, and Offence).
These work with any MUGEN-standard character, so you'll have something to play right away, and something to use as a template for your own lessons.

### Character Guides
Character Guides teach a single character: their specials, their combos, and how they're meant to be played.
Setting one up will feel very familiar if you've ever created a trials definition file - just add a `tutorial` line to the character's def file.

```
[Files]
trials = trials.def
tutorial = tutorial.def
```

### Combined Tutorial
Finally, the Combined Tutorial puts the game-wide lessons and the character's own lessons in one list, with the game-wide lessons first.
It is off by default.

By default, the module's `+system.def` adds a **Dojo** submenu at the end of the main menu with Trials, Game Tutorial, and Character Guides.
If you don't need one of the modes, turn it off in `config.ini` and it'll be hidden from every menu:

```ini
[Modes]
Trials           = on
SystemTutorial   = on
CharacterGuides  = on
CombinedTutorial = off
```

## Upgrading from Trials Mode
The Dojo replaces Trials Mode 1.x, and you can't keep both installed: they use the same `trials` menu item and the same `[Trials Pause Menu]`.
But don't worry, the Dojo still reads your old trials definition files, so you don't have to rewrite them.
The short version for upgrading to the Dojo is as follows:

1. Back up `external/mods/trials/`, then delete it.
2. Extract the Dojo into your Ikemen GO folder, so you have `external/mods/dojo/`.
3. Copy your `Trials.*`, `TrialsChar` and `TrialsStage` values from the old `config.ini` into the new one. `TrialsChar` is now `TrialsDummy`, but the old name is still read.
4. If you customized the look, copy your old `trialsmode.def` to `external/mods/dojo/dojo.def`, and your own `trials.sff` / `trials.snd` / `trials.air` to `dojo.sff` / `dojo.snd` / `dojo.air`.
5. Leave `save/trials.json` and your characters' `trials.def` files where they are.
6. Start the game and look at the console. The Dojo warns you if the old folder is still installed.

Your old `trialsmode.def` will work as-is.
All of the old key names (`trialtitle`, `trialsteps`, `trialsmenu`, etc.) are still read, and its `[Trials Mode]` section is used as the look for every mode.
That said, the `dojo.def` that ships with the module uses shorter names (`title`, `steps`, `menu`, etc.) in a single `[Dojo]` section.
For anything that should be different between modes, add `.trials` or `.tutorial` at the end:

```ini
counter.text.trials = "Trial %s of %t"
counter.text.tutorial = "Lesson %s of %t"
```

The full walkthrough, including what to do with your screenpack's main menu and pause menus, is in [MIGRATION.md](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/blob/main/MIGRATION.md).

### What Changed for Trial Authors
Existing `trials.def` files load as they are, but you no longer need the `trial.` and `trialstep.` prefixes in new ones.
For instance, `trial.hint` is just `hint`, and `trialstep.1.text` is just `step.1.text`.

Because Trials now runs on the same core as the tutorials, a few of the rules have changed:
- Keys must be written in full. Trials Mode used to accept any line that merely contained a key's name, but a misspelled or abbreviated key is now ignored - check the console for warnings.
- All `validforvarvalpairs` pairs are checked. Trials Mode could ignore every pair after the first, so a trial with several pairs might now be hidden where it used to show.
- A step that hits can follow a step that doesn't. This means that a trial like "dash, then attack" can finally be cleared! Dropping a combo still resets the trial like it always has.
- `trial.difficulty` is gone, replaced by `chapter` (more on that [later](#chapters-and-gating)). A trial that still uses `difficulty` will load with a console warning, but the key is ignored. To keep your old grouping, use `chapter = Beginner` instead.

## Teaching Aids
Trials and lessons share all of the same parameters, so everything below works in both `trials.def` and `tutorial.def`.
None of these are required, so use what makes sense for you.

- **Pages** (`page.N.title`, `page.N.text`): instruction pages shown before the trial or lesson starts. The player has to clear these before playing. Each page can have its own sound and its own portrait, pulled from the module's sprites, the player's `.sff`, or the dummy's `.sff`.
- **Hints** (`hint`, `hintafter`): help that shows up once the player has failed a set number of times.
- **Textbox** (`textbox`): a short note shown while the player works through the steps. If you've used `trial.textbox`, this is the same thing.
- **Repeat** (`repeat`): the number of times the trial or lesson must be cleared before it counts, with an on-screen counter. You can also repeat [single steps](#sticky-steps-and-step-repeats).
- **Demos** (`demoscript`, `demoafter`): what the CPU does when the player picks **Watch Demo** in the pause menu. After `demoafter` failures, a prompt points the player to it. Demos can also [play automatically](#demonstrations-first-or-only).

So, what counts as a failure?
Any attempt that got partway and was dropped, like a combo that ends early, or getting hit in a blocking lesson.
Standing around doing nothing doesn't count.

Here is an example of a Kung Fu Man lesson that uses most of these:

```ini
[Lesson, Kung Fu Palm]
chapter = Basics
repeat = 3

page.1.title = Kung Fu Palm
page.1.text = Kung Fu Man's main special. It travels forward and knocks the opponent away.\nLight is fast; strong reaches further.

hint = Quarter circle forward: down, down-forward, forward - then punch.
hintafter = 2

demoscript = 4:D, 3:D+F, 3:F, 1:F+x, 40:_
demoafter = 3

step.1.text = Kung Fu Palm (any strength)
step.1.glyphs = _QCF^P
step.1.stateno = 1000|1010
```

## Demos and Dummy Scripts
Demos and dummy scripts are two sides of the same coin: `demoscript` is what the CPU does for **Watch Demo**, and `dummyscript` is what the dummy does while the player is playing.
Both use the same syntax, a comma-separated list of `frames:inputs`:

```ini
demoscript = 6:D, 3:D+F, 3:F+x, 40:_   ; quarter circle forward + x, then wait
dummyscript = 50:_, 1:x, 50:_, 6:D, 1:D+a, 6:D
```

- *frames* is how long the inputs are held. Leave it off for a single frame.
- *inputs* are `U`, `D`, `F`, `B` and the buttons `a`, `b`, `c`, `x`, `y`, `z`, `s`, `d`, `w`, joined with `+`. Use `_` for no input.
- `F` and `B` are relative to the way the character is facing, just like in a command.

These inputs go through the character's command buffer just like real button presses, so if you write out the motion for a special, the special comes out.

When the player picks **Watch Demo**, the trial or lesson restarts and the CPU takes over, with the steps lighting up as it performs them.
Once the script ends and the character is back in neutral, the player gets their controller back and the attempt restarts.

### Recording
Now, writing these scripts by hand is tedious, so the module can record them for you.
Set `RecordDemo = true` in `config.ini`, and you'll find **Record Demo** and **Record Dummy** in the pause menu.

With **Record Demo**, all you have to do is perform the trial or lesson.
Recording starts with your first input, and ends when you clear it (or pause).
The console then prints a line that you can paste right into your definition file, which is also saved to `save/dojo_demo.txt`:

```
demoscript = 3:D, 2:D+F, 2:F+x, 1:_
```

**Record Dummy** works the same way, except that your controller drives the dummy and you get a `dummyscript` line when you pause to end the recording.
If you have a second controller connected, it'll drive P1.

:::tip
Don't forget to set `RecordDemo` back to `false` before you release your game!
:::

## Dummy Control
Often, we just want the dummy to stand there and get hit, in which case you don't need to specify anything.
For everything else, you have quite a few options:

| Parameter                                              | Description                                                                                                                                                                     |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dummymode`                                            | `stand`, `crouch`, or one of the jump modes (`jump`, `fjump`, `bjump`, plus `w` variants that add an air jump).                                                                 |
| `guardmode`                                            | `none`, `auto`, and two new ones: `afterhit` (blocks for a moment after being hit, so a combo can be started but not continued) and `random` (blocks about half the time).      |
| `dummybuttonjam` / `dummybuttondelay`                  | A button the dummy presses over and over. With a jump mode, it's pressed once per jump after takeoff, for a jump attack.                                                        |
| `dummyscript` / `dummyscriptloop` / `dummyscriptdelay` | A scripted routine for anything a button jam can't do, like mixups, specials, and throws.                                                                                       |
| `dummylife` / `playerlife`                             | Life totals for both sides. They refill after a moment.                                                                                                                         |
| `dummypos` / `playerpos`                               | Start positions: `left-corner`, `right-corner`, `far`, `medium`, `close`. If you give the dummy a distance and something to do, it walks back to that distance between actions. |

As before, the player can hit :icon{name="^D"}:icon{name="_+"}:icon{name="^W"} at any time to reset both sides to their start positions.

Let's take a look at the mixup lesson from the sample Game Tutorial.
The dummy loops a standing jab and a crouching short, and the player has to block each one correctly:

```ini
[Lesson, Mixed Guard]
chapter = Defence
page.1.text = Now the dummy mixes standing and crouching attacks. Watch for which one is coming and block it the right way: back for standing, down-back for crouching.
hint = Hold down-back by default and stand only when you see a standing attack.
hintafter = 2

dummypos = close
dummyscript = 50:_, 1:x, 50:_, 6:D, 1:D+a, 6:D
dummyscriptloop = true

demoscript = 50:_, 5:B, 100:D+B

step.1.text = Block the standing attack
step.1.glyphs = _B
step.1.guard = high
step.2.text = Block the crouching attack
step.2.glyphs = _DB
step.2.guard = low
```

## playerchar, dummychar and stage
> Optionally specified fields to set the player's character, the dummy, and the stage for a Game Tutorial lesson.
> This is particularly useful for mechanics that are best taught with (or against) a specific character. For instance, a parry lesson could use a dummy that throws fireballs.
>> playerchar = *character* (string) <br>
>> dummychar = *character* (string) <br>
>> stage = *stage_def_path* (string) <br>
>
> *character* and *stage_def_path* are written the same way as in `select.def`.
> When the next lesson needs a different character, dummy, or stage, the match reloads.
> When unspecified, these use `TutorialPlayerChar`, `TutorialDummy` and `TutorialStage` from `config.ini`. If those are blank too, the player picks on the select screen, if it's shown.
> If a character or stage can't be loaded, a warning is printed to the console and the lesson uses those same defaults.
> These only work in game-wide lessons. They are ignored, with a console warning, in a character's own `trials.def` or `tutorial.def`.

Example:

```ini
[Lesson, Parrying Fireballs]
chapter = Defence
playerchar = kfm_zss
dummychar = ryu
stage = stages/training.def
```

Note that a speedrun has to fit in a single match, so Speedrun Mode isn't available in the Game Tutorial if your lessons use different characters or stages.

## Flexible Steps
### Condensed Steps and the "or" Operand
If you've written trials before, you'll know these two.
Use commas to condense several moves into a single step, where each one has to be performed in order:

```ini
step.1.text = Standing Light to Strong Punch
step.1.glyphs = ^X_-^Y
step.1.stateno = 200, 210
step.1.hitcount = 1, 1
```

Use `|` when any one of several values will do, like for a special move that has a different state number for each strength:

```ini
step.1.stateno = 1000|1010|1020
```

### Sticky Steps and Step Repeats
Normally, if the player drops the combo, they go back to step 1.
That's exactly what you want in a combo trial, but it isn't great for a lesson that introduces a few moves one at a time.

This is where `stickysteps = true` comes in: each step is judged on its own, still in order, and once a step is passed, it stays passed.
It also lets you use `step.N.repeat` to set how many times a step must be performed before moving on.
Here is how the sample Game Tutorial uses both:

```ini
[Lesson, Punches]
chapter = Offence
stickysteps = true
page.1.text = Practise each punch on its own, then put them together. The punches only need to combo in the last step.

dummypos = close

step.1.text = Light punch
step.1.glyphs = ^X
step.1.stateno = 200
step.1.repeat = 3
step.2.text = Strong punch
step.2.glyphs = ^Y
step.2.stateno = 210
step.2.repeat = 3
step.3.text = Light punch, then strong punch
step.3.glyphs = ^X_-^Y
step.3.stateno = 200, 210
step.3.hitcount = 1, 1
```

There are a few things to keep in mind:
- Condensed steps still have to combo, so the two punches in step 3 above need to connect together.
- Dropping the combo between steps isn't a failure. Failing partway through a step only loses that attempt, not the repeats the player already completed.
- The move has to be performed again for each repeat, so a move that hits three times only counts once.
- The repeats are shown in their own on-screen counter. If you'd rather have it next to the current step, set `steprepcounter.showoncurrentstep = true` in `dojo.def`.

### Blocking and the Dummy's State
Combo trials only ever cared about hits, but a lesson on defense needs to check for what happens when nothing hits.
So, there are a few new step parameters:
- `guard` (`any`, `high`, `low`, `air`): passes when the *player* blocks. Getting hit instead resets the attempt and counts as a failure.
- `isguarded`: passes when the *dummy* blocks the player's move. Use it with `guardmode = auto` to teach the player what's safe on block. If you have two or more of these steps in a row, they must be a true blockstring - if the dummy recovers in between, the attempt resets. With `stickysteps`, this only applies within a condensed step.
- `p2stateno`: passes when the dummy enters one of the listed states, like `5100` (knocked down). On a step that hits, the hit only counts while the dummy is in that state.

You can follow any of these with a step that hits, which means you can teach the player to block and then punish in a single lesson:

```ini
[Lesson, Punish a Block]
chapter = Basics
dummypos = close
dummybuttonjam = b
dummybuttondelay = 60

page.1.text = When an attack is blocked, the attacker is open for a moment. Block the dummy's kick, then hit back before it recovers.

step.1.text = Block the kick
step.1.glyphs = _B
step.1.guard = high
step.2.text = Punish with a crouching jab
step.2.glyphs = _D_+^X
step.2.stateno = 400
```

## Chapters and Gating
Trials Mode 1.0 introduced `trial.difficulty`, which only let you pick from a fixed set of difficulties.
It has been replaced by `chapter`, which can be anything you want.
For instance, you could use Beginner, Intermediate, and Advanced for trials, or Movement, Offense, and Defense for a tutorial.

Example:

```ini
[TrialDef, KFM's First Trial]
chapter = Beginner
step.1.text = Strong Kung Fu Palm
step.1.glyphs = _QDF^Y
step.1.stateno = 1010
```

As soon as one trial or lesson has a chapter, the player can hit left and right in the list to filter by chapter, and see how much of each one they've cleared.
Anything without a chapter goes under **Other**.
If you don't use chapters at all, the list stays flat and in def order.

Gating goes one step further: each trial or lesson stays locked until the player clears the one before it.
Locked entries still show up in the list, but they can't be picked or skipped to.
You can set this separately for each type of content in `config.ini`:

```ini
[Gating]
Trials          = off
SystemTutorial  = on
CharacterGuides = off
```

## Demonstrations First or Only
If your lessons have a `demoscript`, you can do more with them than wait for the player to pick **Watch Demo**.
The Game Tutorial and Character Guides each have their own setting in `config.ini`, and both are `off` by default:

```ini
[Config]
GameTutorialDemonstrations    = first   ; off | first | only
CharacterGuidesDemonstrations = off
```

### Demonstrations First
With `first`, the CPU shows the player how it's done, then hands over the controller.
The demo plays once each time the player enters a lesson, right after the instruction pages, and it can be skipped.
It won't play again after a failed attempt, but **Watch Demo** is still in the pause menu for that.
Lessons without a `demoscript` are played as usual, and demos don't play during a speedrun.

### Demonstrations Only
Not every game needs an interactive tutorial.
With `only`, the player just watches, kind of like the "How to Play" screens in an arcade attract mode.

- Each lesson shows its instruction pages, then loops its `demoscript`.
- Any button moves on to the next lesson, and the lesson list opens after the last one.
- Nothing is cleared or recorded, so gating is ignored.
- Every lesson needs a `demoscript`. Lessons without one are left out of the list, with a console warning.

Since the Combined Tutorial mixes both kinds of lessons, it only works this way if both settings are `only`.
Otherwise, each lesson follows its own setting, and `only` is treated as `first`.
Trials isn't affected by any of this.

## Final Thoughts
This is easily the biggest update to the module yet.
What started as a way to bring combo trials to Ikemen GO can now teach players your whole game, and I'm really looking forward to seeing what you do with it.

Please read [MIGRATION.md](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/blob/main/MIGRATION.md) before upgrading, and check the console the first time you launch the game.
If something breaks, let me know on [GitHub](https://github.com/two4teezee/Ikemen-GO-Trials-Mode/issues).
Enjoy!

::github{repo="two4teezee/Ikemen-GO-Dojo-Mode"}
