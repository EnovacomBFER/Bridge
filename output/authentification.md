# Authentification et règles communes - Guide D'implementation Bridge v1.1.0

* [**Table of Contents**](toc.md)
* **Authentification et règles communes**

## Authentification et règles communes

Cette page regroupe les règles valables pour tous les services Bridge, éditeurs et établissements : certificats, en-tête `finess` et codes de retour.

### Principe

L'accès à l'API nécessite une **authentification mutuelle TLS** (mTLS) sur l'ensemble des endpoints HTTPS :

* le **serveur** présente son certificat au client ;
* le **client** présente son certificat au serveur ;
* les deux certificats sont validés avant l'établissement de la connexion.

### Certificats

Les certificats X.509 nécessaires à l'authentification mutuelle sont **fournis par Enovacom** et émis par l'**IGC-Santé**, l'infrastructure de gestion de clés de l'Agence du Numérique en Santé.

| | |
| :--- | :--- |
| Format | X.509, livré dans un fichier PKCS#12 (`.p12`) |
| Algorithme | RSA 2048 bits minimum ou ECDSA |
| Autorité de certification | IGC-Santé |

Pour se connecter à l'API, le client doit disposer des éléments suivants. Leurs noms sont repris dans tous les exemples de ce guide :

| | |
| :--- | :--- |
| `client.p12` | Certificat client et clé privée associée |
| `P12_PASSWORD` | Variable d'environnement contenant le mot de passe du fichier`.p12` |
| `ca-cert.pem` | Certificat de l'autorité de certification IGC-Santé |

### Exemple de requête

```
curl -X GET "https://eie-bridge-recette.nd.care/eai/request/fhir/Patient?active=true" \
  --cert-type P12 \
  --cert client.p12 \
  --pass "$P12_PASSWORD" \
  --cacert ca-cert.pem

```

Le mot de passe est lu dans une variable d'environnement, pour ne pas l'écrire en clair dans la commande.

**Alternative au format PEM :** si l'outil utilisé n'accepte pas le format `.p12`, extraire le certificat et la clé privée, puis les fournir séparément.

```
openssl pkcs12 -in client.p12 -clcerts -nokeys -out client-cert.pem
openssl pkcs12 -in client.p12 -nocerts -out client-key.pem

curl -X GET "https://eie-bridge-recette.nd.care/eai/request/fhir/Patient?active=true" \
  --cert client-cert.pem \
  --key client-key.pem \
  --cacert ca-cert.pem

```

La clé privée extraite reste protégée par un mot de passe, demandé à chaque appel.

Pour tester sans écrire de commande, des collections Postman, Bruno et Insomnia sont disponibles dans la page [Explorateur d'API et collections de test](apiExplorer.md).

### En-tête finess

L'en-tête HTTP `finess` identifie l'établissement concerné par son numéro FINESS géographique. Il est **obligatoire** sur tous les services dont l'adresse commence par `/eai/request/BRIDGE/`.

```
finess: 830000000

```

Pour les requêtes FHIR (`/eai/request/fhir/`), l'établissement est précisé par le paramètre `organization.identifier` de la recherche de patient.

### Codes de retour

| | | |
| :--- | :--- | :--- |
| 200 | Succès | - |
| 204 | Aucun message disponible, ou message déjà supprimé (services de récupération des établissements) | - |
| 400 | Paramètres invalides | Corriger la syntaxe |
| 404 | Ressource non trouvée | Vérifier les paramètres |
| 500 | Erreur serveur | Contacter l'équipe technique |

