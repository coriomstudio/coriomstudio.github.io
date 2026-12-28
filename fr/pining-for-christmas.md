---
layout: default
title: "Noël, ça sent le sapin — Guide du joueur"
lang: fr
permalink: /fr/pining-for-christmas/
alternate: /en/pining-for-christmas/
---
# Noël, ça sent le sapin — Guide du joueur

> L'add-on de Noël de Coriom Studio, publié en anglais sous le nom *Pining for Christmas*.
> Tout ce qu'il contient, comment l'obtenir en survie et comment s'en servir : la saison et la neige, les sapins, le calendrier de l'Avent, les cadeaux, le Père Noël, les créatures, les compagnons, les deux boss, les objets et toutes les recettes.

**Version décrite** : 1.20.41 — guide mis à jour le 28 décembre 2026

---

## 1. Pour commencer

- **Installation** : ouvre le fichier `.mcaddon` avec Minecraft, puis active **les deux packs** (comportements et ressources) dans les réglages du monde. Aucune option expérimentale n'est nécessaire. Il faut Minecraft Bedrock 1.26.50 ou plus récent.
- **Langues** : tout l'add-on est en français et en anglais, selon la langue de chaque joueur.
- **La saison de Noël** va du **1er décembre au 6 janvier**, d'après la vraie date. Les zombies à bonnet, la musique des sapins et les visites de Gourmand n'ont lieu que pendant la saison. L'hiver du Roi Givre commence un peu plus tôt, le 23 novembre, et finit le 7 janvier (§2). Les blocs, les objets et les recettes, eux, marchent toute l'année.
- **L'heure du calendrier** est l'heure universelle (UTC) : sans réglage, la case du jour s'ouvre à 1 h du matin en France et la veille au soir en Amérique. Un opérateur règle le fuseau une fois, par exemple `/coriom_christmas:date "utc+1"`, avec les guillemets (§18).
- **Les messages** de l'add-on s'affichent dans le chat, à l'écran ou les deux (par défaut). Chaque joueur choisit avec `/coriom_christmas:messages chat|screen|both|server` (`server` suit le choix du serveur). Pendant le combat du Roi Givre, l'emplacement est le même pour tous : les attaques, les lanternes et les vies à l'écran ; le début du combat, les indices de Grelot, la victoire ou la défaite et le butin dans le chat.
- **La musique** du jeu doit être activée dans les options pour entendre la musique des sapins, des boss et de Gourmand.

## 2. L'hiver et la neige

- **L'hiver monte** au fil des semaines : la neige tombe un peu à partir du 23 novembre, de plus en plus souvent en décembre, jusqu'à la nuit du 21 décembre, où c'est la **tempête partout**. L'hiver reste à son plus fort tant que le Roi Givre n'est pas vaincu (§11). Après la victoire, il se radoucit jusqu'au 7 janvier.
- **Partout, même hors des biomes enneigés** : la neige tombe plus souvent dans les biomes froids, un peu moins dans les biomes tempérés, beaucoup moins dans les biomes chauds.
- **Chutes de neige et tempêtes** : un tirage a lieu toutes les 5 minutes réelles. Une chute de neige dure 4 à 8 minutes, une tempête 3 à 5 minutes. Pendant ces épisodes, la pluie du jeu s'arrête. Les tempêtes amènent deux fois plus de Givrelins (§8).
- **La neige tient au sol**, jusqu'à 3 couches, autour des joueurs. Elle ne se pose ni sur les demi-dalles basses, ni sur les clôtures, les vitres, les tapis, les cultures, la glace ou les décorations de Noël. Elle fond plus vite dans les biomes doux et jamais dans les biomes enneigés. À partir du 7 janvier, elle fond près des joueurs.
- **Chapeaux de neige** : la neige se pose aussi en petit tas sur les poteaux des clôtures et des murets, en demi-couche sur la marche haute des escaliers, et en couche sur les trappes fermées en haut. Ils se cassent d'un coup, ne donnent rien et fondent avec la neige.

## 3. Les sapins

### Le sapin et ses couleurs

- **Sapin de Noël** et **Petit sapin de Noël**, en vert, bleuté ou blanc. Les recettes sont au §15.
- Ils se cassent à la hache.

### Le décorer

Tape le sapin avec la décoration en main :

- **Boîtes de boules** (rouges, dorées, bleues, argentées, violettes, vertes) : jusqu'à **4 boîtes** par sapin, de couleurs au choix.
- **Guirlande lumineuse** (multicolore ou blanche) : **une** par sapin ; une guirlande de l'autre couleur remplace la première, qui te revient. Elle éclaire autour du sapin.
- **Étoile** : en haut du sapin, elle éclaire fort.
- **Étoile de Noël** : elle se pose comme l'étoile, scintille et lance des étincelles. Elle fait de ce sapin **ton sapin** : c'est là que le Père Noël dépose ton cadeau (§6), et une musique joue tout près pendant la saison (§16). Elle ne s'obtient que dans la case du 24 du calendrier.
- **Neige** : une boule de neige enneige le sapin, une pelle retire la neige. Le sapin blanc ne prend pas de neige.
- **Reprendre les décorations** : accroupi, main vide, tu reprends l'étoile, puis la guirlande, puis la dernière boîte posée.

Un sapin compte comme **décoré** quand il porte une étoile, une guirlande ou au moins deux boîtes de boules. C'est ce qui attire Gourmand (§7)… et les zombies à bonnet (§8).

### Les modes de la guirlande

La **Télécommande de guirlande**, tapée sur un sapin qui porte une guirlande (ou sur une guirlande murale, §12), la fait passer au mode suivant : fixe → clignotante (le mode de départ) → chenillard → scintillante → respiration → éteinte.

## 4. Le calendrier de l'Avent

- **Le calendrier est personnel** : seul son propriétaire l'ouvre ou le casse. Si tu poses plusieurs calendriers, ils partagent ta progression.
- **Une case par jour**, du 1er au 24 décembre. Les cases oubliées se rattrapent jusqu'au 6 janvier : tape le calendrier une fois par case en retard.
- **Les bougies** de la couronne, en haut du calendrier, s'allument une à une les quatre dimanches avant Noël.
- **Grelot**, le lutin, laisse un mot dans chaque case et raconte l'histoire du froid qui arrive. À partir du 21, tant que le Roi Givre n'est pas vaincu, c'est Gourmand qui écrit à sa place.

### Ce qu'il y a dans les cases

Quand une case propose plusieurs choses, une seule est tirée au hasard.

