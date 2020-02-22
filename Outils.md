## Outils

Vous pouvez utiliser l'interface web de GitHub pour éditer les modifications, mais il est plus confortable
d'utiliser un logiciel dédié : un éditeur de texte, un comparateur de fichiers pour voir les différences entre
les commits et les fusionner, et un outil pour dialoguer avec git/GitHub.

Pour faire tout çà en même temps, Visual Studio Code a été indiqué sur le forum [https://ludeon.com/forums/index.php?topic=2933.0](https://ludeon.com/forums/index.php?topic=2933.0), mais vous avez le choix.

#### Éditeur de texte compatible XML
- [SublimeText](https://www.sublimetext.com/)
- [Atom.io](https://atom.io/)
- [Notepad++](https://notepad-plus-plus.org/fr/)

#### Comparateur de fichiers
Les meilleurs choix sont ceux qui permettent d'éditer les différences directement, et qui sont automatiquement gérés par git en les configurant avec `git config --global merge.tool XXX` et `git config --global diff.tool XXX`. Vous avez le [choix](https://stackoverflow.com/questions/137102/whats-the-best-visual-merge-tool-for-git#137141) ici aussi, des outils bien pro à ceux assez simples et gratuits : 

- [Meld](http://meldmerge.org/)
- WinMerge
- [kdiff3](http://kdiff3.sourceforge.net/). Mon préféré, toujours puissant et "indémodable" (chacun ses goûts :smile:)
- [Diffuse](http://diffuse.sourceforge.net/). Outil léger mais essayez par exemple la commande `diffuse -r master Keyed/Misc_Gameplay.xml` (ou `diffuse -s --revision master */*.xml`).

etc.

#### Gérer git
- GitHuB desktop
- GitKraken. puissant, dommage que la résolution des conflits soit payant.
- gitk/git-gui

etc.

Si vous vous sentez limité avec ces logiciels, la ligne de commande `git` peut faire **tout ce que vous voulez**. Une fusée contre une Punto.

#### Spécifique à Rimworld
Les outils pour mettre à jour les fichiers de traduction sont intégrés dans le jeu depuis RW version B19.
- ~~[[XML-Comp|Utiliser-XML-Comp]] - _Outil en ligne de commande permettant de générer automatiquement les nouvelles lignes à traduire après chaque mise à jours par comparaison avec le dossier de langage `English`_~~
- ~~[RimTrans](https://github.com/RimWorld-zh/RimTrans) __*__~~
***

## Ressources
#### Traducteur automatique "nouvelle génération"
- [DeepL](https://www.deepl.com/translator) - _Comme tout traducteur automatique il ne faut pas compter dessus aveuglement et toujours relire, mais j'ai été très surpris - *dans le bon sens* - par les tournures de phrases qu'utilisaient cet outil_
#### Dictionnaire en ligne
- [Linguee](https://www.linguee.fr/) - _Pratique, il affiche une traduction du mot recherché en contexte depuis de "vrais textes"_
#### Trouver des synonymes
- [www.dictionnaire-synonyme.com](https://www.dictionnaire-synonyme.com/synonymes/) - _Permet d'affiner la traduction avec le mot qu'il faut dans le contexte de la phrase à traduire_

***
__*__ _Je vais préparer un petit topo explicatif pour l'installation et la manip' de **RimTrans** comme avec XML-Comp_