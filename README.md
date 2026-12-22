# Cobblemon en français : données du jeu (1.8.4)

Où apparaît chaque Pokémon dans Cobblemon, comment il s'appelle en français et en anglais, et de quelle couleur est son shiny. Trois tables CSV lues dans les fichiers du mod, pour les joueurs, les bots Discord, les tableurs et les sites.

*English summary below.*

## Les fichiers

| Fichier | Contenu |
|---|---|
| [`apparitions-cobblemon-1.8.4-fr.csv`](apparitions-cobblemon-1.8.4-fr.csv) | 7 411 règles d'apparition pour 876 espèces : rareté, biomes, biomes exclus, niveaux, position (sol, surface de l'eau, pêche…), moment, conditions (hauteur, météo, blocs, structures), Poké Snack, hordes |
| [`pokemon-cobblemon-noms-fr-en.csv`](pokemon-cobblemon-noms-fr-en.csv) | 1 023 espèces : numéro, nom français, nom anglais, nom à taper dans les commandes, types, génération, présence dans Cobblemon 1.8.4, ce que le shiny change |

Encodage UTF-8, séparateur virgule. Dans une cellule, plusieurs valeurs sont séparées par ` | `.

## Ce qu'il faut savoir

- Les données viennent du jar de Cobblemon 1.8.4 pour Minecraft 1.21.1, sans aucun addon. Les règles réservées aux biomes d'autres mods ne sont pas reprises. Sur un serveur ou dans un modpack, un datapack peut tout changer.
- `rarete` : ce sont les catégories du jeu (commun, peu commun, rare, ultra-rare), et `alpha` pour les Pokémon Baron (« alpha » en anglais). Aucune probabilité n'est donnée.
- « sous terre » : la règle demande peu de lumière du ciel. `avec_poke_snack` = oui : la règle ne vaut qu'autour d'un Poké Snack posé ; toutes les autres valent dans la nature et autour d'un Poké Snack.
- Les Pokémon légendaires n'ont aucune règle d'apparition dans Cobblemon seul : ils ne figurent donc pas dans la première table.

## Les mêmes données, plus lisibles

- [Pokédex Cobblemon en français](https://pokerayou.academy/pokedex/) : une carte par Pokémon, avec filtres.
- [Où trouver un Pokémon](https://pokerayou.academy/pokedex/ou-trouver/) : recherche par biome, heure et météo.
- [Tous les shiny en images](https://pokerayou.academy/pokedex/shiny/), rendus avec les modèles du jeu.
- [Guides Cobblemon en français](https://pokerayou.academy/guides/) : évolutions, Balls, fossiles, reproduction, légendaires.

Données préparées par l'équipe de [PokéNyle](https://pokerayou.academy/), serveur Minecraft Cobblemon français, gratuit. Projet indépendant, non affilié à l'équipe de Cobblemon, à Mojang, à Nintendo ni à The Pokémon Company.

Une erreur ? Ouvre une *issue* avec le nom du Pokémon et la ligne concernée.

## In English

French-language reference data for the Minecraft mod **Cobblemon 1.8.4**, read from the mod files:

- `apparitions-cobblemon-1.8.4-fr.csv`: 7,411 spawn rules for 876 species (rarity bucket, biomes, levels, position, time, conditions, Poké Snack, herds). Labels are in French, species names in French and English.
- `pokemon-cobblemon-noms-fr-en.csv`: 1,023 species with French name, English name, command name, types, generation, and what the shiny version changes.

## Licence

Faits tirés des fichiers de [Cobblemon](https://gitlab.com/cable-mc/cobblemon), publié sous MPL 2.0 ; ces tables sont partagées sous la même licence. Si tu les réutilises, un lien vers cette page aide les autres joueurs à les trouver.
