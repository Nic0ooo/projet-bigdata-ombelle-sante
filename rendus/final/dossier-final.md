# Ombelle Santé — Dossier final — 04/12/2026

**Proposition (≤ 12 p.) · Chemin (≤ 5 p.) · Annexes**

Dernière sortie prise en compte : R6

Trinôme : Nicolas François Bon Garçon · Nohlan Hamidouche · Nicolas Guilland

<div style="page-break-before: always"></div>

# Partie 1 — La proposition

<div style="page-break-before: always"></div>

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

<div style="page-break-before: always"></div>

# L1 — Note de cadrage — v5, 04/12/2026

> Dernière sortie prise en compte : R6. Remplace la v4 (conservée). Ce qui change : le score de réhospitalisation est retiré du projet [R5 ; L5 v2] ; le financement de l'ARS est acquis pour la télésurveillance et n'est plus une condition [R5 ; H10]. Sources entre crochets : pièce (R0 §…, R1…R4) ou hypothèse du registre (H…).

## 1. Décision métier visée

**Chaque nuit, l'infirmière du centre de suivi de Lyon, seule face à environ 1 600 patients à domicile, choisit quels patients en alerte examiner en premier. Aujourd'hui, elle n'a que des alertes calculées sur des seuils fixes, identiques pour tous, sans ordre de priorité : 41 % se révèlent sans gravité, elle met 47 min en moyenne à prendre une alerte en charge, et deux dégradations réelles n'ont été vues que le lendemain.** [R1 (cadre de santé) ; R2 ; R4 ; H9]

## 2. Indicateurs de succès à 12 mois

| Indicateur | Valeur de départ | Cible à 12 mois |
|---|---|---|
| **Principal** : part des patients suivis à domicile réhospitalisés dans les 30 jours après leur sortie | **14 %** (19 % chez les patients sortis sans suivi à domicile) [R4 ; H2] | **13 %**, soit −1 point : le suivi à domicile fait déjà gagner 5 points, on ne change que le tri de nuit [H29] |
| **Secondaire**, visible dès les premières semaines : délai moyen de prise en charge d'une alerte la nuit | **47 min** [R4] | **≤ 30 min** [H30] |

Mesure : chaque mois, par établissement. Les 3 établissements rachetés sont publiés à part : 18 % d'erreurs de codage de l'information médicale, contre 4 % ailleurs [R4 ; H31]. À vérifier avec le médecin DIM : les 14 % comptent-ils les réhospitalisations hors Ombelle ? Sinon, on les complète par le relevé du centre de suivi [H13, H15].

## 3. Périmètre

| Dans le périmètre | Hors périmètre |
|---|---|
| 1. Un tableau de nuit pour le centre de suivi de Lyon : l'évolution des mesures de chaque patient en alerte, avec des seuils fixés par patient par le médecin au lieu de seuils identiques pour tous. Aucun ordre calculé : l'infirmière trie et décide. [H9, H25] | 1. Une plateforme de données généraliste pour tout le réseau : aucune décision nommée ne la justifie. [R0 §1] |
| 2. Les patients déjà inscrits au programme de suivi à domicile (environ 3 200). [R0 §2] | 2. La reprise du codage de l'information médicale des 3 établissements rachetés (18 % d'erreurs) : elle relève du médecin DIM ; ces établissements sont suivis à part. [R4 ; H31] |
| 3. Le suivi mensuel des deux indicateurs ci-dessus. [R4 ; H29, H30] | 3. Toute alerte ou tout capteur en plus : le besoin est de mieux trier les alertes, pas d'en produire plus. [R1 ; R4 ; journal R1 et R4] |

## 4. Premier livrable utile

Un **premier tableau de nuit**, utilisé par les infirmières du centre de suivi, **en mars 2027** (3 mois après un démarrage supposé début décembre 2026), avant le conseil d'administration de juin 2027 qui attend un résultat visible [R1 ; H11]. Il montre l'évolution d'une mesure sur plusieurs nuits plutôt qu'un seuil ponctuel. Les seuils sont réglés patient par patient par le médecin, dans le système d'alerte du fabricant. Il est validé par la directrice médicale puis la commission médicale d'établissement [H12]. Il n'interprète rien et ne classe pas les patients : il reste hors du statut de dispositif médical, donc sans marquage CE, ce que la directrice médicale et la DPO doivent confirmer [H25]. Le score de réhospitalisation est retiré du projet : il ne sert pas cette décision et l'ARS ne le finance pas [R5 ; L5 v2]. Dès mars 2027, son effet se lit sur le délai de nuit [H30]. **Conditions avant tout usage** : analyse d'impact validée par la DPO, information des patients refaite [R3 ; H24 ; L3 v3] ; audit de sécurité avant mise en production [L5 v2 ; H44].

<div style="page-break-before: always"></div>

# L2 — Inventaire des données — v5, 04/12/2026

> 11 sources. Dernière sortie prise en compte : R6. Remplace la v4 (conservée). Ce qui change : score retiré [R5 ; L5 v2] : l'historique Vitalink (source 10) n'est plus chargé ; la donnée manquante n° 2 ne bloque plus un score. **Volumes inchangés** : L4 v2 repart de ces chiffres. Volumétrie : 1 Go = 1 000 Mo, 365 jours par an, arrondi à la fin. Chaque terme du calcul renvoie à une pièce (R0 à R4) ou à une hypothèse du registre (H…).

