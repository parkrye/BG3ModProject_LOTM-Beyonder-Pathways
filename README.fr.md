# LotM - Beyonder Pathways

<!-- langbar -->
[한국어](README.md) · [English](README.en.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Español (Latinoamérica)](README.es-419.md) · [Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · **Français**
<!-- /langbar -->

**Nexus Mods**: https://www.nexusmods.com/baldursgate3/mods/27466 · **Issues**: [BG3ModProject_LOTM-Beyonder-Pathways/issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) · **Discussions**: [BG3ModProject_LOTM-Beyonder-Pathways/discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)

> **Mod de fan non officiel.** Sans lien avec les ayants droit de 诡秘之主 (*Lord of the Mysteries*, auteur 爱潜水的乌贼, China Literature). Distribué gratuitement et sans but commercial (c'est une description du mode de diffusion, pas une condition de licence).

Ajoute à Baldur's Gate 3 les 22 voies Beyonder de *Lord of the Mysteries*. N'importe quelle classe peut préparer et boire une potion pour devenir Beyonder et monter de la séquence 9 à la 3.

- Potions : formule + ingrédient principal (ou Caractéristique de Beyonder) + ingrédient secondaire → préparer dans l'écran d'alchimie → boire
- Progression : digérez la potion actuelle (longs repos, usage des capacités de voie), puis buvez la potion de la séquence suivante
- Spiritualité (ressource des capacités), santé mentale et folie, changements corporels propres à chaque voie, livres dans tout le monde (les règles sont expliquées en jeu)
- Beyonders parmi les ennemis d'origine : 15 boss sont des Beyonders fixes. Dans les groupes de faction, le chef (niveau le plus haut) est toujours un Beyonder et 10 % des autres membres aussi (fixe par ennemi). Les chefs de niveau 17+ vont jusqu'à la séquence 4
- Six boutiques d'ingrédients : le marchand à l'entrée du Bosquet d'Émeraude et l'alchimiste de la colonie myconide (séquences 9–8), l'intendante des Ménestrels de l'Auberge de l'Ultime Lueur et Araj aux Tours de Hautelune (7–6), La Hache Dansante de Danthelon et Magie & Sortilèges (5–3) vendent des ingrédients principaux et secondaires (les formules ne sont pas vendues)
- Un Beyonder vaincu laisse sa Caractéristique de Beyonder ; lancez Communication avec les morts sur le cadavre pour apprendre la formule de cette séquence
- Progression des capacités : toutes les capacités de voie gagnent un peu à chaque niveau (dégâts +1 tous les 2 niveaux) et beaucoup à chaque nouvelle séquence (dégâts supplémentaires, +1 tour de durée, +1 au DD). Un « ↑ » dans l'infobulle signifie que la valeur augmente à partir de sa valeur de départ
- Atelier mystique : les Artisans de la voie du Savant (séquence 6) reçoivent une Boîte d'atelier mystique (l'intendante des Ménestrels de l'acte 2 en vend aussi). Placez-y des ingrédients et un objet de base, puis utilisez Lancer l'atelier pour fabriquer une recette correspondante (charme, matériau rituel, équipement de voie ou artefact scellé) ; les matériaux en trop restent
- **Wiki** : [Français](wiki/fr/Home.md) et 9 autres langues — voies, séquences, ingrédients et boutiques, capacités, ennemis Beyonders, emplacements des artefacts scellés et des documents (**spoilers**)

## Attention, spoilers
Les noms de voies et de séquences, les ingrédients, les artefacts scellés et les textes des livres viennent directement du roman. Si vous êtes encore en train de le lire, les noms des hautes séquences (5–3) et les pages de t `wiki/` contiennent la fin de l'intrigue. Certains boss d'origine portent des Caractéristiques de Beyonder, ce qui dévoile aussi une partie de l'histoire de Baldur's Gate 3.

## Prérequis
- **Solo.** Le multijoueur n'a pas été testé.

| Type | Nom | Pourquoi |
|---|---|---|
| Obligatoire | [BG3 Script Extender](https://github.com/Norbyte/bg3se) v20+ | Règles de base : effets des potions (octroi de capacités), folie, payer les capacités en PV ou en santé mentale |
| Obligatoire | [ImprovedUI](https://www.nexusmods.com/baldursgate3/mods/366) (pour le patch 8, une version compatible ou un fork) | Icônes du mod, comme celles des historiques à la création du personnage. Sans lui, elles sont vides |
| Compatible (optionnel) | UnlockLevelCurve - Level 13-20 | Atteindre les niveaux recommandés (14/17/20) des hautes séquences (5/4/3) |

- UnlockLevelCurve n'est pas une dépendance. Sans lui, toutes les séquences peuvent être bues, mais boire sous le niveau recommandé augmente le risque de perte de contrôle. Ordre de chargement ensemble : UnlockLevelCurve → ce mod.

### Sans Script Extender
Le jeu démarre, mais l'essentiel du mod ne fonctionne pas.
- Boire une potion n'accorde aucune capacité (vous ne devenez pas Beyonder)
- Les menus de choix internes aux historiques (Profession de foi, Éveil, Rejoindre un rassemblement, etc.) n'apparaissent pas
- Impossible de payer en PV ou en santé mentale quand la Spiritualité manque — le coût est seulement affiché et déduit, et sans assez de Spiritualité on ne peut pas lancer
- Les invocations ne réservent pas de Spiritualité
- La Boîte d'atelier mystique ne fonctionne pas (pas de fabrication)
- La folie à long terme n'ajoute qu'un stade dans un ordre fixe ; ni aggravation ni folie permanente
- Les livres ne sont pas placés dans le monde (marchands seulement)
- Les ennemis d'origine ne deviennent pas Beyonders et Communication avec les morts ne révèle pas de formule

## Installation
- **Gestionnaire de mods (recommandé)** : téléchargez-le depuis le gestionnaire de mods du jeu (mod.io) ou BG3 Mod Manager et activez-le.
- **Manuel** : placez `LotM_BeyonderPathways.pak` dans `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods` et activez-le dans un gestionnaire de mods.
- Il est recommandé de commencer une nouvelle partie.

## Désinstallation · compatibilité des sauvegardes
- Retirer le mod en cours de partie peut corrompre les sauvegardes qui contiennent encore ses capacités, états ou objets, ou les bloquer au chargement. Ne le retirez que pour de nouvelles parties.
- Si le nom du dossier du mod (`MOD_FOLDER`) change, l'UUID du mod change et **les anciennes sauvegardes ne fonctionnent plus.** Dans cette version, il est passé de `SeerPathway` à `LotM_BeyonderPathways` : les sauvegardes des anciennes versions de test sont inutilisables.
- Quittez le jeu par Quitter le jeu dans le menu. Une fermeture forcée peut bloquer le menu principal ou désactiver des mods au lancement suivant.

## Langues
- Texte en jeu : coréen (original), anglais, chinois simplifié, chinois traditionnel, russe, espagnol, espagnol d'Amérique latine, portugais du Brésil, allemand, français. Les traductions ont été faites par IA et vérifiées avec la terminologie officielle de BG3, mais n'ont pas été relues par des locuteurs natifs.
- Les autres langues de BG3 (italien, polonais, japonais, turc, ukrainien) affichent l'anglais. Une ligne non traduite s'affiche dans cet ordre : la langue → une langue proche (espagnol d'Amérique latine → espagnol, traditionnel → simplifié) → anglais → coréen.
- Les notifications du Script Extender utilisent les mêmes fichiers de texte et suivent les nouvelles traductions.

## Remplacement d'interface · conflits avec d'autres mods
Pour ajouter la catégorie « Potions Beyonder » à l'écran d'alchimie, le mod remplace entièrement 2 fichiers d'interface d'origine :
- `Public/Game/GUI/Library/CharacterSheetTemplates_k.xaml`
- `Mods/MainUI/GUI/Pages/AlchemyPanel_c.xaml`

Avec des mods d'interface qui modifient les mêmes fichiers (refontes de la fiche de personnage ou de l'alchimie), seul le fichier du mod placé plus bas dans l'ordre de chargement s'applique. Si ce mod est plus bas, les modifications de l'autre mod sur ces écrans disparaissent ; s'il est plus haut, la catégorie « Potions Beyonder » n'apparaît pas (les potions restent préparables depuis la liste « Potions »). Les fichiers d'interface sont générés à partir de la version du jeu extraite à la compilation ; une mise à jour qui modifie ces écrans peut nécessiter une nouvelle extraction et compilation.

## Problèmes connus
- Plusieurs notifications simultanées s'affichent une par une, à 4,5 secondes d'intervalle (évite le gel de la fenêtre de notifications du jeu).
- Sans Script Extender, impossible d'obtenir les matériaux des artefacts scellés (Caractéristiques de séquence 5). D'autres sources de curiosités et d'artefacts scellés sont prévues.
- Il n'y a pas d'introduction en jeu (objets de départ ou tutoriel). Ce README et les livres du monde servent de guide.
- En cas de plantage, joignez à votre rapport de bug `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Script Extender\LotM_trace_prev.txt` (le journal du mod juste avant le plantage, écrit au lancement suivant). Il n'existe qu'avec Script Extender.

## Retours · signaler un bug
- Bugs, suggestions, corrections de traduction : [GitHub Issues](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/issues/new/choose) — choisissez un formulaire, il demande ce qu'il faut
- Questions et avis libres : [GitHub Discussions](https://github.com/parkrye/BG3ModProject_LOTM-Beyonder-Pathways/discussions)
- En cas de plantage, joignez `LotM_trace_prev.txt` (voir Problèmes connus).
- Les commentaires sur la page Nexus sont aussi les bienvenus.

Toutes les langues sont acceptées. Tout est lu lors de la préparation de la version suivante, et la décision et le résultat sont notés dans l'issue.
