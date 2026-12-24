---
layout: default
title: "Coriom Companions — Player Guide"
lang: en
permalink: /en/coriom-companions/
alternate: /fr/coriom-companions/
---
# Coriom Companions — Player Guide

> *Coriom Companions*, the companion add-on by Coriom Studio.
> The Petdex, kennels, Plip, Zephyr, Lugger and the companions of the studio's other add-ons: what they do and how to use them.

**Version covered**: 1.5.8 — guide updated on December 19, 2026

---

## 1. Getting started

- **Installation**: open the `.mcaddon` file with Minecraft, then turn on **both packs** (behavior and resources) in your world settings. No experimental toggles. Minecraft Bedrock 1.26.50 or later.
- **Languages**: English and French, following each player's language. Until it is renamed, a companion uses the name from its owner's language: Plip is called *Ploc* in French.
- **Contents**:
  - the **Petdex**: it keeps your companions at rest, calls them back and tracks your collection (§2);
  - three companions, **Plip**, **Zephyr** and **Lugger**, one of each role (§5 to §7);
  - **kennels** where your companions live when you don't take them along (§8);
  - a place in the Petdex for the companions of Coriom Studio's other add-ons and for your wolves, cats and parrots (§9).
- **To each their own**: your Petdex only shows your companions. The limits (§3) count per player.

## 2. The Petdex

### Crafting it

Shapeless, at a crafting table: **a copper ingot, a glass pane and a lead**. The recipe unlocks with your first copper ingot. If you lose it, craft another: it finds all your companions again.

### Your first companion

The first time you open it, the Petdex offers you **Plip, Zephyr or Lugger**. The one you choose arrives right away, for free. The other two are crafted (§10). If you don't choose, the offer comes back the next time you open it.

### What it shows

Use the Petdex in hand. At the top, your **collection**: "Collection: 5 / 14" and its gauge, the kinds of companions you have had out of all those that exist. Below, your companions in groups:

- **with you** ("With you: 1 / 3"): those following you;
- **far from you**: those you left somewhere else, with their position;
- **resting**: those resting in the Petdex, or "In its home" (§8);
- **fallen**: those that died. Add-on companions come back the next day (a real-life day, not a game day), near your bed. A wolf, cat or parrot that dies doesn't come back: it stays in this group for 24 hours, marked "Dead — won't come back";
- **not met yet**: the kinds you have never had, as silhouettes. Those from an add-on not released yet are marked "coming soon".

Each button shows the portrait, number and name ("No. 001 · Plip"), role and element (§4), and health ("❤ 7/10"). Plip's also shows her heals ("Heals: 2 / 3").

### What you can do

Tap a companion: its **page** opens. At the top, its portrait, add-on, role, element and health. Below, three boxes:

- **Surroundings**: what it **loves** and what that gives it, what it **fears** (in red) and what that costs it. Under "HERE", the environment it is in: framed in green if it loves it, red if it fears it, grey if it's neutral (§4);
- **Eats**: its foods, "LIFE +2", "LIFE +4" and "BOOST" (§4);
- **Abilities**: what it can do, one line per ability (its hits, its heals, its powers).

The buttons:

- **Send to rest**: it goes back into the Petdex, even when far from you. It keeps its name, health and what it carries. At rest, it can't die and **regains one heart per hour**, even while the world is closed. Plip gets all her heals back after an hour of rest.
- **Call back**: it comes to your feet and follows you.
- **Bring here**: a companion far from you comes to your feet. If its part of the world isn't loaded, it is marked "On its way to your Petdex" and arrives as soon as that area loads.
- **Stay** / **Follow**: it waits where it is, or follows you again.
- **Rename**: type its new name. It's free. A name tag works too.
- **Back**: back to the list.

A fallen companion only has "Back".

### Too far

More than 48 blocks from a companion, or if you change dimension without it, it **goes back to your Petdex on its own** (or to its home), even if it was waiting for you. A message tells you. Wolves, cats and parrots stay where you left them.

## 3. The limits

- **Three companions with you at most**. To call back a fourth, send one to rest first. A companion that arrives when you already have three, or when its role is taken, **goes to rest**, and a message tells you.
- **Only one companion of each role with you**: one Combat, one Utility, one Support. Calling back a companion whose role is taken **swaps them**: the other goes to rest. Wolves count as Combat, cats and parrots as Utility.
- **Only one of each kind per player**: one Plip, one Zephyr, one Stampy… If you already have the companion, the item that brings it doesn't work and you keep it. No limit for wolves, cats and parrots.

