---
title: Installation
description: All the ways to install Léon and its dependencies.
updated: 2026-10-21
---
## With Composer

```bash
composer require cecil/theme-leon
```

Composer installs Léon in `themes/leon`, and its dependencies in `themes/flexsearch`, `themes/darkmodetoggle` and `themes/ogimage`.

:::note
The `composer.json` file of the site must allow the theme installer plugin: `"config": {"allow-plugins": {"cecil/theme-installer": true}}`.
:::

## Manually

Download the [latest release](https://github.com/Cecilapp/theme-leon/releases/latest/) and uncompress it in `themes/leon`.

:::warning
Download the [FlexSearch](https://github.com/Cecilapp/theme-flexsearch), [Dark mode toggle](https://github.com/Cecilapp/theme-darkmodetoggle) and [Open Graph image](https://github.com/Cecilapp/theme-ogimage) themes too, in `themes/flexsearch`, `themes/darkmodetoggle` and `themes/ogimage`: Léon enables them, the build fails if one is missing.
:::

## Requirements

| Software | Version |
| -------- | ------- |
| Cecil    | 9.29.0+ |
