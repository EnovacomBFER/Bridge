# Récupération des actes - Guide D'implementation Bridge v1.1.0

* [**Table of Contents**](toc.md)
* **Récupération des actes**

## Récupération des actes

Ce service permet à un établissement de récupérer la facturation des actes au format HPRIM XML.

**Déroulement :**

%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#D1E0D7', 'actorBorder': '#003F3A', 'actorTextColor': '#003F3A', 'actorLineColor': '#003F3A', 'signalColor': '#003F3A', 'signalTextColor': '#222222', 'labelBoxBkgColor': '#D1E0D7', 'labelBoxBorderColor': '#003F3A', 'labelTextColor': '#003F3A', 'loopTextColor': '#003F3A'}}}%% sequenceDiagram participant E as Établissement participant B as Bridge loop Tant qu'un message est disponible E->>B: Récupère le message (GET) B-->>E: Message E->>B: Supprime le message (DELETE) B-->>E: Confirmation end E->>B: Récupère le message (GET) B-->>E: Aucun message (204)

La récupération s'effectue message par message :

1. récupérer le message disponible ;
1. le supprimer, ce qui libère l'accès au message suivant ;
1. recommencer jusqu'à ce qu'il n'y ait plus de message.

### Récupération d'un message HPRIM XML

#### Récapitulatif

| | |
| :--- | :--- |
| Méthode | `GET` |
| Endpoint | `/eai/request/BRIDGE/ETABLISSEMENT/ACTE` |
| URL de recette | `https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/ACTE` |
| Format | HPRIM XML, dans une enveloppe XML |
| Authentification | [Certificat client TLS](authentification.md) |
| Contrat et tests | [Explorateur d'API et collections de test](apiExplorer.md) |

#### En-têtes HTTP

| | | |
| :--- | :--- | :--- |
| `finess` | FINESS géographique de l'établissement qui récupère les messages | ✅ |

#### Exemple de requête

```
curl -X GET "https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/ACTE" \
  -H "finess: 830000000" \
  --cert-type P12 \
  --cert client.p12 \
  --pass "$P12_PASSWORD" \
  --cacert ca-cert.pem

```

#### Réponse

**Un message est présent (format XML) :**

```
<?xml version="1.0" encoding="UTF-8"?>
<enovacomMessage>
	<rows>
		<responseInformation>
			<contentType>application/octet-stream</contentType>
			<statusCode>200</statusCode>
		</responseInformation>
		<responseHeader>
			<User-Agent>BRIDGE</User-Agent>
			<Content-disposition>attachment;filename=NomDuFichier</Content-disposition>
			<otherHeaders>
				<otherHeader>
					<name>Link</name>
					<value>&lt;https://HostRequestURINomDuFichier;&gt;; rel="acte"; method="DELETE"</value>
				</otherHeader>
			</otherHeaders>
		</responseHeader>
		<content>ContenuFichierHPRIM-XML</content>
	</rows>
</enovacomMessage>

```

**Plus aucun message présent (format XML) :**

```
<?xml version="1.0" encoding="UTF-8"?>
<enovacomMessage>
	<rows>
		<responseInformation>
			<statusCode>204</statusCode>
		</responseInformation>
		<responseHeader>
			<otherHeaders>
 </otherHeaders>
		</responseHeader>
	</rows>
</enovacomMessage>

```

### Suppression d'un message HPRIM XML

#### Récapitulatif

| | |
| :--- | :--- |
| Méthode | `DELETE` |
| Endpoint | `/eai/request/BRIDGE/ETABLISSEMENT/ACTE/NomDuFichier` |
| URL de recette | `https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/ACTE/NomDuFichier` |
| Format | XML (réponse) |
| Authentification | [Certificat client TLS](authentification.md) |
| Contrat et tests | [Explorateur d'API et collections de test](apiExplorer.md) |

`NomDuFichier` est le nom indiqué dans l'élément `Content-disposition` de la réponse de récupération.

#### En-têtes HTTP

| | | |
| :--- | :--- | :--- |
| `finess` | FINESS géographique de l'établissement qui récupère les messages | ✅ |

#### Exemple de requête

```
curl -X DELETE "https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/ACTE/NomDuFichier" \
  -H "finess: 830000000" \
  --cert-type P12 \
  --cert client.p12 \
  --pass "$P12_PASSWORD" \
  --cacert ca-cert.pem

```

#### Réponse

**Message supprimé (format XML) :**

```
<?xml version="1.0" encoding="UTF-8"?>
<enovacomMessage>
	<rows>
		<responseInformation>
			<contentType>text/plain;charset="utf-8"</contentType>
			<statusCode>200</statusCode>
		</responseInformation>
		<responseHeader>
			<User-Agent>BRIDGE</User-Agent>
		</responseHeader>
		<content>Fichier NomDuFichier supprimé</content>
	</rows>
</enovacomMessage>

```

**Message déjà supprimé (format XML) :**

```
<?xml version="1.0" encoding="UTF-8"?>
<enovacomMessage>
	<rows>
		<responseInformation>
			<statusCode>204</statusCode>
		</responseInformation>
		<responseHeader>
			<otherHeaders>
 </otherHeaders>
		</responseHeader>
	</rows>
</enovacomMessage>

```

### Règles communes

Les certificats, l'en-tête `finess` et les codes de retour sont décrits dans la page [Authentification et règles communes](authentification.md).

