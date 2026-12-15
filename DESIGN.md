# Design

<!-- impeccable:design 1 -->

## Monde visuel

**Dictionnaire de paillasse** — le répertoire de médicaments relié de rouge que tout interne garde sur la paillasse : bandeau de toile oxblood, papier bible chaud, mots-vedettes en serif, onglets découpés sur la tranche pour passer d'un germe à l'autre au pouce. Mode : **Operate** (outil, le design sert la tâche). Surface pensée **mobile d'abord** (smartphone à la paillasse), lisible aussi sur desktop en colonne centrée (560 px).

## Couleurs

| Rôle | Valeur |
|---|---|
| Masthead / accent | oxblood `#5E1220` → `#44101A` |
| Fond (papier) | `#FBFAF7` ; tranche `#F0EBE0` |
| Encre | `#17161A` ; adouci `#5a5650` |
| Filet | `#E2DBCC` / `#CFC6B1` |
| Sensible (S) | `#1C7A54` sur `#E6F2EB` |
| Intermédiaire (I) | `#9A6B12` sur `#F7EFD9` |
| Résistant (R) | `#C0311F` sur `#F8E6E2` |
| Gram + (cristal violet) | `#5B3B8C` |
| Gram − (safranine) | `#C2185B` |

S/I/R portent **toujours la lettre** en plus de la couleur (jamais la couleur seule).

## Typographie

- **Serif** `Georgia` : mots-vedettes (noms de germes, titres de fiche) — registre « dictionnaire », auto-hébergé de fait donc hors-ligne.
- **Sans** système (`-apple-system, Segoe UI, Roboto…`) : interface, étiquettes, corps.
- **Mono** système (`ui-monospace, SF Mono, Consolas…`) : nombres de la réglette en mm, charges, seuils CMI.

## Geste signature

La **réglette en millimètres** : pour chaque antibiotique testable en diffusion, les zones R / I / S sont dessinées comme une règle graduée (6 → 40 mm, bornes adaptatives). On saisit le diamètre mesuré → un repère tombe sur la règle et le verdict S/I/R s'affiche. Le seuil critique devient un objet physique, pas une ligne de tableau.

## Composants

- **Masthead** oxblood collant, recherche instantanée.
- **Segmented control** : Germes / Résistances naturelles.
- **Rail d'onglets** (BGN · CGP · Exigeant · Neisseria) fixé sur la tranche droite, dans le pouce.
- **Entrée de dictionnaire** : pastille Gram + mot-vedette serif + sous-titre + compteur d'antibiotiques.
- **Fiche** : bandeau germe, bande technique (milieu / inoculum / incubation), liste d'antibiotiques (réglette + lecteur inline).
- **Résistances naturelles** : par espèce, chips rouges ou « souche sauvage » (coche verte).

## Contraintes

Fichier unique, 100 % hors ligne (`file://`), aucune dépendance ni police réseau. Données AARN 9ᵉ éd. 2025 figées dans le script ; l'interface ne les modifie jamais. Hors anaérobies et automates (VITEK/Phoenix).
