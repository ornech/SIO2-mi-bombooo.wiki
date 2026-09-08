Structure du fichier map.json

**`salles`** (tableau, à la racine du fichier) — contient l'ensemble des salles de la carte.

Chaque salle est un objet avec les champs suivants :

**`id`** (texte, obligatoire, unique)
Identifiant de la salle, utilisé par les portes des autres salles pour y faire référence. Convention : préfixé par le numéro de l'issue GitHub dont la salle est issue (ex. `us02-salon-est`) — sauf les salles du squelette de départ (`hall-principal`, `entree-chateau`), qui n'ont pas de préfixe.

**`description`** (texte, obligatoire)
Texte affiché au joueur à l'arrivée dans la salle.

**`objets`** (tableau, obligatoire — peut être vide)
Les objets présents dans la salle. Chaque objet a :
- `nom` (texte) — nom de l'objet.
- `visible` (booléen) — `true` si l'objet est visible dès l'arrivée, `false` s'il est caché et ne se découvre qu'en fouillant le meuble qui le contient.

**`mobilier`** (tableau, obligatoire — peut être vide)
Les meubles ou éléments de décor de la salle. Chaque élément a :
- `nom` (texte) — nom du meuble.
- `fouillable` (booléen) — `true` si le joueur peut le fouiller, `false` pour un élément purement décoratif.
- `contient` (tableau de textes, présent seulement si `fouillable: true`) — noms des objets révélés en fouillant ce meuble ; chaque nom doit correspondre exactement au `nom` d'un objet `visible: false` de la même salle.

**`portes`** (tableau, obligatoire — peut être vide)
Les connexions vers d'autres salles. Chaque porte a :
- `vers` (texte) — doit correspondre exactement à l'`id` d'une autre salle, existante ou à venir.
- `description` (texte) — texte affiché au joueur comme option de déplacement.


<img width="894" height="376" alt="image" src="https://github.com/user-attachments/assets/786291af-20a5-42ca-a94f-5b8fdaeb3746" />


``` json
{
  "salles": [
    {
      "id": "hall-principal",
      "description": "Un hall d'entrée aux murs lambrissés. Deux portes s'ouvrent de part et d'autre.",
      "objets": [],
      "mobilier": [],
      "portes": [
        { "vers": "us02-salon-est", "description": "Une porte à double battant" },
        { "vers": "us03-cuisine", "description": "Une porte basse en bois" }
      ]
    },
    {
      "id": "us02-salon-est",
      "description": "Un salon poussiéreux, les rideaux tirés.",
      "objets": [
        { "nom": "chandelier en argent", "visible": true }
      ],
      "mobilier": [
        { "nom": "commode en chêne", "fouillable": true, "contient": ["clé rouillée"] }
      ],
      "portes": [
        { "vers": "hall-principal", "description": "Une porte à double battant" }
      ]
    },
    {
      "id": "us03-cuisine",
      "description": "Une cuisine vide, les placards ouverts.",
      "objets": [],
      "mobilier": [],
      "portes": [
        { "vers": "hall-principal", "description": "Une porte basse en bois" }
      ]
    }
  ]
}
```
