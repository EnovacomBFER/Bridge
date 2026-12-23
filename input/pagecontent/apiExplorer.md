Cette page présente le contrat de tous les services Bridge, côté éditeurs et côté établissements, au format OpenAPI. Elle donne aussi accès aux collections prêtes à l'emploi pour tester le bac à sable.

<p><a href="api-explorer.html" target="_blank" rel="noopener"><strong>Ouvrir l'explorateur en plein écran</strong></a></p>

### Téléchargements

| Fichier | Usage |
|---|---|
| [Collection Postman](Bridge-Postman.zip) | Collection, environnement « Bac à sable » et mode d'emploi |
| [Collection Bruno](Bridge-Bruno.zip) | Collection prête à ouvrir, certificat client préconfiguré pour l'hôte du bac à sable |
| [Collection Insomnia](Bridge-Insomnia.zip) | Export à importer dans Insomnia, avec l'environnement « Bac à sable » |
| [Contrat OpenAPI (YAML)](bridge-openapi.yaml) | Source du contrat, importable dans la plupart des outils |
| [Contrat OpenAPI (JSON)](bridge-openapi.json) | Même contenu, au format JSON |
{: .my-ig-table}

### Tester le bac à sable

1. **Obtenir un certificat.** L'accès au bac à sable nécessite le certificat client (`.p12`) fourni par Enovacom. Voir [Authentification et règles communes](authentification.html).
2. **Importer une collection** dans l'outil de votre choix, puis sélectionner l'environnement « Bac à sable ».
3. **Déclarer le certificat** dans l'outil pour l'hôte `eie-bridge-recette.nd.care`. La marche à suivre pour chaque outil figure dans le fichier `LISEZMOI.txt` de la collection.
4. **Enchaîner les requêtes.** Les identifiants utiles (identifiant du patient, nom du fichier à supprimer) sont repris automatiquement d'une requête à l'autre.

Le bac à sable ne contient que des données fictives. Son adresse contient « recette » pour des raisons historiques.

### Explorateur

L'explorateur est en lecture seule : le certificat client ne peut pas être présenté depuis cette page. Les appels se font depuis les collections ci-dessus.

<iframe src="api-explorer.html" title="Explorateur d'API Bridge" style="width:100%; height:1500px; border:1px solid #D1E0D7; border-radius:4px;"></iframe>
