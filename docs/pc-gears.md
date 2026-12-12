# Equipements

Cette section permet de tenir à jour l'inventaire du matériel possédé par le personnage.

Le trésor affiché est la somme de toutes les pièces dans la bourse du personnage. Selon l'option choisie, cette somme est convertie en pièces d'argent ou en pièces d'or.

Pour chaque élément de l'inventaire, vous indiquez :
- Le nom de la pièce d'équipement.
- Sa valeur d'encombrement (qui n'est utilisée que si la règle optionnelle d'encombrement est active).
- Le nombre de pièces d'équipement de ce type actuellement possédées par le PJ.
- Si l'équipement est actuellement porté (case à cocher).

Une section dépliante permet d'ajouter plus de détail :
- Un description longue de l'équipement.
- Une liste de propriétés (cf ci-dessous).
- Si cet équipement correspond à une arme pour laquelle un ligne d'attaque doit être ajoutée sur l'onglet [attributs](({{ site.baseurl }}/pc-attribs)).
- Une liste de prédicats si l'équipement est porté.

Une icone "bulle" permet d'afficher dans le chat Roll20 un message avec la description longue quand l'objet est utilisé.

Une icone "engrenage" permet d'afficher dans le chat Roll20 un message avec la liste éventuelle des propriétés de l'objet. Ce message est **toujours** public même si la fiche est configurée pour chuchoter les messages au MJ.

### Fonctions _Loot_

Si le script **ChatSetAttr** est installé dans la partie et que l'option de configuration correspondante est active, un bouton est ajouté dans ce message de chat produit par l'icone engrenage afin qu'un joueur puisse cliquer et ajouter cet objet à l'inventaire de son personnage.

Si ce script n'est pas installé, il est possible de coller un texte émis dans le chat depuis la fiche d'un PNJ ou d'un autre PJ, et le coller dans le champ _Description longue_ d'une ligne d'équipement crée manuellement. La fiche analyse le contenu de ce texte et assigne le nom, le détail et les propriétés de l'équipement.

## Propriétés d'équipement

Pour chaque pièce d'équipement, vous pouvez indiquer une liste de propriétés qui peuvent modifier d'autres sections de la fiche.

Cette liste de propriétés est à indiquer dans le champ de texte, une propriété/valeur par ligne.

La syntaxe de cette liste est la même que pour les [prédicats]({{ site.baseurl }}/pc-script).

Les codes et valeurs correspondantes que vous pouvez indiquer sont :

- Pour les armes :
  - `critique` : seuil de réussite critique
  - `dm-1m` : jet de DM quand l'arme est maniée à une main
  - `dm-2m` : jet de  DM quand l'arme est maniée à deux mains
  - `type-dm` : type de DM
  - `portee` : portée de l'arme à distance
  - `lancer` : portée de l'arme lancée
  - `usure` : seuil d'usure
  - `recharge` : type d'action pour recharger l'arme
  - `special` : valeur du champ _Spécial_
  - `atk` : nom de l'attribut attaque (si différent de celui par défaut)
    - `atkcac`, `atktir`, `atkmag`
    - `0` s'il n'y a pas de jet d'attaque à faire
  - `bonus-dm` : nom de la caractéristique à ajouter aux DM (si différent de celle par défaut)
  - `atkmods`, `mods` : modificateurs de l'attaque (liste de mots-clés séparés par des `,`)
  - `options` : options d'attaque (principalement pour le script **COFantasy2**). Toutes les valeurs des propriétés qui ne font pas partie de la liste ci-dessus sont ajoutées dans ce champ.

- Pour les protections (armures et boucliers) :
  - `bonus-def` : bonus apporté à la DEF par l'armure ou le bouclier
  - `armure` : bonus apporté à la DEF par l'armure
  - `armure-malus` : malus à l'AGI de l'armure portée
  - `bouclier` : bonus apporté à la DEF par le bouclier
  - `bouclier-malus` : malus à l'AGI du bouclier porté
  - `casque` : RD du casque contre les DM critiques
  - `casque-malus` : malus à la PER & Init du casque porté
  - `agi-max` : valeur maximum d'AGI pour port de l'armure

