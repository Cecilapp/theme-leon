---
title: Installation
description: Toutes les façons d'installer Léon et ses dépendances.
updated: 2026-10-21
---
## Avec Composer

```bash
composer require cecil/theme-leon
```

Composer installe Léon dans `themes/leon`, et ses dépendances dans `themes/flexsearch`, `themes/darkmodetoggle` et `themes/ogimage`.

:::note
Le fichier `composer.json` du site doit autoriser le plugin d'installation des thèmes : `"config": {"allow-plugins": {"cecil/theme-installer": true}}`.
:::

## Manuellement

Téléchargez la [dernière version](https://github.com/Cecilapp/theme-leon/releases/latest/) et décompressez-la dans `themes/leon`.

:::warning
Téléchargez aussi les thèmes [FlexSearch](https://github.com/Cecilapp/theme-flexsearch), [Dark mode toggle](https://github.com/Cecilapp/theme-darkmodetoggle) et [Open Graph image](https://github.com/Cecilapp/theme-ogimage), dans `themes/flexsearch`, `themes/darkmodetoggle` et `themes/ogimage` : Léon les active, la génération échoue s'il en manque un.
:::

## Prérequis

| Logiciel | Version |
| -------- | ------- |
| Cecil    | 9.29.0+ |
