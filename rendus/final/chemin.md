# Le chemin — 04/12/2026

> 5 pages au plus : la frise (2 p.), le registre en version courte (2 p., `registre-court.md`), les trois hypothèses qui nous ont coûté le plus cher (1 p.).
> Chaque ligne renvoie à une entrée du journal (annexe A) et aux versions déposées aux dates du calendrier.

## 1. Frise, sortie après sortie

| Sortie (date) | Ce qui arrive | Pistes ouvertes | Pistes fermées | Décision (tranchée par le chef de projet) | Versions déposées |
|---|---|---|---|---|---|
| **R0** (05/11, 8h20) | La DG demande une « plateforme pilotée par la donnée » et de l'IA anti-réhospitalisation. Aucune décision n'est nommée. Le contrat Vitalink est tronqué. | Cadrer sur une décision quotidienne du centre de suivi (H1). Valeur de départ via le DIM (H2). Obtenir l'annexe 3 (H3, H4). | Aucune. Le data lake est écarté sans être fermé : aucune décision ne le justifie. | Avancer sur H1–H8 sans attendre de réponse. | Registre créé (H1–H8). L1 v1. |
| **R1** (05/11, 11h30) | Le besoin réel : trier les alertes de nuit, une infirmière pour ≈ 1 600 patients. Enveloppe de 900 k€, dont une part dépend de l'ARS. Le DIM juge le PMSI fiable. | PMSI comme socle. Tri des alertes plutôt que des rappels. Attendre l'ARS avant de figer le budget. | Toucher au codage PMSI. Capteurs en plus (ECG). Un score sans validation de la CME. | L1 centrée sur le tri de nuit (H9). Cible −15 % (H14). | **Rendu 1 (05/11, 15h30)** : L1 v2, L2 v1, entrées R0–R2. |
| **R2** (05/11, 14h) | L'oxymètre fait 99,99 % du volume (≈ 7,6 To/an). Le DPI n'a pas d'API : export complet de 2 Go chaque nuit. L'équipe SI n'a aucun profil data. | Partir des mesures brutes. Choisir la cadence de relève de l'API. Comparer un hébergeur de santé aux serveurs sur site. | Run assuré par l'équipe SI seule (H16). | L2 v1 sur 9 sources avec les volumes de R2. | (inclus au rendu 1) |
| **R3** (06/11, 11h30) | Vitalink est propriétaire des données brutes et peut les réutiliser (art. 7.3). Aucune AIPD. Un patient demande ses données. | Export de l'historique (60 jours, facturé). Contrat à modifier (art. 7.3–7.5). AIPD avec la DPO. | Vitalink simple sous-traitant (H4). Le formulaire d'admission actuel comme information des patients. | Le droit avant l'architecture : aucun schéma avant hébergement, propriété et durée de conservation. | **Rendu 2 (06/11, 13h)** : entrée R3, réponse au patient, registre. |
| *Autonomie* (06/11 → 29/11) | — | Seuils par patient. Le premier livrable reste hors dispositif médical (H25). | — | Tableau de nuit sans classement calculé (H25). Durées de conservation (H26). | **Rendu 3 (29/11)** : L1 v3, L2 v3, L3 v1, H25–H28. |
| **R4** (30/11, 14h) | Audit : 14 % à 30 jours (19 % sans suivi), 41 % d'alertes sans gravité, 47 min la nuit. PMSI à 18 % d'erreurs dans les 3 établissements rachetés. Hébergeur sous contrat jusqu'au 31/01/2028. | Indicateur secondaire rapide (délai de nuit). Réversibilité de l'hébergement. Indicateur à part pour les 3 rachetés. | La fiabilité du PMSI pour tous. Plus d'alertes. Un nouvel hébergeur dès maintenant, ou les serveurs sur site. | Cible 13 % (H29), délai ≤ 30 min (H30). Hébergeur actuel (D1). Lot quotidien (D2). 3 rachetés exclus (D3). | **Rendu 4 (30/11, 19h)** : L1 v4, L2 v4, L3 v2, **L4 v1**, entrées R4 et R5. |
| **R5** (30/11, 18h) | L'ARS finance la télésurveillance, pas le score. Enveloppe de **630 k€**. | Retirer le score en bloc. Refaire le budget sur 630 k€. | Un budget construit sur 900 k€. | Le cœur du projet ne bouge pas. Retrait du score à trancher en L5. **Écart signalé** : L4 v1 compte encore 900 k€ et G3. | (inclus au rendu 4) |
| **R6** (03/12, 9h45) | Aucun profil data en interne. Recrutement ≈ 4 mois, 75 k€/an. Prestataire à 650 € HT/jour. | Faire faire le build, garder la connaissance. Passation testée. Renfort ponctuel. | Attendre le recrutement. Tout sous-traiter. Renfort fixe de 0,5 ETP. Plateforme payante. Data scientist. | 2 data engineers prestataires, puis 1 interne. Score retiré. ≈ 561 k€ sur 630 k€. | **Rendu 5 (03/12, 12h15)** : **L5 v2** (L5 v1 remplacée le même jour), entrée R6. |
| *Dossier final* (04/12) | — | — | — | Écarts signalés en R5 et R6 corrigés : L1 v5, L2 v5, L3 v3, L4 v2 (sans score), L5 v3 (73 j au lieu de 73,33 j). | **Rendu 6 (04/12, 9h30)** |

**Bilan** : 44 hypothèses posées, 33 ouvertes, 5 confirmées (H2, H6, H9, H10, H16) et 6 tombées (H1, H4, H8, H14, H31, H34). Aucune n'a été supprimée (registre court ci-après, registre complet en annexe B).

## 2. Registre (version courte)

→ `registre-court.md` (inséré ici à l'export).

## 3. Les trois hypothèses qui nous ont coûté le plus cher

| Hypothèse | Ce qu'on a supposé | Ce que ça a coûté | Ce qu'on referait |
|---|---|---|---|
| **H34** (posée R4, tombée R6) | Un data engineer interne fait tourner la plateforme dès l'année 1, avec un renfort de 0,5 ETP. | L5 v1 (≈ 286 k€) a été refaite le jour même en L5 v2 (≈ 561 k€). Il a fallu ajouter 2 prestataires de build, un chef de projet et une passation. On savait pourtant depuis R2 qu'il n'y avait aucun profil data (H16). | Chiffrer le **délai de recrutement** dès L4 v1. Une équipe vide au départ se dimensionne avec du build externe et une passation : le run ne démarre pas tout seul. |
| **H10 / H31** : garder le score jusqu'à R5 | La part de l'enveloppe conditionnée par l'ARS (H10) finançait le projet entier. Le score s'entraînait sur 9 établissements (H31). | Zone G3, fiche D3, traitement T2 de l'AIPD, H23, H27, H31, historique Vitalink de 30,5 To : tout a été construit puis retiré. L1, L2, L3 et L4 ont dû être reprises le dernier jour. | Faire du score, dès R1, une **option séparée** avec son propre budget et sa propre base légale, dépendante de l'ARS. Le cœur (le tri de nuit) n'en dépendait pas. |
| **H4** (posée R0, tombée R3) | Vitalink est un simple sous-traitant et Ombelle maîtrise ses données. | L2 a été reprise (propriétaires). La réponse au patient dépend d'un export de 60 jours. L'accès réel à l'API reste inconnu (annexe 3 absente) et le prix de l'avenant n'est pas chiffré. | Traiter la propriété des données comme un **prérequis bloquant** dès R0. On ne dessine aucun flux tant que le contrat (art. 7.3, annexe 3) n'est pas lu en entier. |
