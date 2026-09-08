``` json
{
  "id": "us02-salon-est",
  "description": "Un salon poussiéreux, les rideaux tirés.",
  "objets": [
    { "nom": "chandelier en argent", "visible": true },
    { "nom": "lettre froissée", "visible": false }
  ],
  "mobilier": [
    { "nom": "commode en chêne", "fouillable": true, "contient": ["lettre froissée"] },
    { "nom": "tableau mural", "fouillable": false }
  ],
  "portes": [
    { "vers": "hall-principal", "description": "Une porte à double battant" }
  ]
}
```