| Jour | Contenu |
|---|---|
| 1 | Un petit sapin de Noël |
| 2 | 3 papillotes, 2 pains d'épices ou 1 chocolat chaud, avec la **Lettre au Père Noël** (§6) |
| 3, 10, 17, 22 | Une boîte de boules d'une couleur au hasard |
| 4 | 8 flèches — défi : bats 3 zombies à bonnet |
| 5 | 3 feuilles de papier cadeau |
| 6 | La **Lettre au sceau noir** (§10) et 3 papillotes |
| 7 | 16 boules de neige ou 4 blocs de neige |
| 8 | 2 feuilles de papier cadeau — défi : emballe un cadeau pour quelqu'un d'autre |
| 9 | 2 lanternes ou 3 bougies rouges |
| 11 | 16 flèches, une canne à pêche ou une longue-vue |
| 12 | Une guirlande lumineuse multicolore |
| 13 | Une étoile — défi : décore un sapin (au moins une boîte de boules, la guirlande et une étoile) |
| 14 | Une couronne de Noël ou un bonhomme de neige |
| 15 | 2 chocolats chauds ou 4 papillotes |
| 16 | 3 émeraudes, 4 lingots de fer ou 2 lingots d'or |
| 18 | 4 pommes ou 8 baies sucrées |
| 19 | Le **Pisteur de yéti** et 4 morues cuites — défi : approche-toi à moins de 8 blocs d'un yéti |
| 20 | Une **Torche de combat** et 2 **Fioles ardentes** |
| 21 | Le **Cœur de givre** (§11) |
| 23 | Une bûche de Noël ou 4 pains d'épices |
| 24 | L'**Étoile de Noël** et 3 papillotes |

- **Défis** : un défi réussi rapporte un bonus de 2 émeraudes et 3 papillotes. Les défis restent ouverts jusqu'au 24.
- **Calendrier complet** : les 24 cases ouvertes rapportent le **Disque de Noël**.

### Farfouille, le cousin farceur

Un jour, **Farfouille** chipe la friandise d'une case (le 9, 10, 11, 14, 15 ou 16), surgit à 5 blocs de toi et s'enfuit aussitôt.

- **Un seul coup** l'attrape : il te rend la case, en double.
- S'il s'éloigne à plus de 24 blocs ou tient 2 minutes, il s'échappe. Il revient 2 jours plus tard pour une nouvelle chance.
- S'il s'échappe encore, Grelot te rend la case 2 jours après.

Hors du calendrier, Farfouille peut aussi venir chiper des papillotes (§8).

## 5. Les cadeaux et la chaussette

### Emballer un cadeau

- Utilise un **papier cadeau** (rouge, vert, doré ou bleu) : une fenêtre s'ouvre, aux couleurs et au motif du papier que tu tiens.
- Choisis le destinataire : un joueur déjà venu dans le monde, ou **tout le monde**. Un cadeau pour tout le monde n'existe qu'en un exemplaire : le premier qui l'ouvre le garde. Pour gâter chacun, emballe un paquet par joueur.
- Choisis ce que tu fêtes : **Noël** (par défaut) ou **un anniversaire**.
- Mets-y jusqu'à **3 piles** de ton inventaire, et un petit mot de 120 caractères au plus.
- Le cadeau, de la couleur du papier, se pose sur un bloc et affiche « Pour …, de … » (ou « Bon anniversaire … ! »). Un cadeau ne se pose jamais à la place d'un autre.

### L'ouvrir

- **Avant le 25 décembre**, un cadeau de Noël ne s'ouvre pas : tape-le pour le secouer et deviner son contenu. Il dit si ça sent bon (de la nourriture), si c'est un outil, si c'est lourd (64 objets ou plus) ou léger (un seul objet).
- **À partir du 25**, il s'ouvre d'un coup : le contenu sort, et le mot s'affiche dans le chat. Un cadeau de Noël emballé entre le 25 décembre et le 6 janvier s'ouvre tout de suite.
- **Un cadeau d'anniversaire** s'ouvre tout de suite, même pendant l'Avent.
- **L'expéditeur** reprend son cadeau, toujours emballé, d'un coup en restant accroupi.
- Pour défaire ton propre paquet, tiens-le en main et utilise-le dans le vide (pas sur un bloc, où il se pose) : sa fenêtre montre pour qui il est et ce qu'il contient ; le bouton **Défaire le paquet** te rend tes objets et ta feuille de papier.
- Attention : les **zombies à bonnet** volent les cadeaux posés (§8). Tue le voleur pour récupérer le paquet, toujours fermé ; sinon, Grelot le rapporte le lendemain (un vrai jour, pas un jour du jeu).

Trois façons d'offrir : sous un sapin, dans la chaussette du destinataire, ou par colis avec l'add-on Coriom Mail (§17).

### La chaussette de Noël

- Chaque joueur a **une chaussette** : c'est la dernière qu'il a accrochée qui compte.
- Elle accepte les cadeaux de Noël pour son propriétaire ou pour tout le monde. Elle refuse les cadeaux d'anniversaire : ceux-là s'offrent de la main à la main.
- **À partir du 25 décembre**, elle se remplit une fois de 3 papillotes et d'une carotte dorée. On la vide à partir du 25.

## 6. La lettre au Père Noël et son passage

### Écrire sa lettre

- La **Lettre au Père Noël** se trouve dans la case du 2 du calendrier.
- Écris jusqu'à 400 caractères, puis choisis **un souhait** dans la liste :
  - un trident Loyauté I et Solidité I ;
  - une canne à pêche Chance de la mer III et Appât III ;
  - une carapace de tortue Apnée III ;
  - un disque du jeu et des friandises ;
  - une épée en diamant Tranchant II ;
  - une pioche en diamant Toucher de soie et Efficacité III ;
  - un arc Flamme et 32 flèches ;
  - un totem d'immortalité ;
  - un livre Raccommodage ;
  - des patins à glace ;
  - une boule à neige et des friandises ;
  - un traîneau ;
  - un pull de Noël, son bonnet assorti et des friandises ;
  - une surprise : un bloc de diamant, le Disque de l'Étoile avec des friandises, un panier très garni (friandises, papillotes gelées et un cristal de givre éternel pour tes compagnons) ou l'œuf du **renne de la nuit étoilée**.
- La lettre s'ouvre comme une **carte de vœux**, avec du houx et une étoile dorée. Une fois validée, elle devient la **Lettre au Père Noël cachetée**.

### L'envoyer

- Tape un **feu de camp allumé** (normal ou des âmes) avec la lettre cachetée : elle s'envole dans la fumée. Avec l'add-on Coriom Mail, tu peux aussi la poster dans une boîte aux lettres.
- La réponse du Père Noël arrive 2 jours plus tard : par la poste si Coriom Mail est installé, sinon dans ta chaussette à partir du 25.

### Le passage du Père Noël

- Il passe la nuit du 24 au 25 décembre : à la **première nuit de jeu à partir de 18 h le 24**, ou dès minuit le 25. Un joueur absent le voit passer à sa première venue, jusqu'au 6 janvier.
- Cette heure est celle du fuseau réglé par un opérateur (§18). Sans réglage, il passe à partir de 22 h UTC le 24 : 23 h à Paris, 17 h à New York, 14 h à Los Angeles.
- S'il était passé trop tôt dans la journée du 24 avec une version plus ancienne, il repasse une fois le soir. Le cadeau déjà déposé reste le tien ; il n'en laisse pas un deuxième.
- Son traîneau tiré par six rennes vole au-dessus de toi pendant 24 secondes. Les joueurs proches les uns des autres partagent le même traîneau.
- Il dépose ton cadeau, par ordre de préférence :
  1. sous **ton sapin**, celui qui porte ton Étoile de Noël ;
  2. sous le sapin décoré le plus proche de ton lit, à 96 blocs au plus ;
  3. dans ta chaussette ;
  4. sous le sapin décoré le plus proche du point d'apparition du monde, à 96 blocs au plus.

  Ici, un sapin décoré porte au moins une boîte de boules, la guirlande et une étoile. Sans aucun de ces endroits, il repart sans rien laisser.
