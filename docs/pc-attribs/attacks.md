# Sous-onglet _Attaques_

Cet onglet permet d'indiquer les armes et attaques à la disposition du PJ.

Pour chacune, vous indiquez :
- Le nom de l'attaque,
- Le type d'attaque (contact, distance ou magique),
- Un bonus optionnel pour toucher propre à cette attaque,
- Le score de critique du jet (_20_ par défaut),
- Si l'arme est maniée à deux mains uniquement,
- Les dés de DM (ex : `1d8`, `2d6`, `1d6/1d10` pour les armes à une ou deux mains),
- Le type de DM (_ex : contondants, perforants_)
- Le bonus de caractéristique ajouté aux DM s'il y a lieu,
- Un bonus optionnel de DM
- La portée pour une arme à distance

Si la fiche reconnaît le nom de l'arme, elle assigne automatiquement ces paramètres. De plus, elle vérifie les armes maîtrisées par le profil du personnage, et ajoute le modificateur d'attaque `deMalus` si le profil ne sait pas manier ce type d'arme, et murmure un message d'avertissement dans le chat Roll20.

Si l'attaque a été créée à partir d'un équipement à l'aide de la case à cocher _A une attaque_, une icône apparaît à droite de la première ligne d'options.

Des paramètres optionnels peuvent être ajoutés :
- Un effet spécial ou une description affichée dans le chat Roll20. Ce texte est transformé par insertion de jets en ligne s'il y a lieu.
- Un effet prolongé propre à cette attaque (par exemple, des DM ou un état préjudiciable sur plusieurs rounds). Vous pouvez indiquer jusqu'à 4 paramètres textuels dont les 3 derniers sont optionnels :
  - l'effet prolongé. Il peut contenir une formule de dé pour des DM
  - le nom de l'effet, si vous souhaitez qu'il soit différent du nom de l'attaque
  - la durée de l'effet. Elle peut être spécifiée sous forme d'une valeur fixe ou d'une expression faisant référence à un attribut du personnage (_ex: `[INT]` rounds pour la durée d'un sort_)
  - un texte permettant de rappeler les conditions dans lesquelles l'effet stoppe, si aucune durée n'est indiquée

  Si un effet prolongé est paramétré sur une attaque, un bouton avec une icone _Recycler_ apparait afin d'effectuer un jet pour cet effet. De plus, si le script MOD **AddCustomTurn** est disponible, une entrée personnalisée est ajoutée au Turn-Order Roll20 lorsque l'attaque est effectuée.
- Type d'attaque : vous pouvez indiquer le type de cette attaque en choisissant parmi
  - Arme en main
  - Arme de jet
  - Arme de trait (utilisé par la gestion simplifiée des munitions intégrée à la fiche)
  - Sortilège
  - Arme naturelle 
  
  Ce paramètre est principalement utilisé par le script **COFantasy2**.

- Seuil d'usure : cette valeur est utilisée si l'option low-fantasy correspondante est activée dans la configuration.

- Attaque active : ce paramètre est utilisé par le script **COFantasy2** pour afficher la liste des actions du tour.

