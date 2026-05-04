# Guide de versionnage et d'archivage

Ce guide explique comment conserver un historique des versions et produire une archive datée avec un hash SHA-256.

## Option recommandée : Git

Git conserve l'historique des modifications. Il permet de retrouver qui a changé quoi, quand, et de revenir à une ancienne version.

Si Git n'est pas installé, l'installer depuis :
https://git-scm.com/downloads

Dans le dossier du projet, initialiser l'historique :

```powershell
git init
git add .
git commit -m "Version initiale du simulateur"
```

Après une modification importante :

```powershell
git status
git add .
git commit -m "Améliore le rendu de l'écran flou"
```

Voir l'historique :

```powershell
git log --oneline --decorate
```

Créer une version nommée :

```powershell
git tag v1.0.0
```

Voir les différences avant de valider :

```powershell
git diff
```

## Créer une archive datée

Depuis le dossier du projet :

```powershell
$version = "v1.0.0"
$date = Get-Date -Format "yyyyMMdd-HHmm"
$archiveDir = "archives"
New-Item -ItemType Directory -Force -Path $archiveDir | Out-Null
$archive = Join-Path $archiveDir "simulateur_lentille_mince_$version`_$date.zip"
Compress-Archive -Path "simulateur_lentille_mince.html","memo_projet.md","LICENSE.md","NOTICE.md","GUIDE_VERSIONNAGE.md","geogebra_lentille.ggb" -DestinationPath $archive -Force
Get-FileHash -Algorithm SHA256 $archive
```

Le hash SHA-256 est une empreinte numérique de l'archive. Si le fichier change, le hash change aussi.

## Conserver une preuve simple

Pour garder une preuve d'antériorité raisonnable :

- conserver les archives `.zip` datées ;
- conserver les hashes SHA-256 dans un fichier `archives/HASHES.txt` ;
- garder une copie sur un espace cloud daté ;
- envoyer éventuellement le hash ou l'archive à soi-même par e-mail ;
- conserver les commits Git et les tags de version.

Ajouter le hash dans `archives/HASHES.txt` :

```powershell
Get-FileHash -Algorithm SHA256 $archive | Format-List | Out-File -Append "archives/HASHES.txt"
```

## Nommage conseillé

Utiliser des versions simples :

- `v0.1.0` : brouillon utilisable ;
- `v1.0.0` : première version partagée ;
- `v1.1.0` : ajout ou amélioration notable ;
- `v1.1.1` : correction mineure.