- Sans lettre cachetée, tu reçois quand même un petit cadeau surprise.
- **Revoir le passage** : du 25 décembre au 6 janvier, `/coriom_christmas:santa` fait repasser le traîneau au-dessus de toi, sans cadeau, au plus une fois par minute. Tous les joueurs peuvent l'utiliser.

### Le Nouvel An

- Le **31 décembre**, le chat annonce minuit à 23 h 50, 23 h 55 et 23 h 59, puis compte les dix dernières secondes. Sors à ciel ouvert et lève les yeux.
- **À minuit**, un feu d'artifice éclate devant toi pendant près d'une minute : boules, flocons, étoiles, saules dorés, et la nouvelle année écrite en lumière dans le bouquet final. Les joueurs proches les uns des autres voient le même. Il ne blesse personne et n'abîme rien.
- C'est un moment à ne pas manquer : le feu d'artifice ne se rejoue pas pour ceux qui n'étaient pas là.
- **Les vœux** : un lutin te souhaite la bonne année dans le chat après le bouquet. Avec Coriom Mail, chaque joueur reçoit aussi une carte de vœux le 1er janvier, ou à sa première venue jusqu'au 6. C'est Grelot qui t'écrit si le Roi Givre a été vaincu cet hiver, sinon Gourmand.
- Minuit est celui du fuseau réglé par un opérateur (§18). Sans réglage, c'est minuit UTC : 1 h du matin en France.

## 7. Gourmand, le lutin marchand

- **Ses visites** : du 3 décembre au 6 janvier, il te rend visite un soir sur deux au plus : le premier soir où tu joues, 2 jours après sa dernière visite. Il arrive entre le crépuscule et minuit, près du sapin décoré le plus proche, sinon près de toi, et repart à l'aube.
- À son arrivée, il te dit bonsoir et où il est : juste à côté de toi, au pied du sapin, ou à tant de blocs dans telle direction (nord, nord-est…).
- On ne peut pas le blesser. Il ne bouge pas. On entend sa musique en approchant.
- **Il échange contre des papillotes**, par la fenêtre d'échange du jeu, sans limite.

| Toujours | Prix (papillotes) |
|---|---|
| Étoile | 40 |
| Chocolat chaud | 4 |
| 2 pains d'épices | 4 |
| Torche de combat | 15 |
| 2 fioles ardentes | 20 |
| Couronne de Noël | 10 |
| Il te reprend 1 papillote gelée contre 8 papillotes | — |

| Tirés au hasard à chaque visite | Prix |
|---|---|
| 2 boîtes de boules | 24 chacune |
| 2 lots de 3 papiers cadeau | 6 le lot |
| Une guirlande, multicolore ou blanche | 20 |
| Un pull de Noël | 30 |
| Un bonnet | 30 |
| Une écharpe | 20 |

- **Une visite sur 3**, il propose en plus un objet rare : Traîneau (128), Patins à glace (96), Boule à neige (112), Disque de Gourmand (64) ou Disque de Farfouille (64).
- **Après la victoire sur le Roi Givre**, une visite sur 3, il vend aussi un **Morceau de cœur de givre** pour 40 papillotes, un seul par visite.

## 8. Les créatures

| Créature | Où et quand | Dangereuse ? |
|---|---|---|
| Zombie à bonnet | Dehors, la nuit, du 1er décembre au 6 janvier | Oui, et il pille les sapins |
| Givrelins | La nuit, dehors, pendant l'hiver (23 novembre – 7 janvier), à la place d'autres monstres | Oui, en bande |
| Boule de neige vivante | La nuit, dehors, là où il y a de la neige pendant l'hiver ; toute l'année dans les biomes enneigés | Oui |
| Esprit de neige | Pendant les tempêtes, la nuit | Non, mais il gèle l'eau |
| Yéti | Toute l'année dans les biomes enneigés ; près de tous les joueurs les nuits à partir du 18 décembre | Oui, s'il a faim |
| Renne | Toute l'année, en troupeaux, dans les biomes gelés et les taïgas froides | Non |
| Craft-noisette | Celui que tu fabriques | Non : il garde ton sapin |
| Farfouille | Près d'un joueur qui a des papillotes, à partir du 8 décembre | Non, mais il chipe |
| Gourmand | Les soirs de visite (§7) | Non |

### Zombie à bonnet

- Il apparaît la nuit, comme un zombie, et brûle au soleil. Il porte un pull de Noël et un bonnet au hasard.
- **Il pille les sapins** : il vise le sapin décoré le plus proche, arrache une décoration au hasard ou prend un cadeau posé, puis s'enfuit avec, en évitant les joueurs. Il ne vole que lorsqu'un joueur est dans les parages.
- **Les portes** : il gratte une porte en bois pendant 40 secondes, puis la force. Les portes en fer et en cuivre lui résistent.
- **Le combattre** : les boules de neige le blessent, donc des golems de neige défendent bien un sapin. Si tu le tues, il lâche ce qu'il porte, et un cadeau volé reste fermé. Rien n'est perdu : s'il s'échappe ou meurt autrement (golem, compagnon, soleil), Grelot rapporte le lendemain (un vrai jour, pas un jour du jeu) le paquet à sa place au pied du sapin, la décoration sur le sapin ; à défaut, dans la chaussette, près du lit ou à tes pieds.
- **Butin** : 1 à 3 papillotes, et 5 % de chances d'avoir le pull ou le bonnet qu'il porte.

### Les Givrelins

- **Givrelin de glace** : il se bat au corps à corps et laisse de la neige à ses pieds.
- **Givrelin lanceur** : il garde ses distances et lance des **éclats de givre** qui ralentissent.
- Pendant l'hiver, la nuit, une partie des zombies, zombies momifiés, squelettes, vagabonds, araignées et creepers sont remplacés par **une bande** de Givrelins (ou, là où il y a de la neige, par une boule de neige vivante). Les bandes grandissent et comptent plus de lanceurs au fil de décembre, puis diminuent après la victoire sur le Roi Givre. Il n'y en a jamais sous un toit ni dans les grottes.
- **Leurs faiblesses** : ils fuient les feux de camp et le joueur qui tient une torche de combat. Le feu leur fait deux fois plus mal, ils brûlent au soleil, et la fiole ardente les fait fondre d'un coup.
- **Se protéger** : le manteau de yéti et la papillote gelée empêchent la lenteur de leurs éclats.
- **Butin** : 0 à 2 papillotes, parfois une papillote gelée. Après la première victoire sur le Roi Givre, une bande sur 5 porte un morceau de cœur de givre.

### La boule de neige vivante

- Elle roule sur toi et te ralentit. Elle existe en trois tailles :

| Taille | Vie | Dégâts | Ralentissement |
|---|---|---|---|
| Petite | 4 | 1 | Lenteur I, 2 s |
| Moyenne | 8 | 3 | Lenteur I, 3 s |
| Grosse | 16 | 4, gros recul | Lenteur II, 4 s |

