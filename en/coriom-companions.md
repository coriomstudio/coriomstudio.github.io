---
layout: default
title: "Coriom Companions — Player Guide"
lang: en
permalink: /en/coriom-companions/
alternate: /fr/coriom-companions/
---
# Coriom Companions — Player Guide

> The Companions add-on by Coriom Studio, published as *Coriom Companions*.
> Everything it contains and how to use it: the Companion Journal, kennels, Plip, Zephyr and Lugger, and the companions of the studio's other add-ons.

**Version covered**: 0.22.0 — guide updated on December 6, 2026

---

## 1. Getting started

- **Installation**: open the `.mcaddon` file with Minecraft, then activate **both packs** (behavior and resources) in your world settings. No experimental toggles are needed. Requires Minecraft Bedrock 1.26.50 or later.
- **Languages**: the whole add-on is in English and French, following each player's language. The name shown above a companion follows its owner's language until you rename it: Plip is called *Ploc* for a player who plays in French.
- **What it adds**:
  - the **Companion Journal**, which keeps your companions resting and calls them back whenever you want (§2);
  - three companions, **Plip**, **Zephyr** and **Lugger**, one of each role (§5 to §7);
  - **kennels** where your companions live when you don't take them along (§8);
  - a place in the journal for the companions of Coriom Studio's other add-ons and for your wolves, cats and parrots (§9).
- **To each their own**: every player sees only their own companions in their journal. The limits (§3) count per player.

## 2. The Companion Journal

### Crafting it

Shapeless, at a crafting table: **a book and a lead**. Losing it loses nothing: a new journal finds all your companions again.

### Your first companion

The first time you open the journal, it offers you **Plip, Zephyr or Lugger**: the one you choose comes right away, for free. The other two are crafted afterwards (§10). If you close the window without choosing, the choice waits for the next time you open it.

### What it shows

Use the journal in hand: a window opens, headed **"With you: 1 / 3"**, then your companions in groups:

- **with you**: those following you, within 32 blocks;
- **far from you**: those you left somewhere else, "Far from you, near x, z";
- **resting**: those resting in the journal, or "In its home" (§8);
- **fallen**: those that died, with "❤ 0/…"; they come back the next day, near your bed.

Each button shows the companion's portrait, its name, its role and element (§4), and its health in hearts ("❤ 7/10"). Plip's also shows her heals ("Heals: 2 / 3").

### What you can do

Tap a companion in the list: a second window shows its kind, its add-on, its health and **what it eats** (each food with the hearts it restores, and the one that heals it fully). Its buttons:

- **Send to rest**: it vanishes and rests in the journal. It keeps everything: its name, its health, what it carries. While resting, it can't die and **regains one heart per hour**, even while the world is closed, up to full health.
- **Call back**: it comes back to your feet, just as it was, standing and ready to follow you.
- **Bring here** (a companion far from you): the journal goes and fetches it. If its part of the world isn't loaded, it is "On its way to your journal" and gets there as soon as its part of the world loads.
- **Stay** / **Follow**: it waits where it is, or follows you again.
- **Rename**: type its new name (24 characters at most). It's free; a name tag works too, as usual.
- **Back**: returns to the list.

A fallen companion only has "Back".

### Too far

If you go more than 48 blocks away from a companion, or change dimension without it, it **goes back to your journal on its own** (or to its home, if it has one), even if it was waiting for you: "You went too far from Plip, who went back to your journal." Wolves, cats and parrots stay where you left them.

## 3. The limits

- **Three companions with you at most**. Calling back a fourth is refused: send one to rest first. A companion that arrives while you already have three (a new one, or a fallen one coming back the next day) goes **straight to rest**, and a message tells you so. Nothing is lost.
- **Only one companion of each role with you**: one Combat, one Utility, one Support. Calling back a companion of the same role as one already with you **swaps them**: the one that was with you goes to rest. Wolves count as Combat companions, cats and parrots as Utility.
- **Only one of each kind per player**: one Plip, one Zephyr, one Lugger, and the same for the other add-ons' companions (one Draculito, one Stampy…). Crafting a companion you already have says so ("You already have your Plip.") and you keep the item. If you had two of the same kind from an earlier version, the journal keeps one and sends the other away; what the other carried stays on the ground, and a message tells you where. Wolves, cats and parrots aren't concerned: keep as many as you like.

