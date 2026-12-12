# Jets de compétences

Ce sous-onglet n'apparaît que si la règle optionnelle est activée dans l'onglet _Configuration_ de la fiche.

- Cliquez sur le nom de la compétence pour faire un jet dans le chat Roll20.
- La caractéristique la plus souvent utilisée est indiquée par défaut mais vous pouvez la changer selon les circonstances.
- Le choix _Demander_ permet d'afficher un popup Roll20 pour sélectionner la caractéristique au moment du jet. La liste des caractéristiques affichée dans le popup est restreinte (par les règles pour les compétences _Athlétisme_ et _Equitation_, par la configuration pour les compétences personnalisées).
- Indiquez le bonus de compétence qui s'ajoute au jet. La fiche vérifie que ce bonus reste dans les limites définies par les règles (niveau+5, +15 maximum).
- Si un objet possédé par le personnage peut octroyer un bonus au jet de compétence (l'équipement comporte une propriété `bonus: competence +X`), alors le nom de cet objet est affiché, précédé d'un `+` si la case _Equipé_ est cochée dans la section Equipement.

A moins que l'option de configuration _Un seul jet de compétence_ ne soit active ou que le PJ ne soit _Affaibli_, deux jets distincts sont effectués. En cas de jet normal, prenez en compte le premier jet affiché. Prenez le plus élevé des deux jets si le PJ bénéficie d'un _dé bonus_ ou le moins élevé s'il subit un _dé malus_.

---

[Retour]({{ site.baseurl }}/pc-abilities)