## 4. Roles, elements and environments

Every companion has a **role** and an **element**, shown under its name in the Petdex:

- the roles: **Combat**, **Utility**, **Support**;
- the elements: **Water**, **Air**, **Earth**, **Ice**, **Fire**, **Nature**, **Shadow**.

The element gives a **loved environment** and a **feared environment**. In the loved one, it regains half a heart every 30 seconds. In the feared one, it weakens, and a message warns you when it gets there. A small sign at the end of its hearts shows its environment.

**Underground**, the surface biome no longer counts: Plip deep in a cave under a desert doesn't feel the heat. Dripstone caves, lush caves and the Deep Dark have their own environment. Neither loved nor feared, the environment is **neutral**: the "=" sign, framed in grey on its page.

### Food and BOOST

Every companion has one food that restores **2 hearts**, one that restores **4**, and a **BOOST**. Give them by hand; its page shows them. The BOOST restores **all its health** and protects it for **5 minutes**: no more harmful effects (poison, wither, slowness, weakness…), and its feared environment does nothing to it.

### The habitat command

Type **`/coriom_companions:habitat`**: for each of your nearby companions, it gives the biome, what is above its head and its environment. No cheats needed.

## 5. Plip, the droplet

*Support · Water.* A little water droplet that follows you and heals you. 8 hearts.

- **She heals you** when your health drops below half: **+2 ❤**, then 8 seconds before the next heal.
- **Three heals**. She shrinks with each heal; when tiny, she's empty.
- **She refills** one heal every 20 seconds **in water, in rain or in snow** (under open sky), or at a fountain (§8). A **water bottle** given by hand fills her at once; you get the empty bottle back. When she isn't full, she goes to nearby water or a fountain by herself.
- **Her gestures**, when you tap her:
  - **Heal**: she heals you right away if she has a heal left. Not if you have all your health, or where it's hot;
  - **Refill**, with a water bottle in hand: she gets all her heals back.
- **When you're in good shape**, she heals the most hurt companion of yours or player around her, if they are below half health. She always keeps her last heal for you.
- **Her environment**: she likes biomes with water (oceans, rivers, beaches, swamps). Rain, the fountain or a body of water in another biome only refill her. She fears **heat** (desert, savanna, badlands, the whole Nether). Somewhere hot and dry, she **evaporates**: no more refilling, and one heal less every 30 seconds. In water, in rain or with a bottle, she still fills up where it's hot.
- **Feeding her**: dried kelp (+2 ❤); raw cod or raw salmon (+4 ❤); BOOST: prismarine crystals (§4).
- **Getting her**: the **Plip Vial** (§10), used in hand.

## 6. Zephyr, the little griffin

*Combat · Air.* A little griffin that flies around you and knocks monsters back. 12 hearts.

- **He flies** behind you and lands when you stop.
- **He defends you**: he dives on a nearby monster, strikes it (2 ❤) and **knocks it back**. **Creepers first**, knocked back before they explode. Like a wolf, he first goes after whatever hurt you or whatever you just hit.
- **His attack distance**: tap him to change it (only you). He keeps it, even at rest; his page shows it. After dying, he goes back to Far.
  - **Far** (default): he defends up to 10 blocks from you. For outdoors.
  - **Close**: he defends up to 5 blocks from you. For a cave or a house.
