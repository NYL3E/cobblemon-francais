# Cobblemon 1.8.4 : toutes les données du jeu, en français et en anglais

Où apparaît chaque Pokémon, comment il évolue, ce qu'il lâche, les recettes, les CT, les habitats, les structures, les montures, les noms et les mods qui vont avec la 1.8.4. Des tableurs Excel et des tables CSV, pour les joueurs, les bots Discord, les tableurs et les sites.

**English:** where every Pokémon spawns, how it evolves, what it drops, crafting recipes, TMs, habitats, structures, rides, names and compatible mods for Cobblemon 1.8.4. Excel workbooks and CSV files. [Jump to the English part](#in-english).

## Les fichiers · The files

| Français | English | Contenu · What's inside |
|---|---|---|
| [Tableur Excel](cobblemon-1.8.4-tableur.xlsx) | [Excel workbook](cobblemon-1.8.4-spreadsheet.xlsx) | Toutes les tables dans un seul fichier, avec des filtres · every table in one file, with filters |
| [Dans Google Sheets](https://docs.google.com/spreadsheets/d/1SRtEdvVSNI_c8IdrUQ9pkFFwGDf8mbM0IPs8hNyMeCg/edit?usp=sharing) | [In Google Sheets](https://docs.google.com/spreadsheets/d/1JxE57_Lq6D9bBu2fEJ08BXCE3ObPvO4CJOOyfcPY0Bc/edit?usp=sharing) | Le même classeur, en ligne et sans compte · the same workbook, online, no account needed |
| [Apparitions](fr/cobblemon-1.8.4-apparitions.csv) | [Spawns](en/cobblemon-1.8.4-spawns.csv) | Les 5 176 règles du mod, une ligne par Pokémon (8 716 lignes) · the mod's 5,176 spawn rules, one row per Pokémon (8,716 rows) |
| [Où et quand, en une phrase](spawns-cobblemon-1.8.4-fr-en.csv) | [Where and when, in one sentence](spawns-cobblemon-1.8.4-fr-en.csv) | Les 876 Pokémon sauvages : biomes, heure, météo, hauteur, niveaux (1 494 lignes) · all 876 wild Pokémon: biomes, time, weather, height, levels (1,494 rows) |
| [Évolutions](cobblemon-1.8.4-evolutions.csv) | [Evolutions](cobblemon-1.8.4-evolutions.csv) | Les 692 évolutions : niveau, objet, échange, bonheur, moment, et une phrase qui résume · all 692 evolutions: level, item, trade, friendship, time, and one sentence that sums it up |
| [Butins](fr/cobblemon-1.8.4-butins.csv) | [Drops](en/cobblemon-1.8.4-drops.csv) | Ce que chaque Pokémon lâche · what each Pokémon drops |
| [Recettes](fr/cobblemon-1.8.4-recettes.csv) | [Recipes](en/cobblemon-1.8.4-recipes.csv) | Établi, marmite, four, alambic, table de forge · crafting table, campfire pot, furnace, brewing stand, smithing table |
| [CT](fr/cobblemon-1.8.4-ct.csv) | [TMs](en/cobblemon-1.8.4-tms.csv) | Les 334 CT : recette, comment la débloquer, un Pokémon sauvage qui la débloque · all 334 TMs: recipe, how to unlock it, a wild Pokémon that unlocks it |
| [Habitats](fr/cobblemon-1.8.4-habitats.csv) | [Habitats](en/cobblemon-1.8.4-habitats.csv) | Les 51 habitats de la 1.8 et leurs Pokémon · the 51 habitats added in 1.8 and their Pokémon |
| [Structures](cobblemon-1.8.4-structures.csv) | [Structures](cobblemon-1.8.4-structures.csv) | Les 36 ruines, tours et bateaux du mod : biomes, profondeur, commande, contenu · the mod's 36 ruins, towers and boats: biomes, depth, command, contents |
| [Montures](fr/cobblemon-1.8.4-montures.csv) | [Rides](en/cobblemon-1.8.4-rides.csv) | Les 95 Pokémon montables : milieu, places, statistiques, vitesse · the 95 rideable Pokémon: land, air or water, seats, stats, speed |
| [Noms](fr/cobblemon-1.8.4-noms.csv) | [Names](en/cobblemon-1.8.4-names.csv) | Nom français, nom anglais, nom à taper dans les commandes · French name, English name, command name |
| [Noms et shiny](pokemon-cobblemon-noms-fr-en.csv) | | 1 023 espèces, avec ce que le shiny change (en français) · French-language list of what each shiny changes |
| [Mods](cobblemon-1.8.4-mods.csv) | [Mods](cobblemon-1.8.4-mods.csv) | Les 170 mods Cobblemon les plus téléchargés de Modrinth, comparés au code de la 1.8.4 · the 170 most downloaded Cobblemon mods on Modrinth, compared with the 1.8.4 code |

UTF-8, séparateur virgule · UTF-8, comma-separated.

**Les textes français de 13 extensions · French language files for 13 add-ons:** des fichiers `fr_fr.json` prêts pour les auteurs de mods · ready for mod authors to use: [traductions](traductions).

**Pour un bot ou un site · For a bot or a website:** les mêmes données en JSON, à charger directement depuis une adresse · the same data in JSON, ready to load from a URL: [cobblemon-data](https://github.com/NYL3E/cobblemon-data).

## Ce qu'il faut savoir

- Les données viennent du jar de Cobblemon 1.8.4 pour Minecraft 1.21.1, sans addon. Sur un serveur ou dans un modpack, un datapack peut tout changer.
- **Apparitions.** La colonne « Mod nécessaire » dit quelles lignes ne servent qu'avec un mod de biomes : filtre-la sur les cases vides pour jouer avec Cobblemon seul. Dans une horde, le niveau est celui du Pokémon de la ligne, pas de toute la horde. Un Baron, lui, suit le niveau de ton Pokémon le plus fort.
- **Formes.** « Aspect de Galar », « de Hisui » ou « d'Alola » : le Pokémon a son apparence normale, mais il évolue en forme de cette région.
- **Rareté.** Ce sont les catégories du jeu (commun, peu commun, rare, ultra-rare, et « boss » pour les Barons). Aucune probabilité n'est donnée.
- **Légendaires.** Aucun n'a de règle d'apparition dans Cobblemon seul, pas plus que les fabuleux, les Ultra-Chimères et les Pokémon Paradoxe : ils ne figurent donc pas dans la table.
- **Mods.** Chaque fichier est comparé au code, sans y jouer. « compatible » : il accepte la 1.8.4 et tout ce qu'il appelle existe encore. « peut planter » : il démarre, puis appelle du code qui a disparu.
- **Évolutions.** Aucun niveau à gagner quand la phrase n'en donne pas : dès que les conditions sont remplies, le jeu propose l'évolution, hors combat.
- **Structures.** Pour trois ruines de grotte (Arche effritée, Crypte des profondeurs, Arche enracinée), `/locate` ne marche pas : le jeu les pose comme du terrain. La table donne la commande qui marche.
- **Montures.** Les vitesses sont calculées depuis les réglages du mod, pas chronométrées en jeu.
- **La feuille de l'équipe de Cobblemon.** Elle partage [ses propres feuilles](https://drive.google.com/drive/folders/10MaF_o9llEstfYKD-WRA8EXWUfHiVqAG), en anglais, avec les poids d'apparition que nous ne donnons pas. Comparée le 23 décembre 2026 aux fichiers dont viennent ces tables : les 2 059 hordes et les 2 054 lignes d'habitats sont les mêmes, comme les apparitions hors horde de 865 Pokémon sur 874. Huit autres n'en diffèrent que par des variantes réunies sur une ligne. Une vraie différence : Malamandre a quatre règles de Poké Snack dans la feuille, aucune dans les fichiers de la 1.8.4.

**Correction du 23 décembre 2026.** Dans la liste des mods, Cobblemon UI Tweaks 1.0.7 et Legendary Monuments passent de « compatible » à « peut planter » : le premier plante à l'ouverture des statistiques, le second à la fin d'un combat gagné contre un dresseur. Les deux tableurs Excel sont corrigés aussi.

**Corrections du 22 décembre 2026.** L'ancienne table `apparitions-cobblemon-1.8.4-fr.csv` donnait à 255 Pokémon le niveau maximum de toute leur horde (Bulbizarre jusqu'à 53, au lieu de 32) et nommait mal trois zones. Elle est remplacée par la table des apparitions ci-dessus : reprends-la si tu l'avais téléchargée. Dans la liste des mods, Cobblemon Quests 1.2.0 et Wiki Cobblemon 1.4.0b passent de « compatible » à « peut planter ».

## Les mêmes données, plus lisibles

- [Où trouver chaque Pokémon](https://pokerayou.academy/guides/apparitions-cobblemon/), avec recherche par nom et par biome
- [Le tableur et ses explications](https://pokerayou.academy/donnees/)
- [Tous les crafts, grille par grille](https://pokerayou.academy/crafts/)
- [Comment évolue chaque Pokémon](https://pokerayou.academy/guides/evolution-cobblemon/)
- [Monter le bonheur d’un Pokémon](https://pokerayou.academy/guides/bonheur-cobblemon/) : baies, niveaux, temps, avec un calcul pour chacun des 905 Pokémon du mod
- [Les 126 objets tenus](https://pokerayou.academy/guides/objets-tenus-cobblemon/) : ce que fait chacun, mesuré dans le moteur de combat de la 1.8.4, où le trouver et lesquels se perdent
- [Monter de niveau vite](https://pokerayou.academy/guides/monter-de-niveau-cobblemon/) : qui battre à chaque niveau, le Multi Exp, les Bonbons Exp., avec un calculateur d’expérience pour les 905 Pokémon du mod
- [Les 36 structures en images](https://pokerayou.academy/guides/structures-cobblemon/)
- [Ce que lâche chaque Pokémon](https://pokerayou.academy/guides/butin-pokemon-cobblemon/)
- [Les 51 habitats en images](https://pokerayou.academy/pokedex/habitats/)
- [Les 64 formes régionales : où les trouver, comment y évoluer](https://pokerayou.academy/guides/formes-regionales-cobblemon/)
- [Trois exercices corrigés pour le lycée](https://pokerayou.academy/donnees/tp-nsi-pokemon/), au tableur, en Python et en SQL, sur ces tables (SNT et NSI)
- [Vérifier son dossier mods](https://pokerayou.academy/outils/verificateur-de-mods/) : l'outil dit lesquels ne vont pas avec Cobblemon 1.8.4. Rien n'est envoyé. Il fait aussi un écusson pour la page d'un mod.
- [Régler Cobblemon](https://pokerayou.academy/outils/reglages-cobblemon/) : ce que fait chacun des 118 réglages de `main.json`, et un contrôle de ton fichier avant de lancer le jeu. Rien n'est envoyé.
- [Calculer ses chances de capture](https://pokerayou.academy/outils/taux-de-capture/), et [les 46 recettes de Balls](https://pokerayou.academy/guides/poke-balls-noigrumes-cobblemon/), dont trois ont changé avec la 1.7
- [Lire un rapport de plantage](https://pokerayou.academy/outils/rapport-de-plantage/) : quel mod a fait planter le jeu, et quoi faire. Rien n'est envoyé.
- [Interroger ces données avec ton IA](https://pokerayou.academy/donnees/#ia) : Claude, Codex, Gemini CLI ou Cursor répondent d'après ces tables, avec un petit programme gratuit ([cobblemon-mcp](https://github.com/NYL3E/cobblemon-mcp)). Les noms français marchent.
- [Avoir les 62 légendaires du mod Legendary Monuments](https://pokerayou.academy/guides/legendary-monuments/), étape par étape
- [Faire des raids avec le mod Cobblemon Raid Dens](https://pokerayou.academy/guides/raids-cobblemon/) : trouver un antre, les 942 boss, les récompenses, les commandes, et comment avoir des raids légendaires
- [La liste des serveurs Cobblemon français](https://github.com/NYL3E/serveurs-cobblemon-francais) : adresse, compte demandé et installation de chacun, sans classement
- [Le wiki Cobblemon en français](https://pokerayou.academy/guides/) : tous nos guides, avec une recherche par Pokémon, capacité, objet ou craft

Données préparées par l'équipe de [PokéNyle](https://pokerayou.academy/), serveur Minecraft Cobblemon français, gratuit. Projet indépendant, non affilié à l'équipe de Cobblemon, à Mojang, à Nintendo ni à The Pokémon Company.

Une erreur ? Ouvre une *issue* avec le nom du Pokémon ou du mod et la ligne concernée.

## In English

- Everything is read from the files of Cobblemon 1.8.4 for Minecraft 1.21.1, with no addon. A server or a modpack can change any of it with a datapack.
- **Spawns.** The "Needs a mod" column marks the rows that only matter with a biome mod: keep the empty cells to play with Cobblemon alone. In a herd, the level is the one of that Pokémon, not of the whole herd. An Alpha follows the level of your strongest Pokémon.
- **Forms.** "Galar Bias", "Hisui Bias" and "Alola Bias" look like the normal Pokémon, but evolve into the form of that region.
- **Legendaries**, mythicals, Ultra Beasts and Paradox Pokémon have no spawn rule in Cobblemon alone, so they are not listed.
- **Rarity** is the game's own bucket (common, uncommon, rare, ultra-rare, and "boss" for Alphas). No probability is given.
- **Mods.** Each file is compared with the Cobblemon code, not played. "compatible" means that it accepts 1.8.4 and that everything it calls still exists; "may crash" means that it starts, then calls code that is gone.
- **Evolutions.** When the sentence names no level, the Pokémon does not need to gain one: the game offers the evolution as soon as the conditions are met, out of battle.
- **Structures.** `/locate` does not find three cave ruins (Crumbling arch, Deep crypt, Rooted arch), because the game places them as terrain. The table gives the command that works.
- Ride speeds are computed from the mod's settings, not timed in game.

**Easier to read:** [how every Pokémon evolves](https://pokerayou.academy/en/cobblemon-evolution-guide/) · [the 36 structures in pictures](https://pokerayou.academy/en/cobblemon-structures/) · [every spawn location](https://pokerayou.academy/en/cobblemon-spawn-locations/) · [the spreadsheet explained](https://pokerayou.academy/en/cobblemon-spreadsheet/) · [crafting recipes with their grids](https://pokerayou.academy/en/cobblemon-crafting-recipes/) · [drops](https://pokerayou.academy/en/cobblemon-drops/) · [TM recipes](https://pokerayou.academy/en/cobblemon-tm-recipes/) · [the 51 habitats](https://pokerayou.academy/en/cobblemon-habitats/) · [regional forms](https://pokerayou.academy/en/cobblemon-regional-forms/) · [mod checker](https://pokerayou.academy/en/cobblemon-mod-checker/)

**Fixed on December 23, 2026.** In the mod list, Cobblemon UI Tweaks 1.0.7 and Legendary Monuments go from "works" to "may crash": the first crashes when you open the stats, the second at the end of a battle won against a trainer. Both Excel workbooks are fixed too.

**Fixed on December 22, 2026.** The first spawn table gave 255 Pokémon the maximum level of their whole herd: use the new one above. In the mod list, Cobblemon Quests 1.2.0 and Wiki Cobblemon 1.4.0b go from "works" to "may crash".

**Looking for add-ons?** [awesome-cobblemon](https://github.com/NYL3E/awesome-cobblemon) lists the ones that work with Cobblemon 1.8.4, and the ones that crash. **Game crashed?** Drop the report in our [crash log reader](https://pokerayou.academy/en/cobblemon-crash-log-reader/): it names the mod at fault, in your browser. **Prefer to ask an AI assistant?** The [Cobblemon MCP server](https://github.com/NYL3E/cobblemon-mcp) lets Claude, Codex, Gemini CLI or Cursor read these tables.

Found a mistake? Open an issue with the name of the Pokémon or the mod.

## Licence

Faits tirés des fichiers de [Cobblemon](https://gitlab.com/cable-mc/cobblemon), publié sous MPL 2.0 ; ces tables sont partagées sous la même licence. La liste des mods est un relevé de l'équipe de PokéNyle, partagé sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Si tu réutilises ces tables, un lien vers cette page aide les autres joueurs à les trouver.
