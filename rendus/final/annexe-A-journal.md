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