- **The Tornado**: when several monsters are grouped near you, he spins above them. The monsters are struck (2 ❤), lifted into the air, then fall back down and take fall damage. 15-second cooldown.
- He **never** attacks a player, a villager or a tamed creature.
- **Stay** (in the Petdex): he waits for you and stops attacking.
- **His environment**: he likes **mountains and the open sky** (peaks, slopes, meadows, windswept hills, or above height 90 under open sky); he fears **being underground** (a ceiling above him, even a plank one, or a cave; leaves, logs and glass don't count): half-strength hits, no knockback, and no Tornado.
- **Feeding him**: raw chicken or raw rabbit (+2 ❤); cooked chicken or cooked rabbit (+4 ❤); BOOST: golden carrot (§4).
- **Getting him**: the **Griffin Egg** (§10), used in hand.

## 7. Lugger, the chest on legs

*Utility · Nature.* A wooden chest on legs that carries your things. 10 hearts.

- **His chest**: tap him to open it. **27 slots**. **Only you** can open it.
- **At rest**, he keeps what he carries. **If he dies**, he drops everything on the spot and comes back the next day (a real-life day), empty. Go and pick up your things.
- **If you lose him**, he comes back to your Petdex, empty. Your things are still in the old Lugger, where you left him: go back to him, he leaves and drops them on the ground.
- **Stay** / **Follow** are in the Petdex.
- **His environment**: he likes **forests** (forests, jungles, bamboo, cherry groves); he fears **barren lands** (desert, badlands, mushroom island, the Deep Dark, the Nether): there, he **sulks** and stops following you. Send him to rest or bring him somewhere else with the Petdex.
- **Feeding him**: bone meal (+2 ❤); an apple (+4 ❤); BOOST: golden apple (§4).
- **Getting him**: the **Sleeping Lugger** (§10), used in hand.

## 8. Kennels

A kennel is your companions' home when you don't take them along. Place as many as you like.

### The add-on's two kennels

- **The Companion Kennel**: **all companions**, 4 places.
- **The Companion Fountain**: **Water** companions (Plip), 2 places. Plip refills there.

### Using them

- **Tap the kennel**: the Petdex opens. Pick a companion, then **"Make this its home"** (or "Unlink from this home"). A companion has only one home.
- **At rest**, a linked companion goes home right away. **With you**, it follows you: "Send to rest" sends it home. Kennel full: it stays in the Petdex.
- **In its home**, it **sleeps at night** and **plays around it during the day**. Shadow companions do the opposite. It can't die there.
- The Petdex shows it as "In its home". You can **call it back from anywhere**.
- **A kennel belongs to whoever places it**: other players see its companions but can't touch them.
- **Broken kennel**: its companions go back to their owner's Petdex.

### The other add-ons' kennels

Coriom Studio's other add-ons have their own kennels, which work the same way: the Christmas **Igloo** for Ice, the Coriom Mail **dovecote** for Air birds (Zephyr, the parrot), the Halloween **Mini Crypt** for Shadow. See their guides.

## 9. The other add-ons' companions

- **The companions of Coriom Studio's other add-ons** have their place and their page in the Petdex: the **Baby Yeti** and the **Mini Lich** from *Pining for Christmas*; **Pumpky**, **Draculito**, **Boo**, **Candlewick** and **Looty** from Halloween; **Stampy**, the carrier pigeon from *Coriom Mail*. Some have two elements. To get them, see their add-on's guide.
- **The Petdex works the same for them**: rest, call back, stay or follow, rename, kennel, and the limits of §3.
- **On an errand**: a companion that went off to do something for you (Stampy carrying a letter) is marked "On an errand, back soon". No other companion of the same role until it's back.
- **Your wolves, cats and parrots** also have their page in the Petdex. A tamed parrot doesn't heal by eating: only with a splash potion of healing. To make them sit, do it as usual in the game. When they die, they don't come back. Mounts (horses, donkeys, llamas…) don't go in it.
- **Lost**: a companion that can't be found comes back to your Petdex on its own, and a message tells you.
- **Add-on removed**: its resting companions stay in the Petdex and come back when you reinstall it.

## 10. Recipes

| Item | Recipe | What it does |
|---|---|---|
| **Petdex** | Shapeless: a copper ingot, a glass pane and a lead | The Petdex (§2) |
| **Plip Vial** | Shapeless: a water bottle, a slimeball and a cornflower | Used in hand, Plip pops out (§5) |
| **Griffin Egg** | An egg in the center, 4 feathers in the corners, 4 gold nuggets between them | Used in hand, Zephyr hatches (§6) |
| **Sleeping Lugger** | An oak sapling at the top, a chest in the middle, 2 sticks below, in the corners | Used in hand, Lugger wakes up (§7) |
| **Companion Kennel** | One plank at the top; plank, wool, plank in the middle; 3 planks at the bottom | The kennel (§8) |
| **Companion Fountain** | Stone bricks all around, a cornflower at the top center, a water bucket in the center; you get the empty bucket back | The fountain (§8) |

Planks and wool can be of any kind.

## 11. Commands

For all players, without cheats:

- `/coriom_companions:habitat`: describes the environment of your nearby companions (§4).

---

*Coriom Companions is an add-on by Coriom Studio. NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.*
