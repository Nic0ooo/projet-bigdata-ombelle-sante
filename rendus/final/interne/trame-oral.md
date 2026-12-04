# Trame de l'oral — document interne (ne pas déposer) — 04/12/2026

> Soutenance : 24 min = **10 min de présentation** (les 3 parlent) · 5 min d'imprévu R7 (1 min de concertation à voix haute, le chef de projet tranche) · 6 min de questions individuelles (2 min par rôle, sans concertation) · 3 min de battement.
> Chiffres : chaque calcul est dans `fiche-calculs.md` (C01 → C41). Diapos : https://claude.ai/artifact/KmwxAxMh19aqhsUanNCSdB

## Répartition (10 min)

| Diapo | Porteur | Temps | Fiche |
|---|---|---|---|
| 1. Décision visée | Nicolas Guilland (chef de projet) | 1 min 15 | C01–C05 |
| 2. Indicateurs | Nicolas François Bongarçon (données et conformité) | 1 min | C06–C08 |
| 3. Données | Nicolas François Bongarçon | 1 min | C09–C14 |
| 4. Le droit avant l'architecture | Nicolas François Bongarçon | 1 min 15 | C15–C19 |
| 5. Architecture | Nohlan Hamidouche (architecte) | 1 min 15 | C20–C22 |
| 6. Chiffrage technique | Nohlan Hamidouche | 1 min | C23–C27 |
| 7. Équipe et budget | Nicolas Guilland | 1 min | C28–C33 |
| 8. Retraits et feuille de route | Nicolas Guilland | 45 s | C34–C37 |
| 9. Chemin 1 : la frise | les 3 (une ligne chacun) | 45 s | — |
| 10. Chemin 2 : 3 hypothèses | les 3 (une carte chacun) | 45 s | C38–C41 |

Temps de parole : Nicolas Guilland ≈ 3 min 15 + frise, Nicolas François Bongarçon ≈ 3 min 15 + frise, Nohlan Hamidouche ≈ 2 min 15 + frise + chemin (H10/H31).

---

## Diapo 1 — Décision visée (Nicolas Guilland)

**Message** : on ne vend pas une plateforme, on éclaire une décision de nuit.

**À dire** :
- La DG demandait une plateforme et de l'IA (R0). Une plateforme n'est pas un besoin.
- La décision : *qui* l'infirmière de nuit du centre de suivi, *quoi* quels patients en alerte rappeler en premier, *quand* chaque nuit, *sur quelle base* des seuils fixes, identiques pour tous.
- Le problème est chiffré par l'audit (R4) : 41 % d'alertes sans gravité, 47 min de délai moyen, 2 dégradations vues le lendemain.

**Piège** : « Pourquoi pas l'IA demandée ? » → parce qu'elle ne sert pas cette décision, que l'ARS ne la finance pas (R5) et que la décision se tranche avant l'outil.

## Diapo 2 — Indicateurs (Nicolas François Bongarçon)

**Message** : un indicateur a une valeur de départ et une cible ; on choisit une cible qu'on peut prouver.

