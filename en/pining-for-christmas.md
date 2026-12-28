---
layout: default
title: "Pining for Christmas — Player Guide"
lang: en
permalink: /en/pining-for-christmas/
alternate: /fr/pining-for-christmas/
---
# Pining for Christmas — Player Guide

> The Christmas add-on by Coriom Studio, known in French as *Noël, ça sent le sapin*.
> Everything it contains, how to get it in survival and how to use it: the season and the snow, trees, the Advent Calendar, gifts, Santa, creatures, companions, the two bosses, items and every recipe.

**Version covered**: 1.20.41 — guide updated on December 28, 2026

---

## 1. Getting started

- **Installation**: open the `.mcaddon` file with Minecraft, then activate **both packs** (behavior and resources) in your world settings. No experimental toggles are needed. Requires Minecraft Bedrock 1.26.50 or later.
- **Languages**: the whole add-on is in English and French, following each player's language.
- **The Christmas season** runs from **December 1 to January 6**, following the real date. Beanie Zombies, tree music and Nibbles' visits only happen during the season. The Frost King's winter starts a little earlier, on November 23, and ends on January 7 (§2). Blocks, items and recipes work all year round.
- **The calendar's clock** is universal time (UTC): by default, the day's box opens at 1 a.m. in France and the evening before in America. An operator sets the time zone once, for example `/coriom_christmas:date "utc+1"`, quotes included (§18).
- **Add-on messages** show in the chat, on screen, or both (the default). Each player chooses with `/coriom_christmas:messages chat|screen|both|server` (`server` follows the server's choice). During the Frost King fight, the place is the same for everyone: attacks, lanterns and lives on screen; the start of the fight, Jingle's hints, victory or defeat and the loot in the chat.
- **Music** must be turned on in the options to hear the tree, boss and Nibbles music.

## 2. Winter and snow

- **Winter builds up** over the weeks: a little snow from November 23, more and more often in December, until the night of December 21, when **a storm hits everywhere**. Winter stays at its strongest until the Frost King is defeated (§11). After that victory, it eases off until January 7.
- **Everywhere, even outside snowy biomes**: snow falls more often in cold biomes, a bit less in temperate ones, much less in hot ones.
- **Snowfalls and storms**: a draw takes place every 5 real minutes. A snowfall lasts 4 to 8 minutes, a storm 3 to 5 minutes. During these spells, vanilla rain stops. Storms bring twice as many Frostlings (§8).
- **Snow settles on the ground**, up to 3 layers, around players. It never settles on bottom slabs, fences, glass panes, carpets, crops, ice or Christmas decorations. It melts faster in mild biomes and never in snowy ones. From January 7, it melts near players.
- **Snow Caps**: snow also gathers as a small mound on fence and wall posts, as a half layer on the high step of stairs, and as a layer on closed top trapdoors. They break in one hit, drop nothing and melt with the snow.

## 3. Christmas trees

### Trees and their colors

- **Christmas Tree** and **Small Christmas Tree**, in green, blue or white. Recipes are in §15.
- Break them with an axe.

### Decorating

Tap the tree with the decoration in hand:

- **Boxes of Baubles** (red, gold, blue, silver, purple, green): up to **4 boxes** per tree, in any colors.
- **String of Lights** (multicolored or white): **one** per tree; a string of the other color replaces the first, which comes back to you. It lights up the area around the tree.
- **Star**: on top of the tree, it gives bright light.
- **Christmas Star**: placed like the Star, it sparkles and sends out sparks. It makes this tree **your tree**: that's where Santa leaves your gift (§6), and music plays nearby during the season (§16). It only comes from the December 24 door of the calendar.
- **Snow**: a snowball covers the tree in snow, a shovel removes it. The white tree takes no snow.
- **Taking decorations back**: sneak with an empty hand to take back the star, then the lights, then the last box placed.

A tree counts as **decorated** when it has a star, a string of lights or at least two boxes of baubles. That's what attracts Nibbles (§7)… and Beanie Zombies (§8).

### Light modes

The **String Lights Remote**, tapped on a tree with a string of lights (or on a wall string, §12), switches it to the next mode: steady → blinking (the starting mode) → chaser → twinkling → slow glow → off.

## 4. The Advent Calendar

- **The calendar is personal**: only its owner can open or break it. If you place several calendars, they share your progress.
- **One door a day**, from December 1 to 24. Missed doors can be caught up until January 6: tap the calendar once for each late door.
- **The candles** of the wreath on top of the calendar light up one by one on the four Sundays before Christmas.
- **Jingle** the elf leaves a note behind every door and tells the story of the coming cold. From the 21st, as long as the Frost King has not been defeated, Nibbles writes instead.

### What's behind the doors

When a door offers several things, one of them is drawn at random.

| Day | Contents |
|---|---|
| 1 | A Small Christmas Tree |
| 2 | 3 Christmas Candies, 2 Gingerbreads or 1 Hot Chocolate, plus the **Letter to Santa** (§6) |
| 3, 10, 17, 22 | A Box of Baubles in a random color |
| 4 | 8 arrows — challenge: defeat 3 Beanie Zombies |
| 5 | 3 sheets of Wrapping Paper |
| 6 | The **Black-Sealed Letter** (§10) and 3 Christmas Candies |
| 7 | 16 snowballs or 4 snow blocks |
| 8 | 2 sheets of Wrapping Paper — challenge: wrap a gift for someone else |
| 9 | 2 lanterns or 3 red candles |
| 11 | 16 arrows, a fishing rod or a spyglass |
| 12 | A Multicolored String of Lights |
| 13 | A Star — challenge: decorate a tree (at least one box of baubles, the string of lights and a star) |
| 14 | A Christmas Wreath or a Snowman |
| 15 | 2 Hot Chocolates or 4 Christmas Candies |
| 16 | 3 emeralds, 4 iron ingots or 2 gold ingots |
| 18 | 4 apples or 8 sweet berries |
| 19 | The **Yeti Tracker** and 4 cooked cod — challenge: get within 8 blocks of a yeti |
| 20 | A **Battle Torch** and 2 **Blazing Flasks** |
| 21 | The **Frost Heart** (§11) |
| 23 | A Yule Log or 4 Gingerbreads |
| 24 | The **Christmas Star** and 3 Christmas Candies |

- **Challenges**: each challenge completed gives a bonus of 2 emeralds and 3 Christmas Candies. Challenges stay open until the 24th.
- **Full calendar**: opening all 24 doors gives the **Christmas Music Disc**.

### Rummage, the prankster cousin

One day, **Rummage** snatches the treat from a door (the 9th, 10th, 11th, 14th, 15th or 16th), pops up 5 blocks from you and runs off at once.

- **One hit** catches him: he gives the door back, doubled.
- If he gets more than 24 blocks away or lasts 2 minutes, he escapes. He comes back 2 days later for another chance.
- If he escapes again, Jingle gives you the door back 2 days later.

Outside the calendar, Rummage may also come and snatch Christmas Candies (§8).

## 5. Gifts and the stocking

### Wrapping a gift

- Use a **Wrapping Paper** (red, green, gold or blue): a window opens, in the colors and pattern of the paper you're holding.
- Choose the recipient: a player who has already visited the world, or **everyone**. A gift for everyone exists only once: the first player to open it keeps it. To treat everyone, wrap one present per player.
- Choose the occasion: **Christmas** (the default) or **a birthday**.
- Put in up to **3 stacks** from your inventory, and a short note of up to 120 characters.
- The gift, in the color of its paper, is placed on a block and shows "For …, from …" (or "Happy birthday …!"). A gift is never placed where another one already stands.

### Opening it

- **Before December 25**, a Christmas gift won't open: tap it to shake it and guess what's inside. It tells you whether it smells good (food), whether it's a tool, whether it's heavy (64 items or more) or light (a single item).
- **From the 25th**, it opens in one hit: the contents pop out and the note shows in the chat. A Christmas gift wrapped between December 25 and January 6 opens right away.
- **A birthday gift** opens right away, even during Advent.
- **The sender** can take their gift back, still wrapped, by hitting it while sneaking.
- To unwrap your own gift, hold it and use it in the air (not on a block, where it gets placed): its window shows who it's for and what's inside; the **Unwrap the gift** button gives you back your items and your sheet of paper.
- Beware: **Beanie Zombies** steal placed gifts (§8). Kill the thief to get the gift back, still wrapped; otherwise, Jingle brings it back the next day (a real-life day, not a game day).

Three ways to give: under a tree, in the recipient's stocking, or by parcel with the Coriom Mail add-on (§17).

### The Christmas Stocking

- Each player has **one stocking**: the last one they hung is the one that counts.
- It accepts Christmas gifts for its owner or for everyone. It refuses birthday gifts: those are given in person.
- **From December 25**, it fills up once with 3 Christmas Candies and a golden carrot. It can be emptied from the 25th.

## 6. The Letter to Santa and his visit

### Writing your letter

- The **Letter to Santa** is behind the December 2 door of the calendar.
- Write up to 400 characters, then choose **one wish** from the list:
  - a trident with Loyalty I and Unbreaking I;
  - a fishing rod with Luck of the Sea III and Lure III;
  - a turtle shell with Respiration III;
  - a vanilla music disc and treats;
  - a diamond sword with Sharpness II;
  - a diamond pickaxe with Silk Touch and Efficiency III;
  - a Flame bow and 32 arrows;
  - a Totem of Undying;
  - a Mending book;
  - Ice Skates;
  - a Snow Globe and treats;
  - a Sleigh;
  - a Christmas Sweater, its matching beanie and treats;
  - a surprise: a block of diamond, the Christmas Star Music Disc with some treats, a well-filled basket (treats, frozen candies and an Eternal Frost Crystal for your companions) or the egg of the **Starry Night Reindeer**.
- The letter opens like a **greeting card**, with holly and a golden star. Once confirmed, it becomes the **Sealed Letter to Santa**.

### Sending it

- Tap a **lit campfire** (regular or soul) with the sealed letter: it flies away in the smoke. With the Coriom Mail add-on, you can also post it in a mailbox.
- Santa's reply arrives 2 days later: by mail if Coriom Mail is installed, otherwise in your stocking from the 25th.

### Santa's visit

- He comes during the night of December 24 to 25: on the **first in-game night from 6 p.m. on the 24th**, or from midnight on the 25th. A player who was away sees him on their first visit, until January 6.
- That time follows the time zone set by an operator (§18). If none is set, he comes from 10 p.m. UTC on the 24th: 11 p.m. in Paris, 5 p.m. in New York, 2 p.m. in Los Angeles.
- If he came too early on the 24th with an older version, he comes back once that evening. The present he already left stays yours; he doesn't leave a second one.
- His sleigh, pulled by six reindeer, flies over you for 24 seconds. Players close to each other share the same sleigh.
- He leaves your gift, in order of preference:
  1. under **your tree**, the one with your Christmas Star;
  2. under the decorated tree nearest your bed, within 96 blocks;
  3. in your stocking;
  4. under the decorated tree nearest the world spawn, within 96 blocks.

  Here, a decorated tree has at least one box of baubles, the string of lights and a star. If none of these places exists, he leaves nothing.
- Without a sealed letter, you still get a small surprise gift.
- **Watching it again**: from December 25 to January 6, `/coriom_christmas:santa` makes the sleigh fly over you again, without a gift, at most once a minute. All players can use it.

### New Year's Eve

- On **December 31**, the chat announces midnight at 11:50, 11:55 and 11:59 p.m., then counts down the last ten seconds. Step outside under the open sky and look up.
- **At midnight**, fireworks burst in front of you for almost a minute: balls, snowflakes, stars, golden willows, and the new year written in light in the grand finale. Players close to each other see the same show. It hurts no one and damages nothing.
- Don't miss it: the fireworks don't play again for players who were away.
- **Wishes**: an elf wishes you a happy new year in the chat after the finale. With Coriom Mail, every player also gets a greeting card on January 1, or on their first visit until January 6. It comes from Jingle if the Frost King was beaten this winter, otherwise from Nibbles.
- Midnight follows the time zone set by an operator (§18). If none is set, it is midnight UTC: 7 p.m. in New York, 1 a.m. in Paris.

## 7. Nibbles, the merchant elf

- **His visits**: from December 3 to January 6, he visits you at most every other evening: the first evening you play, 2 days after his last visit. He arrives between dusk and midnight, near the closest decorated tree, otherwise near you, and leaves at dawn.
- When he arrives, he says good evening and where he is: right next to you, at the foot of the tree, or so many blocks away in a given direction (north, northeast…).
- He can't be hurt. He doesn't move. You hear his music as you get close.
- **He trades for Christmas Candies**, through the vanilla trading window, with no limit.

| Always | Price (candies) |
|---|---|
| Star | 40 |
| Hot Chocolate | 4 |
| 2 Gingerbreads | 4 |
| Battle Torch | 15 |
| 2 Blazing Flasks | 20 |
| Christmas Wreath | 10 |
| He gives 8 Christmas Candies for 1 Frozen Candy | — |

| Drawn at random each visit | Price |
|---|---|
| 2 Boxes of Baubles | 24 each |
| 2 lots of 3 Wrapping Papers | 6 per lot |
| A String of Lights, multicolored or white | 20 |
| A Christmas Sweater | 30 |
| A beanie | 30 |
| A scarf | 20 |

- **One visit in 3**, he also offers a rare item: Sleigh (128), Ice Skates (96), Snow Globe (112), Nibbles Music Disc (64) or Rummage Music Disc (64).
- **After the victory over the Frost King**, one visit in 3, he also sells a **Frost Heart Shard** for 40 candies, only one per visit.

## 8. Creatures

| Creature | Where and when | Dangerous? |
|---|---|---|
| Beanie Zombie | Outside, at night, December 1 – January 6 | Yes, and it raids trees |
| Frostlings | At night, outside, during winter (November 23 – January 7), in place of other monsters | Yes, in packs |
| Living Snowball | At night, outside, where there's snow during winter; all year in snowy biomes | Yes |
| Snow Spirit | During storms, at night | No, but it freezes water |
| Yeti | All year in snowy biomes; near any player at night from December 18 | Yes, when hungry |
| Reindeer | All year, in herds, in frozen biomes and cold taigas | No |
| Craftcracker | The one you craft | No: it guards your tree |
| Rummage | Near a player carrying Christmas Candies, from December 8 | No, but he snatches |
| Nibbles | On visit evenings (§7) | No |

### Beanie Zombie

- It spawns at night like a zombie and burns in sunlight. It wears a random Christmas Sweater and beanie.
- **It raids trees**: it heads for the closest decorated tree, pulls off a random decoration or grabs a placed gift, then runs off with it, avoiding players. It only steals when a player is around.
- **Doors**: it scratches at a wooden door for 40 seconds, then breaks it open. Iron and copper doors hold.
- **Fighting it**: snowballs hurt it, so snow golems make good tree guards. If you kill it, it drops what it carries, and a stolen gift stays wrapped. Nothing is lost: if it gets away or dies some other way (golem, companion, sunlight), Jingle brings it back the next day (a real-life day, not a game day) — the gift to its spot under the tree, the decoration back on the tree; failing that, into the stocking, by the bed, or at your feet.
- **Drops**: 1 to 3 Christmas Candies, and a 5% chance of the sweater or beanie it wears.

### Frostlings

- **Ice Frostling**: fights in melee and leaves snow at its feet.
- **Frostling Thrower**: keeps its distance and throws **Frost Shards** that slow you down.
- During winter, at night, some zombies, husks, skeletons, strays, spiders and creepers are replaced by **a pack** of Frostlings (or, where there's snow, by a Living Snowball). Packs grow and bring more throwers as December goes on, then shrink after the victory over the Frost King. They never appear under a roof or in caves.
- **Weaknesses**: they flee campfires and players holding a Battle Torch. Fire hurts them twice as much, they burn in sunlight, and a Blazing Flask melts them at once.
- **Protection**: the Yeti Coat and Frozen Candy prevent the slowness of their shards.
- **Drops**: 0 to 2 Christmas Candies, sometimes a Frozen Candy. After the first victory over the Frost King, one pack in 5 carries a Frost Heart Shard.

### Living Snowball

- It rolls into you and slows you down. It comes in three sizes:

| Size | Health | Damage | Slowness |
|---|---|---|---|
| Small | 4 | 1 | Slowness I, 2 s |
| Medium | 8 | 3 | Slowness I, 3 s |
| Large | 16 | 4, big knockback | Slowness II, 4 s |

- **It grows** as it rolls through snow.
- **It splits**: a large one gives 2 medium ones, a medium one 2 small ones.
- **Fire** deals double damage, and a snowball finished off by fire melts without splitting. A Blazing Flask melts it at once.
- Hot Chocolate and Frozen Candy remove the slowness.
- **Drops** (small ones only): snowballs, sometimes a Christmas Candy or a Frozen Candy.

### Snow Spirit

- They come in twos or threes during **storms**, at night, and leave when the storm ends.
- It never attacks and flees anyone running at it. But whoever hits it is slowed for 4 seconds.
- It **freezes water** beneath it and leaves snow behind.
- **Catching it**: with an **empty bottle** in hand, the "Catch" button. It turns into a **Snow Globe**.
- Fire melts it, with no drops.
- **Drops**: Christmas Candies, snowballs, sometimes ice, blue ice, a Frozen Candy, rarely a Silk Touch book and, after the first victory over the Frost King, a Frost Heart Shard.

### The Yeti

- A big snow ape that lives **in snowy biomes**. From December 18, at night, it may also come down near any player. It always arrives behind you.
- **Tracking it**: it leaves **footprints** in the snow that fade after 5 minutes. From December 9, before the yetis come down, trails of footprints sometimes cross the snow near you at night. When it snows, you can't see it from afar, except for its frosty breath. The **Yeti Tracker** (§14) points to the nearest snowy biome.
- **Its frost gauge** protects it: while frosted, it only takes a quarter of the damage. Fire, heat (campfire, lava, magma, a torch held in hand) and the Blazing Flask melt it. Once wet, its fur turns grey: it's slower and hits less hard. In the cold, it frosts over again.
- **It's hungry**: it attacks anyone carrying food nearby, or anyone who hits it. On its first hit, it steals some of your food and runs away. Once full, it leaves everyone alone for a while. Killed, it gives back what it stole.
- **Distracting it**: throw food on the ground near it. It eats it and stays calm for a few seconds.
- **Its roar**: when it spots you, it raises its arms, throws its head back and roars, jaws wide open.
- **Its attacks**: it throws snowballs that slow you down and, sometimes, a painful block of ice: it roars right before, so that's your cue to dodge. Up close, its breath leaves powder snow at your feet.
- **Its lair**: a dome of ice and snow, with the entrance facing south and a chest at the back where it stores what it steals. Anyone can take back what's inside. During the day, if nobody is around, it sleeps there.
- **Taming it**: hand-feed it **5 meals in a row** without hitting it: cooked cod or salmon, sweet berries, glow berries, Christmas Candy or Frozen Candy. After the 5th, it falls asleep and wakes up as your companion. Tamed, it follows you, defends you and attacks monsters.
- **Drops**: 1 to 3 **Yeti Fur**, sometimes a **Yeti Claw** or a Frozen Candy. With them, you craft the Yeti Coat and Yeti Crampons (§14).

### Reindeer

- Peaceful, with a sprig of holly on their brow, they live in herds of 2 to 4 in frozen biomes and cold taigas. They paw the ground now and then, and when tamed, saddled or harnessed.
- **Taming**: with **apples**, a 1 in 3 chance per apple. It can be led on a lead.
- **The Starry Night Reindeer**: midnight blue dotted with golden stars, with golden antlers and collar. It is never found in the wild: its egg comes from the surprise of the Letter to Santa. It is born already tamed by whoever places the egg.
- **Riding**: tap a tamed reindeer with a vanilla **saddle** (the "Saddle" button), then mount it. It steers like a horse and climbs one-block steps. Sneak to get off. **Shears** remove the saddle.
- **Drops**: 0 to 2 leather, and its saddle if it wore one.

### The Sleigh

- Placed like a boat, it breaks in a few hits.
- **5 seats**: the driver in front, who steers, and two benches of two behind. Sneak to get off.
- **Harnessing**: bring a tamed reindeer on a lead and tap the sleigh (the "Harness" button): it then wears a breast collar with bells. Reindeer are harnessed one at a time, **6 at most**. While sneaking, "Unharness" gives them back on their leads.
- **Speed**: it won't move with fewer than 2 reindeer, then goes faster with each extra reindeer, and faster still on snow and ice.
- At night, its lanterns light up and its bells jingle as it moves.
- A harnessed reindeer can't be ridden; once unharnessed, it's a mount again.

### Craftcracker

- A wooden soldier that **guards your tree**. Craft it (§15), then place it within 8 blocks of a Christmas tree, 2 at most per tree.
- **Wind up**: tap it (the "Wind up" button) and it stands guard for **one hour** of real time. It attacks approaching monsters, then stops and waits to be wound up again.
- **Give berries**: 4 sweet berries make 1 Christmas Candy, at most 3 a day per soldier.
- **Repair**: out of health, it falls broken. An iron ingot repairs it (the "Repair" button); then wind it up again.
- It never fights back against a player.

### Rummage outside the calendar

From December 8, at most twice per player per season, Rummage may pop up near a player carrying Christmas Candies, never during a fight. He snatches up to 3 and runs off. Catch him in one hit and he gives them back **doubled**; if he escapes, they're lost.

## 9. Companions

### The Baby Yeti

- **Finding it**: once per player per season, from December 8, if there's a yeti lair close enough, a **lost Baby Yeti** may appear near you. It can't be hurt. It follows anyone holding a **snowball**: lead it back to its lair.
- **The reward**: 2 Frozen Candies, and yetis leave you alone for the season, as long as you don't hit them.
- **The next day** (a real-life day, not a game day), the little one comes back to you and becomes your companion for good.
- **Its button**:
  - "Dress" with a scarf or beanie in hand;
  - "Undress" while sneaking with an empty hand;
  - otherwise "Play": a snowball fight without damage, a snowball to fetch for you, or a Tiny Snowman placed on the snow.
- **Its powers**:
  - it throws snowballs at monsters and slows them down; in hot places (desert, savanna, badlands, Nether), it's weaker;
  - **its army of Snow Soldiers**: when a monster comes close in sight or hurts one of you, it raises 3 Snow Soldiers from the ground that pelt the monster for 10 seconds. Monsters ignore them and nothing can hurt them;
  - it fetches the snowballs you throw, sneezes snowflakes and sometimes builds a **Tiny Snowman**;
  - it sniffs out thieving zombies and yeti lairs, and growls in their direction.
- **Its name**: *Baby Yeti* above its hearts, until you give it one with a name tag.
- **Feeding it**: a Christmas Candy restores 2 hearts, a raw cod or salmon 4 hearts, and a Frozen Candy gives a **BOOST**: all its health back, and no harmful effects for 5 minutes. The **Ice Bowl** holds up to 8 servings: when hurt, it eats from it on its own.
- **If it falls**, it comes back the next day (a real-life day, not a game day), with its name, near your bed.

### The Mini Lich

- **Getting one**: each victory over the Frost King has a small chance (5%, growing with each victory without one) that a Mini Lich escapes from his heart. It is rolled for between the players of the fight who don't have one yet. The winner gets the **Mini Lich Heart**: used on a block, it brings the Mini Lich to life, already tamed.
- **Its "Spin" button**: it spins right away or, if a monster is further off, raises an ice spike beneath it.
- **Its powers**, against monsters only:
  - **mini spin**: when a monster is very close, it spins and hits everything around it;
  - **mini ice spikes**: a spike bursts up under the nearest monster, up to 10 blocks away;
  - its hits slow monsters down; in hot places (desert, savanna, badlands, Nether), it hits half as hard and no longer slows.
- **Ice and Shadow**: its ice spike slows monsters down and gives it back a little health. In the heat or in broad daylight, it is weakened; in the cold or in the dark, it slowly heals. Its name, *Mini Lich*, shows above its hearts until you give it one.
- At night, snowflakes fall behind it.
- **Feeding it**: a rotten flesh restores 2 hearts, a bone 4 hearts, and an Eternal Frost Crystal gives a **BOOST**: all its health back, and no harmful effects for 5 minutes. Falls and cold don't hurt it.
- **If it falls**, it comes back the next day (a real-life day, not a game day), with its name, near your bed.

### Stay or follow

With the Coriom Companions add-on, the Baby Yeti and the Mini Lich join the **Petdex**, where you tell them to stay or follow; it shows the Mini Lich's two elements (§17).

## 10. Père Fouettard (December 6)

- **Summoning him**: the December 6 door of the calendar gives the **Black-Sealed Letter**. Break it (use it) **at night**, in the Overworld: the chat announces his arrival, and he appears near you 15 seconds later.
- **Who fights**: all nearby players. The more of you there are, the more health he has.
- **His weak spot**: a hit **in the back** (in his basket) deals double damage. In a group, one player keeps him busy while another hits the basket. Alone, get behind him while his arm hangs low after a missed whip lash.
- **His attacks**, announced on screen:
  - **"Whip lash!"**: he raises his arm for a second, then strikes in front of him. Step back to dodge. If he hits you, he **steals a stack** from your inventory (never your armor or the item in hand; three stacks at most per player) and puts it in his basket.
  - **"Coal throw!"**: aimed at the furthest player; the screen goes dark for a moment. A shield blocks it.
  - **"Soot wind!"**: he breathes in, then blows all around him: within 6 blocks, you're blinded and pushed back, even behind him. A **Hot Chocolate** removes the blindness.
- **His rage**, at 60% health ("Père Fouettard is furious!"): he moves faster, strikes twice in a row and blows soot much more often.
- He doesn't break any blocks. If nobody is within reach, he teleports next to whoever summoned him.
- **Victory**: he isn't killed. Once beaten, he leaves his **Père Fouettard's Basket** behind and vanishes.
  - Everyone takes back what they lost.
  - Every player present gets Saint Nicholas' gift: a Gingerbread and a Hot Chocolate, once a year.
  - Two rare items, 1 in 5 each, are rolled for: the **Martinet** and the **Père Fouettard Music Disc**.
- **Defeat**: at dawn, or if every player dies, he leaves and drops his basket far away; the chat gives the distance and direction. It stays for 2 days and gives back the stolen items, without Saint Nicholas' gift.

## 11. The Frost King

### Waking him

- Place the **Frost Heart** **at night**, **on snow under the open sky**, in the Overworld, **from December 21 to January 6**. The first heart is behind the December 21 door of the calendar.
- The ground seems to cave in: after 4 seconds, nearby players fall, unharmed, into the **Ice Prison**. Nobody can join once the fight has started.
- During the fight, everyone keeps their inventory and night stops for everyone.
- **Jingle** is locked in a cage above the room. He gives hints throughout the fight.

### Lives

- Depending on the number of players, each player has 3 to 8 lives.
- When you die, you become a **ghost** for 20 seconds, then come back at the safe spot closest to your ghost: move it to choose where you return.
- Out of lives, you stay a ghost until the end. When nobody has a life left, the fight is lost.

### Phase 1: relight the lanterns

- The king sleeps inside the ice: he can't be hurt.
- **Relight the Ice Lanterns**: hold a torch, a soul torch, a Battle Torch, flint and steel or a fire charge right next to one for 3 seconds. A flaming arrow or the vapor of a Blazing Flask lights it at once.
- Once all are lit, the king's ice melts in one minute.
- **Snow Spirits** drift towards the lanterns and blow them out: stop them with fire, a weapon or an empty bottle.
- **Reinforcements** keep arriving: Frostlings and Living Snowballs.

### Phase 2: armor and light

- **In the dark, his armor fears nothing.** He only takes damage near a lit lantern: lure him close to one.
- Each time his health drops by one share, he puts out the nearest lit lantern, which can't be relit, and calls reinforcements. At the last lantern, he loses his armor.
- **His attacks**:
  - **axe blow** on the player he targets: heavy damage and slowness; sometimes, that player is trapped in ice for a second, and the others can break it to free them sooner;
  - **spinning axe**: a short warning, then two hits all around him;
  - **ice spikes**: cracks and a ring of blue flames mark the spot, preferably under a player other than the one he targets. Get out of the ring.
- **Your shield**: sneaking and facing him, a shield or the Frost Pavise blocks the axe blow and the spinning axe, but not the ice spikes.
- **Taunting him**: he always targets the closest player. Hit him with the Battle Torch or a flaming arrow to make him target you instead.

### Phase 3: the lich and its heart

- Without his armor, he shows his true face: a lich, whose **heart beats inside a cage of ribs**. While the ribs are closed, nothing hurts it.
- **Its breath**: it stops, growls, a ring of frost forms in front of its mouth and a blue cone appears on the ground. **Get out of the cone**: the breath hurts and slows you down heavily. Don't rely on your shield: if you keep your guard up inside the cone, the ice traps you and frost jams your shield for a while. Your friends can break the ice to free you.
- **Right after**, its cage opens for a few seconds: strike **its heart** from the front, or shoot an arrow into it.
- Reinforcements keep coming.
- **Heat Shards**: a Frostling or Living Snowball killed during the fight sometimes leaves a Heat Shard. Pick it up to regain health.

### Victory

- His heart shatters. Every player of the fight gets **3 Frozen Candies** and **1 Eternal Frost Crystal**.
- **Rare loot** is rolled for between the players:

| Loot | Normal mode | Hard mode |
|---|---|---|
| Frost Axe | 20% | 50% |
| Frost Crown | 40% | 75% |
| Frost Pavise | — | 60% |
| Frost King Music Disc | 20% | 20% |
| Mini Lich (§9) | 5%, more with each victory without one | same |

- The cage falls: **Jingle, set free**, gives everyone a gift holding a **Frost Heart Shard**.
- A snow whirlwind brings everyone back to the surface. Winter eases off and Frostling packs shrink.

### Defeat

"The Frost King falls back asleep…": everyone returns to the surface and the heart goes back to whoever placed it.

### Rematch and hard mode

- **4 Frost Heart Shards** at a crafting table make a new Frost Heart. Shards can only be found after the first victory of the season: in Jingle's gift, on some Frostlings and small Living Snowballs, more rarely on Snow Spirits, or from Nibbles. They melt out of season (January 7 to November 30); the heart itself never melts.
- **After a first victory in the winter**, in this world, placing a Frost Heart opens a window: **Normal** or **Hard**. The fight starts when you choose. Close the window: nothing happens and you keep your heart. Before that victory, the fight is always in normal mode.
- In **hard mode**:
  - he has one and a half times more health, his spikes target two players and his breath blinds;
  - **phase 1**: spirits are more numerous and faster, and a lit lantern eventually frosts over, later if there are three of you or fewer. When it starts cracking, rekindle it with fire;
  - **phase 2, the frost pavise**: from the front, he blocks every blow, even near a lantern, and slows down whoever hits him in melee. Strike him from the side or from behind. Fire still gets through: one player keeps his attention with the Battle Torch while the others go around him;
  - **phase 3, the cave collapses**: once the lich has lost half the health she starts this phase with, Jingle shouts "The cave won't hold!" and there are **2 minutes 30** left. Icicles fall on the players (their shadow grows on the ground first). After one minute, then after 1 minute 30, the edge of the floor caves in: it cracks and glows for 6 seconds first, so get away from the walls. Falling into the void costs a life. When the 2 minutes 30 are up, the fight is lost. After a hit, the lich barely feels any other for half a second: on the heart, the strongest weapon matters more than numbers.

## 12. Decorations

- **Christmas Wreath**: hangs on a wall or on a door. On a door, it centers on both blocks, disappears when the door opens and comes back when it closes.
- **Snowman**: two blocks tall, with a red scarf.
  - Tap it with a **dye** to change the color of its scarf, with a **beanie** to replace its top hat, or with a **patterned scarf** to put it on. It gives back what it wore.
  - With a broom from Coriom Studio's Halloween add-on, if installed, it holds the broom in its hand.
  - Sneak with an empty hand to take back what you gave it. Broken, it drops everything it wore.
  - A Blazing Flask melts it.
- **Wall String of Lights**: use a String of Lights against the **side** of a block (not a tree). It takes the block you aim at and its two neighbors, in a single swag across three blocks; if the wall is shorter or a spot is taken, it fits on two blocks, or one. Strings placed side by side link up. Breaking any of its blocks removes the whole string and gives it back to you. The remote changes the mode of the whole string at once.
- **Snow Globe**: tap it and snowflakes fall with a jingle.
- **Yule Log**: eaten in 8 slices (§13).
- **King Cake**: eaten in 6 slices. **Placed in January**, it hides a bean: whoever finds it gets the **Paper Crown**, and the chat announces "… is the king!". Outside January, no bean. Broken, it only comes back whole if nobody has eaten from it.

## 13. Treats

| Treat | Effect |
|---|---|
| Christmas Candy | 1 drumstick, and a joke in the chat. Also Nibbles' currency |
| Frozen Candy | 2 drumsticks; for 2 minutes, no slowness and no powder snow freezing |
| Gingerbread | Speed I for 10 seconds |
| Hot Chocolate | Regeneration I for 6 seconds; removes slowness and blindness; you get the bowl back |
| Yule Log | A block to place: 8 slices of 2 drumsticks |
| King Cake | A block to place: 6 slices of 2 drumsticks, and a bean in January |

Christmas Candy, Frozen Candy, Gingerbread and Hot Chocolate can be eaten even when you're not hungry. Gingerbread fills 2 drumsticks of the hunger bar, Hot Chocolate 3.

## 14. Equipment

### Against the cold

- **Battle Torch**: a weapon that sets everything it hits on fire, players included, and gives light when held. It scares Frostlings away and melts the yeti's frost.
- **Blazing Flask**: thrown. Around the impact, snow melts, ice turns into water, packed ice into ice and blue ice into packed ice. It melts Frostlings, Snow Spirits and Living Snowballs at once (with no drops), as well as snowmen. It doesn't start fires.
- **Yeti Coat** (chestplate): protects from the slowness of Frost Shards and yeti snowballs, and from powder snow freezing.
- **Yeti Crampons** (boots): faster on snow and ice, and powder snow hardens under your feet.
- **Ice Skates** (boots): very fast on ice, very slow everywhere else.
- **Yeti Tracker**: use it in the Overworld to get the direction and distance of the nearest snowy biome.

### Christmas clothes

They're worn for fun and give no protection: **6 Christmas Sweaters** (Christmas Tree, Reindeer, Snowflake, Snowman, Gingerbread, Gift), **6 beanies** (Christmas, Elf, Snowflake, Striped, Reindeer, Sky Blue) and **6 scarves** (Red and White Striped, Green and Red Striped, Blue and White Striped, Rainbow, Tartan, Elf). You get them from Nibbles; sweaters and beanies also from Beanie Zombies and through the Letter to Santa.

### The Frost King's treasures

- **Eternal Frost Crystal**: at an anvil, it repairs the Frost Axe, Frost Crown and Frost Pavise. It fully heals the Mini Lich. At a crafting table, it makes 8 Eternal Ice or 8 Arrows of Slowness.
- **Eternal Ice**: ice that never melts, is as slippery as ice and gives a little light.
- **Frost Axe**: a powerful, sturdy axe. Hold "use" to charge it; once charged, its next hit **freezes** the creature it strikes in a block of ice for 3 to 5 seconds (never a player). Hitting the ice shatters it and deals heavy damage to the creature trapped inside: the charged hit plus the shatter are enough to kill a zombie. The axe then recharges for 8 seconds.
- **Frost Crown** (helmet): removes all slowness, protects from powder snow freezing and from being trapped in ice, and gives light around you.
- **Frost Pavise** (shield, in either hand, and shown as a shield in first person): while sneaking, it blocks hits, projectiles and explosions coming from the front. Whoever hits it while you block is slowed down.
- **Martinet** (Père Fouettard's trophy): a light weapon with big knockback.

## 15. Every recipe

In the grids below, each letter is an ingredient (key underneath) and `·` an empty slot. "Shapeless" recipes can go anywhere in the grid. Everything is made at a crafting table, except the King Cake, which is cooked.

### Trees and decorations

**Christmas Tree** (1)
```
· F ·
F F F
F B F
```
F = spruce leaves · B = spruce log

**Small Christmas Tree** (1)
```
· F ·
F F F
· B ·
```
F = spruce leaves · B = spruce log

**Blue or White Christmas Tree** (1), shapeless: a tree (large or small) + light blue dye (blue) or white dye (white).

**Box of Baubles** (1), shapeless: 2 glass blocks + a gold nugget + a dye: red (red), yellow (gold), blue (blue), light gray (silver), purple (purple) or green (green).

**Multicolored String of Lights** (1)
```
S S S
B B B
```
S = string · B = glow berries

**White String of Lights** (1)
```
S S S
B B B
· W ·
```
S = string · B = glow berries · W = white dye

**String Lights Remote** (1)
```
R
B
I
```
R = redstone dust · B = stone button · I = iron ingot

**Star** (1)
```
· O ·
O B O
· O ·
```
O = gold ingot · B = glow berries

**Christmas Wreath** (1)
```
F F F
F · F
F R F
```
F = spruce leaves · R = sweet berries

**Snowman** (1)
```
C
N
N
```
C = carrot · N = snow block

**Christmas Stocking** (1)
```
B B
L ·
L L
```
B = white wool · L = red wool

**Advent Calendar** (1)
```
P P P
P C P
P P P
```
P = paper · C = chest

**Craftcracker** (1)
```
· N ·
R B F
G L G
```
N = black wool · R = red dye · B = log (any wood) · F = iron ingot · G = gold nugget · L = lapis lazuli

### Gifts

**Wrapping Paper** (3)
```
P P P
· D ·
```
P = paper · D = red (red), green (green), yellow (gold) or blue (blue) dye

### Treats

**Christmas Candy** (4), shapeless: cocoa beans + sugar + paper.

**Gingerbread** (4), fits the 2 × 2 inventory grid: wheat and sugar on top, honey bottle bottom left. You get the empty bottle back.

**Hot Chocolate** (1), fits the 2 × 2 inventory grid: cocoa beans and sugar on top, milk bucket and bowl below. You get the empty bucket back.

**Yule Log** (1)
```
L L L
S O S
B C B
```
L = milk bucket · S = sugar · O = egg · B = wheat · C = cocoa beans

You get the three empty buckets back.

**Raw King Cake** (1)
```
B B B
S O S
B L B
```
B = wheat · S = sugar · O = egg · L = milk bucket

You get the empty bucket back.

**King Cake**: cook the Raw King Cake in a furnace, a smoker or on a campfire (regular or soul).

### Equipment

**Battle Torch** (1)
```
C
W
S
```
C = coal or charcoal · W = red wool · S = stick

**Blazing Flask** (3), shapeless: 3 glass bottles + charcoal + redstone dust.

**Yeti Coat** (1)
```
F · F
F F F
```
F = Yeti Fur

**Yeti Crampons** (1), shapeless: leather boots + Yeti Claw.

### The cold and the Frost King

**Frost Heart** (1), shapeless: 4 Frost Heart Shards.

**Eternal Ice** (8)
```
G G G
G C G
G G G
```
G = blue ice · C = Eternal Frost Crystal

**Arrows of Slowness** (8)
```
F F F
F C F
F F F
```
F = arrow · C = Eternal Frost Crystal

### Companions

**Ice Bowl** (1)
```
I · I
· I ·
```
I = packed ice

**Igloo** (1)
```
· N ·
N G N
N N N
```
N = snow block · G = packed ice or snow bricks

**Snow Bed** (1)
```
N L N
```
N = snow block · L = white wool

### What can't be crafted

| Item | Where to find it |
|---|---|
| Christmas Star | December 24 door |
| Letter to Santa | December 2 door |
| Black-Sealed Letter | December 6 door |
| Yeti Tracker | December 19 door |
| Frozen Candy | Frostlings, Snow Spirits, Living Snowballs, yetis; victory over the Frost King; bringing the Baby Yeti home |
| Yeti Fur and Yeti Claw | Yeti |
| Sweaters, beanies, scarves | Nibbles; Beanie Zombies and Letter to Santa (sweaters and beanies) |
| Ice Skates, Sleigh | Nibbles (rare item); Letter to Santa |
| Snow Globe | Nibbles (rare item); a caught Snow Spirit; Letter to Santa |
| Frost Heart Shard | After the first victory over the Frost King: Jingle's gift, Frostlings, small Living Snowballs, Snow Spirits, Nibbles |
| Paper Crown | The bean in the King Cake, in January |
| Eternal Frost Crystal, Frost Axe, Frost Crown, Frost Pavise, Mini Lich Heart | Victory over the Frost King |
| Martinet | Victory over Père Fouettard |
| Music discs | See §16 |

## 16. Music and discs

- **Tree music** plays near a tree topped with the **Christmas Star**, during the season. It fades out gently as you walk away.
- Only one piece of music plays at a time: first a boss's, then a nearby jukebox, Rummage's chase, Nibbles' visit, the trees, and finally the game's own music.

| Disc | How to get it |
|---|---|
| Christmas Music Disc | All 24 calendar doors opened |
| Christmas Star Music Disc | The surprise from the Letter to Santa (1 in 4) |
| Père Fouettard Music Disc | Victory over Père Fouettard (1 in 5) |
| Frost King Music Disc | Victory over the Frost King (1 in 5) |
| Nibbles Music Disc | Nibbles (rare item) |
| Rummage Music Disc | Nibbles (rare item) |

**Rolled for**: each player of the fight rolls a number from 1 to 100, the highest wins, and ties roll again. The chat shows the rolls.

## 17. With Coriom Studio's other add-ons

- **Coriom Mail**:
  - post your Letter to Santa in a mailbox, and get his reply by mail;
  - receive a letter from Santa at the start of the season, then a thank-you letter after Christmas and a greeting card on January 1; from Coriom Mail 1.9.0, they open as greeting cards;
  - a letter from Saint Nicholas announces Père Fouettard;
  - send your gifts by parcel.
- **Coriom Companions**:
  - the Baby Yeti and the Mini Lich join your Petdex, where you tell them to stay or follow;
  - the **Igloo** becomes their kennel: place up to 4 Snow Beds around it. A companion set to rest sleeps there at night and plays around it during the day.
- Without these add-ons, everything else works: Santa's reply arrives in your stocking, and the Igloo and Snow Beds are just decorations.

## 18. Commands

**For all players**:
- `/coriom_christmas:messages chat|screen|both|server`: where your Christmas messages show.
- `/coriom_christmas:santa`: watch Santa's visit again, from December 25 to January 6.

**For operators** (no cheats needed):
- `/coriom_christmas:server_messages chat|screen|both`: the server's default message display.
- `/coriom_christmas:date`: shows the calendar date. With a date (`YYYY-MM-DD`), freezes it for testing; `nightly` moves it forward one day each night; `real` goes back to the real date; `"utc-5"` (or another offset, in quotes whenever it has a sign: `"utc+1"`, `"utc+5:30"`; with no sign, `utc1` means +1) sets the calendar's time zone; `server` goes back to the server's clock, which is UTC.
- `/coriom_christmas:snowfall snow|storm|stop`: starts a snowfall (`snow`) or a storm (`storm`), or stops it.
- `/coriom_christmas:gifts`: lists the gifts never opened and where they are known to be; with a number, puts that gift back in your hand. The first copy opened empties the other: no item is ever duplicated.
- `/coriom_christmas:new_year`: plays the last ten seconds of the year and the fireworks right away, for all players.
- `/coriom_christmas:nibbles`: brings Nibbles right away, for 5 minutes.
- `/coriom_christmas:pere_fouettard`: brings Père Fouettard right away, without a letter.
- `/coriom_christmas:frost_king [1|2|3] [normal|hard]`: starts a Frost King fight right away, optionally at the given phase and in the given mode (`1 hard`: hard from the start; without a mode, normal).
- `/coriom_christmas:frost_king_lives [1-9|0]`: lives per player for the next fights (`0` goes back to the normal setting).
- `/coriom_christmas:frost_king_hard arm|disarm|status`: `arm` makes the next Frost Heart placed start a hard-mode fight, without the window; `disarm` cancels it; `status` shows the current setting.
- `/coriom_christmas:reset nibbles|calendar|all|items`: clears the season's memory (Nibbles, the calendar, or everything). `items` removes the Christmas blocks and creatures placed around players, without giving anything back.

---

*Pining for Christmas is an add-on by Coriom Studio. NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.*
