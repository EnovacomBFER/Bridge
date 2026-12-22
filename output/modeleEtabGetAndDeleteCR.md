# Modèle Etablissement Get comptes rendus - Guide D'implementation Bridge v1.1.0

* [**Table of Contents**](toc.md)
* **Modèle Etablissement Get comptes rendus**

## Modèle Etablissement Get comptes rendus

La section ci-dessous explique comment un établissement peut récupérer les fichiers comptes rendus en format HL7 MDM via l'API Bridge. Vous y trouverez les étapes et les modalités pour récupérer ces messages conformément aux standards HL7, afin d'assurer une communication efficace et conforme avec le système cible.

La récupération d'un message HL7 MDM et sa suppression libère l'accès au message suivant. Ce processus est à répéter jusqu'à obtention de la totalité des fichiers.

## Récupération d'un message HL7 MDM

**Endpoint :** GET /eai/request/BRIDGE/ETABLISSEMENT/CR

**URL :** https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/CR

**Paramètres :**

| | | | |
| :--- | :--- | :--- | :--- |
| finess | Finess géographique de l'établissement émetteur | Texte | ✅ |

**Exemple de requête :**

```
    curl -X GET https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/CR \
  -H "finess: 830000000" \
  --cert /chemin/vers/certificat.pem \
  --key /chemin/vers/cle_privee.pem \
  --cacert /chemin/vers/ca_certificat.pem


```

**Exemple de retour si un fichier est présent (format XML) :**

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

**Exemple de retour si plus aucun fichier présent (format XML) :**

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

## Suppression d'un message HL7 MDM

**Endpoint :** DELETE /eai/request/BRIDGE/ETABLISSEMENT/CR/NomDuFichier

**URL :** https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/CR/NomDuFichier

**Paramètres :**

| | | | |
| :--- | :--- | :--- | :--- |
| finess | Finess géographique de l'établissement émetteur | Texte | ✅ |

**Exemple de requête :**

```
    curl -X DELETE https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/CR/NomDuFichier \
  -H "finess: 830000000" \
  --cert /chemin/vers/certificat.pem \
  --key /chemin/vers/cle_privee.pem \
  --cacert /chemin/vers/ca_certificat.pem


```

**Exemple de retour si fichier supprimé (format XML) :**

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

**Exemple de retour si fichier déjà supprimé (format XML) :**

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

