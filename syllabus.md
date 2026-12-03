# Syllabus — Linux — utilisation

## 1. Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Linux — utilisation |
| Titres visés | TSSR (RNCP42463), bloc 2 — Exploiter les éléments de l'infrastructure ; AIS (RNCP37680), bloc 1 — Administrer et sécuriser les infrastructures |
| Durée | 3 jours (21 h), dont 16 h 30 de contenu pédagogique et 4 h 30 de pauses |
| Version du cours | v1.0.1 |
| Date de mise à jour | 3 décembre 2026 |

## 2. Public visé

Ce module s'adresse aux apprenants qui préparent :

- le titre professionnel TSSR — Technicien supérieur systèmes et réseaux (RNCP42463), pour le bloc 2 « Exploiter les éléments de l'infrastructure » ;
- le titre professionnel AIS — Administrateur d'infrastructures sécurisées (RNCP37680), pour le bloc 1 « Administrer et sécuriser les infrastructures ».

## 3. Prérequis

- Une machine Linux (Debian ou Ubuntu de préférence) accessible en SSH ou en console : machine virtuelle, WSL sous Windows ou serveur de TP.
- Un compte utilisateur sur cette machine, avec les droits d'administration (`sudo`) nécessaires aux manipulations sur `/etc` et sur les fichiers système.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin de ce module, l'apprenant sait :

1. Situer Linux dans l'histoire d'Unix, distinguer ses familles de distributions et ses licences.
2. Décrire les composants d'un système Linux et son arborescence de fichiers.
3. Se connecter, se repérer dans une session et trouver de l'aide (`--help`, `man`).
4. Naviguer dans l'arborescence et manipuler fichiers et répertoires.
5. Rechercher du texte avec `grep` et des fichiers avec `find`.
6. Éditer un fichier avec `vi`.
7. Lire et modifier les permissions Unix (`chmod`, `chown`, `chgrp`, `umask`).
8. Archiver et compresser avec `tar`, `gzip` et `bzip2`.
9. Rediriger les flux et enchaîner les commandes avec des pipes.
10. Gérer les processus, les variables d'environnement et les alias.

### Contribution au bloc

**TSSR (RNCP42463) — bloc 2 « Exploiter les éléments de l'infrastructure »**

- Installer et assurer l'exploitation de serveurs Windows et Linux
- Gérer les accès et la sécurité dans un environnement hybride

**AIS (RNCP37680) — bloc 1 « Administrer et sécuriser les infrastructures »**

- Appliquer les bonnes pratiques dans l'administration des infrastructures
- Administrer et sécuriser les infrastructures systèmes

## 5. Programme

Le programme reprend les dix chapitres du cours public et leurs durées. Chaque chapitre comprend ses exemples et son exercice ou ses questions de vérification de fin de chapitre. Les trois journées comportent chacune 5 h 30 de contenu et 1 h 30 de pauses.

### Journée 1 — 5 h 30

| Durée | Chapitre | Contenu |
|---|---|---|
| 2 h | 01 — Présentation de Linux | Historique, distributions et familles, licences, noyau, shells, arborescence (FHS) |
| 1 h 30 | 02 — Premiers pas et aide | Connexion SSH, changement d'utilisateur, arrêt et redémarrage, historique, informations de session, `man` et `--help` |
| 2 h | 03 — Fichiers et répertoires | Chemins absolus et relatifs, navigation, création, copie, déplacement, suppression, affichage de texte |
| **5 h 30** | | |

### Journée 2 — 5 h 30

| Durée | Chapitre | Contenu |
|---|---|---|
| 1 h 30 | 04 — Rechercher : `grep` et `find` | Recherche de texte, recherche de fichiers, combinaison de critères, actions sur les résultats |
| 2 h | 05 — Éditer avec `vi` | Modes, navigation, insertion, copier-coller, substitution, `~/.vimrc` |
| 2 h | 06 — Les permissions Unix | Lecture des droits, notation symbolique et octale, `umask`, `chown`, `chgrp`, `chmod` |
| **5 h 30** | | |

### Journée 3 — 5 h 30

| Durée | Chapitre | Contenu |
|---|---|---|
| 1 h | 07 — Archivage et compression | `tar`, `gzip`, `bzip2`, décompression |
| 1 h 30 | 08 — Redirections et pipes | Flux standard, redirections, `/dev/null`, pipes, `tee` |
| 1 h 30 | 09 — Les processus | `ps`, `pstree`, `top`, `pgrep`, `kill`, arrière-plan, `jobs` |
| 1 h 30 | 10 — L'environnement du shell | `screen`, variables, variables d'environnement, alias |
| **5 h 30** | | |

**Total : 16 h 30 de contenu pédagogique sur trois journées de 7 h, pauses comprises.**

## 6. Méthodes pédagogiques

- Apports notionnels courts, appuyés sur des exemples de commandes, des tableaux de synthèse et des schémas.
- Mise en pratique individuelle sur une machine Linux après chaque notion : navigation, manipulation de fichiers, recherche, permissions, processus.
- Exercices de fin de chapitre avec correction détaillée, pour une auto-évaluation immédiate.
- Apprentissage de la recherche d'aide avec `--help`, `man` et la documentation en ligne, accompagné d'un regard critique sur les commandes trouvées.
- Mises en garde systématiques sur les commandes destructrices et sur les bonnes pratiques d'administration.

## 7. Moyens

- Support de cours public : <https://github.com/DiginamicAcademy/Linux-Utilisation> (version v1.0.1).
- Une machine Linux accessible en SSH ou en console (machine virtuelle, WSL sous Windows ou serveur de TP).
- Un terminal et un compte disposant des droits `sudo` pour les manipulations système.

## 8. Modalités d'évaluation

L'évaluation est formative. Chaque chapitre se termine par un exercice ou des questions de vérification des acquis, accompagnés de leur correction ; ces activités permettent de contrôler la maîtrise des commandes et des notions du chapitre. Le module ne comporte pas d'épreuve sommative propre.

## 9. Accessibilité

Le support est intégralement textuel : les commandes, leurs sorties et les corrections sont fournies sous forme de texte, lisible par un lecteur d'écran. Les manipulations s'effectuent au clavier, sans dépendance à une interface graphique.

## 10. Ressources

- Support de cours : <https://github.com/DiginamicAcademy/Linux-Utilisation>
- Fiche France Compétences RNCP42463 : <https://www.francecompetences.fr/recherche/rncp/42463/>
- Fiche France Compétences RNCP37680 : <https://www.francecompetences.fr/recherche/rncp/37680/>
- Pages de manuel (`man`), aide intégrée (`--help`) et documentations des distributions citées dans le cours.

## 11. Mise à jour

Syllabus mis à jour le 3 décembre 2026, à partir de la version v1.0.1 du cours public « Linux — utilisation » (<https://github.com/DiginamicAcademy/Linux-Utilisation>).
