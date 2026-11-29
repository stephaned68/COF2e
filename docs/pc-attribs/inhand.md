# Sous-onglet _En main_

Ce sous-onglet permet de définir les objets en main principale et main gauche/secondaire et les potions attachées à la ceinture.

## En main

En main principale, on peut équiper :
- L'une des armes indiquées dans l'onglet Attaques
  
  Les armes _naturelles_ et les _sortilèges_ ne sont pas pris en compte dans la liste
- Une torche,
- Un autre objet.

En main secondaire, on peut équiper :
- Une autre arme,
- L'arme à deux mains choisie en main principale,
- Un bouclier,
- Une torche,
- Un autre objet.

Les règles suivantes s'appliquent :
- Si l'arme équipée en main principale est une arme à deux mains, la main secondaire prend automatiquement la valeur _Tenu à deux mains_.
- Si la main secondaire tient un autre objet que le bouclier, le case _Equipé_ correspondante dans la Défense est décochée.

Selon qu'une arme est équipée ou non, un bouton _d20_ apparaît en regard de chaque main et permet de lancer l'attaque en question.

**NB** : _Les listes déroulantes d'objet sont chargées à l'ouverture de la fiche. En cas de modification de la liste des attaques, il est nécessaire de fermer et ré-ouvrir la fiche._

De plus, selon le type d'armes actuellement en main, une troisième ligne avec un bouton _d20_ peut apparaître pour effectuer deux attaques avec les règles de combat à deux armes (règles p215).

**NB** : _Pour des raisons techniques propres à Roll20, l'utilisation de ce bouton est incompatible avec l'option **Attaques ciblées**. Celle-ci est donc temporairement désactivée et la cible des deux attaques n'est pas demandée par la fiche._

## A la ceinture

Deux emplacements sont disponibles pour porter une potion à la ceinture (cf Compagnon du joueur).

Les listes déroulantes sont chargées avec certains consommables de la section _Ressources_.
- La propriété `type` doit être `soins`, `mana` ou `potion`.
- Le nombre de consommables doit être supérieur à 0.

Un bouton _d20_ apparaît en regard de chaque emplacement non vide, et permet d'utiliser le consommable. L'emplacement de la ceinture est aussitôt vidé et la liste des consommables mise à jour, au cas où la dernière ressource aurait été consommée.

---

[Retour]({{ site.baseurl }}/pc-attribs)