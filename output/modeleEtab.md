# Envoi des identités, séjours et rendez-vous - Guide D'implementation Bridge v1.1.0

* [**Table of Contents**](toc.md)
* **Envoi des identités, séjours et rendez-vous**

## Envoi des identités, séjours et rendez-vous

Ce service permet à un établissement d'envoyer ses identités, séjours et rendez-vous sous forme de messages HL7 2.5 (ADT ou SIU).

### Récapitulatif

| | |
| :--- | :--- |
| Méthode | `POST` |
| Endpoint | `/eai/request/BRIDGE/ETABLISSEMENT/` |
| URL de recette | `https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/` |
| Format | HL7 2.5 (`application/hl7-v2`) |
| Authentification | [Certificat client TLS](authentification.md) |
| Contrat et tests | [Explorateur d'API et collections de test](apiExplorer.md) |

### En-têtes HTTP

| | | |
| :--- | :--- | :--- |
| `Content-Type` | `application/hl7-v2` | ✅ |
| `finess` | FINESS géographique de l'établissement émetteur | ✅ |

### Exemple de requête

```
curl -X POST "https://eie-bridge-recette.nd.care/eai/request/BRIDGE/ETABLISSEMENT/" \
  -H "Content-Type: application/hl7-v2" \
  -H "finess: 830000000" \
  --cert-type P12 \
  --cert client.p12 \
  --pass "$P12_PASSWORD" \
  --cacert ca-cert.pem \
  --data-binary @message.hl7

```

### Contenu à envoyer

Le corps de la requête contient le fichier HL7 2.5 de l'établissement (obligatoire).

### Réponse

**Message intégré (format XML) :**

```
<enovacomMessage>
   <status>
      <code>200</code>
      <libelle></libelle>
   </status>
   <responseHeader>
      <Cache-Control>no-cache, no-store, max-age=0, must-revalidate</Cache-Control>
      <Date>Tue, 03 Mar 2026 11:23:03 GMT</Date>
      <Pragma>no-cache</Pragma>
      <Transfer-Encoding>chunked</Transfer-Encoding>
      <Location></Location>
      <Server>nginx</Server>
      <Vary>Access-Control-Request-Headers</Vary>
      <Vary>Access-Control-Request-Method</Vary>
      <Vary>Origin</Vary>
      <Content-Location></Content-Location>
      <Content-Type>application/fhir+json;charset=UTF-8</Content-Type>
      <Expires>0</Expires>
   </responseHeader>
   <content>Retour de l'intégration dans la base patient en B64 ( format JSON ) </content>
</enovacomMessage>

```

### Règles communes

Les certificats, l'en-tête `finess` et les codes de retour sont décrits dans la page [Authentification et règles communes](authentification.md).

