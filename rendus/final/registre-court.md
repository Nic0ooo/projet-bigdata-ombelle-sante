## Registre des hypothèses — version courte (au 04/12/2026, dernière sortie R6)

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
