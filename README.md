# Cobblemon en français : données du jeu (1.8.4)

Où apparaît chaque Pokémon dans Cobblemon, comment il s'appelle en français et en anglais, de quelle couleur est son shiny, lesquels se montent, et quels mods vont avec la 1.8.4. Cinq tables CSV, pour les joueurs, les bots Discord, les tableurs et les sites.

*English summary below. Where does a Pokémon spawn? [spawns-cobblemon-1.8.4-fr-en.csv](spawns-cobblemon-1.8.4-fr-en.csv), one sentence per line, in English and French. Looking for mods that work with Cobblemon 1.8.4? [Check your mods folder](https://pokerayou.academy/en/cobblemon-mod-checker/) in your browser, or open the [CSV list](cobblemon-1.8.4-mods.csv).*

## Les fichiers

| Fichier | Contenu |
|---|---|
| [`spawns-cobblemon-1.8.4-fr-en.csv`](spawns-cobblemon-1.8.4-fr-en.csv) | Où, quand et comment vient chacun des 876 Pokémon sauvages, en une phrase, en français et en anglais : vrais biomes de Minecraft, heure, météo, hauteur, bloc ou structure, rareté, niveaux (1 495 lignes) |
| [`apparitions-cobblemon-1.8.4-fr.csv`](apparitions-cobblemon-1.8.4-fr.csv) | Les mêmes apparitions, règle par règle (7 411 règles, étiquettes de biomes du mod) : rareté, biomes, biomes exclus, niveaux, position (sol, surface de l'eau, pêche…), moment, conditions (hauteur, météo, blocs, structures), Poké Snack, hordes |
| [`pokemon-cobblemon-noms-fr-en.csv`](pokemon-cobblemon-noms-fr-en.csv) | 1 023 espèces : numéro, nom français, nom anglais, nom à taper dans les commandes, types, génération, présence dans Cobblemon 1.8.4, ce que le shiny change |
| [`montures-cobblemon-1.8.4-fr.csv`](montures-cobblemon-1.8.4-fr.csv) | Les 95 Pokémon montables, une ligne par milieu (air, terre, eau) : style, places, cinq statistiques au minimum et au maximum, vitesse en blocs par seconde |
| [`cobblemon-1.8.4-mods.csv`](cobblemon-1.8.4-mods.csv) | Les 170 mods Cobblemon les plus téléchargés de Modrinth, comparés au code de Cobblemon 1.8.4 : version, date, résultat pour Fabric et NeoForge, ce qui coince, que faire (en français et en anglais) |

Encodage UTF-8, séparateur virgule. Dans une cellule, plusieurs valeurs sont séparées par ` | `.

## Ce qu'il faut savoir

- Les données viennent du jar de Cobblemon 1.8.4 pour Minecraft 1.21.1, sans aucun addon. Les règles réservées aux biomes d'autres mods ne sont pas reprises. Sur un serveur ou dans un modpack, un datapack peut tout changer.
- `spawns-cobblemon-1.8.4-fr-en.csv` : un script tire ces phrases des règles du mod, puis un second, écrit à part, relit chaque phrase face aux fichiers. « près de béton » veut dire un bloc de béton à 4 blocs au plus ; « tout l'Overworld » exclut presque toujours les Abîmes. Les niveaux sont ceux de l'espèce, toutes lignes confondues.
- **Correction du 22 décembre 2026** dans la table règle par règle : la colonne `zones` disait « près des constructions » pour « près de blocs de béton », « à la cime des arbres » pour « au sol ou dans les arbres », « dans des épaves » pour « dans le noir complet, sur un sol construit ». Si tu l'as téléchargée avant, reprends-la.
- `rarete` : ce sont les catégories du jeu (commun, peu commun, rare, ultra-rare), et `alpha` pour les Pokémon Baron (« alpha » en anglais). Aucune probabilité n'est donnée.
- « sous terre » : la règle demande peu de lumière du ciel. `avec_poke_snack` = oui : la règle ne vaut qu'autour d'un Poké Snack posé ; toutes les autres valent dans la nature et autour d'un Poké Snack.
- Montures : une espèce compte comme montable si elle a au moins un siège et un comportement, comme dans le code du jeu. 28 autres espèces ont un bloc de monte vide et ne se montent pas. Les vitesses sont calculées depuis les réglages du mod, pas chronométrées ; « pointe » = piqué ou boost ; au sol, une case vide veut dire que la monture marche sans sprinter.
- Mods : chaque fichier est comparé au code de Cobblemon 1.8.4 (relevé du 22 décembre 2026), sans y jouer. « compatible » : il accepte la 1.8.4 et tout le code de Cobblemon qu'il appelle existe encore. « peut planter » : il démarre, puis appelle du code qui a disparu. Pour 31 mods connus, les dernières colonnes donnent leur dernière version d'avant Cobblemon 1.8 et son résultat.
- Les Pokémon légendaires n'ont aucune règle d'apparition dans Cobblemon seul : ils ne figurent donc pas dans la première table.

## Les mêmes données, plus lisibles

- [Où trouver chaque Pokémon dans Cobblemon](https://pokerayou.academy/guides/apparitions-cobblemon/) : la table des spawns, avec recherche par nom, biome, rareté et type.
- [Pokédex Cobblemon en français](https://pokerayou.academy/pokedex/) : une carte par Pokémon, avec filtres.
- [Spawns de notre serveur](https://pokerayou.academy/pokedex/ou-trouver/) : recherche par biome, heure et météo.
- [Tous les shiny en images](https://pokerayou.academy/pokedex/shiny/), rendus avec les modèles du jeu.
- [Monter et voler sur un Pokémon](https://pokerayou.academy/guides/monture-cobblemon/) : touches, montures les plus rapides, améliorations.
- [Vérifier son dossier mods](https://pokerayou.academy/outils/verificateur-de-mods/) : dépose tes mods, l'outil dit lesquels ne vont pas avec Cobblemon 1.8.4. Rien n'est envoyé.
- [Guides Cobblemon en français](https://pokerayou.academy/guides/) : évolutions, Balls, fossiles, reproduction, légendaires.

Données préparées par l'équipe de [PokéNyle](https://pokerayou.academy/), serveur Minecraft Cobblemon français, gratuit. Projet indépendant, non affilié à l'équipe de Cobblemon, à Mojang, à Nintendo ni à The Pokémon Company.

Une erreur ? Ouvre une *issue* avec le nom du Pokémon ou du mod et la ligne concernée.

## In English

**Cobblemon 1.8.4 mod compatibility**

- `cobblemon-1.8.4-mods.csv`: the 170 most downloaded Cobblemon mods on Modrinth, compared with the code of Cobblemon 1.8.4: version, date, result on Fabric and NeoForge, what breaks and what to do (English and French). For 31 well-known mods, the last columns give their last version from before Cobblemon 1.8 and its result.
- [Cobblemon mod checker](https://pokerayou.academy/en/cobblemon-mod-checker/): the same check on your own mods folder, in your browser. Nothing is uploaded.

**Where every Pokémon spawns**

- `spawns-cobblemon-1.8.4-fr-en.csv`: all 876 wild Pokémon, one plain sentence per way to spawn, in English and French: real Minecraft biomes, time, weather, height, nearby block or structure, rarity bucket and levels (1,495 rows). A script writes the sentences from the mod's own rules; a second, separate script checks each one against the files.

**French-language reference data**, read from the mod files:

- `apparitions-cobblemon-1.8.4-fr.csv`: 7,411 spawn rules for 876 species (rarity bucket, biomes, levels, position, time, conditions, Poké Snack, herds). Labels are in French, species names in French and English. Three labels of the `zones` column were wrong and were fixed on December 22, 2026.
- `pokemon-cobblemon-noms-fr-en.csv`: 1,023 species with French name, English name, command name, types, generation, and what the shiny version changes.
- `montures-cobblemon-1.8.4-fr.csv`: the 95 rideable Pokémon, one row per environment (air, land, water): style, seats, the five ride stats (min and max), speed in blocks per second (computed from the mod settings, not timed in game).

## Licence

Faits tirés des fichiers de [Cobblemon](https://gitlab.com/cable-mc/cobblemon), publié sous MPL 2.0 ; ces tables sont partagées sous la même licence. La liste des mods est un relevé de l'équipe de PokéNyle, partagé sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Si tu réutilises ces tables, un lien vers cette page aide les autres joueurs à les trouver.
