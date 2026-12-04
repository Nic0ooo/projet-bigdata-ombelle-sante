# Synthèse pour la directrice générale — 04/12/2026

> 1 page. Dernière sortie prise en compte : R6. Détail et calculs : L1 v5, L2 v5, L3 v3, L4 v2, L5 v3. Sources entre crochets.

## Décision visée

**Chaque nuit, l'infirmière du centre de suivi de Lyon choisit quels patients en alerte rappeler en premier.** Elle suit seule ≈ 1 600 patients [R1]. Aujourd'hui, elle trie des alertes à seuils fixes, identiques pour tous : 41 % sont sans gravité, elle met 47 min en moyenne à en prendre une en charge, et deux dégradations réelles n'ont été vues que le lendemain [R4].

Nous lui donnons un **tableau de nuit**. Il montre l'évolution des mesures de chaque patient sur plusieurs nuits, avec des seuils réglés patient par patient par le médecin. Il ne calcule aucun classement : l'infirmière trie et décide [L1 v5 ; H25].

| Indicateur | Aujourd'hui | Cible à 12 mois |
|---|---|---|
| Réhospitalisation à 30 jours des patients suivis | 14 % (19 % sans suivi) [R4] | **13 %** [H29] |
| Délai de prise en charge d'une alerte la nuit | 47 min [R4] | **≤ 30 min** [H30] |

## Coût

| | Montant | Source |
|---|---|---|
| Projet sur 18 mois (déc. 2026 → mai 2028), réserve de 15 % comprise | **≈ 561 k€ TTC** | L5 v3 |
| Enveloppe en vigueur | 630 k€ | R5 |
| Reliquat non engagé : il couvre d'abord les postes non chiffrés (avenant Vitalink, recrutement, information des patients) | ≈ 69 k€ | H40 |
| Fonctionnement après le projet, à financer hors enveloppe | **≈ 158 k€/an TTC** | H40 ; L4 v2 |

L'équipe pèse ≈ 91 % du coût de fonctionnement, l'infrastructure ≈ 5 % [L4 v2].

## Délai

| Jalon | Date | Ce que le métier en fait |
|---|---|---|
| Tableau de nuit utilisé | **mars 2027** (M4) | Les infirmières trient leurs alertes avec |
| Premier résultat | juin 2027 (M7), CA | La direction suit le délai de nuit et le taux à 30 jours |
| Fonctionnement autonome | mai 2028 (M18) | Un data engineer interne tient la plateforme |

## Ce que nous ne faisons pas

- **Le score de réhospitalisation** : l'ARS ne le finance pas [R5] et il ne sert pas la décision de nuit. Vous restez seule à décider de sa relance [L5 v3].
- **Une plateforme généraliste.**
- **De nouvelles alertes.**

## Risques et ce que nous demandons

| Risque | Effet | Ce que nous demandons |
|---|---|---|
| Recrutement du data engineer en retard | ≈ 8 050 € par mois de retard ; la réserve couvre ≈ 9 mois [H36] | Lancer le recrutement en décembre 2026 (DRH) |
| Contrat Vitalink : Vitalink est propriétaire des données brutes (art. 7.3), l'annexe 3 est absente [R0 ; R3] | Accès et coût de l'API inconnus | Négocier un avenant sur la propriété, l'export et la restitution [L3 v3] |
| Conformité pas prête : aucune AIPD, information des patients à refaire [R3] | Aucun usage avant validation | AIPD validée par la DPO avant mars 2027 [H24] |
| Statut de dispositif médical | Le tableau resterait bloqué s'il venait à classer les patients | Confirmation par la directrice médicale et la DPO [H25] |
| Fonctionnement après mai 2028 hors enveloppe | La plateforme se dégrade si rien n'est financé | Inscrire ≈ 158 k€/an au budget à partir de 2028 (DAF) [H40] |
| Fin du contrat d'hébergement de santé au 31/01/2028 [R4] | Migration éventuelle : 15,6 k€ | Remise en concurrence en septembre 2027 [L4 v2, D1] |
