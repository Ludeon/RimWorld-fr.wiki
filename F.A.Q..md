# F.A.Q.

Quelle est la meilleure façon de travailler dans GitHub ?

- Il y a plusieurs moyens de travailler sur GitHub, mais l'idéal reste de travailler sur son propre répertoire, généralement un fork du master. 
Une fois l'ensemble des modifications que l'on voulait réaliser effectuées, on crée un PR (Pull Request) vers le master qui sera vérifié par tous ceux qui le désirent. Une fois cela fait, le PR est "squash and merge", écrasé et fusionné, pour éviter un historique à rallonge.

Comment avons-nous décidé de gérer le féminin dans les Backstories ?

- Nous avons décidé de mettre à la fois le masculin et le féminin dans chacune d'entre elles.
  Seuls les titres courts échappent à la règle, pour qu'ils restent courts justement.
  (A discuter, peut-être à l'avenir mettra-t-on aussi les titres longs au masculin uniquement)

Comment cela se traduit-il réellement ?

- Les "il/elle" sont remplacés par le code "[PAWN_pronoun]" qui s'adapte au genre du personnage.
  Lorsqu'il sagit de "Il/Elle" au début d'une phrase, ce sera par "[PAWN_pronoun]" aussi.  
- Les "lui/elle" sont remplacés par le code "[PAWN_objective]".
  Lorsqu'une majuscule est requise, par "[PAWN_objective]" aussi.  
- Les féminins ne se traduisant que par une modification d'une lettre comme "sauvé(e)" seront mis entre parenthèses.  
- Les féminins modifiant plus d'une lettre comme "animateur/rice" seront mis en parallèle avec le masculin et séparés par "/"

Y a-t-il des astuces pour éviter de surcharger une traduction à cause du féminin ?

- Privilégier au maximum les noms mixtes et éviter autant que possible les tournures de phrase comprenant des "le/la".

Comment traduire les "[PAWN_possessive]" (anciennement HIS et HISCAP) ?

- Les HIS et HISCAP découlent des règles de la langue anglaise qui veulent qu'un déterminant possessif s'accorde avec son possesseur. En français, nous n'avons pas ce problème, le déterminant s'accordant avec le nom auquel il se rapporte. Les HIS et HISCAP seront donc traduits par "son/sa/ses" en fonction du nom considéré.

Comment utiliser le nom d'une créature (colon ou autre) dans une traduction ?

- Pour se faire, il convient d'insérer le code [PAWN_nameDef] là où l'on désire voir le nom apparaître.
Ce code renverra automatiquement le nom de la créature dans la traduction.

Serait-il possible d'ajouter quelques codes pour faciliter les traductions ?

- Les [PAWN_pronoun] et [PAWN_objective] nous facilitent grandement la vie mais l'absence de le/la est assez contraignante.
  Les codes en relation se trouvent dans Keyed/Grammar, alors si quelqu'un se sent d'attaque pour rajouter un code s'accordant avec le genre du personnage et retournant le ou la en fonction, ce serait l'idéal.

Faut-il mettre des majuscules aux titres ?

- Après d'intenses discussions, nous avons dans l'ensemble décidé de ne pas mettre de majuscules aux titres ("labels" en anglais) car ceux-ci sont utilisés au sein même des phrases. Comme par exemple : <Chat.label>conversation amicale</Chat.label>.

Si vous avez des questions supplémentaires qui pourraient être intéressantes pour tout un chacun, posez-les ici et moi ou un autre y répondront.