- Pour les armes magiques :
  - `magie` : valeur du bonus au jet pour toucher et DM
  - `magieAtt` : valeur du bonus magique au jet pour toucher
  - `magieDmg` : valeur du bonus magique aux DM (peut être un jet de dé)
  - `affutee` : pour réduire de 1 le seuil de critique et ajouter 1d4° DM en cas de coup critique
  - `element` : nom d'élément/substance pour ajouter une ligne de 1d4° DM élémentaires (2d4° si le nom de l'élément est suivi d'un espace et du mot `intense`)
  - `fleau` : nom d'un type de créature pour que Roll20 demande confirmation lors de l'attaque et qu'une ligne de 1d4° DM soit ajoutée si la créature ciblée est du même type

- Pour les autres types d'objet :
  - `bonus` : valeur du bonus de compétence, suivi d'un espace et du ou des noms des compétences ou des jets de capacités concernés. Séparez les noms par une virgule `,` le cas échéant. La fiche applique le bonus spécifié aux jets de capacités (sous-onglet _Jets_) ou de compétences (sous-onglet _Compétence_) correspondants.

## Equipement lié à la défense

Si vous cochez la case `Equipment porté` d'une armure ou d'un bouclier ou d'un casque, tout autre équipement de même nature qui était précédemment coché est décoché (une seule pièce portée à la fois), et les paramètres de calcul de la Défense sont automatiquement mis à jour à partir des propriétés.

Si aucune armure, aucun bouclier ou aucun casque n'est porté, la case correspondante de la Défense est décochée.

### Détermination de la nature de l'équipement

- Une pièce d'équipement est une armure
  - si elle a une propriété `armure` avec son bonus
  - ou si elle a une propriété `bonus-def` et que son nom ne contient pas le mot `bouclier`
- Une pièce d'équipement est un bouclier
  - si elle a une propriété `bouclier` avec son bonus
  - ou si elle a une propriété `bonus-def` et que son nom contient le mot `bouclier`
- Une pièce d'équipement est un casque si elle a une propriété `casque` avec sa RD

## Equipement lié à une attaque

Si vous cochez la case `A une attaque`, une ligne d'attaque est automatiquement ajoutée à la liste des attaques/armes du PJ. Elle est supprimée de cette liste si vous décochez la case.

La ligne d'attaque est créée en fonction des propriétés d'équipement que vous avez indiqué pour l'arme. De plus, la fiche vérifie les armes maîtrisées par le profil du personnage, et ajoute le modificateur d'attaque `deMalus` si le profil ne sait pas manier ce type d'arme, et murmure un message d'avertissement dans le chat Roll20.

Si l'arme possède la propriété `lancer`, la fiche crée deux lignes d'attaque : une pour le maniement au contact et une pour le lancer, sauf si le script **COFantasy2** est installé, auquel cas le modificateur `armeDeContact` est ajouté à la ligne d'attaque.

# Ressources

Dans cette section, vous pouvez renseigner une liste de ressources et de consommables.

Pour chaque élément de la liste, vous indiquez :
- Le nom de la ressource,
- Le nombre actuellement en possession du PJ,
- Une description longue optionnelle de la ressource,
- Une liste optionnelle de propriétés permettant de préciser la nature de la ressource.

Un bouton permet de décompter une ressource et éventuellement d'envoyer un message dans le chat Roll20 selon le type de ressource.

## Munitions

Si vous spécifiez une propriété `type: munitions`, la fiche recherche dans les attaques une ligne dont le type est _Trait_ et dont le nom de munition correspond au nom de la ressource. Elle établit la relation entre les deux éléments pour décrémenter la ressource à chaque attaque et afficher un message d'avertissement lorsque le personnage est à court de munitions.

## Potions de soins

Spécifiez la propriété `type: soins` pour une potion de soins. Quand vous cliquez sur le bouton _Consommable_, un message de chat indiquant le nombre de PV récupérés s'affiche. Par défaut, il s'agit d'une potion de soins standard permettant de récupérer 1d4° PV. Vous pouvez si besoin indiquer une formule de dés différente entre _[]_ à la suite du mot `soins`.

La fiche sélectionne automatiquement le meilleur bonus de caractéristique entre CHA, CON et +1.

_Ex :_
_Pour paramétrer une potion de récupération majeure, indiquez `type: soins [3d4°+CHA]`._

## Potions de mana