**À dire** :
- Principal : 14 % → 13 % à 12 mois (R4, H29).
- Pourquoi seulement −1 point : le suivi fait déjà gagner 5 points (19 % sans suivi). On ne change que le tri de nuit. La cible de −15 % (H14) est tombée à R4.
- Secondaire, visible dès mars 2027 : délai de nuit 47 → ≤ 30 min (H30). On le voit avant le CA de juin.
- Les 3 établissements rachetés sont publiés à part (codage à 18 % d'erreurs).

**Piège** : « Les 14 % comptent-ils les hôpitaux hors Ombelle ? » → on ne sait pas (H13, H15) ; à vérifier avec le DIM, complété par le relevé du centre de suivi.

## Diapo 3 — Données (Nicolas François Bongarçon)

**Message** : 11 sources, mais le volume tient à un seul capteur ; le défaut principal est juridique, pas technique.

**Calcul à voix haute** : 8 h × 3 600 = 28 800 mesures × 250 o = 7,2 Mo par patient et par nuit ; × 2 900 ≈ 21 Go par nuit ; × 365 ≈ 7,6 To par an.

**À dire** : 21 Go par jour ne justifient pas de calcul réparti. Les trois défauts du tableau viennent des sources : propriété Vitalink (R3), absence d'identifiant commun (H7), PMSI hétérogène (R4).

**Piège** : « Pourquoi 250 o par mesure ? » → c'est la taille du message donnée par la fiche Vitalink (R2), en borne haute : capteur utilisé toutes les nuits (H19).

## Diapo 4 — Le droit avant l'architecture (Nicolas François Bongarçon)

**Message** : le droit a dessiné l'architecture ; chaque risque a au moins une mesure qui change un schéma.

**À dire** :
- Donnée de santé (art. 9) : hébergement certifié HDS, AIPD obligatoire (plusieurs critères CNIL).
- Les 3 risques de la télésurveillance, chaque cote justifiée par un fait (V × G : 4×3, 3×3, 3×3).
- Hors dispositif médical tant que le tableau ne classe personne (H25).
- Contrat Vitalink à modifier : art. 7.3, 7.4, 7.5 et la clause HDS.

**Piège** : « Et le score ? » → c'est le 2e traitement de L3, retiré du projet (R5). L'analyse est gardée pour une relance, elle n'est pas mise en œuvre.

## Diapo 5 — Architecture (Nohlan Hamidouche)

**Message** : chaque brique répond à une contrainte nommée.

**À dire** :
- Lot à 6h30, un appel par patient, tableau prêt à 7h (D2).
- Bronze nominatif, pseudonymisation à l'entrée de silver, table de correspondance à part (L3).
- Gold : G1 tableau de nuit, G2 indicateurs.
- Hébergeur certifié actuel jusqu'au 31/01/2028, avec réversibilité (D1). 3 établissements rachetés non raccordés (D3).

**Calcul à voix haute** : flux = 3 200 × 1 440 = 4,6 M appels/jour ; lot = 3 200 appels/jour.

**Piège** : « Pourquoi pas du temps réel ? » → les 47 min sont un délai humain de tri, pas un retard de donnée. Le temps réel existe déjà dans les alertes Vitalink. Un calcul temps réel qui alerte rapprocherait du dispositif médical.

## Diapo 6 — Chiffrage technique (Nohlan Hamidouche)

**Message** : l'infrastructure coûte ≈ 5 %, l'équipe ≈ 91 %.

**Calcul à voix haute** : 7 685 Go ÷ 5 = 1 537 Go ; × 2 copies = 3 074 Go ; × 25 €/To/mois × 12 = 922 €/an. Calcul : 4 035 € × 1,2 = 4 842 €/an. Run sur 3 ans ≈ 427 k€ TTC.

**Piège** : « Et si la compression est ×3 ? » → +738 €/an, moins de 1 %. « HT ou TTC ? » → l'infrastructure se calcule en HT, se budgète en TTC (H41).

## Diapo 7 — Équipe et budget (Nicolas Guilland)

**Message** : on externalise la réalisation (R), jamais la décision (A).

**À dire** :
- Aucun profil data en interne (R6). On recrute un data engineer dès décembre, il arrive en avril (M5).
- Deux prestataires font le build pour tenir mars 2027. Passation en binôme M5–M6, testée.
- Total ≈ 561 k€ TTC sur 630 k€, réserve de 15 % comprise.

**Calcul à voix haute** : 330 j ÷ 18 = 18,33 j/mois ; 6 mois = 110 j × 650 = 71 500 € HT. Retard du recrutement : 14 300 € TTC de prestataire − 6 250 € d'interne ≈ 8 050 €/mois, et la réserve en couvre ≈ 9.

**Piège** : « Un seul A par ligne ? » → oui. La DPO n'est jamais A : elle conseille.

## Diapo 8 — Retraits et feuille de route (Nicolas Guilland)

**Message** : on retire ce qui ne sert pas la décision, pas ce qui coûte trop.

**À dire** :
- Retirés : le score en bloc, l'historique Vitalink, une plateforme payante, le renfort fixe.
- Jalons : M4 mars 2027, M7 juin 2027 (CA), M18 mai 2028.
- Risque principal pour la DG : ≈ 158 k€/an après mai 2028, hors enveloppe (H40).

## Diapo 9 — Chemin 1 (les 3)

**Message** : le dossier a changé à chaque sortie, et c'est écrit le jour même.

**Répartition des lignes** :
- R0–R1 : Nicolas Guilland.
- R2–R3 : Nicolas François Bongarçon.
- R4 : Nohlan Hamidouche.
- R5–R6 : Nicolas Guilland.

**À dire** : chaque décision a été tranchée par le chef de projet le jour de la sortie. Les écarts signalés en R5 et R6 sont corrigés dans le dossier final (L4 v2 sans score, L5 v3).

## Diapo 10 — Chemin 2 (les 3)

**Répartition des cartes** :
- H34 : Nicolas Guilland.
- H10/H31 : Nohlan Hamidouche.
- H4 : Nicolas François Bongarçon.

Pour chaque carte : ce qu'on a supposé, ce que ça a coûté, ce qu'on referait.

**Transition vers R7** : « Nous sommes prêts pour l'imprévu. »

---

## Imprévu R7 (5 min)

1. **Lecture à voix haute** de l'imprévu, par le chef de projet.
2. **1 min de concertation à voix haute**, une question par rôle :
   - **données** : quelle donnée, quel propriétaire, quel risque juridique ?
   - **architecte** : quelle brique bouge, quel coût ?
   - **chef de projet** : quel impact sur l'enveloppe (réserve de 73 k€, reliquat de 69 k€) et sur les jalons ?
3. **Le chef de projet tranche** en une phrase : décision, ce qu'on perd, l'hypothèse ouverte (H45…).

## Questions individuelles (2 min par rôle)

| Rôle | Calculs à savoir refaire | Thèmes |
|---|---|---|
| Chef de projet | Budget 560 757 €, réserve, 8 050 €/mois, 158 k€/an | RACI, gouvernance, retraits, chemin |
| Architecte | 7,6 To, 3,1 To, 922 €, 4 842 €, 91 % | D1, D2, D3, réversibilité |
| Données et conformité | 28 800 mesures, 7,2 Mo, 21 Go/jour, cotes V × G | Art. 9, HDS, Vitalink art. 7.3–7.5, AIPD, droits des patients (R3) |

**Exploitation, tests et déploiement** (barème individuel, 2 pts) :
- contrôles à chaque chargement, quarantaine des lots ;
- environnements dév (données fictives), recette (pseudonymisée), prod ;
- recette métier par la cadre de santé ;
- audit de sécurité avant la mise en production ;
- passation testée ;
- déploiement progressif : le centre de suivi d'abord.
