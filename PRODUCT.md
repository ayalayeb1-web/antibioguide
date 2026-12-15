# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

delegated: single self-contained static HTML/CSS/JS file, no dependencies, opened from disk (offline, file://).

## Users

Résidents / internes en microbiologie médicale, en formation, lisant des antibiogrammes à la paillasse sur smartphone (saisie au pouce, parfois gantés). Ils ont besoin des commentaires et rappels du fascicule, pas seulement des chiffres.

## Product Purpose

Aide-mémoire hors ligne de la Standardisation AARN 9e édition 2025 (Algérie) pour l'antibiogramme par diffusion : retrouver un germe, consulter sa fiche (milieu, inoculum, incubation, antibiotiques à tester avec charge et diamètres critiques, résistances naturelles) et convertir un diamètre mesuré en S/I/R. Succès : vérifier un seuil en quelques secondes sans erreur.

## Operating Context

Paillasse de laboratoire, boîtes de Petri ouvertes, smartphone posé ou en main, réseau parfois absent. Tâche la plus fréquente : vérifier le seuil / la charge d'un antibiotique précis pour un germe donné.

## Capabilities and Constraints

- 14 germes (Tables de lecture 1–14), ~181 lignes antibiotiques ; seuils R ≤ r, S ≥ s, I entre.
- Hors anaérobies, hors bactéries rares/dangereuses, hors automates (VITEK, Phoenix).
- Aucune donnée ne doit être modifiée par le design ; les molécules en CMI seule ne passent pas par le lecteur de diamètre.
- Terminologie française du fascicule (charge, diamètre critique, résistance naturelle, CMI).

## Evidence on Hand

Fascicule AARN 9e éd. 2025 et CLSI M100 36e éd. fournis par l'utilisateur. Aucune donnée inventée.

## Product Principles

1. La donnée du fascicule fait foi ; l'interface ne l'altère jamais.
2. Vérifier un seuil doit prendre moins de trois gestes.
3. Le contexte pédagogique (commentaires) reste à portée sans encombrer la lecture.
4. Fonctionne entièrement hors ligne, au pouce.

## Accessibility & Inclusion

Cibles tactiles larges (gants), contraste élevé, S/I/R jamais codé par la couleur seule.