- **Elle grossit** en roulant dans la neige.
- **Elle éclate** : une grosse donne 2 moyennes, une moyenne 2 petites.
- **Le feu** lui fait double dégât, et une boule achevée par le feu fond sans éclater. La fiole ardente la fait fondre d'un coup.
- Le chocolat chaud et la papillote gelée enlèvent la lenteur.
- **Butin** (seulement la petite) : boules de neige, parfois une papillote ou une papillote gelée.

### L'esprit de neige

- Il vient par 2 ou 3 pendant les **tempêtes**, la nuit, et part quand la tempête finit.
- Il ne frappe jamais et fuit qui court vers lui. Mais qui le frappe est ralenti 4 secondes.
- Il **gèle l'eau** sous lui et pose de la neige derrière lui.
- **L'attraper** : une **fiole vide** en main, bouton « Attraper ». Il devient une **Boule à neige**.
- Le feu le fait fondre, sans butin.
- **Butin** : papillotes, boules de neige, parfois de la glace, de la glace bleue, une papillote gelée, rarement un livre Toucher de soie et, après la première victoire sur le Roi Givre, un morceau de cœur de givre.

### Le yéti

- Un gros singe des neiges qui vit **dans les biomes enneigés**. À partir du 18 décembre, la nuit, il peut aussi descendre près de n'importe quel joueur. Il arrive toujours dans ton dos.
- **Le pister** : il laisse des **empreintes** dans la neige, qui s'effacent au bout de 5 minutes. Dès le 9 décembre, avant que les yétis descendent, des traces d'empreintes traversent parfois la neige près de toi, la nuit. Quand il neige, on ne le voit plus de loin, sauf son souffle de givre. Le **Pisteur de yéti** (§14) indique le biome enneigé le plus proche.
- **Sa jauge de givre** le protège : givré, il ne prend qu'un quart des coups. Le feu, la chaleur (feu de camp, lave, magma, torche tenue en main) et la fiole ardente la font fondre. Mouillé, sa fourrure devient grise : il est plus lent et frappe moins fort. Dans le froid, il se givre de nouveau.
- **Il a faim** : il attaque qui porte de la nourriture près de lui, ou qui le frappe. Au premier coup, il te vole de la nourriture et s'enfuit. Repu, il laisse tout le monde tranquille un moment. Tué, il rend ce qu'il a volé.
- **Le distraire** : jette de la nourriture par terre près de lui. Il la mange et reste calme quelques secondes.
- **Son rugissement** : quand il te repère, il lève les bras, rejette la tête en arrière et rugit, gueule grande ouverte.
- **Ses attaques** : il lance des boules de neige qui ralentissent et, parfois, un bloc de glace qui fait mal : il rugit juste avant, c'est le moment de t'écarter. De près, son souffle pose de la poudreuse à tes pieds.
- **Son antre** : un dôme de glace et de neige, avec l'entrée au sud et un coffre au fond, où il range ce qu'il vole. Chacun peut reprendre ce qui s'y trouve. Le jour, s'il n'y a personne autour, il y dort.
- **L'apprivoiser** : donne-lui à la main **5 repas de suite** sans le frapper : morue ou saumon cuits, baies sucrées, baies lumineuses, papillote ou papillote gelée. Après le 5e, il s'endort et se réveille ton compagnon. Apprivoisé, il te suit, te défend et attaque les monstres.
- **Butin** : 1 à 3 **fourrures de yéti**, parfois une **griffe de yéti** ou une papillote gelée. Avec elles, tu fabriques le manteau et les crampons de yéti (§14).

### Le renne

- Paisible, un brin de houx au front, il vit en troupeaux de 2 à 4 dans les biomes gelés et les taïgas froides. Il piaffe de temps en temps, et quand on l'apprivoise, le selle ou l'attelle.
- **L'apprivoiser** : avec des **pommes**, une chance sur 3 par pomme. Il se mène en laisse.
- **Le renne de la nuit étoilée** : bleu nuit semé d'étoiles d'or, bois et collier dorés. On ne le trouve jamais dans la nature : son œuf vient de la surprise de la lettre au Père Noël. Il naît déjà apprivoisé par celui qui pose l'œuf.
- **Le monter** : tape un renne apprivoisé avec une **selle** du jeu (bouton « Seller »), puis monte dessus. Il se dirige comme un cheval et franchit une marche d'un bloc. Pour descendre, accroupis-toi. Des **cisailles** lui retirent la selle.
- **Butin** : 0 à 2 cuirs, et sa selle s'il en portait une.

### Le traîneau

- Il se pose comme une barque et se casse en quelques coups.
- **5 places** : le cocher devant, qui dirige, et deux banquettes de deux derrière. Pour descendre, accroupis-toi.
- **Atteler** : viens avec un renne apprivoisé en laisse et tape le traîneau (bouton « Atteler ») : il porte alors une bricole à grelots. On attelle les rennes un par un, **6 au plus**. Accroupi, « Dételer » les rend en laisse.
- **La vitesse** : il ne bouge pas avec moins de 2 rennes, puis va plus vite à chaque renne ajouté, et encore plus vite sur la neige et la glace.
- La nuit, ses lanternes éclairent et ses grelots tintent quand il avance.
- Un renne attelé ne se monte pas ; dételé, il redevient une monture.

### Le Craft-noisette

- Un soldat de bois qui **garde ton sapin**. Fabrique-le (§15), puis pose-le à 8 blocs au plus d'un sapin de Noël, 2 au plus par sapin.
- **Remonter** : tape-le (bouton « Remonter ») pour qu'il monte la garde **une heure** de temps réel. Il attaque alors les monstres qui approchent, puis s'arrête et attend qu'on le remonte.
- **Donner des baies** : 4 baies sucrées donnent 1 papillote, au plus 3 par jour et par soldat.
- **Réparer** : à bout de vie, il tombe cassé. Un lingot de fer le répare (bouton « Réparer ») ; il faut ensuite le remonter.
- Il ne riposte jamais contre un joueur.

### Farfouille hors du calendrier

À partir du 8 décembre, au plus 2 fois par joueur et par saison, Farfouille peut surgir près d'un joueur qui a des papillotes, jamais pendant un combat. Il en chipe jusqu'à 3 et s'enfuit. Attrapé d'un coup, il te les rend **en double** ; s'il s'échappe, elles sont perdues.

## 9. Les compagnons

### Le petit yéti

- **Le trouver** : une fois par joueur et par saison, à partir du 8 décembre, s'il y a un antre de yéti assez près, un **petit yéti perdu** peut apparaître près de toi. On ne peut pas le blesser. Il suit qui tient une **boule de neige** : ramène-le près de son antre.
- **La récompense** : 2 papillotes gelées, et les yétis te laissent tranquille pour la saison, tant que tu ne les frappes pas.
- **Le lendemain** (un vrai jour, pas un jour du jeu), le petit revient vers toi et devient ton compagnon pour toujours.
- **Son bouton** :
  - « Habiller » avec une écharpe ou un bonnet en main ;
  - « Déshabiller », accroupi et main vide ;
  - sinon « Jouer » : une bataille de boules de neige sans dégâts, une boule de neige à te rapporter, ou un mini bonhomme de neige posé sur la neige.
