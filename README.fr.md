# Dé ivoire pour Windows Island

Un petit plugin indépendant pour [Island for Windows](https://github.com/HeyyCzer/windows-island) : un dé à six faces en 3D, avec saut, rotation, rebond et historique des trois derniers lancers.

**Version 0.1.0 · SDK 1.0 · Aucune permission · Aucune dépendance d’exécution**

[English README](README.md) · [Changelog](CHANGELOG.md) · [Tests](docs/TESTS.md)

![Le dé ivoire après un lancer de six](docs/apercu-resultat.png)

*Rendu réel dans Chromium, pas une capture de l’application Windows native.*

## Installation depuis le marketplace

Après la mise en ligne du dépôt public et de ses fichiers sur la branche par défaut :

1. Dans Windows Island, ouvrir **Settings → Plugins → Sources**.
2. Ajouter la source `Sasameche/windows-island-dice`.
3. Rechercher **Dé ivoire / Ivory Dice** et installer le plugin.
4. Ouvrir le module Dé dans le lanceur. Il peut être épinglé via **Settings → Modules**.

Cette source est indépendante : elle n’est pas encore incluse dans le catalogue officiel.

## Installation locale

Extraire [ivory-dice-0.1.0.zip](packages/ivory-dice-0.1.0.zip) dans un dossier permanent. Dans Windows Island, ouvrir **Settings → Plugins → Developer mode → Choose…**, puis sélectionner `plugin.json`. Le fichier `plugins/ivory-dice/plugin.json` peut aussi être sélectionné directement depuis les sources.

## Fonctionnement

Le dé se lance au clic ou au clavier (Entrée/Espace lorsque le bouton est focalisé). Son animation dure 1,15 seconde et s’adapte à la préférence système de réduction des mouvements. Le tirage utilise `crypto.getRandomValues` avec rejet des valeurs induisant un biais modulo 6 ; il est indépendant de l’animation. La physique est simulée visuellement.

L’historique est limité à trois résultats et sauvegardé via `island.state` et `island.storage`. Le panneau n’exécute rien au repos. Il n’utilise ni réseau, ni CDN, ni presse-papiers, ni backend. Les textes du panneau sont en français ; les métadonnées du catalogue sont disponibles en français et anglais.

## Développement

Ouvrir `apercu.html` dans un navigateur pour tester l’animation sans installation (historique en mémoire seulement).

Avec Node.js 18+ et Python 3 :

```sh
npm run validate
npm test
python tools/check_catalogue.py
```

Tests navigateur facultatifs :

```sh
python -m pip install playwright
python -m playwright install chromium
python tests/browser_test.py
```

Les [tests automatiques GitHub](.github/workflows/checks.yml) sont configurés pour vérifier les sources, le catalogue, le validateur officiel de Windows Island et le rendu navigateur. Ils ne remplacent pas un test réel dans l’application Windows. Consulter [les résultats locaux](docs/TESTS.md).

Le dépôt contient les sources dans `plugins/ivory-dice/`, le ZIP installable dans `packages/` et l’index `island-plugins.json` à la racine. Consulter le [guide de publication](docs/PUBLICATION.md) avant de mettre en ligne ou de préparer une nouvelle version.