## 4. Roles, elements and environments

Every companion has a **role** and an **element**, shown under its name in the journal, each in its own color:

- the roles: **Combat**, **Utility**, **Support**;
- the elements: **Water**, **Air**, **Earth**, **Ice**, **Fire**, **Nature**, **Shadow**.

The element sets an **environment it likes** and an **environment it fears**. Where it likes to be, it regains half a heart every 30 seconds. Where it fears to be, it weakens, and a message warns you when it gets there ("Zephyr feels shut in underground"). A small sign at the end of its hearts shows where it thinks it is.

To find out how your companions feel where they are, type **`/habitat`**: for each of your nearby companions, the biome, what is above its head and the environment it counts as. The command works without cheats.

## 5. Plip, the droplet

*Support · Water.* A little water droplet that hops along behind you and heals you. 8 hearts.

- **She heals you** when your health drops below half: she leaps at you and bursts into a mist, **+2 ❤**, then waits 8 seconds before the next heal.
- **Three heals**, shown by her size: she shrinks with each heal, and is tiny when empty.
- **She refills** one heal every 20 seconds **in water, in rain or in snow** (with open sky above her), or at a fountain (§8). A **water bottle** given by hand fills her at once; you get the empty bottle back. When she isn't full and water is close, she goes there by herself, and jumps into a fountain within 8 blocks.
- **Her gestures**, when you tap her:
  - **Heal**: she heals you right away, if she has a heal left, even if you aren't badly hurt;
  - **Refill**, with a water bottle in hand: she gets all her heals back.
- **A heal to spare** and you in good shape: she heals your most hurt companion, or the most hurt player around her.
- **Her environment**: she likes water (oceans, rivers, beaches, swamps); she fears **heat** (desert, savanna, badlands, the whole Nether). Somewhere hot and dry, she **evaporates**: no more refilling, and one heal less every 30 seconds. She heals with what she has left. In water, in rain or with a bottle, she fills up even where it's hot.
- **Feeding her**: dried kelp (+2 ❤); glow berries restore all her health.
- **Getting her**: the **Plip Vial** (§10), used in hand.

## 6. Zephyr, the little griffin

*Combat · Air.* A little griffin that flies around you and sends monsters flying. 12 hearts.

- **He flies** behind you and lands when you stop.
- **Two fighting styles**, chosen by tapping him (only you): the button shows the style he will switch to, and he keeps it, while resting too. His journal window shows his style. After a fall, he comes back in Dive.
  - **Dive**, his starting style: a monster within 10 blocks of you, he swoops down on it, strikes it (2 ❤) and **knocks it back** with a gust of wind. **Creepers first**, knocked far away before they explode. Like a wolf, he first goes after whatever hurt you or whatever you just hit. The right style to clear the way before monsters reach you.
  - **Wind Shield**: he stays close to you and chases no one. Every second, if monsters are within 3 blocks of you, a gust strikes them all (½ ❤) and pushes them away from you, creepers even farther. The right style in a cave or in the middle of a crowd: you finish them off.
- **Never** a player, a villager or a tamed creature.
- **Stay** (in the journal): he waits for you and no longer attacks, whatever his style.
- **His environment**: he likes **mountains and the open sky** (peaks, slopes, or very high up under open sky); he fears **being underground** (a ceiling above his head, other than leaves, wood or glass): there, his blows and gusts are half as strong and no longer knock back.
- **Feeding him**: raw chicken or raw rabbit (+2 ❤); a golden carrot restores all his health.
- **Getting him**: the **Griffin Egg** (§10), used in hand.

## 7. Lugger, the chest on legs

*Utility · Nature.* A wooden chest on legs, with a leaf on its lid, that carries your things. 10 hearts.