- **Ses pouvoirs** :
  - il lance des boules de neige sur les monstres et les ralentit ; au chaud (désert, savane, badlands, Nether), il est moins fort ;
  - **son armée de soldats de neige** : quand un monstre approche à sa vue ou qu'un monstre vous blesse, il fait sortir du sol 3 soldats de neige qui bombardent le monstre pendant 10 secondes. Les monstres les ignorent et rien ne les blesse ;
  - il rapporte les boules de neige que tu lances, éternue des flocons et pose parfois un **mini bonhomme de neige** ;
  - il flaire les zombies voleurs et les antres de yéti, et grogne dans leur direction.
- **Son nom** : *Petit yéti* au-dessus de ses cœurs, tant que tu ne lui en donnes pas un avec une étiquette.
- **Le nourrir** : une papillote rend 2 cœurs, un cabillaud ou un saumon cru 4 cœurs, et une papillote gelée donne un **BOOST** : toute sa vie, et plus aucun effet néfaste pendant 5 minutes. La **Gamelle de glace** garde jusqu'à 8 portions : blessé, il y mange tout seul.
- **S'il tombe**, il revient le lendemain (un vrai jour, pas un jour du jeu), avec son nom, près de ton lit.

### La mini liche

- **L'obtenir** : à chaque victoire sur le Roi Givre, il y a une petite chance (5 %, qui augmente à chaque victoire sans elle) qu'une mini liche s'échappe de son cœur. Elle est tirée aux dés entre les joueurs du combat qui n'en ont pas encore. Le gagnant reçoit le **Cœur de la mini liche** : utilisé sur un bloc, il la fait naître, apprivoisée.
- **Son bouton « Tournoyer »** : elle tournoie tout de suite ou, si un monstre est plus loin, fait jaillir un pic de glace sous lui.
- **Ses pouvoirs**, contre les monstres seulement :
  - **mini tournoiement** : quand un monstre est tout près, elle tournoie et frappe tous ceux qui l'entourent ;
  - **mini pics de glace** : un pic jaillit sous le monstre le plus proche, jusqu'à 10 blocs ;
  - ses coups ralentissent ; au chaud (désert, savane, badlands, Nether), elle frappe deux fois moins fort et ne ralentit plus.
- **Glace et Ombre** : son pic de glace ralentit les monstres et lui rend un peu de vie. À la chaleur ou en plein jour, elle est affaiblie ; au froid ou dans le noir, elle se soigne doucement. Son nom, *Mini liche*, s'affiche au-dessus de ses cœurs tant que tu ne lui en donnes pas un.
- La nuit, des flocons tombent derrière elle.
- **La nourrir** : une chair de zombie rend 2 cœurs, un os 4 cœurs, et un cristal de givre éternel donne un **BOOST** : toute sa vie, et plus aucun effet néfaste pendant 5 minutes. Ni les chutes ni le froid ne la blessent.
- **Si elle tombe**, elle revient le lendemain (un vrai jour, pas un jour du jeu), avec son nom, près de ton lit.

### Rester ou suivre

Avec l'add-on Coriom Companions, le petit yéti et la mini liche rejoignent le **Petdex**, où tu leur dis de rester ou de suivre ; il montre les deux éléments de la mini liche (§17).

## 10. Le Père Fouettard (6 décembre)

