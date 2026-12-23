# Enovacom Bridge - Explorateur d'API

Collections de test :
[Postman](Bridge-Postman.zip)
[Bruno](Bridge-Bruno.zip)
[Insomnia](Bridge-Insomnia.zip)
Contrat :
[OpenAPI (YAML)](bridge-openapi.yaml)
[OpenAPI (JSON)](bridge-openapi.json)

**Explorateur en lecture seule.**Le bac à sable exige un certificat client (
`.p12`) fourni par Enovacom : les appels de test se font depuis Postman, Bruno ou Insomnia, où le certificat se configure pour l'hôte
`eie-bridge-recette.nd.care`. La marche à suivre figure dans le fichier
`LISEZMOI.txt`de chaque collection. Les notifications d'abonnement, envoyées par Bridge vers l'éditeur, figurent dans la section
**Webhooks**en bas de page.