- Modificateurs d'attaque : vous pouvez spécifier une série de mentions spéciales permettant de régler le comportement du jet d'attaque. Séparez les différentes mentions par des virgules. Vous pouvez également saisir cette liste sur plusieurs lignes.
  - `deBonus` : effectuer l'attaque avec un dé bonus, sauf si le personnage est _Affaibli_
  - `deMalus` : effectuer l'attaque avec un dé malus
  - `explodeMax` : le dé de DM est _explosif_ (relance d'un nouveau dé de DM en cas de résultat maximum)
  - `reroll1` : relancer le dé de DM jusqu'à ce que son résultat soit supérieur à 1
  - `reroll1 1` : relancer le dé de DM _une seule fois_ si le résultat initial est de 1
  - `poudre` : appliquer la règle de non maîtrise des armes à poudre p. 187
  - `zone` : l'attaque est un sort de zone
  - `magie X` suivi de la valeur X du bonus au jet pour toucher et aux DM
  - `magieAtt X` suivi de la valeur X du bonus magique au jet pour toucher
  - `magieDmg X` suivi de la valeur du bonus magique aux DM (peut être un jet de dés)
  - `affutee` : réduire de 1 le seuil de critique et ajouter 1d4° DM en cas de coup critique
  - `element xxxxx [intense]` suivi d'un nom d'élément/substance xxxxx : ajouter une ligne de 1d4° DM élémentaires (2d4° si le nom de l'élément est suivi d'un espace et du mot `intense`)
  - `fleau xxxxx` suivi du nom d'un type de créature xxxxx : Roll20 demande confirmation lors de l'attaque et une ligne de 1d4° DM est ajoutée si la créature ciblée est du même type
  - `manoeuvres` : l'attaque propose de choisir une des manoeuvres possibles (cf règles page 217) et d'appliquer le modificateur correspondant au jet pour toucher. La description des effets de la manoeuvre sont chuchotés dans le chat Roll20.
  - `aoe X` suivi de la valeur X du rayon d'effet
  - `save XXX DD` suivi du nom d'une caractéristique XXX (ex: `AGI`) et de la difficulté DD du jet, séparés des espaces. La fiche ajoute une ligne dans le chat indiquant le test à faire et sa difficulté pour réduire les DM de moitié. La difficulté peut être calculée à partir d'une formule entre `[]` (_ex: `[10+INT]`_). De plus, un message est murmuré au MJ et comporte un bouton qui permet de sélectionner le token d'un PNJ et de faire le test de caractéristique.
  - `save XXX DD 0` suivi du nom d'une caractéristique XXX, de la difficulté DD d'un jet et de `0`, séparés par des espaces. L'effet est le même que ci-dessus, mais les DM sont affichés à 0.
  - `multi` : l'attaque permet d'atteindre plusieurs cibles avec un seul jet pour toucher, la fiche ne doit pas demander de cliquer sur la cible si l'option de configuration _Attaques ciblées_ est active.
  - `crit X xxxxx` suivi d'une valeur X de DM (peut être un jet de dés) et d'un intitulé xxxxx. La fiche ajoute une ligne supplémentaire de DM en cas de coup critique.
  - `seuil X xxxxx` suivi d'une valeur X et d'un intitulé xxxxx. Cet intitulé s'affiche si le jet de D20 atteint ou dépasse la valeur cible X. Ce texte est transformé par insertion de jets en ligne s'il y a lieu.

- Options d'attaques avec arguments :
  
  Ce paramètre est principalement utilisé par le script **COFantasy2**.
  Vous pouvez toutefois y indiquer l'option suivante reconnue directement par la fiche :
  - `fx: ` suivi du nom d'un FX Roll20 et d'un nombre facultatif de répétition

- Pour les armes de type _En main_, vous pouvez spécifier une liste de prédicats si l'arme est portée. Ce paramètre est utilisé par le script **COFantasy2**.
- Pour les armes de type _Trait_, vous pouvez spécifier le nom de la munition (utile si le suivi simplifié des munitions est activé dans la configuration) ainsi que le nombre dépensé par chaque attaque. La fiche crée automatiquement dans l'onglet _Equipement_ une ressource avec une propriété `type: munitions` si nécessaire, et la lie à l'attaque. Il faut ensuite modifier la quantité de munitions possédées, la ressource étant créée avec une valeur de 1.
- Vous pouvez utiliser le type _Trait_ pour une attaque liée à un autre type de ressource (une baguette contenant plusieurs charges d'un sort, un objet utilisable un certain nombre de fois par combat ou par jour). Il suffit ensuite de modifier la propriété `type: munitions` si besoin.
- Pour les armes de type _Jet_, vous pouvez spécifier le nombre disponible, nombre possédé et taux de perte. Ces paramètres sont utilisés par le script **COFantasy2**.

Un clic sur le bouton d20 permet de lancer le jet d'attaque et de DM dans le chat en tenant compte des divers paramètres.

A moins que l'option de configuration _Un seul jet d'attaque_ ne soit active, deux jets distincts d'attaque sont effectués, sauf si le PJ est _Affaibli_ ou _Immobilisé_. En cas de jet normal, prenez en compte le premier jet affiché. Prenez le plus élevé des deux jets si le PJ bénéficie d'un _dé bonus_ ou le moins élevé s'il subit un _dé malus_.

Si l'arme est maniée à deux mains et que le bouclier est équipé, le jet d'attaque n'est pas effectué, un message d'avertissement s'affiche à la place.

Si l'arme peut être maniée à une main ou à deux mains, les dés de DM peuvent être indiqués sous la forme `DM 1m/DM 2m` (_Ex. : `1d8/1d12`_). Un popup Roll20 s'affiche pour demander comment l'arme est maniée, à moins que le bouclier soit équipé, auquel cas ce sont les DM à une main qui sont pris en compte.

Le texte d'effet spécial est traité par la fiche pour substituer les jets en ligne comme décrit pour la description des [capacités]({{ site.baseurl }}/pc-abilities).

L'icone située à côté de **ARME/SORT** permet d'afficher un menu d'action dans le chat avec un bouton pour chaque jet d'attaque.

Si l'option _Attaques ciblées_ est active, cliquer sur le bouton d'attaque demande au joueur de sélectionner le token de la cible et le résultat du jet d'attaque est comparé à sa Défense pour en déterminer le succès ou l'échec.

Si l'icone _Manoeuvres_ est active, cliquer sur le bouton d20 de l'attaque affiche un popup Roll20 proposant de choisir une manoeuvre. Selon les propriétés de l'arme utilisée, les bonus accordés aux profils de combattants pour certaines manoeuvres sont pris en compte (règle du _Compagnon du joueur_). Si une manoeuvre a été effectuée, le jet de dommages n'apparaît pas dans le chat.

Le bouton d20 de l'attaque peut être épinglé dans la barre d'actions de Roll20 par glisser-déposer.

## Affichage des options tactiques

Si l'option _Options tactiques favorites_ est active, la liste déroulante des options standard est affichée au-dessus de la liste des attaques, ainsi qu'un nombre paramétrable (de 3 à 5) d'options tactiques spécifiques. Si le personnage en possède plus du nombre paramétré, la fiche affiche de préférence celle(s) dont le nom se termine par `*` (options favorites), sinon ce sont les 3 à 5 premières par ordre d'affichage dans le sous-onglet _Options_.

Il est ainsi possible d'activer ou de désactiver des options personnalisées directement depuis le sous-onglet _Attaques_.

La même icone _Interrupteur_ que celle disponible dans le sous-onglet _Buffs_ est disponible pour permettre l'activation et désactivation rapide de plusieurs buffs.

Une icone _Bouclier_ est disponible pour indiquer si la cible de la prochaine attaque subit un état préjudiciable qui réduit sa DEF de -5.

---

[Retour]({{ site.baseurl }}/pc-attribs)