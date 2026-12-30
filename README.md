# rallye-trip-meter-android

Android rally trip meter with GPS distance tracking, stage distance, total distance and manual calibration.

Application Android (Kotlin / Jetpack Compose, package `fr.arsenal.rallyetripmeter`)
de **trip meter de rallye orienté navigation au roadbook** : compteur partiel
remis à zéro et corrigé au mètre, kilométrage total, vitesse instantanée. Ce n'est
pas un roadbook numérique ni une carte de navigation (cf. contrat fonctionnel).

## État actuel

Tag courant : **`v0.3.1-preview`** (utilisable ; validation terrain finale non
encore faite). Code applicatif identique à `v0.3.0-preview`, validé sur appareil ;
seule la distribution de l'APK change.

Livré : trip meter fonctionnel, runtime GPS foreground, filtre anti-dérive,
observabilité JSONL, export GPX a posteriori, mode paysage, relecture locale de
trace en polyligne. Non encore : validation terrain (P6.a), précision certifiée,
vraie carte, Play Store, Android Auto.

Détail vivant (capacités, limites, chantiers ouverts, prochaine étape) :
**[`docs/ETAT.md`](docs/ETAT.md)**.

## Installer l'APK

**Télécharger** : [`rallye-trip-meter-v0.3.1-preview.apk`](https://github.com/antoinevalentinHA/rallye-trip-meter-android/releases/download/v0.3.1-preview/rallye-trip-meter-v0.3.1-preview.apk)
([notes de version, commit compilé et SHA-256](https://github.com/antoinevalentinHA/rallye-trip-meter-android/releases/tag/v0.3.1-preview)).
Android 9 ou plus.

> **Préversion** : validation terrain finale (P6.a) non encore faite, précision
> métrologique **non certifiée**.

Sur le téléphone :

1. Si une version de l'application est déjà installée, la **désinstaller** (voir
   « Mise à jour » ci-dessous).
2. Ouvrir le lien de téléchargement, puis le fichier `.apk` téléchargé.
3. Au premier essai, Android bloque l'installation : toucher **Paramètres**, activer
   **Autoriser cette source** pour le navigateur utilisé, puis revenir en arrière.
4. Toucher **Installer**. Si Play Protect affiche un avertissement (application
   hors Play Store), choisir de poursuivre l'installation.
5. Au premier lancement, accepter les **notifications**. Au premier **START**,
   accorder la **position exacte**, « Lorsque vous utilisez l'appli ». Si aucune
   demande ne s'affiche : *Paramètres → Applications → Rallye Trip Meter →
   Autorisations → Position*.

Depuis un ordinateur, débogage USB activé sur le téléphone :

```bash
adb install rallye-trip-meter-v0.3.1-preview.apk
```

**Mise à jour.** L'APK est un build *debug*, signé avec une clé différente à chaque
build : Android refuse d'installer une version par-dessus une autre. Il faut
désinstaller l'ancienne, ce qui **efface les compteurs, la calibration et les traces
relisibles dans l'application**. Noter la calibration avant. Les copies JSONL et GPX
exportées dans `Téléchargements/gpslogs` sont conservées.

**Vérification des développeurs Android.** Google étend progressivement cette
exigence aux applications installées hors Play Store (extension mondiale annoncée à
partir de 2027). Si Android bloque l'installation à ce titre, restent `adb` et la
procédure avancée décrite par
[Google](https://developer.android.com/developer-verification).

## Doctrine

- **Contract-first** : les documents de `docs/contrats/` sont la référence ; le
  code s'y conforme.
- **Mesure brute ⟂ correction d'affichage** : le filtre GPS produit une distance
  brute ; le coefficient utilisateur de calibration n'est appliqué qu'à
  l'affichage. Les deux étages sont étanches.

## Carte du dépôt

| Chemin | Contenu |
|---|---|
| `app/src/main/java/fr/arsenal/rallyetripmeter/` | Code applicatif (domaine pur, runtime, UI Compose, adaptateurs Android). |
| `app/src/test/` | Tests JVM (domaine, runtime, mappers) et corpus de replay GPS. |
| `docs/contrats/` | **Contrats normatifs** (fonctionnel, TripState, TripController, LocationEngine, DistanceEngine, TripDisplay, filtre d'accumulation GPS). |
| `docs/plan/` | Plans, audits et validations (non normatifs). |
| `docs/plan/reprises/` | Reprises de chantier (clôtures P2→P4, design, captures). |
| `docs/features/` | Idées de fonctionnalités (ex. trace rallye OSM), non planifiées. |

## Build & tests

```bash
./gradlew testDebugUnitTest assembleDebug
```

CI : GitHub Actions (`.github/workflows/android-ci.yml`) exécute la même commande
sur `push` et `pull_request`, ou à la demande (*Actions → Android CI → Run
workflow*). minSdk 28, targetSdk 36.

### Publier une préversion

Les artefacts GitHub Actions expirent ; une GitHub Release, non. Pour en publier une :
lancer *Run workflow* sur `main` en renseignant `release_tag` avec un tag neuf de la
forme `vX.Y.Z-preview`. Si les contrôles passent, l'APK qu'ils viennent de produire est
publié en préversion et le tag est posé sur le commit compilé. Sans `release_tag`,
seuls les contrôles sont exécutés.

## Licence

Ce projet est distribué sous **GNU General Public License v3.0 ou ultérieure**
(`GPL-3.0-or-later`). Texte intégral : [`LICENSE`](LICENSE).

En pratique, cela te donne la liberté d'**utiliser**, d'**étudier**, de
**modifier** et de **redistribuer** le logiciel. En contrepartie (copyleft) : toute
version **redistribuée**, y compris un APK, doit l'être **sous la même licence** et
avec son **code source** disponible. Le code ne peut donc pas être repris dans un
produit **propriétaire fermé**.

Copyright (C) 2026 Antoine VALENTIN.

## Contributions

Les contributions sont **bienvenues**. Le projet est maintenu principalement par son
auteur, sans bureaucratie inutile :

- **pas de CLA** ; tu conserves ton copyright ;
- ta contribution est acceptée **sous la licence du projet** (`GPL-3.0-or-later`,
  inbound = outbound) ;
- un **DCO** (Developer Certificate of Origin) léger est requis : chaque commit est
  signé via `git commit -s`.

Détails (workflow PR, DCO, exemple de signature) : [`CONTRIBUTING.md`](CONTRIBUTING.md).