- **Le faire venir** : la case du 6 du calendrier donne la **Lettre au sceau noir**. Brise-la (utilise-la) **la nuit**, dans le monde normal : le chat annonce son arrivée, et il apparaît 15 secondes plus tard près de toi.
- **Qui combat** : tous les joueurs proches. Plus vous êtes nombreux, plus il a de vie.
- **Son point faible** : un coup **dans le dos** (dans sa hotte) fait double dégât. À plusieurs, l'un l'occupe pendant que l'autre frappe la hotte. Seul, passe derrière lui quand il reste bras baissé après un coup de martinet raté.
- **Ses attaques**, annoncées à l'écran :
  - **« Coup de martinet ! »** : il lève le bras une seconde, puis frappe devant lui. Recule pour l'éviter. S'il te touche, il **vole une pile** de ton inventaire (jamais ton armure ni l'objet en main ; trois piles au plus par joueur) et la met dans sa hotte.
  - **« Lancer de charbon ! »** : sur le joueur le plus éloigné ; l'écran noircit un instant. Le bouclier le pare.
  - **« Vent de suie ! »** : il inspire, puis souffle tout autour de lui : à moins de 6 blocs, tu es aveuglé et repoussé, même dans son dos. Un **chocolat chaud** enlève l'aveuglement.
- **Sa rage**, à 60 % de sa vie (« Le Père Fouettard est furieux ! ») : il va plus vite, frappe deux fois de suite et souffle bien plus souvent.
- Il ne casse aucun bloc. Si personne n'est à sa portée, il se téléporte près de celui qui l'a appelé.
- **Victoire** : on ne le tue pas. Vaincu, il laisse sa **Hotte du Père Fouettard** et disparaît.
  - Chacun y reprend ce qu'il avait perdu.
  - Chaque joueur présent reçoit le cadeau de Saint-Nicolas : un pain d'épices et un chocolat chaud, une fois par an.
  - Deux objets rares, une chance sur 5 chacun, se disputent aux dés : le **Martinet** et le **Disque du Père Fouettard**.
- **Défaite** : à l'aube, ou si tous les joueurs meurent, il part et pose sa hotte loin de là ; le chat donne la distance et la direction. Elle reste 2 jours et rend les objets volés, sans le cadeau de Saint-Nicolas.

## 11. Le Roi Givre

### Le réveiller

- Pose le **Cœur de givre** **la nuit**, **sur de la neige à ciel ouvert**, dans le monde normal, **du 21 décembre au 6 janvier**. Le premier cœur est dans la case du 21 du calendrier.
- Le sol semble s'effondrer : au bout de 4 secondes, les joueurs proches tombent, sans dégâts, dans la **Prison de glace**. Personne ne peut rejoindre le combat en cours de route.
- Pendant le combat, chacun garde son inventaire et la nuit s'arrête pour tout le monde.
- **Grelot** est enfermé dans une cage au-dessus de la salle. Il donne des indices tout au long du combat.

### Les vies

- Selon le nombre de joueurs, chacun a de 3 à 8 vies.
- En mourant, tu deviens un **fantôme** pendant 20 secondes, puis tu reviens à l'endroit sûr le plus proche de ton fantôme : déplace-le pour choisir où tu reviens.
- Sans plus de vies, tu restes fantôme jusqu'à la fin. Quand plus personne n'a de vie, c'est la défaite.

### Phase 1 : rallumer les lanternes

- Le roi dort dans la glace : on ne peut pas le blesser.
- **Rallume les lanternes de glace** : tiens une torche, une torche des âmes, une torche de combat, un briquet ou une boule de feu tout près pendant 3 secondes. Une flèche enflammée ou la vapeur d'une fiole ardente l'allume d'un coup.
- Quand toutes sont allumées, la glace du roi fond en une minute.
- **Les esprits de neige** dérivent vers les lanternes et les éteignent : arrête-les par le feu, une arme ou une fiole vide.
- **Des renforts** arrivent régulièrement : Givrelins et boules de neige vivantes.

### Phase 2 : l'armure et la lumière

- **Dans l'ombre, son armure ne craint rien.** Il ne prend de dégâts que près d'une lanterne allumée : attire-le près d'elle.
- Chaque fois que sa vie baisse d'une part, il éteint la lanterne allumée la plus proche, qu'on ne peut plus rallumer, et appelle des renforts. À la dernière lanterne, il perd son armure.
- **Ses attaques** :
  - **coup de hache** sur le joueur qu'il vise : gros dégâts et lenteur ; parfois, ce joueur est pris une seconde dans la glace, et les autres peuvent la casser pour le libérer plus tôt ;
  - **hache tournoyante** : un court signal, puis deux coups tout autour de lui ;
  - **pics de glace** : des fissures et un cercle de flammes bleues annoncent l'endroit, de préférence sous un autre joueur que celui qu'il vise. Sors du cercle.
- **Le bouclier** : accroupi face à lui, un bouclier ou le pavois de givre pare le coup de hache et la hache tournoyante, pas les pics de glace.
- **Le provoquer** : il vise toujours le joueur le plus proche. Frappe-le avec la torche de combat ou touche-le d'une flèche enflammée pour qu'il te vise à la place.

### Phase 3 : la liche et son cœur

- Sans armure, il montre son vrai visage : une liche, dont le **cœur bat dans une cage de côtes**. Côtes fermées, rien ne la blesse.
- **Son souffle** : elle s'arrête, grogne, un anneau de givre se forme devant sa bouche et un cône bleu se dessine au sol. **Sors du cône** : son souffle fait des dégâts et ralentit fort. Ne compte pas sur ton bouclier : si tu restes en garde dans le cône, la glace te prend et le givre bloque ton bouclier un moment. Tes amis peuvent casser la glace pour te libérer.
- **Juste après**, sa cage s'ouvre quelques secondes : frappe **son cœur**, de face, ou tire-lui une flèche dedans.
- Les renforts continuent d'arriver.
- **Éclats de chaleur** : un Givrelin ou une boule de neige vivante tué pendant le combat laisse parfois un éclat de chaleur. Ramasse-le pour regagner de la vie.

### La victoire

- Son cœur se brise. Chaque joueur du combat reçoit **3 papillotes gelées** et **1 cristal de givre éternel**.
- **Les butins rares** se disputent aux dés entre les joueurs :

| Butin | Mode normal | Mode difficile |
|---|---|---|
| Hache de givre | 20 % | 50 % |
| Couronne de givre | 40 % | 75 % |
| Pavois de givre | — | 60 % |
| Disque du Roi Givre | 20 % | 20 % |
| Mini liche (§9) | 5 %, plus à chaque victoire sans elle | idem |

- La cage tombe : **Grelot, libéré**, offre à chacun un cadeau qui contient un **Morceau de cœur de givre**.
- Un tourbillon de neige ramène tout le monde à la surface. L'hiver se radoucit et les bandes de Givrelins diminuent.

### La défaite

« Le Roi Givre se rendort… » : chacun remonte et le cœur revient à celui qui l'a posé.

### La revanche et le mode difficile

- **4 Morceaux de cœur de givre** à l'établi refont un Cœur de givre. Les morceaux ne se trouvent qu'après la première victoire de la saison : dans le cadeau de Grelot, sur certains Givrelins et petites boules de neige vivantes, plus rarement sur les esprits de neige, ou chez Gourmand. Ils fondent hors saison (du 7 janvier au 30 novembre) ; le cœur, lui, ne fond jamais.
- **Après une première victoire dans l'hiver**, sur ce monde, poser un Cœur de givre ouvre une fenêtre : **Normal** ou **Difficile**. Le combat commence quand tu choisis. Ferme la fenêtre : rien ne se passe et tu gardes ton cœur. Avant cette victoire, le combat est toujours en mode normal.
- En **mode difficile** :
  - il a une fois et demie plus de vie, ses pics visent deux joueurs et son souffle aveugle ;
  - **phase 1** : les esprits sont plus nombreux et plus rapides, et une lanterne allumée finit par se couvrir de givre, plus tard si vous êtes trois ou moins. Quand elle craque, ravive-la avec du feu ;
  - **phase 2, le pavois de givre** : de face, il arrête tous les coups, même près d'une lanterne, et ralentit qui le frappe au corps à corps. Frappe-le de côté ou de dos. Le feu passe quand même : un joueur garde son attention avec la torche de combat pendant que les autres le contournent ;
  - **phase 3, la grotte s'effondre** : quand il ne reste à la liche que la moitié de sa vie de départ dans cette phase, Grelot crie « La grotte ne tiendra pas ! » et il reste **2 minutes 30**. Des stalactites tombent sur les joueurs (leur ombre grandit au sol avant). Au bout d'une minute, puis de 1 minute 30, le bord du sol s'écroule : il craque et luit pendant 6 secondes avant, éloigne-toi des murs. Tomber dans le vide coûte une vie. À la fin des 2 minutes 30, c'est la défaite. Après un coup, la liche ne sent presque pas ceux qui suivent dans la demi-seconde : au cœur, l'arme la plus forte compte plus que le nombre.

## 12. Le décor

- **Couronne de Noël** : elle s'accroche au mur ou sur une porte. Sur une porte, elle se centre sur les deux blocs, s'efface quand la porte s'ouvre et revient quand elle se ferme.
- **Bonhomme de neige** : deux blocs de haut, avec une écharpe rouge.
  - Tape-le avec un **colorant** pour changer la couleur de l'écharpe, avec un **bonnet** pour remplacer son haut-de-forme, ou avec une **écharpe à motif** pour la lui mettre. Il te rend ce qu'il portait.
  - Avec un balai de l'add-on d'Halloween de Coriom Studio, s'il est installé, il le tient à la main.
  - Accroupi, main vide, tu reprends ce que tu lui as donné. Cassé, il rend tout ce qu'il portait.
  - Une fiole ardente le fait fondre.
- **Guirlande murale** : utilise une guirlande lumineuse contre le **côté** d'un bloc (pas contre un sapin). Elle prend la case visée et ses deux voisines, en un seul feston sur trois blocs ; si le mur est plus court ou qu'une case est prise, elle tient sur deux blocs, ou sur un. Des guirlandes posées côte à côte s'enchaînent. Casser l'un de ses blocs retire toute la guirlande et te la rend. La télécommande change le mode de toute la guirlande d'un coup.
- **Boule à neige** : tapée, ses flocons tombent avec un tintement.
- **Bûche de Noël** : se mange en 8 parts (§13).
- **Galette des rois** : se mange en 6 parts. **Posée en janvier**, elle cache une fève : qui la trouve reçoit la **Couronne en carton**, et le chat annonce « … est le roi ! ». Hors de janvier, pas de fève. Cassée, elle ne se rend entière que si personne n'y a touché.

## 13. Les friandises

| Friandise | Effet |
|---|---|
| Papillote | 1 cuisse, et une blague dans le chat. C'est aussi la monnaie de Gourmand |
| Papillote gelée | 2 cuisses ; pendant 2 minutes, plus de lenteur ni de gel de la poudreuse |
| Pain d'épices | Vitesse I pendant 10 secondes |
| Chocolat chaud | Régénération I pendant 6 secondes ; enlève la lenteur et l'aveuglement ; le bol te revient |
| Bûche de Noël | Un bloc à poser : 8 parts de 2 cuisses |
| Galette des rois | Un bloc à poser : 6 parts de 2 cuisses, et une fève en janvier |

La papillote, la papillote gelée, le pain d'épices et le chocolat chaud se mangent même quand on n'a pas faim. Le pain d'épices remplit 2 cuisses de la barre de faim, le chocolat chaud 3.

## 14. L'équipement

### Contre le froid

- **Torche de combat** : une arme qui met le feu à tout ce qu'elle frappe, joueurs compris, et qui éclaire quand on la tient. Elle fait fuir les Givrelins et fait fondre le givre du yéti.
- **Fiole ardente** : elle se lance. Autour de l'impact, la neige fond, la glace devient de l'eau, la glace compactée devient de la glace et la glace bleue de la glace compactée. Elle fait fondre d'un coup les Givrelins, les esprits de neige et les boules de neige vivantes (sans butin), ainsi que les bonshommes de neige. Elle ne met pas le feu.
- **Manteau de yéti** (plastron) : il protège de la lenteur des éclats de givre et des boules de neige du yéti, et du gel de la poudreuse.
- **Crampons de yéti** (bottes) : plus rapides sur la neige et la glace, et la poudreuse durcit sous tes pieds.
- **Patins à glace** (bottes) : très rapides sur la glace, très lents partout ailleurs.
- **Pisteur de yéti** : utilise-le dans le monde normal pour connaître la direction et la distance du biome enneigé le plus proche.

### Les vêtements de Noël

Ils se portent pour le plaisir, sans protéger : **6 pulls de Noël** (au sapin, au renne, aux flocons, au bonhomme de neige, au pain d'épices, au paquet cadeau), **6 bonnets** (de Noël, de lutin, à flocons, rayé, renne, bleu ciel) et **6 écharpes** (rayée rouge et blanc, rayée vert et rouge, rayée bleu et blanc, multicolore, écossaise, de lutin). On les trouve chez Gourmand ; les pulls et les bonnets aussi sur les zombies à bonnet et dans la lettre au Père Noël.

### Les trésors du Roi Givre

- **Cristal de givre éternel** : à l'enclume, il répare la hache, la couronne et le pavois de givre. Il soigne entièrement la mini liche. À l'établi, il donne 8 glaces éternelles ou 8 flèches de lenteur.
- **Glace éternelle** : une glace qui ne fond jamais, glisse comme la glace et éclaire un peu.
- **Hache de givre** : une hache puissante et solide. Maintiens « utiliser » pour la charger ; chargée, son prochain coup **gèle** la créature touchée dans un bloc de glace, de 3 à 5 secondes (jamais un joueur). Frapper la glace la brise et blesse durement la créature prisonnière : le coup chargé et le bris suffisent à tuer un zombie. La hache se recharge ensuite 8 secondes.
- **Couronne de givre** (casque) : elle enlève toute lenteur, protège du gel de la poudreuse et de la prise dans la glace, et éclaire autour de toi.
- **Pavois de givre** (bouclier, dans une main comme dans l'autre, et vu comme un bouclier à la première personne) : accroupi, il bloque les coups, les projectiles et les explosions venus de devant. Qui le frappe pendant que tu bloques est ralenti.
- **Martinet** (trophée du Père Fouettard) : une arme légère au gros recul.

## 15. Toutes les recettes

Dans les grilles ci-dessous, chaque lettre est un ingrédient (légende en dessous) et `·` une case vide. Les recettes « en vrac » se posent n'importe où dans la grille. Toutes se font à l'établi, sauf la galette des rois, qui cuit.

### Sapins et décorations

**Sapin de Noël** (1)
```
· F ·
F F F
F B F
```
F = feuilles d'épicéa · B = bûche d'épicéa

**Petit sapin de Noël** (1)
```
· F ·
F F F
· B ·
```
F = feuilles d'épicéa · B = bûche d'épicéa

**Sapin bleuté ou blanc** (1), en vrac : un sapin (grand ou petit) + un colorant bleu clair (bleuté) ou blanc (blanc).

**Boîte de boules** (1), en vrac : 2 blocs de verre + une pépite d'or + un colorant : rouge (rouges), jaune (dorées), bleu (bleues), gris clair (argentées), violet (violettes) ou vert (vertes).

**Guirlande lumineuse multicolore** (1)
```
S S S
B B B
```
S = ficelle · B = baies lumineuses

**Guirlande lumineuse blanche** (1)
```
S S S
B B B
· W ·
```
S = ficelle · B = baies lumineuses · W = colorant blanc

**Télécommande de guirlande** (1)
```
R
B
I
```
R = poudre de redstone · B = bouton en pierre · I = lingot de fer

**Étoile** (1)
```
· O ·
O B O
· O ·
```
O = lingot d'or · B = baies lumineuses

**Couronne de Noël** (1)
```
F F F
F · F
F R F
```
F = feuilles d'épicéa · R = baies sucrées

**Bonhomme de neige** (1)
```
C
N
N
```
C = carotte · N = bloc de neige

**Chaussette de Noël** (1)
```
B B
L ·
L L
```
B = laine blanche · L = laine rouge

**Calendrier de l'Avent** (1)
```
P P P
P C P
P P P
```
P = papier · C = coffre

**Craft-noisette** (1)
```
· N ·
R B F
G L G
```
N = laine noire · R = colorant rouge · B = bûche (n'importe quel bois) · F = lingot de fer · G = pépite d'or · L = lapis-lazuli

### Cadeaux

**Papier cadeau** (3)
```
P P P
· D ·
```
P = papier · D = colorant rouge (rouge), vert (vert), jaune (doré) ou bleu (bleu)

### Friandises

**Papillotes** (4), en vrac : fèves de cacao + sucre + papier.

**Pains d'épices** (4), tient dans la grille 2 × 2 de l'inventaire : blé et sucre en haut, fiole de miel en bas à gauche. La fiole vide te revient.

**Chocolat chaud** (1), tient dans la grille 2 × 2 de l'inventaire : fèves de cacao et sucre en haut, seau de lait et bol en bas. Le seau vide te revient.

**Bûche de Noël** (1)
```
L L L
S O S
B C B
```
L = seau de lait · S = sucre · O = œuf · B = blé · C = fèves de cacao

Les trois seaux vides te reviennent.

**Galette des rois crue** (1)
```
B B B
S O S
B L B
```
B = blé · S = sucre · O = œuf · L = seau de lait

Le seau vide te revient.

**Galette des rois** : cuis la galette crue au four, au fumoir ou sur un feu de camp (normal ou des âmes).

### Équipement

**Torche de combat** (1)
```
C
W
S
```
C = charbon ou charbon de bois · W = laine rouge · S = bâton

**Fioles ardentes** (3), en vrac : 3 fioles vides + charbon de bois + poudre de redstone.

**Manteau de yéti** (1)
```
F · F
F F F
```
F = fourrure de yéti

**Crampons de yéti** (1), en vrac : bottes en cuir + griffe de yéti.

### Le froid et le Roi Givre

**Cœur de givre** (1), en vrac : 4 morceaux de cœur de givre.

**Glace éternelle** (8)
```
G G G
G C G
G G G
```
G = glace bleue · C = cristal de givre éternel

**Flèches de lenteur** (8)
```
F F F
F C F
F F F
```
F = flèche · C = cristal de givre éternel

### Compagnons

**Gamelle de glace** (1)
```
I · I
· I ·
```
I = glace compactée

**Igloo** (1)
```
· N ·
N G N
N N N
```
N = bloc de neige · G = glace compactée ou briques de neige

**Couchage de neige** (1)
```
N L N
```
N = bloc de neige · L = laine blanche

### Ce qui ne se fabrique pas

| Objet | Où le trouver |
|---|---|
| Étoile de Noël | Case du 24 |
| Lettre au Père Noël | Case du 2 |
| Lettre au sceau noir | Case du 6 |
| Pisteur de yéti | Case du 19 |
| Papillote gelée | Givrelins, esprits de neige, boules de neige vivantes, yéti ; victoire sur le Roi Givre ; petit yéti ramené |
| Fourrure et griffe de yéti | Yéti |
| Pulls, bonnets, écharpes | Gourmand ; zombies à bonnet et lettre au Père Noël (pulls et bonnets) |
| Patins à glace, Traîneau | Gourmand (objet rare) ; lettre au Père Noël |
| Boule à neige | Gourmand (objet rare) ; un esprit de neige attrapé ; lettre au Père Noël |
| Morceau de cœur de givre | Après la première victoire sur le Roi Givre : cadeau de Grelot, Givrelins, petites boules de neige vivantes, esprits de neige, Gourmand |
| Couronne en carton | La fève de la galette, en janvier |
| Cristal de givre éternel, Hache, Couronne et Pavois de givre, Cœur de la mini liche | Victoire sur le Roi Givre |
| Martinet | Victoire sur le Père Fouettard |
| Disques | Voir §16 |

## 16. La musique et les disques

- **La musique des sapins** joue près d'un sapin qui porte l'**Étoile de Noël**, pendant la saison. Elle s'efface doucement quand on s'éloigne.
- Une seule musique joue à la fois : d'abord celle d'un boss, puis un jukebox proche, la poursuite de Farfouille, la visite de Gourmand, les sapins, et enfin la musique du jeu.

| Disque | Comment l'avoir |
|---|---|
| Disque de Noël | Les 24 cases du calendrier ouvertes |
| Disque de l'Étoile | La surprise de la lettre au Père Noël (1 chance sur 4) |
| Disque du Père Fouettard | Victoire sur le Père Fouettard (1 chance sur 5) |
| Disque du Roi Givre | Victoire sur le Roi Givre (1 chance sur 5) |
| Disque de Gourmand | Gourmand (objet rare) |
| Disque de Farfouille | Gourmand (objet rare) |

**Disputé aux dés** : chaque joueur du combat tire un nombre de 1 à 100, le plus haut l'emporte, et les ex æquo retirent. Le chat affiche les tirages.

## 17. Avec les autres add-ons de Coriom Studio

- **Coriom Mail** :
  - poste ta lettre au Père Noël dans une boîte aux lettres, et reçois sa réponse par la poste ;
  - reçois une lettre du Père Noël au début de la saison, puis une lettre de remerciement après Noël et une carte de vœux le 1er janvier ; à partir de Coriom Mail 1.9.0, elles s'ouvrent en carte de vœux ;
  - une lettre de Saint-Nicolas annonce le Père Fouettard ;
  - envoie tes cadeaux par colis.
- **Coriom Companions** :
  - le petit yéti et la mini liche rejoignent ton Petdex, où tu leur dis de rester ou de suivre ;
  - l'**Igloo** devient leur niche : pose autour jusqu'à 4 couchages de neige. Un compagnon mis au repos y dort la nuit et joue autour le jour.
- Sans ces add-ons, tout le reste fonctionne : la réponse du Père Noël arrive dans la chaussette, et l'igloo et les couchages sont du décor.

## 18. Commandes

**Pour tous les joueurs** :
- `/coriom_christmas:messages chat|screen|both|server` : où s'affichent tes messages de Noël.
- `/coriom_christmas:santa` : revoir le passage du Père Noël, du 25 décembre au 6 janvier.

**Pour les opérateurs** (sans activer les triches) :
- `/coriom_christmas:server_messages chat|screen|both` : l'affichage des messages par défaut du serveur.
- `/coriom_christmas:date` : affiche la date du calendrier. Avec une date (`AAAA-MM-JJ`), la fige pour un essai ; `nightly` la fait avancer d'un jour à chaque nuit ; `real` revient à la vraie date ; `"utc-5"` (ou un autre décalage, entre guillemets dès qu'il a un signe : `"utc+1"`, `"utc+5:30"` ; sans signe, `utc1` vaut +1) règle l'heure du calendrier ; `server` revient à l'heure du serveur, l'heure UTC.
- `/coriom_christmas:snowfall snow|storm|stop` : lance une chute de neige ou une tempête, ou l'arrête.
- `/coriom_christmas:gifts` : liste les cadeaux jamais ouverts et où on les sait ; avec un numéro, remet ce paquet en main. Le premier paquet ouvert vide l'autre : aucun objet en double.
- `/coriom_christmas:new_year` : joue tout de suite, pour tous les joueurs, les dix dernières secondes de l'année et le feu d'artifice.
- `/coriom_christmas:nibbles` : fait venir Gourmand tout de suite, pour 5 minutes.
- `/coriom_christmas:pere_fouettard` : fait venir le Père Fouettard tout de suite, sans lettre.
- `/coriom_christmas:frost_king [1|2|3] [normal|hard]` : lance un combat contre le Roi Givre tout de suite, éventuellement à la phase et dans le mode donnés (`1 hard` : en difficile depuis le début ; sans mode, normal).
- `/coriom_christmas:frost_king_lives [1-9|0]` : nombre de vies par joueur pour les prochains combats (`0` revient au réglage normal).
- `/coriom_christmas:frost_king_hard arm|disarm|status`  : `arm` : le prochain Cœur de givre posé lance un combat en mode difficile, sans fenêtre ; `disarm` annule ; `status` dit où on en est.
- `/coriom_christmas:reset nibbles|calendar|all|items`  : efface la mémoire de la saison (Gourmand, calendrier, ou tout). `items` retire les blocs et créatures de Noël posés autour des joueurs, sans rien rendre.

---

*Noël, ça sent le sapin (Pining for Christmas) est un add-on de Coriom Studio. Ce n'est pas un produit officiel de Minecraft ; il n'est ni approuvé par Mojang ou Microsoft, ni associé à eux.*
