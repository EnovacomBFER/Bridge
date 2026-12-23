# Envoi des comptes rendus - Guide D'implementation Bridge v1.1.0

* [**Table of Contents**](toc.md)
* **Envoi des comptes rendus**

## Envoi des comptes rendus

Ce service permet à un éditeur de transmettre des comptes rendus au format JSON via HTTPS. Bridge les transforme en messages HL7 MDM T02 (version 2.6) et les met à disposition de l'établissement demandeur et de l'établissement exécutant.

**Parcours du compte rendu :**

%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#D1E0D7', 'actorBorder': '#003F3A', 'actorTextColor': '#003F3A', 'actorLineColor': '#003F3A', 'signalColor': '#003F3A', 'signalTextColor': '#222222', 'labelBoxBkgColor': '#D1E0D7', 'labelBoxBorderColor': '#003F3A', 'labelTextColor': '#003F3A', 'loopTextColor': '#003F3A'}}}%% sequenceDiagram participant ED as Éditeur participant B as Bridge participant D as Établissement demandeur participant X as Établissement exécutant ED->>B: Envoie le compte rendu (POST JSON) B->>B: Transforme en HL7 MDM T02 D->>B: Récupère puis supprime le compte rendu X->>B: Récupère puis supprime le compte rendu

### Récapitulatif

| | |
| :--- | :--- |
| Méthode | `POST` |
| Endpoint | `/eai/request/BRIDGE/JSON_CR` |
| URL de recette | `https://eie-bridge-recette.nd.care/eai/request/BRIDGE/JSON_CR` |
| Format | `application/json` |
| Authentification | [Certificat client TLS](authentification.md) |
| Contrat et tests | [Explorateur d'API et collections de test](apiExplorer.md) |

### En-têtes HTTP

| | | |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | ✅ |
| `Accept` | `application/json` | ✅ |
| `finess` | FINESS géographique de l'établissement émetteur | ✅ |

### Exemple de requête

```
curl -X POST "https://eie-bridge-recette.nd.care/eai/request/BRIDGE/JSON_CR" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "finess: 830000000" \
  --cert-type P12 \
  --cert client.p12 \
  --pass "$P12_PASSWORD" \
  --cacert ca-cert.pem \
  --data @cr.json

```

### Contenu à envoyer

#### Document (obligatoire)

| | |
| :--- | :--- |
| `document.creationDate` | Date de création du document. |
| `document.content` | Compte rendu encodé en base 64. |
| `document.mimeType` | Type du document :`application/pdf`. |

#### Patient

| | |
| :--- | :--- |
| `patient.birthname` | Nom de naissance. |
| `patient.firstname` | Prénom de naissance. |
| `patient.usual_name` | Nom d’usage. |
| `patient.usual_firstname` | Prénom d’usage. |
| `patient.birthdate` | Date de naissance. |
| `patient.birthplace` | Code INSEE du lieu de naissance, sur 5 caractères. |
| `patient.sex` | Sexe codé`F`,`M`ou`O`. |
| `patient.identifiers` | Liste d’identifiants contextuels, par exemple IPP, INS, RRI, numéro de sécurité sociale ou identifiant patient. |

#### Professionnel de santé

| | |
| :--- | :--- |
| `requestAuthor.firstname` | Prénom du professionnel de santé demandeur. |
| `requestAuthor.lastname` | Nom du professionnel de santé demandeur. |
| `responseAuthor.firstname` | Prénom du professionnel de santé exécutant. |
| `responseAuthor.lastname` | Nom du professionnel de santé exécutant. |

L’établissement (`healthcareProvider`) comprend :

* `finess` : FINESS géographique de l'établissement ;
* `identifiers` : identifiants contextuels, par exemple FINESS ou identifiant de l’annuaire.

Un identifiant contextuel peut comporter les propriétés suivantes :

| | |
| :--- | :--- |
| `identifier` | Valeur de l’identifiant. |
| `domain` | Domaine de l’identifiant. |
| `assigner` | Organisme émetteur. |
| `assignerURI` | URI de l’organisme émetteur. |

#### Exemple de contenu

L’exemple ci-dessous reprend la structure des objets attendus. Il s’agit d’un modèle à adapter.

```
{
	"transmissionId": "1.2.250.1.59.859.2.4159762496.44649.1779868144.616114.test-20261123153042",
	"source": {
		"xCaseId": "1.2.250.1.59.859.2.4159762496.44649.1779868144.616114",
		"stepId": "test-20261123153042",
		"templateCode": "xds_demande_generique"
	},
	"document": {
		"type": "Demande de téléexpertise",
		"title": "Avis de téléexpertise - Pneumologie",
		"creationDate": "2026-09-03T10:00:00+00:00",
		"fileName": "Compte-rendu_CONNAN_Marguerite_20260903.pdf",
		"mimeType": "application/pdf",
		"content": "contenu_encode_base64"
			},
	"patient": {
		"birthname": "CONNAN",
		"usual_name": "LEGRAND",
		"given_name_list": "Marguerite Jeanne Yvette",
		"firstname": "Marguerite",
		"usual_firstname": "Jeanne",
		"birthdate": "1918-05-16",
		"birthplace": "22278",
		"sex": "F",
		"multiple_birth_order": null,
		"encounterId": "ENC-2026-09-03-004",
		"encounterClass": "AMB",
		"encounterDateStart": "2026-09-03",
		"encounterDateEnd": null,
		"identifiers": [
			{
				"identifier": "2250575256189",
				"domain": "INS-NIR",
				"assigner": "INS",
				"assignerURI": "urn:oid:1.2.250.1.213.1.4.8"
			},
			{
				"identifier": "545434415",
				"domain": "IPP",
				"assigner": "130000000",
				"assignerURI": "urn:oid:1.2.250.1.71.4.2.2.130000000.patient"
			}
		]
	},
	"requestAuthor": {
		"login": "requester",
		"firstname": "Request",
		"lastname": "Author",
		"identifiers": [
		],
		"healthcareProvider": {
			"name": "ETABLISSEMENT_1",
			"publicAet": "ETAB1_AET",
			"finess": "130000000",
			"identifiers": [
				{
					"identifier": "130000000",
					"domain": "FINESS-G",
					"assigner": null,
					"assignerURI": null
				}
			]
		},
		"healthcareService": null
	},
	"responseAuthor": {
		"login": "jrousseau",
		"firstname": "Jean",
		"lastname": "ROUSSEAU",
		"identifiers": [
			{
				"identifier": "99700777688",
				"domain": "RPPS",
				"assigner": "ANS",
				"assignerURI": null
			}
		],
		"healthcareProvider": {
			"name": "ETABLISSEMENT_2",
			"publicAet": "ETAB2_AET",
			"finess": "830000000",
			"identifiers": [
				{
					"identifier": "830000000",
					"domain": "FINESS-G",
					"assigner": null,
					"assignerURI": null
				}
			]
		},
		"healthcareService": {
			"name": "Service de Pneumologie",
			"identifiers": [
				{
					"identifier": "3e479d1d-3b07-57f7-22f7-fd8011668010",
					"domain": "healthcare_service",
					"assigner": "runtime",
					"assignerURI": null
				}
			]
		}
	}
		}

```

### Règles communes

Les certificats, l'en-tête `finess` et les codes de retour sont décrits dans la page [Authentification et règles communes](authentification.md).

