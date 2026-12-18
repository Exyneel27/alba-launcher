<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="Alba"></p>

<h1 align="center">Alba Launcher</h1>

<p align="center">Un écran d'accueil Android calme, pensé pour le pouce.</p>

<p align="center">
<img src="https://img.shields.io/badge/Android-12%E2%80%9317-5e3b6c?style=flat-square" alt="Android 12 à 17">
<img src="https://img.shields.io/badge/100%25-hors%20ligne-5e3b6c?style=flat-square" alt="100 % hors ligne">
<img src="https://img.shields.io/badge/z%C3%A9ro-pub-5e3b6c?style=flat-square" alt="Zéro pub">
<img src="https://img.shields.io/badge/APK-~4%2C1%20Mo-5e3b6c?style=flat-square" alt="APK d'environ 4,1 Mo">
</p>

<p align="center">
<a href="https://exyneel27.github.io/alba-launcher/">Site web</a> ·
<a href="README.md">English</a> ·
<a href="https://github.com/Exyneel27/alba-launcher/releases">Versions</a> ·
<a href="https://github.com/Exyneel27/alba-launcher/issues">Signaler un problème</a>
</p>

## Pourquoi Alba ?

La plupart des launchers empilent grilles sans fin, widgets et publicités, ou réduisent tout à une liste de texte.
Alba garde un écran d'accueil familier, mais place l'essentiel à portée de votre pouce.
Le verre dépoli est utilisé avec parcimonie pour laisser respirer votre fond d'écran, et chaque transition suit votre doigt à 120 Hz.

## Captures

<table>
  <tr>
    <td align="center" width="20%"><img src="assets/screens/fr/accueil.webp" width="150" alt="Écran d'accueil : horloge, 8 applis en bas et pilule Quotidien / Focus"></td>
    <td align="center" width="20%"><img src="assets/screens/fr/glisser.webp" width="150" alt="Glisser-Relâcher sur Appareil photo avec trois raccourcis"></td>
    <td align="center" width="20%"><img src="assets/screens/fr/focus.webp" width="150" alt="Espace Focus avec une tâche en cours et l'anneau du minuteur"></td>
    <td align="center" width="20%"><img src="assets/screens/fr/tiroir.webp" width="150" alt="Tiroir d'applis avec la réglette A–Z et les applis suggérées"></td>
    <td align="center" width="20%"><img src="assets/screens/fr/recherche.webp" width="150" alt="Recherche Éclair calculant 12*8+4 = 100"></td>
  </tr>
  <tr>
    <td align="center"><b>Accueil</b><br><sub>8 applis sous le pouce, horloge teintée par l'aube</sub></td>
    <td align="center"><b>Glisser-Relâcher</b><br><sub>Touchez, glissez, relâchez sur une action</sub></td>
    <td align="center"><b>Focus</b><br><sub>Une tâche, un anneau qui se vide</sub></td>
    <td align="center"><b>Tiroir</b><br><sub>Réglette A–Z, 4 applis probables</sub></td>
    <td align="center"><b>Recherche Éclair</b><br><sub>Applis, calculs, idées, contacts</sub></td>
  </tr>
</table>

## Fonctionnalités

**Ergonomie à une main, mise en page adaptative**
- 8 applis essentielles ancrées en bas de l'écran.
- Horloge en 3 styles et 3 tailles.
- Mode gaucher : la réglette A–Z, les résultats de recherche et les pilules du Glisser-Relâcher passent du côté de votre pouce gauche.
- Mise en page sur deux colonnes sur les pliables et les grands écrans.

**Glisser-Relâcher**
- Touchez une appli, glissez vers le haut et relâchez sur l'un de ses raccourcis natifs ou sur une sous-appli, en un seul geste continu.
- Un léger cran haptique chaque fois que la cible change.

**Tiroir calme et Recherche Éclair**
- Glisser vers le haut : un tiroir calme, avec la réglette A–Z sous le pouce et vos 4 applis les plus probables.
- Glisser vers le bas : la Recherche Éclair, clavier prêt et barre à hauteur du pouce, pour les applis, une calculatrice en direct, vos idées notées et, si vous l'autorisez, vos contacts.

**Espace Focus pensé pour le TDAH**
- Changez d'espace depuis la pilule du bas, à la main ou selon des horaires.
- Icônes adoucies en monochrome, fond d'écran atténué, applis distrayantes en retrait.
- Une seule tâche ancrée sur l'accueil, avec un minuteur visuel et une alerte douce à la fin.
- Les idées parasites se notent en un geste, pour plus tard.
- Avant une appli distrayante, Alba vous demande combien de temps : 5 ou 15 minutes, ou noter une idée à la place.

**Cycle de l'aube et bilan doux**
- Le verre et l'horloge prennent une lueur douce le matin et un ambre tamisé le soir, d'après l'heure de votre téléphone, sans localisation.
- Un bilan du soir facultatif, sans jugement. Tout reste sur le téléphone.

## Télécharger

[**Alba 2.0.0** (APK, Android 12 à 17, 4,1 Mo)](https://github.com/Exyneel27/alba-launcher/releases/tag/v2.0.0)

| | SHA-256 |
|---|---|
| `alba-launcher-2.0.0.apk` | `660a34e7bb3fb8c1d903631e6d357b061f85eb57a33f18e3c931d160c48c0e26` |
| Certificat de signature | `231d8ac99eb3aec0142dcd91ceb78961838c223e3b8d42a7b788b185903187c8` |

```sh
sha256sum alba-launcher-2.0.0.apk
apksigner verify --print-certs alba-launcher-2.0.0.apk
aapt2 dump permissions alba-launcher-2.0.0.apk
```

Alba ne cherche pas elle-même ses mises à jour, puisqu'elle n'a pas accès à Internet. Repassez de temps en temps sur la page des [versions](https://github.com/Exyneel27/alba-launcher/releases), ou laissez [Obtainium](https://github.com/ImranR98/Obtainium) suivre les nouvelles versions.

Discussion et astuces sur [XDA Forums](https://xdaforums.com/t/app-12-alba-launcher-v1-2-thumb-first-calm-adhd-100-offline-no-internet-perm.4811721/).

## Transparence

- **Aucune permission `INTERNET`** : Android interdit tout échange réseau à Alba. Permissions demandées : `READ_CONTACTS` (recherche de contacts, si vous l'activez), `POST_NOTIFICATIONS` (fin du minuteur, rappel d'intention), `REQUEST_DELETE_PACKAGES` (désinstallation depuis le menu d'appui long, sur votre demande).
- **Code source privé**, pour éviter les copies republiées avec des publicités ou des pisteurs. Les permissions et la signature se vérifient directement dans l'APK.
- **Installation** : si Google Play Protect affiche un avertissement, touchez « Plus de détails », puis « Installer quand même ».

Un souci, une idée ? [Ouvrez un ticket](https://github.com/Exyneel27/alba-launcher/issues).

## Contact

Pour un bug ou une suggestion, [ouvrez un ticket](https://github.com/Exyneel27/alba-launcher/issues) : les autres pourront lire la réponse. Pour un échange privé : `albalauncher@proton.me`.
