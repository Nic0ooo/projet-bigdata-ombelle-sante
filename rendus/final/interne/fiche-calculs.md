# Fiche de calculs — support d'oral (interne, 04/12/2026)

> Document interne de préparation, non déposé. Unités : 1 Go = 1 000 Mo, 1 To = 1 000 Go, 365 j/an. TTC = HT × 1,2 (H41) ; seuls les salaires sont sans TVA. Arrondir à la fin, jamais pendant.
> Chaque calcul a été revérifié (python3) contre L1 v4, L2 v4, L3 v2, L4 v1/v2, L5 v1/v3, registre, R0–R6. Les ⚠ signalent un écart ou une source non relue.

## Diapo 1 — Décision (Chef de projet)

### C01 — ≈ 3 200 patients suivis (diapo 1)
- **Ce qu'il mesure** : taille du programme de télésurveillance Ombelle Domicile.
- **Calcul posé** : donné, pas calculé : 3 200 patients [R0]. Capteurs : 2 900 oxymètres, 3 100 tensiomètres, 2 400 balances, 1 800 podomètres [R2].
- **Hypothèses / sources** : [R0 §2 ; R2]. H5 : tous les patients n'ont pas tous les capteurs.
- **À voix haute (20 s)** : « Environ 3 200 patients suivis à domicile, dont 2 900 avec un oxymètre de nuit. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Pourquoi 3 200 et non 2 900 ? » — 3 200 = patients ; 2 900 = oxymètres (tous les patients n'en ont pas) [R0, R2, H5].

### C02 — 1 infirmière ≈ 1 600 patients la nuit (diapo 1)
- **Ce qu'il mesure** : charge de l'infirmière seule de nuit au centre de suivi.
- **Calcul posé** : donné : « une infirmière suit seule environ 1 600 patients » [R1, mail N. Roux]. Cohérence : 3 200 ÷ 2 = 1 600, mais R1 ne dit pas ce partage : ne pas le présenter comme un calcul.
- **Hypothèses / sources** : [R1 ; H9]. H9 : la décision est le tri des alertes de nuit par l'infirmière seule.
- **À voix haute (20 s)** : « Une infirmière, la nuit, pour environ 1 600 patients, source : mail de la cadre de santé. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « C'est mesuré ? » — Non, c'est une déclaration de la cadre de santé (« environ ») [R1].

### C03 — 41 % d'alertes sans gravité (diapo 1)
- **Ce qu'il mesure** : part des alertes transmises au centre de suivi jugées sans gravité après rappel du patient.
- **Calcul posé** : donné : 41 % sur un échantillon de 3 mois [R4]. Pas de nombre d'alertes publié ⚠ (L2 v4 pose 50 alertes/nuit par H20, sans lien avec le 41 %).
- **Hypothèses / sources** : [R4 ; H9 ; H20 pour le volume]. 
- **À voix haute (20 s)** : « Sur trois mois, 41 % des alertes, soit un peu moins de la moitié, n'étaient pas graves. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Combien d'alertes par nuit ? » — R1 : « des dizaines » ; 50/nuit est notre hypothèse H20, pas un chiffre d'audit.

### C04 — 47 min de délai moyen la nuit (diapo 1)
- **Ce qu'il mesure** : délai moyen de prise en charge d'une alerte la nuit.
- **Calcul posé** : donné : 47 min, moyenne sur 3 mois [R4].
- **Hypothèses / sources** : [R4 ; H30]. H30 : heures d'alerte et de rappel déjà notées par le centre de suivi, donc mesurable sans nouvelle collecte.
- **À voix haute (20 s)** : « 47 minutes en moyenne, presque 3/4 d'heure. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Est-ce un retard de donnée ? » — Non, c'est un délai humain de tri : un flux ne le réduirait pas [R4 ; D2].

### C05 — 2 dégradations réelles vues le lendemain (diapo 1)
- **Ce qu'il mesure** : cas où une dégradation réelle n'a été repérée que le lendemain matin.
- **Calcul posé** : donné : 2 cas sur 3 mois [R4]. Pas de dénominateur publié.
- **Hypothèses / sources** : [R4 ; L3 v2 (gravité de T1)].
- **À voix haute (20 s)** : « Deux patients dont la dégradation a été vue le lendemain : c'est ce qu'on veut éviter. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Deux cas, est-ce significatif ? » — Non, c'est un signal qualitatif ; la preuve viendra du délai de nuit (C08) [R4 ; H30].

## Diapo 2 — Indicateurs (Chef de projet)

### C06 — 14 % → 13 % (−1 point) (diapo 2)
- **Ce qu'il mesure** : réhospitalisation à 30 jours chez les patients suivis, départ et cible à 12 mois.
- **Calcul posé** : 14 % − 13 % = 1 point ; en relatif 1 ÷ 14 = 7,1 %.
- **Hypothèses / sources** : [R4 : 14 % ; H29]. H29 : −1 point, petite part du gain déjà acquis, car seul le tri de nuit change.
- **À voix haute (20 s)** : « On passe de 14 à 13 %, un point, environ 7 % en relatif. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Pourquoi si modeste ? » — Le suivi fait déjà gagner 5 points (C07) ; on ne change que le tri ; la cible de −15 % (11,9 %) est tombée [H14, R4].

### C07 — 19 % sans suivi : le suivi gagne déjà 5 points (diapo 2)
- **Ce qu'il mesure** : écart de réhospitalisation entre patients sans et avec télésurveillance.
- **Calcul posé** : 19 % − 14 % = 5 points [R4].
- **Hypothèses / sources** : [R4 ; H29]. Comparaison brute, sans ajustement des profils ⚠ (non précisé dans R4).
- **À voix haute (20 s)** : « 19 % sans suivi, 14 % avec : 5 points déjà gagnés. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Le suivi cause-t-il ces 5 points ? » — R4 ne le dit pas ; on s'en sert comme repère d'ordre de grandeur pour fixer une cible prudente (H29).

### C08 — 47 → ≤ 30 min (−17 min, −36 %) (diapo 2)
- **Ce qu'il mesure** : cible du délai de nuit, indicateur rapide.
- **Calcul posé** : 47 − 30 = 17 min ; 17 ÷ 47 = 36,2 %.
- **Hypothèses / sources** : [R4 ; H30]. H30 : 30 min = environ un tiers de moins, ordre de grandeur posé par l'équipe.
- **À voix haute (20 s)** : « De 47 à 30 minutes : 17 minutes de moins, plus d'un tiers. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Pourquoi 30 ? » — Choix de l'équipe, pas une pièce ; à confirmer par la cadre de santé (H30).

## Diapo 3 — Données (Responsable données et conformité)

### C09 — 11 sources (diapo 3)
- **Ce qu'il mesure** : nombre de lignes de l'inventaire L2.
- **Calcul posé** : DPI principal 1 + DPI rachetés 2 + PMSI 3 + planning 4 + 4 capteurs 5–8 + alertes 9 + historique 10 + relevé hospitalisations 11 = 11 [L2 v4].
- **Hypothèses / sources** : [L2 v4]. Sources 2 et 4 non raccordées pendant le projet [H31 ; L3 v2].
- **À voix haute (20 s)** : « 11 sources inventoriées, 9 raccordées, 2 écartées avec raison. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Pourquoi 2 non raccordées ? » — Source 2 : PMSI à 18 % d'erreurs [R4, H31] ; source 4 : aucune décision de L1 ne l'utilise (minimisation).

### C10 — 7,2 Mo/nuit/patient (oxymètre) (diapo 3)
- **Ce qu'il mesure** : volume brut d'un oxymètre sur une nuit.
- **Calcul posé** : 8 h (22h–6h) × 3 600 s = 28 800 mesures ; 28 800 × 250 o = 7 200 000 o = 7,2 Mo [R2].
- **Hypothèses / sources** : [R2 ; H19]. H19 : l'oxymètre mesure toutes les nuits, 250 o la seule charge par mesure (borne haute).
- **À voix haute (20 s)** : « 8 heures, 3 600 secondes : près de 29 000 mesures de 250 octets, 7 Mo par nuit. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Et si tous ne dorment pas avec ? » — H19 est une borne haute ; à 50 % d'usage on tombe à ≈ 3,8 To/an [L2 v4].

### C11 — ≈ 20,9 Go/nuit ≈ 21 Go/jour (diapo 3)
- **Ce qu'il mesure** : volume quotidien de tous les oxymètres.
- **Calcul posé** : 7,2 Mo × 2 900 oxymètres = 20 880 Mo = 20,88 Go [R2].
- **Hypothèses / sources** : [R2 ; H19 ; L2 v4].
- **À voix haute (20 s)** : « 7 Mo fois presque 3 000 : 21 Go par jour. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Faut-il du big data pour 21 Go/jour ? » — Non : pas de calcul réparti (Databricks retiré, L5 v3 §4).

### C12 — ≈ 7,6 To/an : 7 622 Go (capteurs) (diapo 3)
- **Ce qu'il mesure** : volume annuel brut des 4 capteurs.
- **Calcul posé** : oxymètre 20,88 Go × 365 = 7 621,2 Go ; + tensiomètre 566 Mo + balance 219 Mo + podomètre 164 Mo = 7 621 200 + 949 = 7 622 149 Mo ≈ 7 622 Go ≈ 7,6 To [L2 v4].
- **Hypothèses / sources** : [L2 v4 ; H19]. Tensiomètre : 2 × 250 o × 3 100 × 365 ; balance : 250 o × 2 400 × 365 ; podomètre : 250 o × 1 800 × 365.
- **À voix haute (20 s)** : « 21 Go fois 365, environ 7,6 To par an. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Et en 1 024 ? » — Nous comptons en 1 000 ; en 1 024 l'ordre de grandeur ne change pas.

### C13 — part de l'oxymètre : 99,99 % (diapo 3)
- **Ce qu'il mesure** : poids de l'oxymètre dans le volume des capteurs.
- **Calcul posé** : 7 621 200 ÷ 7 622 149 = 99,9876 % ≈ 99,99 %.
- **Hypothèses / sources** : [L2 v4 ; H19]. Arrondi à la fin.
- **À voix haute (20 s)** : « Quasi tout le volume, c'est l'oxymètre à la seconde. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Que garde-t-on ? » — La seconde 1 an glissant seulement ; résumés ensuite [H26].

### C14 — DPI : 2 Go/nuit × 365 = 730 Go/an (diapo 3)
- **Ce qu'il mesure** : volume annuel si on conservait chaque export complet du DPI.
- **Calcul posé** : 2 Go × 365 = 730 Go [R2]. On n'en garde que 30 exports : 30 × 2 = 60 Go (C23).
- **Hypothèses / sources** : [R2 ; L2 v4 ; H33].
- **À voix haute (20 s)** : « 2 Go fois 365 : 730 Go, mais on ne garde que 30 nuits, 60 Go. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Pourquoi une base entière chaque nuit ? » — Pas d'API ni d'export des changements [R2].

## Diapo 4 — Droit (Responsable données et conformité)

Cotes de T1 (télésurveillance) lues dans L3 v2. ⚠ L3 v3 existe (non relu ici) : revérifier que les cotes n'ont pas changé.

### C15 — T1 accès illégitime : V 4 × G 3 (diapo 4)
- **Ce qu'il mesure** : niveau de risque que des tiers accèdent aux données.
- **Calcul posé** : V 4 × G 3 = 12 (sur 16).
- **Hypothèses / sources** : V : art. 7.3, Vitalink peut réutiliser les mesures pseudonymisées [R3 ; H21]. G : données de santé de personnes souvent âgées, « pseudonymisé » reste réidentifiable [R3].
- **À voix haute (20 s)** : « Vraisemblance 4 : le contrat l'autorise déjà ; gravité 3 : santé de personnes âgées. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Pourquoi pas G 4 ? » — Ré-identification possible, mais pas de donnée de tous les patients exposée en soi ; cote posée par l'équipe, à valider par la DPO.

### C16 — T1 modification non désirée : V 3 × G 3 (diapo 4)
- **Ce qu'il mesure** : risque qu'une mesure soit altérée ou attribuée au mauvais patient.
- **Calcul posé** : 3 × 3 = 9.
- **Hypothèses / sources** : V : qualité non vérifiée [R1] ; pas d'identifiant commun DPI–Vitalink [H7]. G : infirmière seule pour 1 600 patients [R1] ; 2 dégradations vues le lendemain [R4].
- **À voix haute (20 s)** : « 3 sur 3 : personne n'a vérifié les mesures, et une infirmière seule ne voit pas l'erreur. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Quelle mesure change l'architecture ? » — Contrôles à chaque chargement, quarantaine, brut jamais modifié [L3 v2].

### C17 — T1 disparition : V 3 × G 3 (diapo 4)
- **Ce qu'il mesure** : risque de perte des données.
- **Calcul posé** : 3 × 3 = 9.
- **Hypothèses / sources** : V : Ombelle n'a aucune copie, données propriété de Vitalink (7.3), export 60 jours (7.4), rien à l'échéance (7.5) [R3]. G : suivi perdu, droit d'accès impossible (Ribeiro) [R3]. Contrat hébergeur : 31/01/2028 [R4].
- **À voix haute (20 s)** : « 3 sur 3 : aucune copie chez nous aujourd'hui. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Que change-t-on ? » — Copie quotidienne en HDS + second site ; clause de réversibilité [L3 v2 ; D1].

### C18 — Vitalink art. 7.3 / 7.4 / 7.5 (diapo 4)
- **Ce qu'il mesure** : ce que le contrat dit sur la propriété, l'export et la fin de contrat.
- **Calcul posé** : 7.3 : données brutes et dérivées propriété de Vitalink, réutilisables pseudonymisées. 7.4 : export sur demande écrite, facturé, sous 60 jours. 7.5 : conservation 12 mois à l'échéance [R3].
- **Hypothèses / sources** : [R3 ; H21 (Ombelle responsable de traitement) ; H22 ; H3 (annexe 3 absente)].
- **À voix haute (20 s)** : « Les données sont à Vitalink, l'historique coûte et prend 60 jours, 12 mois de conservation à la fin. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Combien coûte l'export ? » — Inconnu : facturation non chiffrée [R3] ; non budgété (L4 v1 « non chiffré »), historique retiré (L5 v3 §4).

### C19 — conservation : 1 an glissant (diapo 4)
- **Ce qu'il mesure** : durée de garde des mesures à la seconde.
- **Calcul posé** : chaque jour on ajoute une nuit et on supprime celle d'il y a 365 jours : le stock ne grossit pas.
- **Hypothèses / sources** : [H26]. Un an couvre une saison entière, hiver compris ; aucune pièce ne fixe la durée ; résumés conservés comme le dossier (20 ans, à vérifier par la DPO).
- **À voix haute (20 s)** : « La seconde, un an ; ensuite, des résumés. »
- **Porteur** : Nicolas François Bongarçon (données et conformité)
- **Question piège possible** : « Qui a fixé 1 an ? » — Proposition de l'équipe (H26), à valider par la DPO.

## Diapo 5 — Architecture (Architecte)

### C20 — 4,6 M appels/jour en flux contre 3 200 en lot (diapo 5)
- **Ce qu'il mesure** : nombre d'appels API Vitalink selon le mode de traitement.
- **Calcul posé** : flux : 24 h × 60 = 1 440 appels/patient/jour × 3 200 patients = 4 608 000 ≈ 4,6 M. Lot : 1 appel/patient/jour × 3 200 = 3 200 [R2 ; L4 v1 D2].
- **Hypothèses / sources** : [R2 (1 appel/min/patient max) ; R0 (3 200) ; D2]. ⚠ Le chiffre 3 200 appels/jour n'est pas écrit tel quel dans L4 v1 (« un appel par patient ») : calcul fait ici = 3 200 patients × 1.
- **À voix haute (20 s)** : « 1 440 minutes par jour fois 3 200 : 4,6 millions ; en lot, 3 200. »
- **Porteur** : Nohlan Hamidouche (architecte)
- **Question piège possible** : « Pourquoi ne pas faire du temps réel ? » — Les 47 min sont un délai humain ; le temps réel existe déjà via les alertes Vitalink ; un flux ferait aussi tomber le tableau dans le dispositif médical [R4 ; H25 ; D2].

### C21 — micro-lots horaires : 3 200 appels/h (diapo 5)
- **Ce qu'il mesure** : appels de l'alternative de D2 (nuit en cours visible).
- **Calcul posé** : 1 appel/patient/h × 3 200 = 3 200 appels/h, soit 3 200 ÷ 60 ≈ 53 appels/min ; la limite R2 = 1 appel/min/patient reste respectée.
- **Hypothèses / sources** : [R2 ; D2].
- **À voix haute (20 s)** : « Un appel par patient par heure : 3 200 par heure, sous la limite. »
- **Porteur** : Nohlan Hamidouche (architecte)
- **Question piège possible** : « Pourquoi pas ça ? » — Ajoute une astreinte de nuit, exclue [H34 tombée mais D2 ; H37 sans astreinte] ; bénéfice non démontré.

### C22 — tableau prêt à 7h ; contrôle 28 800 mesures (diapo 5)
- **Ce qu'il mesure** : heure de disponibilité et contrôle de complétude d'une nuit d'oxymètre.
- **Calcul posé** : mesures finies à 6h ; lot à 6h30 (30 min de marge) ; tableau à 7h. Contrôle : 8 h × 3 600 = 28 800 mesures attendues par patient [L2 v4].
- **Hypothèses / sources** : [D2 ; H33 (lot à 6h30)]. Échec = lot en quarantaine, date des dernières données affichée.
- **À voix haute (20 s)** : « 28 800 mesures attendues par nuit ; sinon quarantaine. »
- **Porteur** : Nohlan Hamidouche (architecte)
- **Question piège possible** : « Que voit l'infirmière si le lot échoue ? » — La date des dernières données ; les alertes Vitalink continuent en direct [L4 v1].

## Diapo 6 — Chiffrage technique (Architecte, chiffres L4 v2)

### C23 — stockage : 7 685 → 3 074 Go ≈ 3,1 To (diapo 6)
- **Ce qu'il mesure** : stockage permanent à prévoir.
- **Calcul posé** : 7 622 (capteurs, 1 an) + 60 (30 exports DPI × 2 Go) + 3 (autres, arrondi haut de 2,4) = 7 685 Go ; ÷ 5 = 1 537 Go ; × 2 copies = 3 074 Go ≈ 3,1 To [L4 v2].
- **Hypothèses / sources** : [H33 : compression ×5, 2 copies, 30 exports ; H26 ; L2 v4]. H33 : ×5 milieu de la fourchette ×3 à ×10 du cours.
- **À voix haute (20 s)** : « 7,7 To bruts, divisé par 5, fois 2 : 3 To. »
- **Porteur** : Nohlan Hamidouche (architecte)
- **Question piège possible** : « Et sans compression ? » — 7 685 × 2 = 15 370 Go ; à 25 €/To/mois × 12 : ≈ 4 611 € HT/an ; le coût reste petit devant l'équipe.

### C24 — 922 €/an HT (stockage) (diapo 6)
- **Ce qu'il mesure** : coût annuel du stockage.
- **Calcul posé** : 3,074 To × 25 €/To/mois × 12 = 922 €/an HT ; × 1,2 = 1 106 €/an TTC [L4 v2].
- **Hypothèses / sources** : [H32 : 25 €/To/mois, haut de fourchette 20–25 € du cours ; H41].
- **À voix haute (20 s)** : « 3 To fois 25 euros fois 12 : environ 900 euros par an. »
- **Porteur** : Nohlan Hamidouche (architecte)
- **Question piège possible** : « Le prix est-il réaliste ? » — Prudent : 7 à 14 €/To/mois chez un hébergeur public HDS [L4 v2].

### C25 — calcul : 4 842 €/an HT (diapo 6)
- **Ce qu'il mesure** : coût annuel des machines, sans le score.
- **Calcul posé** : sous-total 4 137 − 102 (entraînement du score, 500 h × 0,2046) = 4 035 € ; × 1,2 (IP, disques) = 4 842 €/an HT ; × 1,2 (TVA) = 5 810 €/an TTC [L4 v1, v2].
- **Hypothèses / sources** : [H33 : machines allumées 8 760 h/an, 0,0512 €/h (2 vCPU/8 Go), 0,1023 €/h (4 vCPU/16 Go), grille publique OVHcloud 30/11/2026 ; H41]. 
- **À voix haute (20 s)** : « Environ 4 000 euros de machines, plus 20 %, soit 4 800 ; avec TVA 5 800. »
- **Porteur** : Nohlan Hamidouche (architecte)
- **Question piège possible** : « Pourquoi allumées en continu ? » — Tableau doublé pour la disponibilité de nuit, environnements dév/recette [L3 v3 ; L4 v2].

### C26 — run 3 ans TTC : ≈ 427 k€ (diapo 6)
- **Ce qu'il mesure** : coût de fonctionnement cumulé sur 3 ans (An 1 = M1–M12).
- **Calcul posé** : An 1 : 1 106,4 + 5 810,4 + 751,8 + 50 000 + 37 440 = 95 108,6 € ; An 2 : 1 106,4 + 5 810,4 + 1 288,8 + 75 000 + 74 880 + 15 600 = 173 685,6 € ; An 3 : 173 685,6 − 15 600 = 158 085,6 € ; total 426 879,8 € ≈ 427 k€ [L4 v2].
- **Hypothèses / sources** : licences : 44,75 $/mois-dév., 14 mois-dév. An 1, 24 ensuite, ×1,2 [H42] ; interne : An 1 = 8 mois × 6 250 [R6 ; H36] ; renfort 8 j × 650 × 1,2 = 6 240 €/mois, An 1 = 6 mois [H37] ; migration 20 j × 650 × 1,2 = 15 600 € [R4 ; D1].
- **À voix haute (20 s)** : « 95 000 puis 174 000 puis 158 000 : environ 427 000 euros. »
- **Porteur** : Nohlan Hamidouche (architecte)
- **Question piège possible** : « Pourquoi An 1 plus bas ? » — Interne arrive en M5, renfort en M7 : on ne paie pas avant.

### C27 — part de l'équipe ≈ 91 % (diapo 6)
- **Ce qu'il mesure** : part de l'équipe dans le run sur 3 ans.
- **Calcul posé** : 50 000 + 37 440 + 2 × 75 000 + 2 × 74 880 = 387 200 ; 387 200 ÷ 426 880 = 90,7 % ≈ 91 % ; infrastructure 3 × 6 917 = 20 750 ÷ 426 880 = 4,9 % ≈ 5 %.
- **Hypothèses / sources** : [L4 v2 ; H34 tombée → H35–H37 ; cours : équipe dimensionnée sur le run].
- **À voix haute (20 s)** : « 387 000 sur 427 000 : neuf dixièmes. L'architecture coûte peu, l'équipe beaucoup. »
- **Porteur** : Nohlan Hamidouche (architecte)
- **Question piège possible** : « Si le stockage double ? » — +922 × 1,2 ≈ 1,1 k€/an, moins de 1 % du total.

## Diapo 7 — Équipe et budget (Chef de projet, L5 v3)

### C28 — 18,33 j/mois (330 j ÷ 18) (diapo 7)
- **Ce qu'il mesure** : jours de prestataire par mois à temps plein.
- **Calcul posé** : 330 j ÷ 18 mois = 18,33 j/mois [cours séance 5].
- **Hypothèses / sources** : [L5 v3 ; H35 ; cours].
- **À voix haute (20 s)** : « 330 jours sur 18 mois : un peu plus de 18 jours par mois. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « D'où 330 ? » — Repère du cours : 18 mois à temps plein (≈ 18,33 j/mois) ; non issu d'une pièce R.

### C29 — prestataires n° 1 et n° 2 (diapo 7)
- **Ce qu'il mesure** : coût HT du build.
- **Calcul posé** : n° 1 : 6 × 18,33 = 110 j × 650 = 71 500 € HT ; n° 2 : 4 × 18,33 = 73,3 j arrondis à 73 j × 650 = 47 450 € HT ; somme 118 950 € HT × 1,2 = 142 740 € TTC [L5 v3].
- **Hypothèses / sources** : [R6 : 650 €/j HT ; H35 ; H43 ; H41]. ⚠ H43 du registre écrit encore 73 j = 47 667 € (ancienne version) : écart documenté en C41.
- **À voix haute (20 s)** : « 110 jours et 73 jours à 650 euros : environ 119 000 HT, 143 000 TTC. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Pourquoi deux prestataires ? » — 4 mois pour monter socle, 3 environnements, pseudonymisation, 6 sources et tableau : un seul ne tient pas (H43).

### C30 — interne, renfort, chef de projet (diapo 7)
- **Ce qu'il mesure** : coût des autres postes de l'équipe.
- **Calcul posé** : interne : 14 × 6 250 = 87 500 € (75 000 ÷ 12 = 6 250) ; renfort : 12 × 8 j = 96 j × 650 = 62 400 € HT × 1,2 = 74 880 € ; chef de projet : 18 × 18,33 × 0,5 = 165 j × 650 = 107 250 € HT × 1,2 = 128 700 € ; appui juridique + audit : (15 000 + 6 500) × 1,2 = 25 800 € [L5 v3].
- **Hypothèses / sources** : [R6 : 75 k€/an, 4 mois de recrutement ; H36 ; H37 ; H44 ; H39 : 15 j × ≈ 1 000 €/j, tarif juridique posé par l'équipe].
- **À voix haute (20 s)** : « 87 500 d'interne, 75 000 de renfort, 129 000 de chef de projet. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Pourquoi 0,5 ETP de chef de projet ? » — Choix de l'équipe (H44), à confirmer par devis.

### C31 — sous-total 487 615 € ; réserve 73 142 € ; total ≈ 561 k€ (diapo 7)
- **Ce qu'il mesure** : budget total sur 18 mois, TTC.
- **Calcul posé** : 142 740 + 87 500 + 74 880 + 128 700 + 25 800 + 15 600 (migration) + 10 375 (infrastructure : (922 + 4 842) × 1,5 an × 1,2) + 2 020 (licences) = 487 615 € ; × 15 % = 73 142 € ; total 560 757 € ≈ 561 k€ [L5 v3].
- **Hypothèses / sources** : [R5 : enveloppe 630 k€ ; H41 ; réserve 10 à 15 % du cours ; H42]. ⚠ Licences : L5 v3 = 1 683 $ × 1,2 = 2 020 € (36 mois-développeur + chef de projet) ; L4 v2 (C26) compte 14 + 24 mois-dév. sur 3 ans : bases différentes, à savoir expliquer.
- **À voix haute (20 s)** : « 488 000, plus 15 % de réserve, 73 000 : environ 561 000 sur 630 000. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « La migration est-elle certaine ? » — Non, seulement si on change d'hébergeur au 31/01/2028 (D1) ; elle est comptée par prudence.

### C32 — reliquat 69 243 € (diapo 7)
- **Ce qu'il mesure** : part de l'enveloppe non engagée.
- **Calcul posé** : 630 000 − 560 757 = 69 243 € (11 % de 630 k€).
- **Hypothèses / sources** : [R5 ; H40]. H40 : ne pas dépenser l'enveloppe pour la dépenser ; couvre d'abord les postes non chiffrés (API et avenant Vitalink, recrutement, services de l'hébergeur…).
- **À voix haute (20 s)** : « 630 moins 561 : environ 69 000 euros de marge. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Pourquoi ne pas tout dépenser ? » — Le run continue après mai 2028 (C34) ; des postes ne sont pas chiffrés faute de pièce.

### C33 — mois de retard ≈ 8 050 € ; réserve ≈ 9 mois (diapo 7)
- **Ce qu'il mesure** : coût d'un mois de retard de recrutement de l'interne et durée couverte par la réserve.
- **Calcul posé** : prestataire 18,33 j × 650 € × 1,2 = 14 300 € TTC ; − 6 250 € (interne non payé) = 8 050 € ; 73 142 ÷ 8 050 = 9,09 ≈ 9 mois.
- **Hypothèses / sources** : [R6 ; H36 ; H41]. On suppose qu'un prestataire à temps plein remplace l'interne pendant le retard.
- **À voix haute (20 s)** : « 14 300 moins 6 250 : 8 000 par mois ; la réserve tient 9 mois. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Et si le recrutement échoue ? » — Au-delà de 9 mois la réserve est vide ; le reliquat (69 k€) donne ≈ 8 mois de plus (69 243 ÷ 8 050 = 8,6).

## Diapo 8 — Retraits et feuille de route (Chef de projet)

### C34 — run après projet ≈ 158 k€/an TTC (diapo 8)
- **Ce qu'il mesure** : coût annuel de fonctionnement après mai 2028, hors enveloppe.
- **Calcul posé** : 75 000 (interne) + 74 880 (renfort) + 6 917 (stockage + calcul : 1 106,4 + 5 810,4 = 6 916,8) + 1 289 (licences An 2–3) = 158 086 € [L4 v2 ; L5 v3 ; H40].
- **Hypothèses / sources** : [H40 : financé par Ombelle hors enveloppe ; H42 ; H41]. Sans migration (ponctuelle).
- **À voix haute (20 s)** : « 75 000 plus 75 000 plus 9 000 : environ 160 000 par an. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Qui paie ? » — Ombelle ; le DAF doit confirmer (H40, ouverte) ; sinon le projet est menacé.

### C35 — jalons M4, M7, M18 (diapo 8)
- **Ce qu'il mesure** : calendrier des 3 jalons.
- **Calcul posé** : M1 = décembre 2026 ; M4 = mars 2027 ; M7 = juin 2027 ; M18 = mai 2028 (18 mois, déc. 2026 → mai 2028) [L5 v3 ; R5].
- **Hypothèses / sources** : [R1 : CA de juin 2027 ; H11 ; H36 : interne en poste en avril 2027 ; H12].
- **À voix haute (20 s)** : « Mars 2027 le tableau, juin 2027 le CA, mai 2028 le run autonome. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Et si l'AIPD n'est pas validée en mars ? » — Le tableau ne démarre pas : condition préalable [H24 ; L1 v5].

### C36 — 330 j × 650 = 214 500 € si tout sous-traité (diapo 8)
- **Ce qu'il mesure** : coût d'un seul profil externe pendant 18 mois.
- **Calcul posé** : 330 × 650 = 214 500 € HT (× 1,2 = 257 400 € TTC) [R6 ; journal R6].
- **Hypothèses / sources** : [R6 : 650 €/j HT ; H35]. ⚠ Le journal R6 donne 214 500 € HT (pas TTC) ; ne pas le comparer à des montants TTC sans ×1,2.
- **À voix haute (20 s)** : « 330 jours à 650 : 214 000 euros, et la connaissance part avec le prestataire. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Pourquoi pas tout externe ? » — Connaissance perdue ; run sans interne ; piste fermée (journal R6).

### C37 — prestataire du score retiré : 13 k€/an (diapo 8)
- **Ce qu'il mesure** : coût annuel du prestataire du score, supprimé avec le score.
- **Calcul posé** : 20 j × 650 € = 13 000 €/an HT [L4 v1 ; H34].
- **Hypothèses / sources** : [R5 : ARS ne finance pas le score ; H34 tombée R6 ; H25]. 
- **À voix haute (20 s)** : « 20 jours à 650 : 13 000 euros par an en moins. »
- **Porteur** : Nicolas Guilland (chef de projet)
- **Question piège possible** : « Pourquoi retirer le score ? » — Non financé [R5], ne sert pas la décision de L1, base légale à part [H23, H25, H27]. La DG reste A de la relance (RACI L5 v3).

## Diapos 9-10 — Chemin (les 3)

### C38 — enveloppe 900 → 630 k€ (−270 k€, −30 %) (diapo 9-10)
- **Ce qu'il mesure** : réduction de l'enveloppe suite à la décision de l'ARS.
- **Calcul posé** : 900 − 630 = 270 k€ ; 270 ÷ 900 = 30 %.
- **Hypothèses / sources** : [R1 : 900 k€ sur 18 mois ; R5 : 630 k€ ; H10].
- **À voix haute (20 s)** : « 900 moins 630 : 270 de moins, 30 %. »
- **Porteur** : les trois
- **Question piège possible** : « Qu'a-t-on retiré ? » — Le score de réhospitalisation (volet non financé) [R5 ; L5 v3 §4].

### C39 — L5 v1 ≈ 286 k€ → L5 v2 ≈ 561 k€ (diapo 9-10)
- **Ce qu'il mesure** : évolution du budget entre les deux versions.
- **Calcul posé** : L5 v1 285 746 € ≈ 286 k€ [L5 v1] ; L5 v2 561 056 € ; L5 v3 560 757 € (C41). Différence v1 → v3 : 560 757 − 285 746 = 275 011 €.
- **Hypothèses / sources** : H34 tombée (R6) : pas de data engineer interne avant avril 2027 (≈ 4 mois de recrutement) → prestataires n° 1 (H35) et n° 2 (H43), chef de projet (H44), TVA (H41). Les décisions de R6 sont postérieures à L5 v1.
- **À voix haute (20 s)** : « De 286 à 561 : le recrutement prend 4 mois, donc on paie des prestataires. »
- **Porteur** : les trois
- **Question piège possible** : « Pourquoi le budget double ? » — R6 est tombée après L5 v1 ; la v1 supposait un interne dès le début ; honnêteté : v1 était rendue avant R6.

### C40 — cible −15 % → −1 point (diapo 9-10)
- **Ce qu'il mesure** : réajustement de la cible de réhospitalisation après R4.
- **Calcul posé** : H14 : 14 % × (1 − 0,15) = 11,9 % (−2,1 points) ; H29 : 14 % − 1 point = 13 %.
- **Hypothèses / sources** : [H14 tombée R4 ; H29 ; R4 : 14 % et 19 %].
- **À voix haute (20 s)** : « On visait 11,9 % ; on vise 13 % : un point, parce que le suivi a déjà gagné 5 points. »
- **Porteur** : les trois
- **Question piège possible** : « Pourquoi avoir changé ? » — R4 donne le 14 % de départ ; −15 % était trop ambitieux pour un simple tri de nuit.

### C41 — erreur 73,33 j corrigée en L5 v3 (diapo 9-10)
- **Ce qu'il mesure** : impact de la correction du prestataire n° 2.
- **Calcul posé** : 73,33 × 650 = 47 667 € ; 73 × 650 = 47 450 € ; écart 217 € HT ; × 1,2 = 260 € TTC ; × 1,15 (réserve) = 299 € ; 561 056 − 560 757 = 299 € [L5 v3].
- **Hypothèses / sources** : [L5 v2 → v3 ; H43 ; H41]. ⚠ Écart avec la demande : « −260 € HT, −299 € TTC » : en réalité −217 € HT, −260 € TTC avant réserve et −299 € TTC avec réserve de 15 %.
- **À voix haute (20 s)** : « Écart de 217 euros HT, 260 TTC, 299 avec la réserve. »
- **Porteur** : les trois
- **Question piège possible** : « Pourquoi si peu d'écart ? » — Un arrondi (73,33 → 73 j) : 0,33 j × 650 € ≈ 217 € ; la v2 était déposée au rendu 5, la v3 corrige sans réécrire l'histoire.

## Récapitulatif

| C° | Diapo | Chiffre | Porteur |
|---|---|---|---|
| C01 | 1 | ≈ 3 200 patients | Chef de projet |
| C02 | 1 | 1 infirmière ≈ 1 600 patients | Chef de projet |
| C03 | 1 | 41 % d'alertes sans gravité | Chef de projet |
| C04 | 1 | 47 min | Chef de projet |
| C05 | 1 | 2 dégradations vues le lendemain | Chef de projet |
| C06 | 2 | 14 % → 13 % | Chef de projet |
| C07 | 2 | 19 % sans suivi, 5 points | Chef de projet |
| C08 | 2 | 47 → ≤ 30 min | Chef de projet |
| C09 | 3 | 11 sources | Responsable données et conformité |
| C10 | 3 | 7,2 Mo/nuit/patient | Responsable données et conformité |
| C11 | 3 | ≈ 21 Go/jour | Responsable données et conformité |
| C12 | 3 | 7 622 Go ≈ 7,6 To/an | Responsable données et conformité |
| C13 | 3 | 99,99 % oxymètre | Responsable données et conformité |
| C14 | 3 | DPI 730 Go/an | Responsable données et conformité |
| C15 | 4 | T1 accès V4 × G3 | Responsable données et conformité |
| C16 | 4 | T1 modification V3 × G3 | Responsable données et conformité |
| C17 | 4 | T1 disparition V3 × G3 | Responsable données et conformité |
| C18 | 4 | Vitalink 7.3 / 7.4 / 7.5 | Responsable données et conformité |
| C19 | 4 | 1 an glissant | Responsable données et conformité |
| C20 | 5 | 4,6 M contre 3 200 appels/jour | Architecte |
| C21 | 5 | 3 200 appels/h | Architecte |
| C22 | 5 | prêt à 7h ; 28 800 mesures | Architecte |
| C23 | 6 | 3 074 Go ≈ 3,1 To | Architecte |
| C24 | 6 | 922 €/an HT | Architecte |
| C25 | 6 | 4 842 €/an HT | Architecte |
| C26 | 6 | run 3 ans ≈ 427 k€ | Architecte |
| C27 | 6 | équipe ≈ 91 % | Architecte |
| C28 | 7 | 18,33 j/mois | Chef de projet |
| C29 | 7 | 71 500 + 47 450 € HT | Chef de projet |
| C30 | 7 | 87 500 + 74 880 + 128 700 € | Chef de projet |
| C31 | 7 | total 560 757 € ≈ 561 k€ | Chef de projet |
| C32 | 7 | reliquat 69 243 € | Chef de projet |
| C33 | 7 | 8 050 €/mois ; 9 mois | Chef de projet |
| C34 | 8 | run après projet ≈ 158 k€/an | Chef de projet |
| C35 | 8 | M4, M7, M18 | Chef de projet |
| C36 | 8 | 214 500 € HT | Chef de projet |
| C37 | 8 | 13 k€/an retiré | Chef de projet |
| C38 | 9-10 | 900 → 630 k€ | Chef de projet |
| C39 | 9-10 | 286 → 561 k€ | Chef de projet (les 3) |
| C40 | 9-10 | −15 % → −1 point | Chef de projet |
| C41 | 9-10 | correction 73,33 j | Chef de projet |
