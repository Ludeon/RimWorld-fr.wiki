# F.A.Q.

**Quelle est la meilleure façon de travailler dans GitHub ?**

- Il y a plusieurs moyens de travailler sur GitHub, mais l'idéal reste de travailler sur un PR (Pull Request) vers le master qui sera vérifié par tous ceux qui le désirent. Une fois cela fait, le PR est "squash and merge", écrasé et fusionné, pour éviter un historique à rallonge.

**Comment avons-nous décidé de gérer le féminin dans les Backstories ?**

- ~~Nous avons décidé de mettre à la fois le masculin et le féminin dans chacune d'entre elles.
  Seuls les titres courts échappent à la règle, pour qu'ils restent courts justement.
  (A discuter, peut-être à l'avenir mettra-t-on aussi les titres longs au masculin uniquement)~~ MAJ 29/10/2018: Les titres longs et courts ont maintenant des tags spécifiques au masculin et féminin. Les descriptions peuvent détecter le genre du personnage à l'aide de tags spéciaux du type `{PAWN_gender ? A : B : C}`: A if male, B if female, C if neuter.  

**Comment cela se traduit-il réellement ?**

- Les "il/elle" sont remplacés par le code "[PAWN_pronoun]" qui s'adapte au genre du personnage.
  Lorsqu'il sagit de "Il/Elle" au début d'une phrase, ce sera par "[PAWN_pronoun]" aussi.  
- Les "lui/elle" sont remplacés par le code "[PAWN_objective]".
  Lorsqu'une majuscule est requise, par "[PAWN_objective]" aussi.  
- ~~Les féminins ne se traduisant que par une modification d'une lettre comme "sauvé(e)" seront mis entre parenthèses.~~  
- ~~Les féminins modifiant plus d'une lettre comme "animateur/rice" seront mis en parallèle avec le masculin et séparés par "/"~~
- MAJ 29/10/2018: le système de grammaire de la version B19 et 1.0 de RimWorld est maintenant capable de résoudre le genre du personnage. Dans chaque fichier, il faut se référer à l'anglais pour savoir si on utilise des accolades `{...}` ou des `[...]`.

**Y a-t-il des astuces pour éviter de surcharger une traduction à cause du féminin ?**

- Privilégier au maximum les noms mixtes et éviter autant que possible les tournures de phrase comprenant des "le/la".

**Comment traduire les "[PAWN_possessive]" (anciennement HIS et HISCAP) ?**

- Les HIS et HISCAP découlent des règles de la langue anglaise qui veulent qu'un déterminant possessif s'accorde avec son possesseur. En français, nous n'avons pas ce problème, le déterminant s'accordant avec le nom auquel il se rapporte. Les HIS et HISCAP seront donc traduits par "son/sa/ses" en fonction du nom considéré.
- MAJ 29/10/2018: le système de grammaire de la version B19 et 1.0 de RimWorld est maintenant capable de résoudre le genre du mot considéré à condition de mettre en place dans le répertoire Strings un dictionnaire/liste des mots masculins, féminins, pluriels etc. Dans cette version française, si un fichier contient le tag `[..._possessive]`, c'est **une erreur**...

**Comment utiliser le nom d'une créature (colon ou autre) dans une traduction ?**

- Pour se faire, il convient d'insérer le code [PAWN_nameDef] là où l'on désire voir le nom apparaître.
Ce code renverra automatiquement le nom de la créature dans la traduction.
- MAJ 29/10/2018: dans le système de grammaire de la version B19 et 1.0 de RimWorld, il y a aussi :
  - {0_nameFull}: John Doe, a cat, a dog (full name if possible, otherwise indefinite form of the pawn kind)
  - {0_nameFullDef}: John Doe, the cat, the dog (full name if possible, otherwise definite form of the pawn kind)
  - {0_label}: John, Constructor; cat; dog (label (name + title))
  - {0_labelShort}: John, cat, dog (short name if possible, otherwise kind label)
  - {0_definite}: John, the cat, the dog (short name if possible, otherwise definite form of the pawn kind)
  - {0_nameDef}: John, the cat, the dog (short name if possible, otherwise definite form of the pawn kind)
  - {0_indefinite}: John, a cat, a dog (short name if possible, otherwise indefinite form of the pawn kind)
  - {0_nameIndef}: John, a cat, a dog (short name if possible, otherwise indefinite form of the pawn kind)

**Serait-il possible d'ajouter quelques codes pour faciliter les traductions ?**

- ~~Les [PAWN_pronoun] et [PAWN_objective] nous facilitent grandement la vie mais l'absence de le/la est assez contraignante.
  Les codes en relation se trouvent dans Keyed/Grammar, alors si quelqu'un se sent d'attaque pour rajouter un code s'accordant avec le genre du personnage et retournant le ou la en fonction, ce serait l'idéal.~~
- MAJ 29/10/2018: information complète sur le système de grammaire de la version B19 et 1.0 de RimWorld  [sur le forum](https://ludeon.com/forums/index.php?topic=43979.0#new)

**Faut-il mettre des majuscules aux titres ?**

- Après d'intenses discussions, nous avons dans l'ensemble décidé de ne pas mettre de majuscules à tous les titres ("labels" en anglais) car ceux-ci sont utilisés au sein même des phrases. Il faudra donc voir au cas par cas. 
Exemple : <Chat.label>conversation amicale</Chat.label>.

**Comment traduire les tale_noun dans les fichiers TaleDefs**

 - Les **tale_noun** sont des titres d'oeuvres d'art ou d'objets dans le jeu et ne devraient pas avoir de verbe conjugué au présent. Ils apparaissent dans des phrases comme "Cette oeuvre se réfère à {tale_noun} le {date}". Par exemple, "Cette oeuvre se réfère à Seara soignant un muffalo le 13 decemvier 2227". Les participes passé ou présent fonctionnent bien dans ce contexte.

Si vous avez des questions supplémentaires qui pourraient être intéressantes pour tout un chacun, posez-les ici et moi ou un autre y répondront.