- **His chest**: tap him to open it. It has **27 slots**, and they all keep what you put in them. **Only you** can open it.
- **While resting**, he keeps everything he carries. **If he falls**, he drops what he carries where he fell, and comes back the next day, empty: go and pick it up quickly.
- **Stay** / **Follow** are in the journal.
- **His environment**: he likes **forests** (forests, jungles, bamboo, cherry groves); he fears **barren lands** (desert, badlands, mushroom island, the Nether): there, he **sulks** and stops following you for as long as he's there. Send him to rest, or take him elsewhere with the journal.
- **Feeding him**: bone meal or an apple (+2 ❤); a golden apple restores all his health.
- **Getting him**: the **Sleeping Lugger** (§10), used in hand.

## 8. Kennels

A kennel is your companions' home when you don't take them along. Place as many as you like, wherever you like.

### The add-on's two kennels

- **The Companion Kennel**: a wooden kennel with a tiled roof. It welcomes **all companions**, 4 places.
- **The Companion Fountain**: a stone basin with a bowl, water springing from it. It welcomes **Water** companions (Plip), 2 places. Plip refills there as in water.

### Using them

- **Tap the kennel**: the journal opens, with, on each companion it accepts, **"Make this its home"** (or "Unlink from this home"). A companion has only one home.
- **Linked and resting**, it moves in right away. **Linked and with you**, it still follows you: "Send to rest" sends it home. If there's no room left, it rests in the journal.
- **In its home**, it **sleeps at night** on its place, with "Zzz" above its head, and **plays around it during the day**, without wandering off. Shadow companions do the opposite. In its home, it can't die.
- The journal shows it as "❤ 7/10 · In its home". You can **call it back from anywhere**.
- **Whoever places a kennel owns it**: other players see its companions, but can't touch them ("This home belongs to …").
- **A broken kennel**: its companions go back to their owner's journal.

### The other add-ons' kennels

Coriom Studio's other add-ons have their own kennels, which work the same way: the Christmas **Igloo** for Ice, the Coriom Mail **dovecote** for Air birds (Zephyr, the parrot), the Halloween **Mini Crypt** for Shadow. Their guides say how to get them.

## 9. The other add-ons' companions

- **Coriom Studio's add-ons** that have companions list them in your journal, with their portrait, their role and element, what they eat and their health: the **Baby Yeti** and the **Mini Lich** from *Pining for Christmas*; **Pumpky**, **Draculito**, **Boo**, **Candlewick** and **Looty** from Halloween; **Stampy**, the carrier pigeon from *Coriom Mail*. How to get them and what they do: their add-on's guide.
- **The whole journal works for them**: send to rest, call back, stay or follow, rename, make a kennel their home, and the limits of §3.
- **On an errand**: a companion that went off to do something for you (Stampy carrying a letter) is "On an errand, back soon". You can't call back another companion of the same role until it's back.
- **Fallen**: they also appear in the fallen group, with "❤ 0/…", until they come back.
- **Your wolves, cats and parrots** also appear in the journal, with the golden paw as their portrait; they still sit through the game. Horses, donkeys, mules, llamas, camels and other mounts never go in it.
- **Without a companion's add-on**, nothing is lost: a resting companion waits in the journal and comes back when the add-on does.

## 10. Recipes

| Item | Recipe | What it does |
|---|---|---|
| **Companion Journal** | Shapeless: a book and a lead | The journal (§2) |
| **Plip Vial** | Shapeless: a water bottle, a slimeball and a cornflower | Used in hand, Plip pops out (§5) |
| **Griffin Egg** | An egg in the center, 4 feathers in the corners, 4 gold nuggets between them | Used in hand, Zephyr hatches (§6) |
| **Sleeping Lugger** | An oak sapling at the top, a chest in the middle, 2 sticks below, in the corners | Used in hand, Lugger wakes up (§7) |
| **Companion Kennel** | One plank at the top; plank, wool, plank in the middle; 3 planks at the bottom | The kennel (§8) |
| **Companion Fountain** | Stone bricks all around, a cornflower at the top center, a water bucket in the center | The fountain (§8) |

Planks and wool can be of any kind.

## 11. Commands

For all players, without cheats:

- `/habitat`: describes the environment of your nearby companions (§4).

---

*Coriom Companions is an add-on by Coriom Studio. NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.*
