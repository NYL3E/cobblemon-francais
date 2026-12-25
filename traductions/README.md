# French language files for 13 Cobblemon add-ons

Ready-to-use `fr_fr.json` files for add-ons that ship no French yet, or only part of it: 2,242 strings in all. They are meant for the authors. Take the file, put it in `assets/<mod id>/lang/`, done.

*En français : [voir plus bas](#en-français).*

| Add-on | File | Strings | Made against |
|---|---|---|---|
| [Cobblemon PokeNav](https://modrinth.com/mod/cobblemon-pokenav) | [cobblenav/fr_fr.json](cobblenav/fr_fr.json) | 618 | [`06abe34`](https://github.com/MeAlam1/cobblenav/tree/06abe348b6/common/src/main/resources/assets/cobblenav/lang), December 24, 2026 |
| [MoreCobblemonTweaks](https://modrinth.com/mod/more-cobblemon-tweaks) | [more_cobblemon_tweaks/fr_fr.json](more_cobblemon_tweaks/fr_fr.json) | 72 | [`3216c54`](https://github.com/JustAHuman-xD/MoreCobblemonTweaks/tree/3216c54990/common/src/main/resources/assets/more_cobblemon_tweaks/lang), October 19, 2026 |
| [Cobblemon Tim Core](https://modrinth.com/mod/cobblemon-tim-core) | [tim_core/fr_fr.json](tim_core/fr_fr.json) | 11 | [`d2a130f`](https://github.com/timinc-cobble/cobblemon-tim-core/tree/d2a130fba9/common/src/main/resources/assets/tim_core/lang), December 16, 2026 |
| [Cobblemon Raid Dens](https://modrinth.com/mod/cobblemonraiddens) | [cobblemonraiddens/fr_fr.json](cobblemonraiddens/fr_fr.json) | 80 new, 157 already there | [`88d53a2`](https://github.com/necro50n3/cobblemon-raiddens/tree/88d53a218e/common/src/main/resources/assets/cobblemonraiddens/lang), December 18, 2026 |
| [Cobblemon UI Tweaks](https://modrinth.com/mod/cobblemon-ui-tweaks) | [cobblemon-ui-tweaks/fr_fr.json](cobblemon-ui-tweaks/fr_fr.json) | 11 | [`43fde30`](https://github.com/landon-wills/cobblemon-ui-tweaks/tree/43fde30b17/src/main/resources/assets/cobblemon-ui-tweaks/lang), July 16, 2024 |
| [Cobblemon Spawn Notification](https://modrinth.com/mod/cobblemon-spawn-notification) | [spawn_notification/fr_fr.json](spawn_notification/fr_fr.json) | 25 | [`0b5cde3`](https://github.com/timinc-cobble/cobblemon-spawn-notification/tree/0b5cde34f2/common/src/main/resources/assets/spawn_notification/lang), October 27, 2026 |
| [Cobblemon RIze Tweaks](https://modrinth.com/mod/cobblemonrizetweaks) | [cobblemonrizetweaks/fr_fr.json](cobblemonrizetweaks/fr_fr.json) | 9 | [`2f29776`](https://github.com/RIze2kNight/cobblemonuitweaks-1.21.1/tree/2f297766e1/src/main/resources/assets/cobblemonrizetweaks/lang), February 7, 2026 |
| [Cobblemon Move Dex](https://modrinth.com/mod/cobblemonmovedex) | [cobblemonmovedex/fr_fr.json](cobblemonmovedex/fr_fr.json) | 4 | [`dca1182`](https://github.com/ZzhangaAo1z/CobblemonMoveDex/tree/dca1182b8d/src/main/resources/assets/cobblemonmovedex/lang), September 9, 2025 |
| [Cobblemon Unchained](https://modrinth.com/mod/cobblemon-unchained) | [unchained/fr_fr.json](unchained/fr_fr.json) | 18 | [`86cc98b`](https://github.com/timinc-cobble/cobblemon-unchained/tree/86cc98bf3f/common/src/main/resources/assets/unchained/lang), October 28, 2026 |
| [Cobbleloots](https://modrinth.com/mod/cobbleloots) | [cobbleloots/fr_fr.json](cobbleloots/fr_fr.json) | 183 | [`c6ffca5`](https://github.com/ResistorCat/cobbleloots/tree/c6ffca5977/common/src/main/resources/assets/cobbleloots/lang), November 28, 2026 |
| [Cobblemon Smartphone](https://modrinth.com/mod/cobblemon-smartphone) | [cobblemon_smartphone/fr_fr.json](cobblemon_smartphone/fr_fr.json) | 1,100 | [`ce17d12`](https://github.com/RapidMesck/cobblemon_smartphone_main/tree/ce17d12074/common/src/main/resources/assets/cobblemon_smartphone/lang), December 23, 2026 |
| [Cobblemon Trials Edition](https://modrinth.com/mod/cobblemon-trials-edition) | [cobblemontrialsedition/fr_fr.json](cobblemontrialsedition/fr_fr.json) | 101 | [`65352c1`](https://github.com/Lemenok/Cobblemon-Trials-Edition/tree/65352c1205/common/src/main/resources/assets/cobblemontrialsedition/lang), November 7, 2026 |
| [Cobblemon Box Link](https://modrinth.com/mod/cobblemon-box-link) | [cobblemonboxlink/fr_fr.json](cobblemonboxlink/fr_fr.json) | 10 | [`92abeb1`](https://github.com/anabsolutesloth/cobblemonboxlink-multiloader/tree/92abeb1dc5/common/src/main/resources/assets/cobblemonboxlink/lang), January 22, 2026 |

Last compared with the authors' repositories on December 25, 2026.

## How they are made

- **The English file, line by line.** Same keys, same order, same indentation: only the values change, so the file is easy to compare with your `en_us.json`. In Raid Dens, the lines already translated by the author are untouched.
- **The words of the game.** Pokémon terms are the ones of Cobblemon's own French file (Alpha is *Baron*, a held item is an *Objet tenu*), and the player is addressed with *vous*, as in Cobblemon.
- **Checked by a program.** Placeholders, line breaks, color codes and leading spaces are compared with the English, and every character exists in the game's font.
- **Written with an AI tool.** So on Modrinth, a mod that bundles one of these files has to tick the “Contains AI-generated content” disclosure ([rule 6.1](https://modrinth.com/legal/rules)). If you would rather not, link our free [resource pack](https://pokerayou.academy/guides/cobblemon-en-francais/) instead: it shows your mod in French, and your files stay as they are. A line sounds off? Open an issue here and we will fix it.

A string changed in your mod since then? Open an issue, we will update the file.

## License

Each file follows the license of the mod it translates: see [LICENSES.md](LICENSES.md).

## En français

Les textes français de 13 extensions de Cobblemon, prêts à être ajoutés par leurs auteurs.

Pour jouer en français dès maintenant, prends plutôt notre [pack de ressources](https://pokerayou.academy/guides/cobblemon-en-francais/) : il réunit les textes manquants de Cobblemon et de 19 extensions, sans attendre que chaque auteur publie les siens.

Une phrase sonne mal ? Ouvre une *issue* ici avec le nom de l’extension et la phrase.

Traductions préparées par l’équipe de [PokéNyle](https://pokerayou.academy/), serveur Minecraft Cobblemon français, gratuit. Projet indépendant, non affilié aux auteurs de ces extensions, à l’équipe de Cobblemon, à Mojang, à Nintendo ni à The Pokémon Company.