| Source | Propriétaire juridique | Responsable opérationnel | Mode d'accès | Fréquence | Volumétrie annuelle (calcul posé) | Donnée de santé (oui / non) | Qualité connue ou supposée | Justification (pièce, sortie ou hypothèse) |
|---|---|---|---|---|---|---|---|---|
| 1. DPI principal (9 établissements) | Ombelle | DSI (K. Benali) | Export CSV complet de la base, un fichier par établissement et par table (≈ 40 tables), pas d'API | Chaque nuit à 2h, base entière | 2 Go/nuit [R2] × 365 = **730 Go/an** si on conserve chaque export ; l'information nouvelle par nuit est inconnue | Oui | Saisies hétérogènes [R1, DIM] ; pas d'export des changements, la base est recopiée en entier chaque nuit [R2] | R2 (fiche DSI) |
| 2. DPI des 3 établissements rachetés | Ombelle | DSI (K. Benali) | API d'un autre éditeur, jamais branchée [R2] | Non défini ; accès à la demande si l'API le permet [H18] | Borne haute : (2 Go ÷ 9 établissements) × 3 = 0,67 Go/nuit × 365 = **243 Go/an** si export complet ; moins si on lit les changements [H18] | Oui | Inconnue : autre éditeur, donc autre schéma ; codage de l'information médicale de ces établissements à 18 % d'erreurs [R4] ; **non raccordé pendant le projet** (exclu de l'entraînement du score (retiré, R5)) [H31] | R2 ; R4 ; H18, H31 |
| 3. PMSI (codage des séjours) | Ombelle | DIM (Dr B. Faure) | Export mensuel du logiciel de codage ; lecture seule | Mensuelle | 14 000 séjours/an [R0] × 10 Ko/séjour [H20] = 140 000 Ko = **140 Mo/an** | Oui | **Pas homogène** : 4 % d'erreurs de codage dans 9 établissements, 18 % dans les 3 rachetés [R4], contrairement à la fiabilité annoncée par le DIM [R1] ; 10 ans d'historique [R1] ; ne voit pas les séjours hors Ombelle [H13] | R1 ; R2 ; R4 ; H13, H20, H31 |
| 4. Planning des équipes soignantes | Ombelle | Non précisé dans R2 : à confirmer (H20) | Export Excel | Hebdomadaire | 52 exports/an × 1 Mo/export [H20] = **52 Mo/an** | Non (données du personnel) | Inconnue ; fichier Excel, donc saisie manuelle probable [supposé] ; **non raccordé** : aucune décision de L1 ne l'utilise [L3 v3, minimisation] | R2 ; H20 |
| 5. Oxymètre de nuit (Vitalink) | Vitalink pour les données brutes et dérivées (art. 7.3) ; Ombelle responsable de traitement pour ses patients [H21] | Vitalink (collecte, hébergement) ; centre de suivi (N. Roux) pour l'usage | API Vitalink, 1 appel/min/patient maximum, renvoie les mesures reçues depuis l'appel précédent [R2] ; historique : export facturé sur demande écrite, sous 60 jours (art. 7.4) [R3] ; limites de l'API : annexe 3 absente [H3] | 1 mesure par seconde de 22h à 6h [R2] | 8 h × 3 600 s = 28 800 mesures/nuit × 250 o [R2] = 7,2 Mo/nuit/patient × 2 900 [R2] = 20,88 Go/nuit × 365 = **7 621 Go/an** (≈ 7,6 To) en supposant un usage permanent [H19] | Oui | Mesures dont personne n'a vérifié la qualité [R1, DIM] | R2, R3 ; H3, H19, H21 |
| 6. Tensiomètre (Vitalink) | Vitalink pour les données brutes et dérivées (art. 7.3) ; Ombelle responsable de traitement pour ses patients [H21] | Vitalink ; centre de suivi | API Vitalink (idem) ; historique : export facturé, 60 jours (art. 7.4) [R2, R3, H3] | 2 mesures/jour [R2] | 2 × 250 o = 500 o/jour × 3 100 [R2] = 1,55 Mo/jour × 365 = **566 Mo/an** [H19] | Oui | Non vérifiée [R1, DIM] ; certains patients n'ont pas ce capteur [H5] | R2, R3 ; H5, H19, H21 |
| 7. Balance (Vitalink) | Vitalink pour les données brutes et dérivées (art. 7.3) ; Ombelle responsable de traitement pour ses patients [H21] | Vitalink ; centre de suivi | API Vitalink (idem) ; historique : export facturé, 60 jours (art. 7.4) [R2, R3, H3] | 1 mesure/jour [R2] | 250 o × 2 400 [R2] = 0,6 Mo/jour × 365 = **219 Mo/an** [H19] | Oui | Non vérifiée [R1, DIM] ; équipement variable selon le patient [H5] | R2, R3 ; H5, H19, H21 |
| 8. Podomètre (Vitalink) | Vitalink pour les données brutes et dérivées (art. 7.3) ; Ombelle responsable de traitement pour ses patients [H21] | Vitalink ; centre de suivi | API Vitalink (idem) ; historique : export facturé, 60 jours (art. 7.4) [R2, R3, H3] | 1 récapitulatif/jour [R2] | 250 o × 1 800 [R2] = 0,45 Mo/jour × 365 = **164 Mo/an** [H19] | Oui | Non vérifiée [R1, DIM] ; seulement 1 800 patients équipés [H5] | R2, R3 ; H5, H19, H21 |
| 9. Alertes Vitalink (seuils fixes) | Vitalink pour les données brutes et dérivées (art. 7.3) ; Ombelle responsable de traitement pour ses patients [H21] | Vitalink (calcul) ; centre de suivi (traitement) | Transmises au centre de suivi par Vitalink ; mode technique non précisé | Au fil de l'eau, dizaines par nuit [R1] | 50 alertes/nuit [H20] × 250 o × 365 = 4,56 Mo, soit **≈ 5 Mo/an** | Oui (liées à un patient) | Seuils fixes, identiques pour tous [R2] ; **41 % sans gravité** après rappel du patient ; prise en charge en 47 min la nuit en moyenne [R4] ; heures d'alerte et de rappel notées par le centre de suivi [H30] | R1 ; R2 ; R3 ; R4 ; H20, H21, H30 |
| 10. Historique des mesures Vitalink (4 ans) | Vitalink pour les données brutes et dérivées (art. 7.3) ; Ombelle responsable de traitement pour ses patients [H21] | Vitalink (export) ; DPO pour la demande écrite | Export unique sur demande écrite, facturé, livré sous 60 jours (art. 7.4) [R3] | Une seule fois (puis la relève quotidienne des sources 5 à 8 prend le relais) | Une seule fois : 7 622 149 Mo/an (total capteurs ci-dessous) × 4 ans [R2] = 30 488 596 Mo ≈ **30,5 To**, borne haute (usage permanent [H19] et parc constant depuis 2022 [R0]) ; 0 les années suivantes | Oui | **Non chargée pendant le projet** : servait à entraîner le score, retiré [R5 ; L5 v2]. Non vérifiée [R1, DIM] ; format de l'export inconnu (annexe 3 absente [H3]) | R0 ; R2 ; R3 ; H3, H19, H21, H22 |
| 11. Hospitalisations des patients suivis, relevées par le centre de suivi | Ombelle | Centre de suivi (N. Roux) | À organiser : relevé tenu par les infirmières quand la télésurveillance s'interrompt [H15] | À chaque hospitalisation d'un patient suivi | Borne haute : 3 200 patients [R0] × 12 hospitalisations/an au plus × 1 Ko [H28] = 38 400 Ko ≈ **38 Mo/an** | Oui | Inconnue : rien ne dit que ce relevé existe aujourd'hui [H15] ; seule source sur les réhospitalisations hors Ombelle [H13] | H13, H15, H28 ; L1 v3 (valeur de départ) |

**Total capteurs** (sources 5 à 8) : 7 621 200 + 566 + 219 + 164 = 7 622 149 Mo ≈ **7 622 Go/an ≈ 7,6 To/an**, dont l'oxymètre fait 99,99 %. Le volume du projet tient à l'oxymètre ; toutes les autres sources récurrentes ensemble pèsent moins de 1 To/an, même en gardant chaque export complet du DPI (730 + 243 Go).
**Reprise unique — abandonnée depuis R5** (score retiré, L5 v2) ; pour mémoire : l'historique (source 10) pèse jusqu'à ≈ 30,5 To, soit 4 années d'oxymètre à la seconde. L'AIPD propose de ne garder la seconde qu'un an [L3 v1 ; H26] : on peut donc ne demander à Vitalink que des résumés par nuit pour les années plus anciennes (à décider en L4).
**Terme le plus incertain** : l'usage réel des oxymètres [H19] ; si seuls 50 % des oxymètres mesurent chaque nuit, on tombe à ≈ 3,8 To/an.

## Trois données que nous voudrions avoir et que nous n'avons pas

| Donnée manquante | Ce que son absence nous coûte |
|---|---|
| 1. Les hospitalisations hors Ombelle (hôpitaux de court séjour extérieurs) | Le taux de réhospitalisation de départ est sous-estimé et le gain du projet ne peut pas être prouvé ; seul le centre de suivi voit ces hospitalisations, et seulement si H15 se confirme [H13, H15]. |
| 2. Un identifiant patient commun entre le DPI et Vitalink | Impossible de relier un patient suivi à domicile à ses séjours : l'indicateur principal (réhospitalisation à 30 jours des patients suivis) dépend d'un rapprochement fait à la main, et tout score futur reste impossible. Une table de correspondance est un nouveau risque RGPD à justifier [H7 ; R5]. |
| 3. Le traitement des alertes par les infirmières (alerte vue, appel passé, patient hospitalisé ensuite) | En partie disponible : l'audit a mesuré le délai et la gravité sur trois mois [R4 ; H30]. Manque le lien entre l'alerte et l'hospitalisation qui suit : sans lui, on ne peut pas prouver qu'un meilleur tri évite des réhospitalisations [H9, H15]. |

<div style="page-break-before: always"></div>

# L3 — AIPD courte — v3, 04/12/2026

> Méthode CNIL simplifiée. Dernière sortie prise en compte : R6. Remplace la v2 (conservée). Ce qui change : le traitement T2 (score) est retiré du projet [R5 ; L5 v2] ; son analyse est conservée telle quelle pour une relance éventuelle, sans être mise en œuvre ; les mesures qui portaient sur la zone G3 tombent avec elle [L4 v2]. Responsable de traitement : Ombelle Santé. **À valider par la DPO (S. Lemaire)** [R3]. V = vraisemblance, G = gravité, de 1 (négligeable) à 4 (maximale).

## 1. Description des traitements

| | T1. Télésurveillance des patients à domicile | T2. Score de réhospitalisation — **retiré du projet (R5)**, analyse conservée pour une relance |
|---|---|---|
| Finalité | Suivre à distance l'état des patients rentrés chez eux et alerter le centre de suivi s'ils se dégradent [R0] ; seuils d'alerte fixés par patient par le médecin, tableau de nuit des tendances [L1 v5 ; H25]. | Estimer le risque de réhospitalisation à 30 jours pour l'analyse rétrospective et le pilotage ; **aucune décision sur un patient pendant le projet** [L1 v5 ; H25]. Finalité nouvelle, distincte de T1 [H23]. |
| Base légale (art. 6) | Proposée : mission d'intérêt public de soins [H27]. Pas le consentement : celui d'aujourd'hui passe par le formulaire général d'admission, qui ne cite ni capteurs ni Vitalink [R3]. Information des patients à refaire [R3 ; H24]. | Développement et usage rétrospectif : réutilisation de données de soins, à qualifier par la DPO (cadre de la recherche en santé possible) [H23, H27]. Information spécifique des patients. |
| Condition art. 9 (donnée de santé) | Prise en charge médicale (suivi, prévention) [H27]. | Recherche, ou gestion des services de santé, selon la qualification de la DPO [H27]. |
| Données collectées | Identité et identifiant patient ; oxymètre 1 mesure/s de 22h à 6h, tension 2/jour, poids 1/jour, pas 1/jour [R2] ; alertes Vitalink et suite donnée par l'infirmière. | Mesures résumées par nuit ou par jour (pas la seconde) ; séjours du DPI et du PMSI (dates, diagnostics) ; hospitalisations relevées par le centre de suivi [H15] ; en sortie, un risque estimé, exploité de façon agrégée. **Exclus** (minimisation) : planning des équipes, texte libre du DPI. |
| Durée de conservation | Mesures à la seconde : 1 an glissant. Résumés et alertes : versés au dossier du patient, conservés comme lui (20 ans après le dernier séjour, à vérifier par la DPO) [H26]. | Jeu d'entraînement pseudonymisé et figé : tant que la version du modèle sert, puis 1 an. Risques estimés : 1 an (contrôler le modèle) [H26]. |
| Critères CNIL cochés (≥ 2 ⇒ AIPD) | Données sensibles · surveillance systématique (à domicile, chaque seconde la nuit) · personnes vulnérables (souvent âgées [R3]) · grande échelle (3 200 patients, ≈ 7,6 To/an [L2 v4]) : **4 critères**. AIPD obligatoire, jamais faite [R3]. | Évaluation ou notation · données sensibles · croisement (DPI, PMSI, capteurs) · personnes vulnérables · grande échelle · usage innovant : **6 critères**. Aucune décision automatisée : le score ne sert à aucune décision sur un patient [H25]. |
| Statut réglementaire | Capteurs et alertes : produits du fabricant, sous sa conformité ; le médecin y règle les seuils par patient. Le tableau de nuit affiche sans interpréter : pas de dispositif médical [H25]. | Sans usage sur les patients, pas de dispositif médical [H25]. Un usage en soins exigerait un marquage CE (ou l'exemption de fabrication interne) et les règles de l'IA à haut risque (AI Act) ; l'avis de la CME ne remplace pas le marquage CE. |

## 2. Risques (par traitement)

| Tr. | Risque | V | G | Fait du cas qui justifie la cote | Mesure 1 | Mesure 2 | Change l'architecture ? |
|---|---|---|---|---|---|---|---|
| T1 | Accès illégitime | 4 | 3 | V : le contrat autorise déjà Vitalink à réutiliser les mesures pour ses propres produits (art. 7.3) [R3 ; H21]. G : données de santé de personnes souvent âgées ; « pseudonymisé » reste réidentifiable [R3 ; cours séance 3]. | Ombelle relève chaque jour ses mesures vers son hébergeur certifié HDS et les pseudonymise dès l'entrée (brut → nettoyé) ; table de correspondance séparée, accès nominatif journalisé. | Contrat : supprimer ou encadrer la réutilisation (§ 3) et, Ombelle ayant sa copie, limiter la durée de conservation chez Vitalink. | Oui (mesure 1) |
| T1 | Modification non désirée | 3 | 3 | V : personne n'a vérifié la qualité des mesures [R1, DIM] ; aucun identifiant commun DPI–Vitalink, une mesure peut aller au mauvais patient [H7]. G : une infirmière seule pour 1 600 patients la nuit ne voit pas l'erreur [R1] ; deux dégradations réelles n'ont déjà été vues que le lendemain [R4]. | Contrôles à chaque chargement (valeur plausible, doublon, nuit manquante), mise en quarantaine des lots en échec ; la couche brute n'est jamais modifiée, on recalcule. | Une seule table de correspondance patient, vérifiée par le centre de suivi à l'équipement ; tout seuil par patient signé par le médecin et tracé. | Oui (mesures 1 et 2) |
| T1 | Disparition | 3 | 3 | V : Ombelle n'a aucune copie ; données propriété de Vitalink (7.3), historique seulement par export facturé en 60 jours (7.4), aucune restitution prévue à l'échéance (7.5) [R3]. G : suivi des patients perdu et droit d'accès impossible à honorer (demande Ribeiro) [R3]. | Copie quotidienne chez l'hébergeur HDS d'Ombelle, sauvegardée sur un second site dans l'Espace économique européen. | Contrat : réversibilité, restitution complète puis suppression attestée (§ 3) ; même clause chez l'hébergeur, dont le contrat finit le 31/01/2028 [R4 ; H32]. | Oui (mesure 1) |
| T2 | Accès illégitime | 3 | 4 | V : croisement DPI + PMSI + capteurs inédit, manipulé par des profils externes (SI sans profil data [R2 ; H16]) ; registre des traitements non tenu depuis 2023 [R3]. G : profil de santé complet de personnes vulnérables. | Accès par couche : data scientists sur la couche pseudonymisée seulement ; aucun résultat nominatif ne sort de l'espace d'analyse ; développement sur données fictives, jamais sur une copie de la production. | Habilitations nominatives revues avec la DPO à intervalle fixé par elle ; registre des traitements remis à jour [H24]. | Oui (mesure 1) |
| T2 | Modification non désirée | 4 | 2 | V : 18 % d'erreurs de codage dans les 3 établissements rachetés, 4 % ailleurs [R4] ; le PMSI ne voit pas les réhospitalisations hors Ombelle [H13]. G : le score ne sert à aucune décision sur un patient [H25] ; une erreur fausse le pilotage, pas les soins. | Entraînement limité aux 9 établissements à 4 % d'erreurs, filtre posé dans la couche nettoyée [H31] ; score isolé dans l'espace d'analyse, sans lien vers le tableau de nuit ; données et modèle versionnés. | Avant tout usage en soins : validation par la directrice médicale et la CME [R1 ; H12] et qualification réglementaire [H25]. | Oui (mesure 1) |
| T2 | Disparition | 2 | 2 | V : l'historique d'entraînement dépend d'un export unique (7.4, 60 jours) [R3] ; serveurs sur site garantis jusqu'à fin 2027 seulement [R2] ; contrat de l'hébergeur jusqu'au 31/01/2028 [R4]. G : perte du travail d'entraînement, sans effet sur les soins [H25]. | Jeu d'entraînement et modèle figés, en formats ouverts, sauvegardés chez l'hébergeur HDS et non sur les serveurs de 2017 : transférables à l'échéance [H32]. | Jeu reconstructible à partir de la copie Ombelle des mesures (T1, mesure 1). | Oui (mesure 1) |

**Repris dans L4 v2** : copie Ombelle en HDS · pseudonymisation à l'entrée · contrôles à chaque chargement · accès par couche · dév sans données réelles · seconde gardée 1 an · formats ouverts (réversibilité) (mesures de T2 : retirées avec le score).

## 3. Contrat avec le fabricant des capteurs (Vitalink)

| Point | Aujourd'hui | À demander |
|---|---|---|
| Rôle de Vitalink | Le contrat ne dit pas s'il est sous-traitant ou agit pour son compte [R3, DPO] | Sous-traitant d'Ombelle pour tout le traitement (RGPD art. 28) ; Ombelle seule responsable de traitement [H21]. |
| Propriété et réutilisation (7.3) | Données brutes et dérivées propriété de Vitalink, réutilisables pseudonymisées [R3] | Données à Ombelle. Réutilisation interdite, ou seulement sur données anonymisées vérifiées, avec accord écrit d'Ombelle. Liste de ce qui a déjà été réutilisé (question du patient Ribeiro). |
| Accès (7.2) ; historique (7.4) | Annexe 3 absente [R0] ; export facturé, 60 jours [R3] | Annexe 3 jointe ; toutes les mesures brutes sans surcoût [H3] ; historique gratuit en moins d'un mois (délai des droits) [H22]. |
| Seuils d'alerte | Fixes, identiques pour tous les patients [R2] | Seuils réglables patient par patient par le médecin d'Ombelle, dans le système de Vitalink et sous sa conformité de fabricant [H25]. |
| Fin de contrat (7.5) ; hébergement (7.1) | 12 mois chez Vitalink sans restitution [R3] ; « conditions conformes » sans HDS nommé [R0 ; H17] | Restitution complète en format ouvert puis suppression attestée ; certificat HDS pour l'activité, stockage dans l'EEE. |
| Sous-traitants, incidents, droits, audit | Non traités | Accord préalable sur ses sous-traitants ; incident notifié sans délai (Ombelle a 72 h pour la CNIL, RGPD art. 33) ; aide gratuite sous un mois pour les droits ; audit. |

<div style="page-break-before: always"></div>

# L4 — Architecture et chiffrage — v2, 04/12/2026

> Dernière sortie prise en compte : R6. Remplace la v1 (conservée). Ce qui change : score retiré [R5 ; L5 v2] → zone G3, calcul d'entraînement, pic de l'historique Vitalink et fiche D3 recadrée ; équipe de run alignée sur L5 (H34 tombée → H36, H37) ; licences par développeur [H42] ; montants TTC [H41] ; enveloppe 630 k€ [R5]. Repart des sources et volumes de L2 v5 (volumes identiques à L2 v4), des mesures de L3 v3 et de la décision de L1 v5. Chaque brique répond à une contrainte nommée (R…, H…, L…). Unités : 1 Go = 1 000 Mo, 1 To = 1 000 Go. D1 à D3 tranchés par l'équipe (chef de projet).

## 1. Schéma (sources L2 v5 → bronze → silver → gold)

```
 SOURCES (L2 v5)                     HÉBERGEUR HDS ACTUEL d'Ombelle — certifié HDS, données dans l'EEE  [R2, R4, D1]
                                     contrat jusqu'au 31/01/2028, sauvegarde sur un 2e site (2 copies) [L3 v3, H33]
                                     Outils libres : Airbyte (lots), dbt Core (pseudonymisation, contrôles), PostgreSQL, Grafana [H42]
                                   ┌────────────────────────────────────────────────────────────────────────────┐
 1 DPI principal (9 étab.) ─ LOT, chaque nuit 2h, CSV complet 2 Go ─►│ BRONZE (brut, nominatif)   ║   SILVER (nettoyé)   ║   GOLD (prêt métier)    │
 3 PMSI ──────────────────── LOT, mensuel ─────────────────────────►│ data engineer seulement    ║   pseudonymisé       ║                          │
 5 Oxymètre  ┐                                                       │ · 30 derniers exports DPI  ║  · contrôles à       ║ G1 Tableau de nuit ─────┼─► Infirmières du centre
 6 Tensiomètre├ API Vitalink : LOT, 1 appel/patient/jour à 6h30 ────►│ · mesures à la seconde,    ║    chaque chargement ║   (mis à jour à 7h)      │   de suivi (ré-identifié
 7 Balance   │  (limite 1 appel/min/patient respectée) [R2, D2]     │   1 an glissant [H26]      ║  · 3 rachetés publiés║                          │   pour le soin seulement)
 8 Podomètre ┘                                                       │                            ║    à part [R4]       ║ G2 Indicateurs mensuels ┼─► DG, directrice médicale,
 9 Alertes + heures de rappel ─ LOT, quotidien ────────────────────►│                            ║  · résumés par nuit  ║   (14 %→13 % ; 47→30 min ;│   DIM (3 rachetés à part)
11 Relevé des hospitalisations ─ LOT, quotidien ───────────────────►│                            ║                      ║   3 rachetés à part)     │
                                                                     │       PSEUDONYMISATION ═══►╝ table de correspondance  │                          │
 2 DPI des 3 étab. rachetés ┄┄ NON RACCORDÉ (D3, H18)                │       à part, accès nominatif journalisé [L3 v3]      │                          │
 4 Planning des équipes ┄┄┄┄┄ NON RACCORDÉ (aucune décision, L3 v3)  └────────────────────────────────────────────────────────────────────────────┘
10 Historique Vitalink 4 ans ┄┄ NON CHARGÉ (score retiré, R5)

 HORS PLATEFORME, inchangé : Vitalink calcule les alertes en temps réel → centre de suivi (FLUX existant, seuils réglés par patient par le médecin) [R2, H25]
 Vitalink héberge ses propres copies (HDS à vérifier, H17). Environnements : dév sur données fictives, recette pseudonymisée, prod [L3 v3].
```

| Couche | Qui y accède | Contrainte qui la justifie |
|---|---|---|
| Bronze, brut nominatif | Data engineer seulement | Rejouer un chargement sans redemander à la source (export Vitalink : 60 jours, facturé [R3]). |
| Pseudonymisation, bronze → silver | Traitement automatique ; table de correspondance à part | Donnée de santé (art. 9) ; pseudonymiser au plus tôt [L3 v3 ; cours]. |
| Silver, nettoyé et pseudonymisé | Data engineer | Qualité non vérifiée [R1] ; PMSI à 18 % d'erreurs dans 3 établissements [R4]. |
| Gold G1, tableau de nuit | Infirmières du centre de suivi, ré-identifié | La décision de L1 v5 : savoir qui rappeler. |
| Gold G2, indicateurs | Direction, directrice médicale, DIM | Les indicateurs de L1 v5 [R4]. |

**Contrôles à chaque chargement** (échec = lot en quarantaine, le tableau affiche la date de ses dernières données) :
- nuit d'oxymètre complète (28 800 mesures attendues [L2 v5]) ;
- valeurs plausibles ;
- export DPI de la nuit présent, avec 40 tables environ [R2] ;
- patient connu dans la table de correspondance [H7].

## 2. Fiches de décision

### D1 — Hébergement

| Rubrique | Contenu |
|---|---|
| **Contexte** | Toutes les données de L2 v5 sont des données de santé, sauf le planning : il faut un hébergement certifié HDS dans l'EEE, choisi avant l'architecture. Le contrat de l'hébergeur actuel finit le 31/01/2028 : le choix se rouvre dans 14 mois [R4]. |
| **Options** | (a) **Rester chez l'hébergeur HDS actuel** jusqu'à l'échéance, par avenant : déjà certifié, déjà sous contrat, aucune migration ; risque de dépendance au renouvellement. (b) **Choisir dès maintenant un nouvel hébergeur HDS** : choix pour plus longtemps, mais migration à payer pendant le projet et appel d'offres avant le premier livrable. (c) **Serveurs sur site** : achetés en 2017, garantis jusqu'à fin 2027 [R2], renouvellement hors enveloppe [R1], certification HDS à obtenir. |
| **Décision** | (a), avec **réversibilité** exigée : formats ouverts, traitements écrits en code versionné et réinstallable, export complet en moins d'un mois. Remise en concurrence lancée en septembre 2027 pour l'échéance du 31/01/2028. Proposé par l'architecte, tranché par l'équipe (chef de projet) le 30/11/2026. |
| **Ce qu'on perd** | La maîtrise du prix après 2028, et peut-être des services plus récents ailleurs. 15,6 k€ TTC sont prévus en année 2 pour une migration éventuelle (§ 3). |
| **Ce qui tranche** | R4 (échéance à 14 mois) ; R1 (serveurs hors enveloppe) ; H32 (l'hébergeur accepte l'avenant). Si H32 tombe : option (b) tout de suite, avec la migration en plus dans L5. |

### D2 — Traitement des flux des capteurs

| Rubrique | Contenu |
|---|---|
| **Contexte** | Les capteurs produisent ≈ 7,6 To/an, dont 99,99 % pour l'oxymètre à la seconde [L2 v5]. Faut-il les recevoir en flux continu ou en lots ? La décision de L1 v5 est le tri des alertes de nuit. |
| **Options** | (a) **Flux** : interroger l'API chaque minute pour chaque patient (limite de R2), calcul permanent, astreinte de nuit, coût élevé. (b) **Lot quotidien** à 6h30 : un appel par patient récupère toute la nuit (l'API renvoie tout depuis l'appel précédent [R2]), traitement le matin, tableau prêt à 7h. |
| **Décision** | (b) **lot quotidien**. Le temps réel reste là où il existe déjà : les alertes de Vitalink, reçues en direct au centre de suivi [R2]. Le tableau de nuit montre l'évolution sur plusieurs nuits, jusqu'à la veille [L1 v5]. |
| **Ce qu'on perd** | La mesure de la nuit en cours n'apparaît pas dans le tableau avant le lendemain matin. L'infirmière la voit seulement à travers l'alerte de Vitalink. |
| **Ce qui tranche** | R4 : les 47 min sont un délai humain de tri, pas un retard de donnée ; un flux ne le réduirait pas. H25 : un calcul en temps réel qui déclencherait ses propres alertes nous rapprocherait du dispositif médical. H37 : pas d'astreinte de nuit. Si le tableau doit montrer la nuit en cours : micro-lots horaires (3 200 appels/h, sous la limite de R2), avec une astreinte en plus. |

### D3 — Les 3 établissements rachetés : ne pas raccorder leur DPI pendant le projet (fiche libre)

| Rubrique | Contenu |
|---|---|
| **Contexte** | Leur DPI est d'un autre éditeur, avec une API jamais branchée [R2, H18]. Leur codage a 18 % d'erreurs, contre 4 % ailleurs [R4]. Depuis R5, il n'y a plus de score à entraîner. |
| **Options** | (a) **Ne pas raccorder** leur DPI et publier leurs indicateurs à part. (b) **Raccorder** l'API inconnue (H18) pour un tableau de nuit : inutile, car le tableau de nuit utilise les mesures Vitalink, pas le DPI ; les patients de ces établissements suivis à domicile sont déjà dans G1. (c) **Attendre la correction du codage** par le DIM : durée inconnue. |
| **Décision** | (a). La source 2 de L2 n'est pas raccordée pendant le projet ; leurs indicateurs sont publiés à part. Tranché par l'équipe (chef de projet) le 30/11/2026, confirmé le 04/12/2026 après retrait du score. |
| **Ce qu'on perd** | Leurs séjours ne sont pas dans le gold ; leur indicateur principal est publié à part. |
| **Ce qui tranche** | R4 (18 % contre 4 %) ; R5 (plus de score) ; L1 v5 (codage hors périmètre) ; aucun surcoût. Si le DIM corrige le codage : réintégration en L5, avec raccordement de l'API (H18 à vérifier). |

## 3. Chiffrage (coûts de fonctionnement ; le build est budgété en L5)

### Stockage à prévoir

| Étape | Valeur | Calcul | Hypothèse / source |
|---|---|---|---|
| Capteurs, brut par an | 7 622 Go | sources 5 à 8 | L2 v5 |
| Gardé à la seconde | 7 622 Go | 1 an glissant × 7 622 Go | H26 |
| DPI, exports gardés | 60 Go | 30 exports × 2 Go | R2 ; H33 |
| Autres sources (PMSI 10 ans, mesures quotidiennes, alertes, relevé) | ≈ 3 Go | 1,4 + 0,95 + 0,005 + 0,04 = 2,4 Go, arrondi haut (marge pour les résumés par nuit) | L2 v5 ; R1 (10 ans) |
| Après rétention | 7 685 Go | 7 622 + 60 + 3 | — |
| Après compression | 1 537 Go | 7 685 ÷ 5 | H33 (cours : ×3 à ×10) |
| **Stockage à prévoir** | **3 074 Go ≈ 3,1 To** | 1 537 × 2 copies | H33 ; L3 v3 (second site) |

Calculs à refaire à l'oral :
- **stockage permanent** : 3,074 To × 25 €/To/mois × 12 mois = **922 €/an HT** [H32]. Le prix réel est plus bas (7 à 14 €/To/mois chez un hébergeur public HDS) : 25 € est un choix prudent ;
- **le stockage ne grossit pas** après l'année 1 : chaque jour, on ajoute une nuit et on supprime celle d'il y a un an [H26].

### Calcul (machines allumées en continu, 8 760 h/an, prix publics hors TVA [H33])

| Machine | Rôle | Calcul | €/an |
|---|---|---|---|
| 1 × 4 vCPU / 16 Go | Traitements : lot de 6h30, DPI, contrôles, pseudonymisation | 0,1023 €/h × 8 760 | 896 |
| 1 × 4 vCPU / 16 Go | Base des couches silver et gold | 0,1023 × 8 760 | 896 |
| 2 × 2 vCPU / 8 Go | Tableau de nuit, doublé pour rester disponible la nuit | 2 × 0,0512 × 8 760 | 897 |
| 2 × 2 vCPU / 8 Go | Environnements de dév et de recette [L3 v3] | 2 × 0,0512 × 8 760 | 897 |
| 1 × 2 vCPU / 8 Go | Supervision, sauvegardes, accès sécurisé | 0,0512 × 8 760 | 449 |
| **Total** | sous-total 4 035 € + 20 % (IP publiques, disques facturés à part) | 4 035 × 1,2 | **4 842 €/an HT** |

### Coûts (années de projet : An 1 = M1–M12, déc. 2026 → nov. 2027 ; An 2 = M13–M24 ; An 3 = M25–M36 ; montants TTC [H41])

| Poste | Année 1 | Année 2 | Année 3 | Total 3 ans | Calcul — hypothèse |
|---|---|---|---|---|---|
| Stockage | 1,1 k€ | 1,1 k€ | 1,1 k€ | 3,3 k€ | 922 € HT × 1,2 = 1 106 €/an [H32, H33, H41] |
| Calcul | 5,8 k€ | 5,8 k€ | 5,8 k€ | 17,4 k€ | 4 842 € HT × 1,2 = 5 810 €/an [H33, H41] |
| Licences par développeur | 0,8 k€ | 1,3 k€ | 1,3 k€ | 3,3 k€ | 44,75 $/mois-dév., 1 $ = 1 €, × 1,2 ; An 1 : 14 mois-dév. (interne 8 + renfort 6) = 752 € ; ensuite 24 mois-dév. = 1 289 € [H42] |
| Équipe de run : data engineer interne | 50,0 k€ | 75,0 k€ | 75,0 k€ | 200,0 k€ | An 1 : M5–M12 = 8 × 6 250 € ; ensuite 75 000 € [R6 ; H36] |
| Équipe de run : renfort prestataire | 37,4 k€ | 74,9 k€ | 74,9 k€ | 187,2 k€ | 8 j × 650 € = 5 200 € HT/mois × 1,2 ; An 1 : M7–M12 = 6 mois = 37 440 € ; ensuite 12 mois = 74 880 € [H37, H41] |
| Migration éventuelle d'hébergeur | — | 15,6 k€ | — | 15,6 k€ | 20 j × 650 € × 1,2, seulement si l'on change au 31/01/2028 (M15) [R4 ; D1] |
| **Total** | **95,1 k€** | **173,7 k€** | **158,1 k€** | **426,9 k€** | exacts : 95 108,6 + 173 685,6 + 158 085,6 = 426 879,8 € |

**Lecture.**
- L'équipe pèse (50 000 + 37 440 + 2 × 75 000 + 2 × 74 880) = 387 200 ÷ 426 880 ≈ **91 %** du coût de run sur 3 ans ; stockage + calcul ≈ 3 × 6 917 = 20 750 € ≈ **5 %**. Une compression ×3 au lieu de ×5 ajoute 922 × (5/3 − 1) × 1,2 ≈ 738 €/an, moins de 1 % [H33].
- **Après le projet** (à partir de juin 2028) : ≈ **158 k€/an TTC**, hors enveloppe de 630 k€ [H40] — c'est l'année 3.
- **Sur les 18 mois de l'enveloppe**, le run est budgété dans L5 v3 : interne 87 500 € + renfort 74 880 € + infrastructure 10 375 € + licences ; total du projet ≈ 561 k€ TTC sur 630 k€ [R5 ; L5].
- **Non chiffré, signalé** : accès API et avenant Vitalink (annexe 3 absente [R0]) ; contrat actuel de l'hébergeur et services gérés [H32] ; temps interne (DIM, DPO, infirmières, cadre de santé, DSI).

<div style="page-break-before: always"></div>

# L5 — Organisation et budget — v3, 04/12/2026

> 2 pages. Dernière sortie prise en compte : R6. Remplace la v2 du 03/12/2026 (conservée, déposée au rendu 5). Ce qui change : **correction d'un calcul** — le prestataire n° 2 était écrit 73 j mais compté 73,33 j (47 667 € au lieu de 47 450 €) ; total ramené de 561 056 € à 560 757 € TTC ; renvois mis à jour vers L1 v5, L2 v5, L3 v3, L4 v2 (score retiré partout). Décisions inchangées : 2 data engineers prestataires [H35, H43], chef de projet et audit [H44], renfort 8 j/mois [H37], outils libres et licences par développeur [H42]. Enveloppe en vigueur : **630 k€ sur 18 mois**, de décembre 2026 (M1) à mai 2028 (M18) [R5]. Montants TTC quand Ombelle paie un fournisseur [H41]. Repère : 330 j de prestataire = 18 mois à temps plein, soit 18,33 j/mois [cours]. Règle : **on externalise la réalisation (R), jamais la décision (A)**.

## 1. Équipe sur 18 mois

| Rôle | ETP | Interne / externe | Mois | Coût (calcul) | Hypothèse / source |
|---|---|---|---|---|---|
| Data engineer prestataire n° 1 : socle, tableau de nuit, passation | 1 | Externe | M1 → M6 | 6 × 18,33 j = 110 j × 650 € = 71 500 € HT | R6 ; H35 |
| Data engineer prestataire n° 2 : build du premier livrable | 1 | Externe | M1 → M4 | 4 × 18,33 j = 73,3 j, arrondi à 73 j × 650 € = 47 450 € HT | R6 ; H43 |
| Data engineer recruté : run, garde la connaissance | 1 | Interne | recrutement M1 → M4, en poste M5 → M18 | 14 mois × 6 250 € = 87 500 € | R6 ; H36 |
| Renfort (absences, relecture, pics) : le prestataire n° 1 | ≈ 0,45 | Externe | M7 → M18 | 12 × 8 j = 96 j × 650 € = 62 400 € HT | H37 |
| Chef de projet | 0,5 | Externe | M1 → M18 | 18 × 18,33 j × 0,5 = 165 j × 650 € = 107 250 € HT | H44 |
| Appui juridique à la DPO | 15 j | Externe | M1 → M4 | 15 j × ≈ 1 000 € = 15 000 € HT | R3 ; H24 ; H39 |
| Audit de sécurité avant mise en production | 10 j | Externe | M3 → M4 | 10 j × 650 € = 6 500 € HT | L3 v3 ; H44 |
| Pilote technique, A sur la technique | temps existant | Interne (DSI) | M1 → M18 | non facturé | R2 ; H35 |
| Data owner Domicile : recette métier, usage | temps existant | Interne (cadre de santé) | M1 → M18 | non facturé | R0 ; L1 v5 |
| Data steward des indicateurs de L1 | 0,1 | Interne (analyste du contrôle de gestion) | M4 → M18 | non facturé | R6 ; H38 |

**Aucun data scientist** : le score est retiré (§ 4) ; data engineer avant tout autre profil [cours].

**Cadrer les prestataires** [H35] : le DSI valide chaque livraison sur critères écrits ; code, documentation et procédures appartiennent à Ombelle, dans son dépôt ; clauses de sous-traitance RGPD (art. 28), accès nominatifs et journalisés, données pseudonymisées hors production [L3 v3]. **Passation** en binôme M5–M6, réussie quand l'interne a fait seul un déploiement et une reprise de lot en quarantaine [H36].

**Outils** [H42] : Airbyte (transfert, planification), dbt Core (transformations, pseudonymisation, tests à chaque chargement), PostgreSQL, Grafana : libres, installés chez l'hébergeur HDS [D1]. Par développeur : PyCharm, Claude (données fictives seulement, aucune donnée patient), GitHub.

**Gouvernance** : comité mensuel (DSI, cadre de santé, DIM, DPO, directrice médicale, chef de projet) ; il valide les accès et suit les indicateurs. Un owner par domaine : cadre de santé (Domicile), DIM (PMSI).

## 2. RACI (un seul A par ligne)

Data engineer = les prestataires de M1 à M6, l'interne à partir de M5.

| Activité | Data engineer | Chef de projet | DSI | Cadre de santé | DIM | Directrice médicale | DPO | DG |
|---|---|---|---|---|---|---|---|---|
| Ingestion des données des capteurs | R | I | **A** | C | | | I | |
| Qualité du codage PMSI | C (contrôles) | I | | | **A**, R | I | | |
| Accès aux données de santé | I | | R | C | | **A** | C | |
| Développement du score | | | | | C | C | C | **A** (aucun R : retiré) |
| Mise en production | R | C | **A** | C (recette) | | I | C | |
| Réponse aux demandes de droits | C (extraction ; Vitalink pour l'historique [R3]) | | | | | | R | **A** (responsable de traitement) |

La DPO n'est jamais A : elle conseille, elle ne décide pas [cours]. Le chef de projet coordonne, il ne décide pas à la place d'Ombelle.

## 3. Budget sur 18 mois

| Poste | Build | Run | Total TTC | Hypothèse / source |
|---|---|---|---|---|
| Data engineers prestataires n° 1 (M1–M6) et n° 2 (M1–M4) | 142 740 € | | 142 740 € | (71 500 + 47 450) € HT × 1,2 [H35, H43, H41] |
| Data engineer interne, M5–M18 | | 87 500 € | 87 500 € | salaire chargé, sans TVA [R6 ; H36] |
| Renfort, M7–M18 | | 74 880 € | 74 880 € | 62 400 € HT × 1,2 [H37, H41] |
| Chef de projet | 128 700 € | | 128 700 € | 107 250 € HT × 1,2 [H44, H41] |
| Appui juridique + audit de sécurité | 25 800 € | | 25 800 € | (15 000 + 6 500) € HT × 1,2 [H39, H44, H41] |
| Migration d'hébergeur, seulement si on en change au 31/01/2028 | | 15 600 € | 15 600 € | 20 j × 650 € × 1,2 [R4 ; L4 v2] |
| Stockage et calcul chez l'hébergeur HDS | | 10 375 € | 10 375 € | (922 + 4 842 €/an) × 1,5 an × 1,2 ; sans le score [L4 v2 ; H33] |
| Licences par développeur | | 2 020 € | 2 020 € | 36 mois-développeur (6 + 4 + 14 + 12) : PyCharm 747 $ + Claude 720 $ + GitHub 216 $ (avec 18 mois du chef de projet) = 1 683 $, 1 $ = 1 €, × 1,2 [H42] |
| Sous-total | 297 240 € | 190 375 € | 487 615 € | |
| Réserve (15 %) | | | 73 142 € | 487 615 € × 0,15 [cours : 10 à 15 %] |
| **Total** | | | **560 757 € ≈ 561 k€** | **Enveloppe : 630 k€ [R5]** ; reliquat ≈ 69 k€ non engagé [H40] |

**Non chiffré, faute de pièce**, couvert par la réserve puis le reliquat : accès à l'API et avenant Vitalink (annexe 3 absente [R0]) ; frais de recrutement ; services gérés de l'hébergeur [H32] ; envoi de la nouvelle information aux ≈ 3 200 patients [R3] ; temps interne (DSI, cadre de santé, DPO, DIM, analyste, infirmières).

**Deux risques chiffrés** : **le recrutement**, chaque mois de retard coûte ≈ 8 050 € net (14 300 € TTC de prestataire − 6 250 € d'interne), la réserve couvre ≈ 9 mois [H36] ; **l'après-projet**, à partir de juin 2028 le run coûte ≈ 158 k€/an et sort de l'enveloppe [H40].

## 4. Ce que nous avons retiré et pourquoi

La décision de L1 est le tri des alertes de nuit par l'infirmière. **Elle ne dépend pas du score de réhospitalisation**, que l'ARS ne finance pas [R5]. Ce n'est pas faute d'argent : on retire ce qui ne sert pas la décision.

| Bloc retiré | Pourquoi |
|---|---|
| **Score de réhospitalisation**, en bloc : data scientist, prestataire du score (13 k€/an), zone G3 et son calcul [L4 v1], entraînement sur 9 établissements [H31] | Non financé [R5] ; ne sert pas la décision de L1 [H25] ; cible incomplète [H13] ; base légale à part [H23, H27] ; aucun profil [R6]. La DG est A sur sa relance. |
| **Historique Vitalink sur 4 ans** (export facturé [R3]) | Servait à entraîner le score ; le tableau de nuit se construit avec la relève quotidienne [D2]. |
| **Renfort fixe de 0,5 ETP** [H34] | Remplacé par 8 j/mois du prestataire qui connaît déjà la plateforme [H37]. |
| **Databricks ou autre plateforme payante** | ≈ 21 Go/jour [L2 v5] ne demandent pas de calcul réparti ; rouvrirait D1 (migration, HDS à vérifier). Réexaminé à la remise en concurrence de sept. 2027. |

Restent hors périmètre, comme dans L1 v5 : plateforme généraliste, reprise du codage des 3 établissements rachetés, nouvelles alertes.

## 5. Feuille de route

| Jalon | Date | Livrable | Métier qui s'en sert | Ce qui conditionne le suivant |
|---|---|---|---|---|
| 1. Premier livrable utilisé (3 mois) | mars 2027 (M4) | Tableau de nuit, seuils réglés par patient par le médecin | Infirmières du centre de suivi | Avant : AIPD validée, patients informés [H24] ; hors dispositif médical confirmé [H25] ; directrice médicale et CME [H12] ; audit de sécurité [H44]. Ensuite : data engineer interne en avril [H36] |
| 2. Résultat au CA | juin 2027 (M7) | Indicateurs mensuels : délai de nuit (47 → ≤ 30 min), réhospitalisation à 30 jours (14 % → 13 %) | DG, directrice médicale, CA | Passation réussie fin mai [H36] ; heures de rappel disponibles [H30] |
| 3. Run autonome | mai 2028 (M18) | Plateforme tenue par l'interne ; hébergeur remis en concurrence avant le 31/01/2028 ; bilan à 12 mois | DSI, DG, DAF | Financement du run après le projet (≈ 158 k€/an) [H40] ; relance éventuelle du score [R5] |

<div style="page-break-before: always"></div>

# Partie 2 — Le chemin

<div style="page-break-before: always"></div>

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

> 44 hypothèses, aucune supprimée. Version complète (colonnes du modèle) en annexe B. Statuts : 33 ouvertes, 5 confirmées, 6 tombées.

| N° | Hypothèse (résumé) | Posée | Statut | Tranchée (par, le) | Renvoi |
| --- | --- | --- | --- | --- | --- |
| H1 | Décision = infirmières du centre de suivi rappellent en priorité pour éviter réhospitalisation à 30 jours | R0 | tombée | équipe, 05/11 | R1 → H9 |
| H2 | Taux de réhospitalisation à 30 jours mesurable via DPI et PMSI sans nouvelle collecte | R0 | confirmée | chef de projet, 30/11 | R4 (14 % ; périmètre en H13) |
| H3 | Mesures brutes accessibles par l'API Vitalink, historique inclus, pas seulement alertes | R0 | ouverte | — | R2, R3 (précisée : 1 appel/min, export 60 j) |
| H4 | Ombelle responsable de traitement, Vitalink sous-traitant sans réutilisation des données brutes | R0 | tombée | équipe, 06/11 | R3 → H21 |
| H5 | Capteurs différents selon le profil patient : données variables d'un patient à l'autre | R0 | ouverte | — | — |
| H6 | Mesures par lots, quelques Mo/jour/patient, pas en temps réel | R0 | confirmée | équipe, 05/11 (proposée) | R2 (7,2 Mo/nuit/patient) |
| H7 | Aucun identifiant patient commun DPI ↔ Vitalink : table de correspondance nécessaire | R0 | ouverte | — | — |
| H8 | Enveloppe, démarrage, hébergement sur site non fixés dans R0 | R0 | tombée | équipe, 05/11 | R1 → H10, H11 |
| H9 | Décision = infirmière de nuit trie les alertes, ≈ 1 600 patients suivis seule | R1 | confirmée | chef de projet, 30/11 | R4 (41 % alertes sans gravité, 47 min) |
| H10 | Enveloppe 900 k€ sur 18 mois, part dépendant de l'ARS, serveurs exclus | R1 | confirmée | chef de projet, 30/11 | R5 (ramenée à 630 k€) |
| H11 | Démarrage début décembre 2026 ; premier résultat visible au CA de juin 2027 | R1 | ouverte | — | — |
| H12 | Tout score validé par la commission médicale d'établissement avant usage | R1 | ouverte | — | — |
| H13 | PMSI ne voit pas les réhospitalisations hors Ombelle : départ à compléter | R1 | ouverte | — | R4 (inchangée) |
| H14 | Baisse de 15 % de la réhospitalisation à 30 jours en 12 mois réaliste | R1 | tombée | chef de projet, 30/11 | R4 → H29 |
| H15 | Centre de suivi informé des hospitalisations de ses patients (hors Ombelle compris) | R1 | ouverte | — | R4 (inchangée) |
| H16 | Équipe SI (4 personnes, aucun profil data) ne peut pas assurer le run | R2 | confirmée | chef de projet, 03/12 | R6 |
| H17 | Vitalink héberge les mesures chez un hébergeur certifié HDS | R2 | ouverte | — | — |
| H18 | API du DPI des 3 établissements rachetés exploitable ; ≈ 0,22 Go par export complet | R2 | ouverte | — | R4 (non raccordé, voir H31) |
| H19 | Capteurs mesurent sans interruption ; message de 250 o seule charge (borne haute) | R2 | ouverte | — | — |
| H20 | Sources sans taille négligeables : PMSI 10 Ko/séjour, planning 1 Mo, alerte 250 o | R2 | ouverte | — | — |
| H21 | Vitalink agit pour son compte en réutilisant les données (art. 7.3) : finalité et base légale inconnues | R3 | ouverte | — | R3 (remplace H4) |
| H22 | Délai export Vitalink 60 j (art. 7.4) tient dans la réponse au patient : 3 mois | R3 | ouverte | — | — |
| H23 | Score = finalité nouvelle : base légale et information des patients propres | R3 | ouverte | — | R5 (en attente) |
| H24 | Mise en conformité prérequis ; DPO à 40 % = goulot, appui à chiffrer | R3 | ouverte | — | — |
| H25 | Premier livrable hors dispositif médical : tableau sans calcul d'ordre, score sans usage de soins | rendu 3 | ouverte | — | — |
| H26 | Conservation : mesures 1 an ; résumés 20 ans comme dossier ; jeu d'entraînement ; rangs 1 an | rendu 3 | ouverte | — | — |
| H27 | Base légale : mission d'intérêt public (art. 6) et soins (art. 9), pas consentement | rendu 3 | ouverte | — | R5 (en attente) |
| H28 | Relevé des hospitalisations du centre de suivi : ≈ 1 Ko/ligne, 1 par patient et par mois max | rendu 3 | ouverte | — | — |
| H29 | Cible à 12 mois : 13 % de réhospitalisation à 30 jours (−1 point sur 14 %) | R4 | ouverte | — | R4 (remplace H14) |
| H30 | Délai de nuit mesurable sans collecte nouvelle ; cible ≤ 30 min (départ 47 min) | R4 | ouverte | — | — |
| H31 | Score entraîné sur les 9 établissements fiables (PMSI 4 % d'erreurs), 3 rachetés exclus | R4 | tombée | chef de projet, 03/12 | R5, R6 (score retiré) |
| H32 | Hébergeur HDS actuel accueille la plateforme par avenant ; ≈ 25 €/To/mois | R4 | ouverte | — | — |
| H33 | Paramètres de chiffrage : compression ×5, 2 copies, 7 machines, stockage 25 €/To/mois | R4 | ouverte | — | — |
| H34 | Run : 1 data engineer interne (75 k€) + 0,5 ETP + 20 j prestataire = 125,5 k€/an | R4 | tombée | chef de projet, 03/12 | R6 → H35 à H37 |
| H35 | Build M1–M6 par data engineer prestataire : 110 j × 650 € = 71 500 € | R6 | ouverte | — | R6 |
| H36 | Recrutement interne lancé en M1, arrivée M5 : 14 mois × 6 250 € = 87 500 € | R6 | ouverte | — | R6 |
| H37 | Après passation, prestataire n° 1 à 8 j/mois : 96 j × 650 € = 62 400 € HT | R6 | ouverte | — | R6 (ajustée en L5 v2) |
| H38 | Analyste du contrôle de gestion data steward, 0,1 ETP, non facturé au projet | R6 | ouverte | — | R6 |
| H39 | Appui juridique externe ≈ 15 j × 1 000 € HT = 15 000 € | R6 | ouverte | — | R6 |
| H40 | Enveloppe 630 k€ couvre 18 mois ; run ≈ 158 k€/an TTC hors enveloppe | R6 | ouverte | — | R6 |
| H41 | TVA non récupérée : achats budgétés TTC (× 1,2), salaires sans TVA | R6 | ouverte | — | R6 |
| H42 | Outils libres sans licence ; seules licences par développeur (prix publics du 03/12) | R6 | ouverte | — | R6 (ajustée en L5 v2) |
| H43 | 2e data engineer prestataire M1–M4 : 73 j × 650 € = 47 667 € HT | R6 | ouverte | — | R6 (L5 v2) |
| H44 | Chef de projet 0,5 ETP (165 j) et audit sécurité (10 j) externes, 650 €/j HT | R6 | ouverte | — | R6 (L5 v2) |


## 3. Les trois hypothèses qui nous ont coûté le plus cher

| Hypothèse | Ce qu'on a supposé | Ce que ça a coûté | Ce qu'on referait |
|---|---|---|---|
| **H34** (posée R4, tombée R6) | Un data engineer interne fait tourner la plateforme dès l'année 1, avec un renfort de 0,5 ETP. | L5 v1 (≈ 286 k€) a été refaite le jour même en L5 v2 (≈ 561 k€). Il a fallu ajouter 2 prestataires de build, un chef de projet et une passation. On savait pourtant depuis R2 qu'il n'y avait aucun profil data (H16). | Chiffrer le **délai de recrutement** dès L4 v1. Une équipe vide au départ se dimensionne avec du build externe et une passation : le run ne démarre pas tout seul. |
| **H10 / H31** : garder le score jusqu'à R5 | La part de l'enveloppe conditionnée par l'ARS (H10) finançait le projet entier. Le score s'entraînait sur 9 établissements (H31). | Zone G3, fiche D3, traitement T2 de l'AIPD, H23, H27, H31, historique Vitalink de 30,5 To : tout a été construit puis retiré. L1, L2, L3 et L4 ont dû être reprises le dernier jour. | Faire du score, dès R1, une **option séparée** avec son propre budget et sa propre base légale, dépendante de l'ARS. Le cœur (le tri de nuit) n'en dépendait pas. |
| **H4** (posée R0, tombée R3) | Vitalink est un simple sous-traitant et Ombelle maîtrise ses données. | L2 a été reprise (propriétaires). La réponse au patient dépend d'un export de 60 jours. L'accès réel à l'API reste inconnu (annexe 3 absente) et le prix de l'avenant n'est pas chiffré. | Traiter la propriété des données comme un **prérequis bloquant** dès R0. On ne dessine aucun flux tant que le contrat (art. 7.3, annexe 3) n'est pas lu en entier. |

<div style="page-break-before: always"></div>

# Annexes

<div style="page-break-before: always"></div>

# Annexe A — Entrées du journal telles que déposées

Entrées reproduites sans modification, dans l'ordre des sorties.

# Entrée R0, le 05/11/2026

**Ce qui arrive.** Ombelle Santé veut une plateforme de données et de l'IA pour anticiper les réhospitalisations des patients en télésurveillance, mais ne dit ni quelle décision cela doit changer, ni qui possède les données Vitalink (extrait de contrat tronqué, annexe 3 absente).

**Hypothèses.** Confirmées : aucune. Tombées : aucune. Nouvelles : H1 à H8 (décision visée, valeur de départ de la réhospitalisation, accès aux mesures brutes, responsabilité de traitement, kits capteurs variables, rythme et volume des mesures, identifiant commun DPI/Vitalink, budget non connu).

**Pistes ouvertes.**

- Cadrer le projet sur une décision quotidienne du centre de suivi (H1) plutôt que sur une « plateforme pilotée par la donnée ».
- Mesurer le taux de réhospitalisation actuel via le DIM (H2) pour fixer la valeur de départ.
- Obtenir l'annexe 3 et l'art. 7.3 complets (H3, H4) : c'est la condition de tout le reste.
- Question sur le dossier de départs :
  - Quelles sont les facteurs qui peuvent reconduire un patient à être rehospitalisé ?
  - Quelles sont les données qui sont analysés par la télésurveillance à domicile ?
  - Est ce que pour tous les patients ce sont les mêmes datas qui sont récupérées ?
  - Sur la télésurveillance, à quelle fréquence les données sont elles transmises ? Temps réelles ou par batch (ex: toutes les heures ou )
  - Quel volume de données sont transmises par patient ?
  - Pour l’accès à ces données (et leur propriété), quelles sont les limites techniques de l’annexe 3 ?

  

  On sait qu' Actuellement ce sont les infirmières qui recoivent une alerte quand les capteur Vitalink détectent un problème de santé grave chez un patient et donc nécessite une hospitalisation, notre hypothèse, serait que Ombelle veut maintenant agir de façon préventive et arriver à détecter des signes qui méneraient à une réhospitalisation future, le but est donc de réduire le temps entre la détéction d'un problème de santé (même minime) et l'hospitalisation pour réduire au mieux la gravité possible du problème de santé.



&nbsp;

**Pistes fermées.** Aucune à ce stade. On écarte seulement, sans la fermer, la piste « data lake généraliste » : elle ne répond à aucune décision nommée.

**Décision.** Avancer avec les hypothèses H1 à H8 plutôt qu'attendre des réponses, et rédiger L1 sur la décision du centre de suivi. 

**Pièces modifiées.** Création du registre (H1 à H8). Aucun livrable L1 ou L2 déposé avant cette entrée.

---

# Entrée R1, le 05/11/2026

**Ce qui arrive.** Le besoin réel est un tri des alertes de nuit pour des infirmières épuisées (une seule suit environ 1 600 patients), l'enveloppe est de 900 k€ sur 18 mois dont une part dépend de l'ARS, et le PMSI est la seule donnée jugée fiable par le DIM.

**Hypothèses.** Confirmées : aucune ; H2 reste ouverte (R1 confirme la fiabilité du PMSI, pas qu'il contienne les réhospitalisations hors Ombelle). Tombées : H1 (reformulée en H9), H8 (enveloppe désormais connue, voir H10 et H11). Nouvelles : H9 (décision de tri des alertes de nuit), H10 (900 k€ dont une part conditionnée à l'ARS, serveurs exclus), H11 (démarrage début décembre 2026, premier résultat avant le CA de juin 2027), H12 (validation du score par la CME), H13 (le PMSI ne voit pas les réhospitalisations hors Ombelle), H14 (cible de -15 % à 12 mois), H15 (le centre de suivi voit les hospitalisations de ses patients).

**Pistes ouvertes.**

- Prendre le PMSI, dix ans d'historique, comme socle pour la valeur de départ et pour l'entraînement.
- Réduire la charge de la nuit : un tri des alertes plutôt que des rappels quotidiens.
- Attendre la réponse de l'ARS (fin novembre) avant de figer le budget.
- Qualité de données à traiter en L2 : saisies hétérogènes du DPI et mesures de capteurs jamais vérifiées (dire du DIM, à confirmer).

**Pistes fermées.**

- Toucher à l'outil de codage PMSI ou à son organisation : le DIM s'y oppose et le codage conditionne le financement des établissements. Lecture seule.
- Capteurs supplémentaires (ECG portable) : demandés par la cadre de santé, mais ils ajoutent des données de santé, des coûts et de la maintenance, alors que le problème est déjà un excès d'alertes. À rouvrir si le tri montre un manque d'information.
- Un score utilisé sans validation de la CME : la directrice médicale s'y oppose.

**Décision.** Reprendre L1 autour de H9 : tri des alertes de nuit, avec un premier livrable soumis à la CME. Cible de réhospitalisation proposée à -15 % (H14), valeur de départ mesurée en croisant le PMSI et les hospitalisations relevées par le centre de suivi (H13).

**Pièces modifiées.** L1 passe en v2 (décision de nuit, périmètre, premier livrable avant le CA de juin 2027). Registre : H1, H8 tombées ; H9 à H15 ajoutées ; H2 confirmée dans le premier brouillon puis rouverte après relecture (R1 ne dit rien sur les séjours hors Ombelle). R1 archivée dans `docs/sorties/R1.md`.

---

# Entrée R2, le 05/11/2026

**Ce qui arrive.** Le volume du projet tient à un seul capteur : l'oxymètre de nuit (1 mesure par seconde) fait ≈ 7,6 To/an sur 99,99 % des données ; le DPI principal n'a pas d'API et se recopie en entier chaque nuit (2 Go) ; l'équipe SI compte 4 personnes sans profil data.

**Hypothèses.** Confirmées : H6 (accès par appel, 7,2 Mo/nuit/patient pour l'oxymètre ; la cadence de relève reste à choisir). Tombées : aucune. Précisée sans changer de statut : H3 (l'API existe et renvoie les mesures brutes, 1 appel/min/patient ; l'historique et les droits restent dans l'annexe 3). Nouvelles : H16 (run à recruter ou externaliser), H17 (Vitalink héberge en HDS), H18 (API du DPI des 3 établissements rachetés), H19 (usage permanent des capteurs, borne haute), H20 (tailles PMSI, planning, alertes).

**Pistes ouvertes.**
- Le score doit partir des mesures brutes : les alertes Vitalink sont des seuils fixes, identiques pour tous.
- Cadence de relève de l'API : au plus 1 appel/min/patient, soit 3 200 × 1 440 = 4,6 millions d'appels/jour au maximum ; le tri de nuit n'exige pas ce rythme (décision pour L4).
- DPI : n'extraire que les changements plutôt que garder 730 Go/an d'exports complets.
- Serveurs sur site de 2017, garantie jusqu'à fin 2027, renouvellement hors enveloppe (H10) : hébergement chez un hébergeur HDS à comparer en L4.

**Pistes fermées.**
- Run assuré par l'équipe SI seule : 4 personnes, aucun profil data (H16).

**Décision.** Rédiger L2 v1 sur 9 sources avec les volumes de R2 ; L1 v2 inchangée (R2 confirme les seuils fixes sans changer la décision). Tranché par : _à compléter (responsable données et conformité)_.

**Pièces modifiées.** L2 v1 créée. Registre : H6 confirmée, H3 précisée, H16 à H20 ajoutées. R2 archivée dans `docs/sorties/R2.md`.


---

# Entrée R3, le 06/11/2026

**Ce qui arrive.** Le contrat donne à Vitalink la propriété des données brutes et dérivées et le droit de les réutiliser sous forme pseudonymisée (art. 7.3) : Ombelle ne maîtrise pas ses données de télésurveillance. La DPO ajoute qu'il n'y a pas d'AIPD, que le registre des traitements date de 2023 et que le formulaire d'admission ne cite ni les capteurs ni Vitalink. Un patient réclame déjà une copie de toutes ses données.

**Hypothèses.** Confirmées : aucune. Tombées : H4 (le contrat ne fait pas de Vitalink un simple sous-traitant sans droit de réutilisation : voir H21). Précisée sans changer de statut : H3 (l'historique s'obtient par un export facturé sous 60 jours, art. 7.4 ; l'annexe 3 reste absente). Nouvelles : H21 (Vitalink agit pour son propre compte quand il réutilise les données), H22 (le délai de 60 jours de l'export tient dans la réponse au patient si on le demande tout de suite), H23 (le score est une finalité nouvelle que l'information actuelle ne couvre pas), H24 (la mise en conformité et la disponibilité de la DPO à 40 % sont un prérequis à budgéter).

**Pistes ouvertes.**
- Demander à Vitalink l'export de l'historique dès maintenant : 60 jours de délai, facturé, sinon l'entraînement du score démarre sans historique (H11).
- Contrat à modifier (L3) : 7.3 (propriété et réutilisation ; « pseudonymisé » reste une donnée personnelle), 7.4 (délai et coût), 7.5 (Vitalink garde les données 12 mois sans restitution ni suppression prévues), clause d'hébergement HDS (H17).
- AIPD à lancer avec la DPO, qui demande à être associée dès maintenant.
- Réponse au patient en dix lignes : `rendus/R3-reponse-patient.md`.

**Pistes fermées.**
- Traiter Vitalink comme simple sous-traitant (H4) : l'art. 7.3 lui donne la propriété et un droit de réutilisation pour son compte.
- S'appuyer sur le formulaire d'admission actuel pour informer les patients du score : il ne mentionne ni capteurs ni Vitalink (H23).

**Décision.** Rendre la réponse au patient et lancer L3 à partir des art. 7.3 à 7.5 ; ne dessiner aucune architecture avant d'avoir décidé hébergement, propriété et durée de conservation.

**Pièces modifiées.** Registre : H4 tombée, H3 précisée, H21 à H24 ajoutées. L2 passe en v2 (propriétaire et accès aux données Vitalink). Réponse au patient créée. R3 archivée dans `docs/sorties/R3.md`.


---

# Entrée R4, le 30/11/2026

**Ce qui arrive.** L'audit interne chiffre le problème. 41 % des alertes sont sans gravité, le délai de nuit est de 47 min, et deux dégradations réelles n'ont été vues que le lendemain. Il donne aussi la valeur de départ : 14 % de réhospitalisation à 30 jours, contre 19 % sans télésurveillance. Il montre que le PMSI n'est pas homogène (18 % d'erreurs dans les 3 établissements rachetés, 4 % ailleurs). Enfin, l'hébergeur HDS est sous contrat jusqu'au 31/01/2028 seulement.

**Hypothèses.** Confirmées : H9 (le besoin est de trier les alertes de nuit), H2 (une valeur de départ existe sans nouvelle collecte : 14 %). Tombées : H14 (−15 % trop ambitieux, la télésurveillance fait déjà gagner 5 points : voir H29). Inchangées : H13, H15 (on ne sait pas si les 14 % comptent les hospitalisations hors Ombelle). Nouvelles : H29 (cible −1 point), H30 (délai de nuit mesurable, cible ≤ 30 min), H31 (score entraîné sur les 9 établissements fiables), H32 (plateforme chez l'hébergeur actuel jusqu'à l'échéance), H33 (paramètres du chiffrage), H34 (équipe de run).

**Pistes ouvertes.**
- Un indicateur secondaire rapide : le délai de prise en charge la nuit, visible dès mars 2027, avant le CA de juin.
- La réversibilité de l'hébergement : formats ouverts et remise en concurrence avant le 31/01/2028.
- Un indicateur publié à part pour les 3 établissements rachetés.

**Pistes fermées.**
- Se fier à la fiabilité du PMSI annoncée par le DIM (R1) : elle est vraie pour 9 établissements, fausse pour les 3 rachetés.
- Produire plus d'alertes ou de nouvelles alertes : le besoin est de mieux les trier.
- Choisir dès maintenant un hébergeur pour l'après-2028, ou rapatrier sur les serveurs sur site : la décision se rouvre dans 14 mois, et les serveurs sont hors enveloppe (R1).

**Décision.** Cible à 13 % (−1 point), délai de nuit ≤ 30 min, 3 établissements rachetés exclus de l'entraînement du score, plateforme chez l'hébergeur HDS actuel avec clause de réversibilité. Ligne directrice : aucun surcoût, pas d'ambition au-delà de ce qu'on peut prouver. Tranché par l'équipe (chef de projet), le 30/11/2026.

**Pièces modifiées.** Registre : H2 et H9 confirmées, H14 tombée, H29 à H34 ajoutées. L1 v4 (valeur de départ, cible, indicateur secondaire, PMSI), L2 v4 (qualité du PMSI et des alertes), L3 v2 (cotes du PMSI et de l'hébergement), L4 v1 créée. R4 archivée dans `docs/sorties/R4.md`.


---

# Entrée R5, le 30/11/2026

**Ce qui arrive.** L'ARS finance le volet de télésurveillance, mais pas, à ce stade, celui de la prédiction des réhospitalisations. L'enveloppe du projet passe de 900 k€ à **630 k€ sur 18 mois** (note de la directrice générale).

**Hypothèses.** Confirmées : H10 (une partie de l'enveloppe dépendait de l'ARS ; elle n'est accordée que pour la télésurveillance). Tombées : aucune. Nouvelles : aucune. En attente de la décision sur le score : H23, H27 (base légale et information pour le score) et H31 (entraînement sur 9 établissements).

**Pistes ouvertes.**
- Retirer le score de réhospitalisation du projet de 18 mois, comme un bloc entier, et le garder comme étape future si un financement revient.
- Reprendre le budget dans l'enveloppe de 630 k€. Le run chiffré en L4 v1 fait ≈ 210 k€ sur 18 mois (408 k€ sur 3 ans), dont 13 k€/an de prestataire pour le score.

**Pistes fermées.**
- Un budget construit sur 900 k€ : l'enveloppe en vigueur est de 630 k€.

**Décision.** Le cœur du projet ne bouge pas : tableau de nuit, seuils par patient et indicateurs relèvent de la télésurveillance, financée par l'ARS. Le retrait du score est proposé et sera tranché et chiffré dans L5 (« ce que nous avons retiré et pourquoi »), avec l'équipe et le budget, après R6. Tranché par l'équipe (chef de projet), le 30/11/2026.

**Pièces modifiées.** Registre : H10 confirmée. Aucun livrable modifié ce soir. **Écart signalé** : L4 v1 rapporte encore le run à l'enveloppe de 900 k€ et contient la brique du score (G3) ; à reprendre avec L5. R5 archivée dans `docs/sorties/R5.md`.


---

# Entrée R6, le 03/12/2026

**Ce qui arrive.** La DRH nous apprend trois choses :

- en interne, il n'y a qu'une analyste du contrôle de gestion à mi-temps, qui fait les tableaux de bord financiers, et aucun data engineer ni data scientist ;
- recruter un data engineer prend ≈ 4 mois, pour ≈ 75 k€/an chargé ;
- un data engineer prestataire confirmé coûte ≈ 650 € HT/jour.

**Hypothèses.** Confirmée : H16 (aucun profil data en interne). Tombées : H34 (ses montants sont confirmés, mais pas de data engineer interne avant avril 2027 ; le prestataire du score n'a plus lieu d'être depuis R5) et H31 (score retiré, aucun entraînement). Nouvelles : H35 (build par un prestataire piloté par le DSI), H36 (recrutement en M1, passation en M5–M6), H37 (prestataire ponctuel ensuite), H38 (analyste data steward), H39 (appui juridique), H40 (run après 18 mois hors enveloppe), H41 (TVA non récupérée), H42 (outils libres et licences par développeur), H43 (2e data engineer pour le build), H44 (chef de projet et audit de sécurité).

**Pistes ouvertes.**

- Faire faire le build pour tenir mars 2027, en gardant le pilotage et la connaissance en interne. Le code et la documentation appartiennent à Ombelle, et le prestataire signe des clauses de sous-traitance RGPD (art. 28).
- Passation testée comme une recette : le data engineer interne fait seul un déploiement et une reprise de lot.
- Le même prestataire, rappelé ponctuellement pour les absences et les pics.

**Pistes fermées.**

- Attendre le recrutement pour démarrer : le premier livrable arriverait après mars 2027.
- Tout sous-traiter sur 18 mois : la connaissance partirait avec le prestataire, et 330 j × 650 € = 214 500 € pour un seul profil.
- Un renfort fixe de 0,5 ETP (H34) : remplacé par un forfait de 8 j/mois du même prestataire.
- Databricks ou une autre plateforme payante : ≈ 21 Go/jour ne demandent pas de calcul réparti, et il faudrait rouvrir D1.
- Un data scientist : le score est retiré (R5).

**Décision.** L'équipe est deux data engineers prestataires (M1 à M6 et M1 à M4), puis un data engineer interne de M5 à M18, un renfort de 8 j/mois et un chef de projet externe à 0,5 ETP. Le DSI est toujours A : on externalise la réalisation, jamais la décision. Le score est retiré comme un bloc entier. Outils libres (Airbyte, dbt Core, PostgreSQL, Grafana) et licences par développeur. Le budget sur 18 mois est ≈ 561 k€ TTC sur 630 k€, réserve comprise (L5 v2, qui remplace la v1 du même jour à ≈ 286 k€). Les postes non chiffrés sont nommés et couverts par la réserve et le reliquat. Tranché par l'équipe (chef de projet), le 03/12/2026.

**Pièces modifiées.** Registre : H16 confirmée ; H31 et H34 tombées ; H35 à H44 ajoutées. L5 v1 puis L5 v2 créées le même jour. **Écarts signalés**, à reprendre pour le dossier final :

- L4 v1 compte encore sur 900 k€, la brique G3 du score et le renfort de 0,5 ETP ;
- L1 v4 cite encore le score pour le pilotage et l'ARS comme condition.

R6 est archivée dans `docs/sorties/R6.md`.

<div style="page-break-before: always"></div>

# Annexe B — Registre des hypothèses complet (au 04/12/2026)

# Registre des hypothèses

> Registre vivant : un seul fichier, mis à jour à chaque rendu. **Jamais de ligne supprimée** : on ferme (`confirmée` / `tombée`) et on renvoie à l'entrée du journal (`rendus/journal/R<n>.md`).
> Colonnes imposées (voir `templates/registre-hypotheses.md`). Statut : `ouverte` · `confirmée` · `tombée`.
> Dernière sortie prise en compte : R6 (03/12/2026). Mis à jour le 30/11/2026 pour le rendu 4 : H2 et H9 confirmées, H14 tombée, H29 à H34 ajoutées (journal R4) ; H10 confirmée (journal R5). Mis à jour le 03/12/2026 pour le rendu 5 : H16 confirmée, H31 et H34 tombées, H35 à H42 ajoutées (journal R6) ; L5 v2 : H37 et H42 ajustées, H43 et H44 ajoutées.
>


| N°  | Hypothèse                                                                                                                                                                                                                                                                       | Pourquoi on la prend                                                                                                                                                                                                                                                         | Ce qui la confirmerait ou l'infirmerait                                                                                                                                              | Impact si elle est fausse                                                                                                                                                       | Statut    | Tranchée par, le                                                                                                                                                                                    |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| H1  | La décision à éclairer est celle des infirmières du centre de suivi de Lyon : choisir quels patients à domicile rappeler en priorité, chaque jour, pour éviter une réhospitalisation à 30 jours. Aujourd'hui elles réagissent aux alertes Vitalink.                             | La lettre de mission (R0 §1) vise « anticiper les réhospitalisations » sans dire qui décide ; le centre de suivi (R0 §2, Nadia Roux) est le seul acteur qui agit au quotidien sur les patients à domicile.                                                                   | Confirmée si une sortie précise qui agit sur la prédiction et à quelle fréquence. Infirmée si la décision est médicale (ex. sortie d'hospitalisation) ou organisationnelle.          | L1 à reprendre entièrement ; les sources utiles (L2) et la fréquence des flux (L4) changent.                                                                                    | tombée    | reformulée en H9 — à confirmer par l'équipe — R1, 05/11/2026                                                                                                                                        |
| H2  | Le taux de réhospitalisation à 30 jours est mesurable aujourd'hui par Ombelle à partir du DPI et du codage PMSI (DIM, Dr Faure), sans nouvelle collecte.                                                                                                                        | R0 définit la réhospitalisation (retour dans les jours suivant la sortie, souvent mesuré à 30 jours) et indique un DPI dans tous les établissements et un codage PMSI par séjour.                                                                                            | Confirmée si le DIM sait fournir la valeur de départ. Infirmée si les retours dans un autre établissement ne sont pas reliés au même patient.                                        | L'indicateur de L1 n'a pas de valeur de départ ; il faut prévoir une mesure préalable.                                                                                          | confirmée | R4, 30/11/2026 : l'audit interne donne la valeur de départ sans nouvelle collecte, 14 % chez les patients suivis (19 % sans télésurveillance) ; le périmètre de la mesure (séjours hors Ombelle ?) reste ouvert en H13 — l'équipe (chef de projet) |
| H3  | Les mesures brutes de télésurveillance sont accessibles à Ombelle par l'API Vitalink, mesure par mesure et sur l'historique, et pas seulement sous forme d'alertes ou d'agrégats.                                                                                               | Art. 7.2 : accès « via l'API, dans les limites de l'annexe 3 », mais l'extrait est tronqué et l'annexe 3 est absente (R0 §5). Sans cette hypothèse, aucun score n'est possible.                                                                                              | Confirmée par l'annexe 3 (débit, historique, granularité, quotas). Infirmée si l'API n'expose que des alertes ou limite l'historique.                                                | Le score de réhospitalisation devient infaisable ou doit se limiter à des données DPI ; tout l'axe télésurveillance est à revoir.                                               | ouverte   | — (R2, 05/11/2026 : l'API Vitalink existe et renvoie les mesures brutes, limitée à 1 appel/min/patient ; l'historique accessible par l'API et les droits restent dans l'annexe 3 ; R3, 06/11/2026 : l'art. 7.4 donne l'historique par export facturé sur demande écrite, sous 60 jours)                   |
| H4  | Ombelle est responsable de traitement des données de ses patients ; Vitalink est son sous-traitant, et l'art. 7.3 (tronqué) ne donne pas à Vitalink de droit de réutilisation des données brutes à ses propres fins.                                                            | L'art. 7.1 confie à Vitalink collecte, transmission et hébergement « pour le Client » ; l'art. 7.3 commence par « Les données brutes issues des dispositifs, ainsi que… » sans suite.                                                                                        | Confirmée ou infirmée par le texte complet de l'art. 7.                                                                                                                              | Propriété et réutilisation des données à renégocier ; l'AIPD (L3) et le contrat à modifier changent de nature.                                                                  | tombée | remplacée par H21 : l'art. 7.3 donne à Vitalink la propriété des données brutes et dérivées et un droit de réutilisation — à confirmer par l'équipe — R3, 06/11/2026 |
| H5  | Tous les patients ne sont pas équipés des mêmes capteurs : l'équipement dépend du profil du patient (cardiaque, respiratoire, post-chirurgie…), donc les données disponibles varient d'un patient à l'autre.                                                                    | Les effectifs de capteurs diffèrent (2 900 oxymètres, 3 100 tensiomètres, 2 400 balances, 1 800 podomètres) pour environ 3 200 patients (R0 §4) : au plus un tensiomètre par patient, et seulement 1 800 podomètres.                                                         | Confirmée par une règle d'équipement par pathologie. Infirmée si chaque patient reçoit le kit complet.                                                                               | Volumétrie (L2) et qualité des variables du score à recalculer ; un modèle unique serait inadapté.                                                                              | ouverte   | —                                                                                                                                                                                                   |
| H6  | Les mesures arrivent par lots (par exemple un envoi par nuit ou par heure), pas en temps réel, et le volume par patient est de l'ordre de quelques Mo par jour.                                                                                                                 | Mode d'accès par API (R0 §5) et oxymètre « de nuit » ; aucune fréquence ni taille n'est donnée. À poser faute de mieux pour chiffrer L2.                                                                                                                                     | Confirmée ou infirmée par l'annexe 3 et le cadre de santé du centre de suivi.                                                                                                        | Le choix lots ou flux (L4) et le chiffrage de stockage changent d'un ordre de grandeur.                                                                                         | confirmée | proposée confirmée : R2 (05/11/2026) chiffre l'oxymètre à 7,2 Mo/nuit/patient et fixe un accès par appel (pas de flux poussé) ; la cadence de relève reste un choix de L4. À confirmer par l'équipe |
| H7  | Aucun identifiant patient commun n'existe entre le DPI et la plateforme Vitalink ; une table de correspondance à construire sera nécessaire pour croiser les deux.                                                                                                              | Deux systèmes de deux éditeurs différents (R0 §2) ; R0 ne mentionne aucun identifiant partagé.                                                                                                                                                                               | Confirmée si l'on identifie comment Vitalink identifie les patients. Infirmée si le DPI transmet son identifiant à Vitalink.                                                         | Impossible de croiser séjours et mesures ; un chantier de rapprochement et un nouveau risque RGPD apparaissent.                                                                 | ouverte   | —                                                                                                                                                                                                   |
| H8  | L'enveloppe budgétaire, la date de démarrage et l'éventuelle exigence d'hébergement sur site ne sont pas fixées dans R0 : on cadre sans les connaître et on les traite comme des contraintes à venir.                                                                           | La lettre de mission indique que « modalités de remise et calendrier » viendront plus tard et ne cite aucun budget.                                                                                                                                                          | Confirmée ou infirmée par une sortie ultérieure donnant l'enveloppe.                                                                                                                 | Le budget (L5) et le choix d'hébergement (L4) sont à reprendre.                                                                                                                 | tombée    | enveloppe connue : voir H10 et H11 — à confirmer par l'équipe — R1, 05/11/2026                                                                                                                      |
| H9  | La décision à éclairer est celle de l'infirmière de nuit du centre de suivi : parmi des dizaines d'alertes, dont beaucoup à peine sous le seuil, choisir quels patients examiner en priorité, alors qu'elle suit seule environ 1 600 patients.                                  | Mail de la cadre de santé (R1) : alertes par dizaines, valeurs à peine sous le seuil, équipe épuisée. Précise H1 : la décision est un tri d'alertes, surtout la nuit, et pas seulement des rappels quotidiens.                                                               | Confirmée si le centre de suivi décrit comment il traite aujourd'hui les alertes et à quelle heure. Infirmée si le tri est fait par une autre fonction ou si le goulot est ailleurs. | L1 et le premier livrable sont à reprendre ; la fréquence passe de quotidienne à nocturne.                                                                                      | confirmée | R4, 30/11/2026 : « le besoin réel est de mieux trier les alertes » ; 41 % d'alertes sans gravité, 47 min de délai la nuit, 2 dégradations vues le lendemain — l'équipe (chef de projet) |
| H10 | L'enveloppe est de 900 k€ sur 18 mois, mais une partie dépend de l'appel à projets de l'ARS (réponse fin novembre) : le montant garanti est inconnu et le renouvellement des serveurs est exclu de l'enveloppe.                                                                 | Compte rendu du comité du 12 octobre (R1) : 900 k€ envisagés, partie financée par l'ARS, serveurs hors enveloppe (DAF).                                                                                                                                                      | Confirmée ou infirmée par la réponse de l'ARS et la part conditionnelle, à obtenir auprès du DAF.                                                                                    | Si l'ARS refuse, le budget (L5) doit être réduit en retirant des blocs entiers ; un hébergement sur serveurs renouvelés devient hors budget (L4).                               | confirmée | R5, 30/11/2026 : l'ARS finance la télésurveillance mais pas la prédiction des réhospitalisations ; enveloppe ramenée à 630 k€ sur 18 mois — l'équipe (chef de projet) |
| H11 | Le projet démarre début décembre 2026, après la réponse de l'ARS, et doit livrer un premier résultat visible au conseil d'administration de juin 2027.                                                                                                                          | Comité du 12 octobre (R1) : le CA de juin 2027 attend un premier résultat concret et visible ; la réponse ARS arrive fin novembre. Le démarrage exact n'est pas donné.                                                                                                       | Confirmée par la date de démarrage fixée par Ombelle. Infirmée si le démarrage est repoussé ou le CA avancé.                                                                         | Le premier livrable à 3 mois (L1, L5) peut tomber après le CA ; la feuille de route est à resserrer.                                                                            | ouverte   | —                                                                                                                                                                                                   |
| H12 | Tout score prédictif devra être validé par la commission médicale d'établissement avant d'être utilisé ; cette validation prend du temps et conditionne le premier livrable.                                                                                                    | Comité du 12 octobre (R1) : la directrice médicale exprime ses réserves sur un score utilisé sans cette validation.                                                                                                                                                          | Confirmée si la CME est citée comme étape obligatoire. Infirmée si un usage limité (tri des alertes sans score) est jugé hors de son champ.                                          | Le premier livrable n'est pas utilisable avant la validation ; le périmètre et le calendrier de L1 et L5 changent.                                                              | ouverte   | —                                                                                                                                                                                                   |
| H13 | Le codage PMSI d'Ombelle ne contient que les séjours dans les établissements Ombelle : une réhospitalisation dans un hôpital de court séjour extérieur n'y apparaît pas. La valeur de départ doit donc être complétée par les hospitalisations relevées par le centre de suivi. | Ombelle ne fait que des soins de suite et de réadaptation (R0 §2) : un patient qui s'aggrave à domicile passe par les urgences d'un hôpital de court séjour, pas par Ombelle. Le DIM vante la fiabilité du PMSI (R1) mais ne dit pas qu'il suit les patients hors du réseau. | Confirmée si le DIM ne peut pas retrouver les séjours hors Ombelle. Infirmée si Ombelle reçoit une information systématique des hôpitaux d'aval.                                     | Si elle est fausse, le PMSI seul suffit pour la valeur de départ. Si elle est vraie et ignorée, on sous-estime fortement le taux de départ et on ne pourra pas prouver le gain. | ouverte   | —                                                                                                                                                                                                   |
| H14 | Une baisse de 15 % du taux de réhospitalisation à 30 jours en 12 mois est une cible réaliste.                                                                                                                                                                                   | La télésurveillance existe depuis 2022 (R0 §2) : on n'ajoute pas un suivi, on change seulement l'ordre de traitement des alertes de nuit (H9). On ne peut donc pas promettre une baisse spectaculaire, mais une cible chiffrée est exigée pour juger le projet à 12 mois.    | Valeur de départ mesurée (H2, H13) et avis de la directrice médicale.                                                                                                                | Cible trop haute : projet jugé en échec au bout de 12 mois. Trop basse : pas convaincante pour le conseil d'administration de juin 2027 (R1).                                   | tombée | R4, 30/11/2026 : départ à 14 % et 19 % sans télésurveillance ; −15 % (11,9 %) jugé trop ambitieux pour un simple changement du tri de nuit ; remplacée par H29 — l'équipe (chef de projet) |
| H15 | Le centre de suivi est informé quand un patient télésurveillé est hospitalisé (la télésurveillance s'interrompt à l'admission), ce qui permet de relever les réhospitalisations hors Ombelle.                                                                                   | Besoin d'une source pour la valeur de départ au-delà du PMSI (H13) ; ni R0 ni R1 ne le disent.                                                                                                                                                                               | Confirmée ou infirmée par la cadre de santé du centre de suivi.                                                                                                                      | Valeur de départ invérifiable pour les séjours hors Ombelle : la mesure de L1 repose alors sur une enquête auprès des patients ou des hôpitaux.                                 | ouverte   | —                                                                                                                                                                                                   |
| H16 | L'équipe SI actuelle (4 personnes, aucun profil data) ne peut pas assurer le run d'une plateforme de données : il faudra recruter ou externaliser, et ce coût est à chiffrer en L4 et L5.                                                                                       | Fiche du DSI (R2) : 4 personnes, aucun profil data. Une plateforme se dimensionne sur le run, pas sur le build.                                                                                                                                                              | Confirmée si le DSI ou la sortie sur l'équipe (R6) exclut de dégager du temps SI. Infirmée si l'équipe SI absorbe le run avec une montée en compétence.                              | Si fausse, le run coûte moins cher. Si vraie et ignorée, le budget de L5 est sous-estimé.                                                                                       | confirmée | R6, 03/12/2026 : la DRH confirme qu'il n'existe aucun data engineer ni data scientist en interne (une analyste du contrôle de gestion à mi-temps) ; run assuré par recrutement et prestataire (L5 v1) — l'équipe (chef de projet) |
| H17 | Vitalink héberge les mesures des capteurs chez un hébergeur certifié HDS.                                                                                                                                                                                                       | R2 dit que les données de santé d'Ombelle sont chez un hébergeur HDS sous contrat, mais ne dit rien de l'hébergement chez Vitalink, qui collecte et héberge « pour le Client » (R0, art. 7.1).                                                                               | Confirmée par le certificat HDS de Vitalink ou par l'annexe 3. Infirmée si Vitalink héberge hors HDS.                                                                                | Si fausse, la conformité n'est pas assurée à la source : L3 et le contrat à modifier, rapatriement des mesures chez un hébergeur HDS.                                           | ouverte   | —                                                                                                                                                                                                   |
| H18 | L'API du DPI des 3 établissements rachetés permet de lire les changements (pas la base entière) et sera branchée par le projet ; chacun de ces établissements pèse en moyenne autant que les 9 autres, soit 2 Go ÷ 9 ≈ 0,22 Go par export complet.                              | R2 : ce DPI est d'un autre éditeur, avec API, jamais branchée ; aucun volume donné. Hypothèse de calcul faute de mieux.                                                                                                                                                      | Confirmée par l'éditeur du DPI (documentation de l'API) et la taille réelle de la base. Infirmée si l'API est inutilisable ou si les trois bases sont d'une autre taille.            | Si fausse, il faut un export CSV spécifique pour ces 3 établissements et la volumétrie de L2 est à reprendre.                                                                   | ouverte | — (R4, 30/11/2026 : DPI des 3 établissements rachetés non raccordé pendant le projet, voir H31 ; l'hypothèse ne pèse plus sur L4) |
| H19 | Chaque capteur en service mesure sans interruption (l'oxymètre toutes les nuits) et le message de 250 o est la seule charge par mesure.                                                                                                                                         | R2 donne les fréquences et la taille d'un message, pas l'usage réel. Hypothèse de borne haute pour L2.                                                                                                                                                                       | Confirmée ou infirmée par les statistiques d'usage de Vitalink.                                                                                                                      | Si fausse, le volume réel est plus bas (L2, L4 surdimensionnés) ; si l'enveloppe du message est plus lourde, il est plus haut.                                                  | ouverte   | —                                                                                                                                                                                                   |
| H20 | Les sources dont R2 ne donne pas la taille sont négligeables devant les capteurs : un séjour codé PMSI pèse environ 10 Ko, un export de planning hebdomadaire environ 1 Mo, une alerte environ 250 o pour une cinquantaine d'alertes par nuit.                                  | R2 ne donne aucun volume pour le PMSI, le planning et les alertes ; R1 parle d'alertes « par dizaines ». Ordres de grandeur posés pour chiffrer L2.                                                                                                                          | Confirmée ou infirmée par le DIM (taille de l'export), le centre de suivi (alertes par nuit) et la fiche du planning.                                                                | Si fausse, un ou deux postes de L2 changent de volume mais restent loin des capteurs, sauf si un export dépasse le Go.                                                          | ouverte   | —                                                                                                                                                                                                   |
| H21 | Vitalink est sous-traitant d'Ombelle pour la collecte et l'hébergement des mesures, mais agit pour son propre compte quand il réutilise ces données (art. 7.3) : pour cette réutilisation, Ombelle n'a ni finalité ni base légale connues, et « pseudonymisé » reste une donnée personnelle. | Art. 7.3 complet (R3) : données brutes et dérivées « propriété du Prestataire », réutilisables sous forme pseudonymisée ; la DPO (R3) note que le contrat ne dit pas si Vitalink est sous-traitant ou agit pour son compte. Pseudonymiser n'est pas anonymiser (cours, séance 3). | Confirmée ou infirmée par la DPO (analyse du contrat) et par la réponse écrite de Vitalink sur ce qu'il réutilise déjà. Infirmée si l'annexe 3 ou un avenant limite 7.3. | Si fausse, Vitalink est un simple sous-traitant et le contrat est conforme. Si vraie et ignorée, Ombelle reste responsable d'un traitement dont elle ne maîtrise ni la finalité ni les destinataires : sanction possible, et L3 et le contrat à réécrire. | ouverte | — |
| H22 | Le délai de 60 jours de l'export Vitalink (art. 7.4) tient dans la réponse au patient à condition de le demander dès réception : un mois, prolongé de deux mois pour une demande complexe, soit 3 mois au total. | R3 : art. 7.4 (export sur demande écrite, facturé, 60 jours) et demande du patient Ribeiro. Cours séance 3 : un mois, deux de plus si la demande est complexe, sous-traitants compris. | Confirmée par la DPO (la complexité justifie la prolongation) et par la date de livraison annoncée par Vitalink. Infirmée si Vitalink dépasse 60 jours ou si la DPO refuse la prolongation. | Si fausse, Ombelle répond en retard à un droit d'accès : sanction possible et refus d'exporter à demander à Vitalink par avenant. | ouverte | — |
| H23 | Le score de réhospitalisation est une finalité nouvelle, distincte de la télésurveillance : il demande sa propre base légale et une information des patients, que le formulaire général d'admission actuel ne fournit pas. | Note de la DPO (R3) : information et consentement des patients télésurveillés par le formulaire d'admission, sans mention des capteurs ni de Vitalink. Cours séance 3 : changer de finalité, c'est repartir de zéro côté juridique. | Confirmée par la DPO. Infirmée si la DPO juge le score couvert par la finalité de suivi des patients à domicile. | Si fausse, aucun nouveau texte d'information à rédiger. Si vraie et ignorée, le score ne peut pas légalement être mis en production sur les patients actuels (L3, L5). | ouverte | — |
| H24 | La mise en conformité (registre des traitements à jour, AIPD, nouveau formulaire d'information) est un prérequis du projet, avec une DPO à 40 % de son temps comme goulot : il faut la prévoir dans L3 et chiffrer son appui dans L5. | Note de la DPO (R3) : registre non mis à jour depuis 2023, aucune AIPD pour Ombelle Domicile, fonction exercée à 40 % ; elle demande à être associée dès maintenant. | Confirmée par la sortie sur l'équipe et la gouvernance (R6) et par le DAF (budget). Infirmée si Ombelle affecte une ressource juridique dédiée. | Si fausse, le calendrier est plus souple. Si vraie et ignorée, L3 et la mise en production prennent du retard faute de relecteur. | ouverte | — |
| H25 | Le premier livrable reste hors du statut de dispositif médical parce qu'il n'interprète rien : un tableau de nuit qui affiche l'évolution des mesures sans calculer d'ordre (l'infirmière trie elle-même), et des seuils d'alerte fixés par patient par le médecin dans le système d'alerte de Vitalink, dont la conformité relève du fabricant. Le score de réhospitalisation ne sert à aucune décision sur un patient pendant le projet (analyse rétrospective et pilotage) ; un usage en soins exigerait un marquage CE ou l'exemption de fabrication interne (règlement UE 2017/745 art. 5.5, à vérifier). | Cours séance 3 : un logiciel qui aide au diagnostic ou à la décision de soins peut être un dispositif médical, marquage CE avant usage ; c'est l'usage prévu qui qualifie. Un marquage CE est incompatible avec un premier livrable en mars 2027 (H11). R2 : seuils fixes identiques pour tous ; R1 : alertes à peine sous le seuil. Choix de l'équipe (chef de projet) le 06/11/2026 pour éviter le marquage CE. | Confirmée ou infirmée par la qualification réglementaire demandée par la directrice médicale et la DPO avant la CME (H12), et par l'accord écrit de Vitalink sur des seuils par patient (L3 § 3). | Si le tableau est jugé dispositif médical : premier livrable réduit à la consultation des mesures existantes, L1, L4 et L5 à reprendre. Si Vitalink refuse les seuils par patient : tableau seul, les alertes restent aussi nombreuses et le gain sur l'indicateur de L1 baisse. | ouverte | — |
| H26 | Durées de conservation proposées : mesures à la seconde, 1 an glissant ; résumés par nuit ou par jour et alertes, versés au dossier du patient et conservés comme lui (20 ans après le dernier séjour, Code de la santé publique art. R1112-7, à vérifier par la DPO) ; jeu d'entraînement du score figé, tant que la version du modèle est en service puis 1 an ; rangs et motifs de chaque nuit, 1 an. | Aucune pièce ne fixe de durée. Vitalink garde 4 ans (R2) et 12 mois après l'échéance (art. 7.5, R3) sans finalité écrite. Un an couvre une saison entière, hiver compris (R1), pour recalculer les résumés et entraîner. Minimisation : la seconde fait 99,99 % du volume (L2 v3). | Confirmée ou infirmée par la DPO (durées légales) et la directrice médicale (besoin clinique de la mesure à la seconde). | Durée plus longue : stockage de L4 multiplié d'autant (≈ 7,6 To par année gardée). Plus courte : entraînement sur moins d'une saison, score moins fiable. | ouverte | — |
| H27 | Base légale proposée pour la télésurveillance et le score : mission d'intérêt public de soins (art. 6) et prise en charge médicale (art. 9) ; pas le consentement. Le développement du score sur l'historique est une réutilisation qui peut relever du cadre spécifique de la recherche en santé. | R0 : réseau privé à but non lucratif d'établissements de soins. R3 : le consentement actuel passe par le formulaire général d'admission, qui ne cite ni capteurs ni Vitalink. Un consentement retiré arrêterait le suivi du patient. Cours séance 3 : bases légales et exceptions de l'art. 9. | Confirmée ou infirmée par la DPO (statut d'Ombelle, qualification du développement du score). | Si la mission d'intérêt public n'est pas ouverte à Ombelle : intérêt légitime ou consentement spécifique, nouveau formulaire, gestion du retrait patient par patient (L4), calendrier de L1 retardé. | ouverte | — |
| H28 | Le relevé des hospitalisations par le centre de suivi tient en une ligne d'environ 1 Ko par hospitalisation, au plus une par patient suivi et par mois (borne haute de calcul). | Source nécessaire à la valeur de départ de L1 (H13, H15) ; aucune pièce ne donne sa forme ni son volume. Ordre de grandeur posé pour L2 v3. | Confirmée ou infirmée par la cadre de santé du centre de suivi (comment et où sont notées les hospitalisations). | Même dix fois plus gros, le volume reste négligeable ; le vrai risque est que ce relevé n'existe pas (H15). | ouverte | — |
| H29 | Cible à 12 mois de l'indicateur principal : 13 % de réhospitalisation à 30 jours chez les patients suivis, soit −1 point par rapport aux 14 % de départ. | R4 : 14 % avec télésurveillance, 19 % sans ; la télésurveillance fait déjà gagner 5 points et le projet ne change que le tri des alertes de nuit. Un point, c'est une petite part de ce gain, défendable et sans moyens supplémentaires. Choix de l'équipe : pas trop ambitieux. | Confirmée par la directrice médicale (cible jugée atteignable) et par la mesure à 12 mois. Infirmée si la valeur de départ est revue (périmètre hors Ombelle, H13). | Trop haute : projet jugé en échec. Trop basse : faible pour le CA, mais l'indicateur secondaire (H30) montre l'effet plus tôt. | ouverte | — |
| H30 | Le délai de prise en charge des alertes la nuit est mesurable sans nouvelle collecte, à partir de l'heure de l'alerte et de l'heure de rappel déjà notées par le centre de suivi ; cible ≤ 30 min à 12 mois (départ 47 min). | R4 : l'audit a pu calculer 47 min sur trois mois, donc les heures existent quelque part. Le tableau de nuit vise exactement ce délai (L1). 30 min : environ un tiers de moins, ordre de grandeur posé par l'équipe. | Confirmée par la cadre de santé (où et comment sont notées les heures). Infirmée si l'audit a reconstitué ces heures à la main. | Si les heures ne sont pas notées : un relevé à organiser au centre de suivi (temps infirmier, pas de coût d'outil) ; indicateur disponible plus tard. | ouverte | — |
| H31 | Le score de réhospitalisation est entraîné sur les 9 établissements dont le PMSI a 4 % d'erreurs ; les 3 établissements rachetés (18 %) en sont exclus et leur DPI n'est pas raccordé pendant le projet ; la reprise de leur codage relève du DIM, hors projet. Ces 9 établissements fournissent assez de séjours pour entraîner le score. | R4 : 18 % contre 4 %. Un score appris sur un codage faux apprend l'erreur. Exclure coûte moins cher que corriger (aucun surcoût : décision de l'équipe). L1 v3 : le codage reste hors périmètre. | Confirmée par le DIM (part des 14 000 séjours/an dans les 9 établissements) et par la qualité du score sur ces données. Infirmée si les 9 établissements ne suffisent pas ou si le DIM corrige le codage rapidement. | Si le volume ne suffit pas : score reporté ou réintégration des 3 établissements après audit de leur codage (L5). Le score ne vaut pas pour ces 3 établissements tant qu'ils sont exclus. | tombée | R5 et R6, 03/12/2026 : l'ARS ne finance pas la prédiction ; le score est retiré du projet de 18 mois comme un bloc entier, sans entraînement (journal R6 ; L5 v1 § 4) — l'équipe (chef de projet) |
| H32 | L'hébergeur HDS actuel peut accueillir la plateforme (stockage et calcul) par avenant jusqu'au 31/01/2028, à un prix de l'ordre de 25 €/To/mois pour le stockage ; le contrat actuel reste payé hors projet ; la remise en concurrence se fait à l'échéance. | R4 : contrat jusqu'au 31/01/2028, choix rouvert dans 14 mois. R2 : données de santé déjà chez cet hébergeur, serveurs sur site garantis fin 2027 seulement. Cours : 20 à 25 €/To/mois, haut de fourchette retenu pour la certification HDS. | Confirmée par le DSI (périmètre du contrat, services proposés, prix). Infirmée si l'hébergeur ne propose pas ces services ou refuse la réversibilité. | Sinon : choisir dès maintenant un autre hébergeur HDS et budgéter une migration (L4, L5). | ouverte | — |
| H33 | Paramètres du chiffrage technique : compression ×5 ; 2 copies (production et sauvegarde sur un second site) ; 30 exports DPI gardés en brut ; lot des capteurs à 6h30 (30 min après la fin des mesures) ; calcul sur 7 machines allumées en continu aux prix publics d'un hébergeur HDS (0,0512 €/h pour 2 vCPU et 8 Go, 0,1023 €/h pour 4 vCPU et 16 Go), plus 20 % pour les IP et disques, soit ≈ 5 000 €/an ; stockage compté à 25 €/To/mois. | Cours : compression ×3 à ×10, milieu de fourchette ; stockage 20 à 25 €/To/mois. L3 v2 : sauvegarde sur un second site, environnements de dév et de recette. Prix de calcul : grille publique OVHcloud, relevée le 30/11/2026 (référence, pas notre hébergeur). Stockage réel relevé à 7 à 14 €/To/mois : 25 € reste prudent. | Confirmée ou infirmée par le devis de l'hébergeur actuel (H32) et un essai sur un mois de mesures. | Stockage et calcul font ≈ 4 % du total sur 3 ans (L4 v1) ; même doublés, moins de 10 % : c'est l'équipe de run qui pèse. Des services gérés HDS pourraient coûter plus cher (non chiffrés). | ouverte | — |
| H34 | Le run tient avec 1 data engineer interne à temps plein (75 k€/an chargé), un renfort de 0,5 ETP (37,5 k€/an) pour la continuité et la qualité des données, et 20 jours/an de prestataire pour le score (650 €/jour), soit 125,5 k€/an ; sans astreinte de nuit ni licence : traitements en lots du matin, outils libres et formats ouverts. | H16 : l'équipe SI actuelle n'a aucun profil data. Cours : data engineer ≈ 75 k€ chargé (1,45 × brut), prestataire ≈ 650 €/jour, 210 à 220 jours travaillés par an : une seule personne ne couvre pas les absences. Lots (D2) : une panne se répare en journée, les alertes du fabricant continuent la nuit. Choix de l'équipe (option B), 30/11/2026. | Confirmée par la sortie sur l'équipe (R6) et par le DSI. Infirmée si un usage de nuit du tableau exige une astreinte ou si un outil payant est imposé. | Astreinte de nuit ou second data engineer à temps plein : +37,5 à +75 k€/an ; budget L5 à revoir. | tombée | R6, 03/12/2026 : les montants sont confirmés (75 k€/an chargé, 650 €/j), mais le recrutement prend ≈ 4 mois, donc pas de data engineer interne avant avril 2027 ; le score est retiré (R5), donc plus de prestataire pour le score. Remplacée par H35 à H37 (journal R6) — l'équipe (chef de projet) |
| H35 | Le build (M1 à M6, décembre 2026 → mai 2027) est fait par un data engineer prestataire à temps plein : 6 mois × 18,3 j ≈ 110 j × 650 € = 71 500 €. Il est piloté par le DSI, qui valide chaque livraison et n'est jamais remplacé par lui. Le contrat prévoit : code et documentation propriété d'Ombelle, dans son dépôt ; outils libres et formats ouverts ; clauses de sous-traitance RGPD (art. 28) ; accès nominatifs et journalisés ; critères d'acceptation par livrable. | R6 : recruter prend ≈ 4 mois, or le premier livrable est attendu en mars 2027 (H11, L1 v4) ; prestataire confirmé ≈ 650 € HT/j. Cours séance 5 : 330 j sur 18 mois à temps plein (18,3 j/mois) ; « tout sous-traiter, c'est voir la connaissance partir avec le dernier consultant ». Le prestataire accède à des données de santé (L3 v2). Choix de l'équipe, 03/12/2026. | Confirmée par le DSI (capacité à piloter et à relire) et par la consultation des prestataires (disponibilité dès décembre, acceptation des clauses). Infirmée si aucun prestataire n'accepte la propriété du code ou l'art. 28. | Sans prestataire en décembre : premier livrable décalé après l'arrivée du data engineer interne (avril 2027 au plus tôt, H36), donc après mars ; L1 et la feuille de route L5 à reprendre. Sans pilotage interne : la connaissance part avec le prestataire. | ouverte | — |
| H36 | Le recrutement du data engineer interne est lancé en M1 (décembre 2026) ; il arrive en M5 (avril 2027), pour 14 mois × 6 250 € = 87 500 € sur l'enveloppe. Deux mois de travail en binôme avec le prestataire (M5–M6) suffisent pour la passation. Critère de réussite : le data engineer interne a fait seul un déploiement et une reprise de lot en quarantaine, et a relu toute la documentation. | R6 : ≈ 4 mois de recrutement, ≈ 75 k€/an chargé (75 000 ÷ 12 = 6 250 €/mois). Cours séance 5 : pendant le recrutement, le poste ne coûte rien et ne produit rien ; garder la connaissance en interne. Deux mois : ordre de grandeur posé par l'équipe. | Confirmée par la DRH (date de lancement du recrutement) et par le test de passation fin mai 2027. Infirmée si le poste reste vacant au-delà de 4 mois ou si la passation échoue. | Chaque mois de retard prolonge le prestataire : 18,3 j × 650 € ≈ 11 917 € HT, soit 14 300 € TTC (H41), contre 6 250 € pour l'interne, donc ≈ +8 050 € net par mois. La réserve de L5 v2 (≈ 73 k€) couvre ≈ 9 mois de retard, au détriment des autres imprévus. | ouverte | — |
| H37 | Après la passation (M7 à M18), le prestataire n° 1 reste mobilisable au forfait de 8 j/mois : 96 j × 650 € = 62 400 € HT, sur bon de commande. Ces jours couvrent les absences du data engineer seul (≈ 37 j/an), la relecture de son code et les pics de charge (nouveaux indicateurs, remise en concurrence de l'hébergeur). Pas d'astreinte de nuit. | Cours : 210 à 220 jours travaillés par an. ≈ 252 jours ouvrés (261 jours de semaine moins ≈ 9 fériés, hypothèse) − 215 ≈ 37 j d'absence par an. Un data engineer seul n'a personne pour relire son code : 8 j/mois laissent ≈ 59 j pour la relecture et les pics. Traitements en lots du matin (L4 v1, D2) : une panne se répare en journée. Le même prestataire connaît déjà la plateforme. Remplace le renfort fixe de 0,5 ETP de H34. Choix de l'équipe (chef de projet), L5 v2, 03/12/2026. | Confirmée par la consommation réelle des jours la première année et par le DSI. Infirmée si un usage de nuit exige une astreinte, ou si les jours restent inutilisés (passer alors à 40 j à la demande, comme en L5 v1). | 40 j à la demande suffiraient pour les seules absences : −56 j × 650 € × 1,2 ≈ −43,7 k€ sur 18 mois et sur chaque année de run. Si 96 j ne suffisent pas : prélever sur la réserve ou recruter un second profil interne (+75 k€/an). | ouverte | — |
| H38 | L'analyste du contrôle de gestion devient data steward des indicateurs de L1 (délai de nuit, taux à 30 jours), pour 0,1 ETP de son mi-temps à partir de M4. Son temps reste à Ombelle et n'est pas facturé au projet. | R6 : seule compétence data interne, à mi-temps, qui produit déjà les tableaux de bord financiers. Cours séance 5 : un owner et un steward par domaine. 0,1 ETP (≈ 2 j/mois) : ordre de grandeur posé par l'équipe. | Confirmée par la DRH et le DAF (arbitrage de son temps). Infirmée si son mi-temps est déjà plein. | Sans steward, les indicateurs n'ont pas de gardien : le data engineer interne cumule les rôles, ou ≈ 0,1 ETP de plus est à financer. | ouverte | — |
| H39 | L'appui juridique externe à la DPO coûte ≈ 15 j × ≈ 1 000 € HT/j = 15 000 €. Il couvre la validation de l'AIPD, le nouveau texte d'information des patients, le contrat de sous-traitance du prestataire et l'avenant Vitalink (L3 v2). | R3 : DPO à 40 %, aucune AIPD, registre non tenu depuis 2023 ; H24. Aucune pièce ne donne de tarif juridique : ordre de grandeur posé par l'équipe, à remplacer par un devis. | Confirmée ou infirmée par un devis et par la DPO (ce qu'elle peut faire elle-même). | ± quelques k€ : absorbés par la réserve. Sans appui, la mise en conformité retarde le premier livrable (H24). | ouverte | — |
| H40 | L'enveloppe de 630 k€ ne couvre que les 18 mois du projet (décembre 2026 → mai 2028). Le run qui suit (≈ 158 k€/an TTC : 75 000 + 62 400 × 1,2 + 5 764 × 1,2 + licences ≈ 1 289, L5 v2) est financé par Ombelle hors enveloppe. Le reliquat (≈ 69 k€ en L5 v2) reste non engagé et couvre d'abord les postes non chiffrés de L5. | R5 : 630 k€ sur 18 mois. R1 et H10 : les serveurs sont hors enveloppe. Cours : une équipe se dimensionne sur le run, qui ne tombe jamais à zéro. Choix de l'équipe : ne pas dépenser l'enveloppe pour la dépenser. | Confirmée ou infirmée par le DAF (budget de fonctionnement après 2028 ; possibilité de garder le reliquat). | Si personne ne finance le run après mai 2028, la plateforme se dégrade : c'est le risque principal à présenter à la DG. Si le reliquat doit être engagé : priorité à un second profil interne pour la continuité. | ouverte | — |
| H41 | Ombelle ne récupère pas la TVA sur les achats du projet : prestations, hébergement et services externes sont budgétés TTC (× 1,2) ; seuls les salaires sont sans TVA. | R0 : réseau privé à but non lucratif d'établissements de soins ; les soins sont exonérés de TVA, donc la TVA payée sur les achats n'est en général pas déductible (à vérifier). R6 : 650 € HT ; L4 v1 : prix « hors TVA ». Choix prudent de l'équipe. | Confirmée ou infirmée par le DAF (régime de TVA d'Ombelle). | Si Ombelle récupère la TVA : budget L5 v2 ≈ −77 k€ (20 % de 333 646 € HT d'achats = 66 729 €, + 15 % de réserve dessus). Si on l'avait oubliée : budget sous-estimé d'autant. | ouverte | — |
| H42 | La plateforme repose sur des outils libres, sans licence : Airbyte (transfert et planification des lots), dbt Core (transformations, pseudonymisation, tests à chaque chargement), PostgreSQL, Grafana, installés sur les machines de L4 chez l'hébergeur HDS, sans support payant. Seules licences : par développeur, prix publics relevés le 03/12/2026 : PyCharm Professional 249 $/an, Claude Team 20 $/mois (données fictives seulement, aucune donnée patient), GitHub Team 4 $/mois ; 1 $ compté 1 € (majorant) ; sièges réattribués d'un développeur à l'autre. | L4 v1 (D1 réversibilité) : formats ouverts, condition de la remise en concurrence au 31/01/2028 (R4). Volume ≈ 21 Go/jour (L2 v4) : aucun calcul réparti, donc pas de plateforme payante. Outils connus du métier, données de santé gardées chez l'hébergeur. Un développeur a besoin d'un environnement de travail : licences comptées par développeur (choix de l'équipe, 03/12/2026). | Confirmée par le DSI (politique de la DSI) et par l'installation du socle en M1. Infirmée si la DSI impose un outil payant, si l'hébergeur refuse l'installation (H32) ou si les prix changent. | Support ou service géré payant : coût inconnu, pris sur la réserve puis le reliquat (H40) ; ligne des licences à revoir. | ouverte | — |
| H43 | Un 2e data engineer prestataire travaille de M1 à M4 (décembre 2026 → mars 2027) : 4 × 18,33 j = 73 j × 650 € = 47 667 € HT. Il construit avec le n° 1 le premier tableau de nuit, puis part ; son siège de licences passe à l'interne. **Correction du 04/12/2026 (L5 v3)** : 73 j × 650 € = 47 450 € HT ; la v2 comptait 73,33 j (47 667 €). | L1 v4 : tableau de nuit en mars 2027. En 4 mois, une seule personne doit monter le socle à partir de zéro, 3 environnements (L3 v2), la pseudonymisation, 6 sources (L2 v4) et le tableau : charge jugée intenable par l'équipe (chef de projet), 03/12/2026. R6 : 650 €/j. | Confirmée par l'avancement à M2 (socle en place, premières sources chargées). Infirmée si le n° 1 tient seul le calendrier. | Sans lui : premier livrable en retard, après mars (H11) ; L1 et la feuille de route à reprendre. S'il est superflu : 57 200 € TTC économisés. | ouverte | — |
| H44 | Le chef de projet (0,5 ETP sur 18 mois, 165 j) et l'audit de sécurité avant mise en production (10 j) sont externes et facturés au tarif du data engineer de R6, 650 €/j HT. | R6 ne donne que le tarif d'un data engineer. Le chef de projet porte la CME, l'AIPD, les avenants Vitalink et hébergeur, la remise en concurrence et le comité mensuel. Le tableau affiche des données de santé ré-identifiées (L3 v2) : un audit avant usage est un minimum. Choix de l'équipe (chef de projet), 03/12/2026. | Confirmée ou infirmée par des devis, ou par la DRH si Ombelle affecte un chef de projet interne. | 128 700 + 7 800 € TTC à revoir ; un chef de projet interne libérerait ≈ 129 k€ ; un audit plus cher se prend sur la réserve. | ouverte | — |