Spécifiez la propriété `type: mana` pour une potion de mana. Quand vous cliquez sur le bouton _Consommable_, un message de chat indiquant le nombre de PM récupérés s'affiche.

## Autres potions

Spécifiez la propriété `type: potion` pour un autre type de potion. Quand vous cliquez sur le bouton _Consommable_, les effets de la potion indiqués dans la description longue sont affichés dans un message de chat.

_Ex :_
_Pour paramétrer les Elixirs de guérison du Forgesort, indiquez `type: potion [2d4°+INT]`._

Si la description de la potion comporte le nom d'une caractéristique, la fiche sélectionne automatiquement le meilleur bonus de caractéristique entre celle-ci, CON et +1.

## Parchemins ou baguette de sorts

Spécifiez la propriété `type: parchemin` pour un parchemin de sort ou `type: baguette` pour une baguette de sort. Indiquez la description du sort dans la description longue. Quand vous cliquez sur le bouton _Consommable_, la description du sort s'affiche dans le chat, avec les paramètres et jets de dés éventuels substitués. Si le nombre disponible tombe à 0, le parchemin ou la baguette est supprimé de la liste.

## Grimoire

Spécifiez la propriété `type: grimoire` pour un sort inscrit dans un grimoire de pouvoir. Insérez la description du sort dans la description longue. Vous pouvez aussi indiquer `type: grimoire N` si un sort est inscrit N fois dans le grimoire, sinon la fiche considère qu'il n'est inscrit qu'une fois.

Quand vous cliquez sur le bouton _Consommable_, la description du sort s'affiche dans le chat, avec les paramètres et jets de dés éventuels substitués. La fiche décrémente un point de mana ou indique le nombre de PV à sacrifier si le personnage n'a plus de PM et souhaite utiliser la Brulûre de Mana.

Si la liste des ressources contient plusieurs éléments de type `grimoire`, une icone _Journal_ apparaît et permet de choisir le sort à lancer. Si tous les sorts du grimoire ont été utilisés, un message est chuchoté dans le chat Roll20 avec un bouton pour recharger les utilisations disponibles. Ce rechargement se produit également lorsque le personnage bénéficie d'une récupération complète.

## Ressource par combat

Spécifiez la propriété `type: combat N` pour une ressource qui peut être utilisée `N` fois par combat. Insérez dans la description longue l'effet obtenu en cas de consommation de la ressource. Cet effet s'affiche dans le chat, avec les paramètres et jets de dés éventuels substitués, quand vous cliquez sur le bouton _Consommable_.

Le nombre de ressources de ce type est réinitialisé lorsque le personnage bénéficie d'une récupération rapide ou complète.

## Ressource par jour

Spécifiez la propriété `type: jour N` pour une ressource qui peut être utilisée `N` fois par jour. Insérez dans la description longue l'effet obtenu en cas de consommation de la ressource. Cet effet s'affiche dans le chat, avec les paramètres et jets de dés éventuels substitués, quand vous cliquez sur le bouton _Consommable_.

Le nombre de ressources de ce type est réinitialisé lorsque le personnage bénéficie d'une récupération complète.

# Potions

Cette section n'apparait que si le script **COFantasy2** est installé dans la partie.

Elle permet de gérer une liste de potions de manière plus détaillée.

Pour chaque élément de la liste, vous indiquez :
- Le nom de la potion
- Sa localisation, à choisir entre main, ceinture et sac
- La quantité possédée
- Des effets supplémentaires pour la potion

# Munitions

Cette section n'apparait que si le script **COFantasy2** est installé dans la partie.

Elle permet de gérer une liste de munitions spéciales de manière plus détaillée que le suivi des munitions simplifié intégré de base à la fiche.

Pour chaque élément de la liste, vous indiquez :
- Le nom de la munition
- Son type (et donc le type d'arme susceptible de l'utiliser)
- Les quantités possédées courantes et maximum
- Le taux de perte de la munition une fois utilisée
- Les effets particuliers de la munition, exprimés comme une liste de mots-clefs
- Des effets étendus, exprimés avec la même syntaxe que les options d'attaque

# Equipement divers et notes

Ces deux zones de saisie libre permettent d'enregistrer des détails supplémentaires sur le matériel du PJ.

---

[Retour]({{ site.baseurl }}/pc-main)