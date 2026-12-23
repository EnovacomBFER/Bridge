# Récupération des comptes rendus - Guide D'implementation Bridge v1.1.0

* [**Table of Contents**](toc.md)
* **Récupération des comptes rendus**

## Récupération des comptes rendus

Ce service permet à un établissement de récupérer les comptes rendus au format HL7 MDM T02 (version 2.6).

Le compte rendu est mis à disposition de deux établissements : le **demandeur** et l'**exécutant**. Chacun récupère et supprime son propre exemplaire. Pour l'exécutant, la mise à disposition est précédée d'un échange de messages SIU avec Bridge.

**Parcours du compte rendu :**

%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#D1E0D7', 'actorBorder': '#003F3A', 'actorTextColor': '#003F3A', 'actorLineColor': '#003F3A', 'signalColor': '#003F3A', 'signalTextColor': '#222222', 'labelBoxBkgColor': '#D1E0D7', 'labelBoxBorderColor': '#003F3A', 'labelTextColor': '#003F3A', 'loopTextColor': '#003F3A'}}}%% sequenceDiagram participant B as Bridge participant D as Établissement demandeur participant X as Établissement exécutant B->>B: Met à disposition le compte rendu du demandeur D->>B: Récupère le compte rendu (GET) B-->>D: Compte rendu (HL7 MDM) D->>B: Supprime le compte rendu (DELETE) B->>X: Envoie un message SIU S12 X-->>B: Répond par un message SIU S14 B->>B: Met à disposition le compte rendu de l'exécutant X->>B: Récupère le compte rendu (GET) B-->>X: Compte rendu (HL7 MDM) X->>B: Supprime le compte rendu (DELETE)

La récupération s'effectue message par message :

1. récupérer le message disponible ;
1. le supprimer, ce qui libère l'accès au message suivant ;
1. recommencer jusqu'à ce qu'il n'y ait plus de message.

### Récupération d'un message HL7 MDM

#### Récapitulatif

| | |
| :--- | :--- |
| Méthode | `GET` |
| Endpoint | `/eai/request/BRIDGE/ETABLISSEMENT/CR` |
| URL de recette | `https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/CR` |
| Format | HL7 MDM, dans une enveloppe XML |
| Authentification | [Certificat client TLS](authentification.md) |
| Contrat et tests | [Explorateur d'API et collections de test](apiExplorer.md) |

#### En-têtes HTTP

| | | |
| :--- | :--- | :--- |
| `finess` | FINESS géographique de l'établissement qui récupère les messages | ✅ |

#### Exemple de requête

```
curl -X GET "https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/CR" \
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
		<content>ContenuFichierHL7-MDM</content>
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

### Suppression d'un message HL7 MDM

#### Récapitulatif

| | |
| :--- | :--- |
| Méthode | `DELETE` |
| Endpoint | `/eai/request/BRIDGE/ETABLISSEMENT/CR/NomDuFichier` |
| URL de recette | `https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/CR/NomDuFichier` |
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
curl -X DELETE "https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/CR/NomDuFichier" \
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

