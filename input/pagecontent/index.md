### Introduction

Ce guide est fourni par Enovacom pour aider les éditeurs et les établissements à comprendre :
- comment les données sont modélisées en FHIR dans la solution BRIDGE.
- comment utiliser les services Bridge, côté éditeur et côté établissement.

### Les échanges en un coup d'œil

Bridge relie les établissements et les éditeurs : ce que l'un envoie est mis à disposition de l'autre.

<div style="text-align: center;" class="mermaid">
%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#D1E0D7', 'actorBorder': '#003F3A', 'actorTextColor': '#003F3A', 'actorLineColor': '#003F3A', 'signalColor': '#003F3A', 'signalTextColor': '#222222', 'labelBoxBkgColor': '#D1E0D7', 'labelBoxBorderColor': '#003F3A', 'labelTextColor': '#003F3A', 'loopTextColor': '#003F3A'}}}%%
sequenceDiagram
    participant S as Établissement
    participant B as Bridge
    participant E as Éditeur
    S->>B: Identités, séjours, rendez-vous (HL7 2.5)
    B->>E: Identités, séjours, rendez-vous (FHIR)
    E->>B: Actes (JSON)
    B->>S: Actes (HPRIM XML)
    E->>B: Comptes rendus (JSON)
    B->>S: Comptes rendus (HL7 MDM)
</div>

| Échange | Côté éditeur | Côté établissement |
|---|---|---|
| Identités, séjours, rendez-vous | [Récupération (FHIR)](modeleEditeurGet.html) | [Envoi (HL7 2.5)](modeleEtab.html) |
| Actes | [Envoi (JSON)](modeleEditeurPostActe.html) | [Récupération (HPRIM XML)](modeleEtabGetAndDeleteActe.html) |
| Comptes rendus | [Envoi (JSON)](modeleEditeurPostJSONCR.html) | [Récupération (HL7 MDM)](modeleEtabGetAndDeleteCR.html) |
{: .my-ig-table}

### Champ d'application

Ce document vise à expliciter la modélisation FHIR définie par Enovacom concernant les objets en relation avec :
- le patient
- la venue du patient
- les rendez-vous du patient

**Modélisation Métier :**

<div style="text-align: center;">
    <img src="../input/images-source/ModelisationMetierBridge.png"  alt="Logo" width="450">
</div>

### Construction du guide

- L'onglet **Documentation générale** présente les ressources FHIR utilisées et le modèle FHIR adopté dans la solution Bridge.

- L'onglet **API Éditeurs** décrit les services destinés aux éditeurs.

- L'onglet **API Établissements** décrit les services destinés aux établissements.

- La page [Authentification et règles communes](authentification.html), présente dans ces deux onglets, regroupe les certificats, l'en-tête `finess` et les codes de retour.

- L'onglet **Ressources de conformité** décrit les différents profils et extensions utilisés.

- L'onglet **Autres ressources** donne accès à l'[explorateur d'API et aux collections de test](apiExplorer.html), aux nouveautés du guide, au téléchargement du package des profils et aux spécifications FHIR R4 et FR Core.

### Standards utilisés

Ce Guide d’implémentation est basé sur la version Release 4 de HL7 FHIR. Il dérive de l'[IG FrCore](https://hl7.fr/ig/fhir/core/) v2.1.0 publié par Interop'Santé dont Enovacom est membre actif. 

Le mapping HL7v2 FHIR s'appuie sur les travaux réalisés par IHE France concernant le [profil PAM](https://www.interopsante.org/f/0684e0c5ee4f9e19c61fc1bffc7c133e38e3e975/Publication-IHE_FRANCE_PAM_National_Extension_v2.11.1.pdf) dans sa version 2.11.1.

Les syntaxes retenues sont le JSON et le XML pour la représentation des ressources FHIR.

### Auteurs et contributeurs 

|**Role**	|**Nom**	|**Organisation**
|Auteur	|Georges-Alexandre CHASTIN	|Enovacom
|Auteur |Marie-Pierre Lahmadi       |Enovacom
|Auteur |Benjamin FERNANDEZ         |Enovacom
