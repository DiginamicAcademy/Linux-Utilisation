# Syllabus du module Linux : utilisation

## 1. Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Linux : utilisation |
| Titre visé | TP - Technicien supérieur systèmes et réseaux (RNCP42463), niveau 5, délivré par le Ministère du Travail et des Solidarités |
| Bloc visé | RNCP42463BC02 - Exploiter les éléments de l'infrastructure |
| Titre visé | TP - Administrateur d'infrastructures sécurisées (RNCP37680), niveau 6, délivré par le Ministère du Travail et des Solidarités |
| Bloc visé | RNCP37680BC01 - Administrer et sécuriser les infrastructures |
| Durée | 3 jours (21 h), dont 16 h 30 de contenu pédagogique |
| Mode de déroulement | Mixte : présentiel, distanciel ou les deux |
| Encadrement | Formateur ou formatrice, en présentiel ou à distance |

## 2. Public visé

Ce module s'adresse aux apprenants qui préparent :

- le titre TP - Technicien supérieur systèmes et réseaux (RNCP42463), niveau 5, pour le bloc RNCP42463BC02 "Exploiter les éléments de l'infrastructure" ;
- le titre TP - Administrateur d'infrastructures sécurisées (RNCP37680), niveau 6, pour le bloc RNCP37680BC01 "Administrer et sécuriser les infrastructures".

## 3. Prérequis

- Une machine Linux (Debian ou Ubuntu de préférence) accessible en SSH ou en console : machine virtuelle, WSL sous Windows ou serveur de TP.
- Un compte utilisateur sur cette machine, avec les droits d'administration (`sudo`) nécessaires aux manipulations sur les fichiers système et les répertoires de configuration.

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

**TP - Technicien supérieur systèmes et réseaux (RNCP42463), bloc RNCP42463BC02 "Exploiter les éléments de l'infrastructure"**

- Assurer l'exploitation de serveurs Linux
- Gérer les accès et la sécurité sur un système Linux

**TP - Administrateur d'infrastructures sécurisées (RNCP37680), bloc RNCP37680BC01 "Administrer et sécuriser les infrastructures"**

- Appliquer les bonnes pratiques dans l'administration des infrastructures
- Administrer et sécuriser les infrastructures systèmes

## 5. Programme

Le programme reprend les dix chapitres du support public et leurs durées. Chaque chapitre comprend ses exemples et son exercice ou ses questions de vérification de fin de chapitre. Les trois journées vont de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30.

### Journée 1 (9h00-17h00)

| Horaire | Phase | Contenu |
|---|---|---|
| 9h00-9h30 | Accueil et présentation | Objectifs du module, organisation des trois journées, prise en main du poste de travail |
| 9h30-11h30 | Chapitre 01 : Présentation de Linux | Historique d'Unix, distributions et familles, licences, noyau, shells, arborescence FHS |
| 11h30-12h30 | Chapitre 02 : Premiers pas et aide (début) | Connexion SSH, changement d'utilisateur, arrêt et redémarrage, historique, informations de session |
| 12h30-13h30 | Déjeuner | |
| 13h30-14h00 | Chapitre 02 : Premiers pas et aide (fin) | Recherche d'aide avec `--help`, `man` et Internet |
| 14h00-16h00 | Chapitre 03 : Fichiers et répertoires | Chemins absolus et relatifs, navigation, création, copie, déplacement, suppression, affichage de texte |
| 16h00-16h30 | Pause | |
| 16h30-17h00 | Bilan de la journée | Questions, retour sur les exercices des chapitres 01 à 03 |

### Journée 2 (9h00-17h00)

| Horaire | Phase | Contenu |
|---|---|---|
| 9h00-9h15 | Accueil et rappel | Retour sur la journée 1 et annonce du programme |
| 9h15-10h45 | Chapitre 04 : Rechercher, grep et find | Recherche de texte, recherche de fichiers, combinaison de critères, actions sur les résultats |
| 10h45-11h00 | Pause | |
| 11h00-12h30 | Chapitre 05 : Éditer avec vi (début) | Modes, ouverture, enregistrement, navigation, insertion |
| 12h30-13h30 | Déjeuner | |
| 13h30-14h00 | Chapitre 05 : Éditer avec vi (fin) | Copier-coller, substitution, personnalisation de `~/.vimrc` |
| 14h00-16h00 | Chapitre 06 : Les permissions Unix | Droits, notation symbolique et octale, `umask`, `chown`, `chgrp`, `chmod` |
| 16h00-16h30 | Pause | |
| 16h30-17h00 | Bilan de la journée | Questions, retour sur les exercices des chapitres 04 à 06 |

### Journée 3 (9h00-17h00)

| Horaire | Phase | Contenu |
|---|---|---|
| 9h00-9h15 | Accueil et rappel | Retour sur la journée 2 et annonce du programme |
| 9h15-10h15 | Chapitre 07 : Archivage et compression | `tar`, `gzip`, `bzip2`, décompression |
| 10h15-10h30 | Pause | |
| 10h30-12h00 | Chapitre 08 : Redirections et pipes | Flux standard, redirections, `/dev/null`, pipes, `tee` |
| 12h00-12h30 | Chapitre 09 : Les processus (début) | `ps`, `pstree`, `top`, `pgrep` |
| 12h30-13h30 | Déjeuner | |
| 13h30-14h30 | Chapitre 09 : Les processus (fin) | `kill`, `time`, arrière-plan, `jobs` |
| 14h30-16h00 | Chapitre 10 : L'environnement du shell | `screen`, variables, variables d'environnement, alias |
| 16h00-16h30 | Pause | |
| 16h30-17h00 | Bilan du module | Questions, retour sur les exercices des chapitres 07 à 10 |

Total : 16 h 30 de contenu pédagogique sur trois journées de 7 h.

## 6. Méthodes pédagogiques

- Apports notionnels courts, appuyés sur des exemples de commandes, des tableaux de synthèse et des schémas.
- Mise en pratique individuelle sur une machine Linux après chaque notion : navigation, manipulation de fichiers, recherche, permissions, processus.
- Exercices de fin de chapitre avec correction détaillée, pour une auto-évaluation immédiate.
- Apprentissage de la recherche d'aide avec `--help`, `man` et la documentation en ligne, accompagné d'un regard critique sur les commandes trouvées.
- Mises en garde systématiques sur les commandes destructrices et sur les bonnes pratiques d'administration.
- La formation est animée par un formateur ou une formatrice, qui peut intervenir en présentiel ou à distance.

## 7. Moyens

- Support de cours public : https://github.com/DiginamicAcademy/Linux-Utilisation (version v1.0.3).
- Une machine Linux accessible en SSH ou en console (machine virtuelle, WSL sous Windows ou serveur de TP).
- Un terminal et un compte disposant des droits `sudo` pour les manipulations système.
- La formation peut se dérouler en présentiel, à distance ou en mode mixte. En distanciel, un accès réseau et un terminal sont nécessaires.
- Un formateur ou une formatrice assure l'encadrement, en présentiel ou à distance.

## 8. Modalités d'évaluation

L'évaluation est formative. Chaque chapitre se termine par un exercice ou des questions de vérification des acquis, accompagnés de leur correction ; ces activités permettent de contrôler la maîtrise des commandes et des notions du chapitre. Le module ne comporte pas d'épreuve sommative propre.

## 9. Accessibilité

Le support est intégralement textuel : les commandes, leurs sorties et les corrections sont fournies sous forme de texte, lisible par un lecteur d'écran. Les manipulations s'effectuent au clavier, sans dépendance à une interface graphique. La formation peut se dérouler en présentiel, à distance ou en mode mixte ; en distanciel, un terminal et une connexion réseau sont nécessaires.

## 10. Ressources

Le support public comporte dix chapitres. Pour chacun, le résumé indique ce qu'il apporte et les objectifs pédagogiques auxquels il contribue.

Support de cours public : https://github.com/DiginamicAcademy/Linux-Utilisation (version v1.0.3).

### Chapitre 01 : Présentation de Linux

Résumé : histoire d'Unix, distributions et familles, licences libres, composants d'un système Linux et arborescence FHS.

Portée pédagogique : contribue aux objectifs 1 ("Situer Linux dans l'histoire d'Unix, distinguer ses familles de distributions et ses licences") et 2 ("Décrire les composants d'un système Linux et son arborescence de fichiers"). Il fournit les repères historiques et la carte du système que les chapitres suivants réutilisent.

### Chapitre 02 : Premiers pas et aide

Résumé : connexion SSH, changement d'utilisateur, arrêt et redémarrage, autocomplétion, historique, informations de session, et recherche d'aide avec `--help`, `man` et Internet.

Portée pédagogique : contribue à l'objectif 3 ("Se connecter, se repérer dans une session et trouver de l'aide"). Il installe les gestes de base de la session et la méthode de recherche d'aide réutilisée dans tous les chapitres.

### Chapitre 03 : Fichiers et répertoires

Résumé : chemins absolus et relatifs, navigation dans l'arborescence, création, copie, déplacement et suppression de fichiers et répertoires, affichage de texte avec `cat`, `head`, `tail`, `less`, `wc` et `diff`.

Portée pédagogique : contribue à l'objectif 4 ("Naviguer dans l'arborescence et manipuler fichiers et répertoires"). Il fait pratiquer les commandes de manipulation sur des fichiers réels, notamment `/etc/passwd`.

### Chapitre 04 : Rechercher, grep et find

Résumé : recherche de texte avec `grep` (options et expressions régulières), recherche de fichiers avec `find` (critères, combinaison, actions).

Portée pédagogique : contribue à l'objectif 5 ("Rechercher du texte avec `grep` et des fichiers avec `find`"). Il entraîne à cibler une recherche et à combiner plusieurs critères avant d'agir sur les résultats.

### Chapitre 05 : Éditer avec vi

Résumé : modes de `vi`, ouverture, enregistrement et sortie, navigation, insertion, copier-coller, substitution et configuration de `~/.vimrc`.

Portée pédagogique : contribue à l'objectif 6 ("Éditer un fichier avec `vi`"). Il rend l'apprenant autonome sur un éditeur présent sur tout système Unix, y compris minimal.

### Chapitre 06 : Les permissions Unix

Résumé : droits de lecture, d'écriture et d'exécution, lecture symbolique et octale, masque `umask`, changement de propriétaire et de groupe avec `chown` et `chgrp`, modification des droits avec `chmod`.

Portée pédagogique : contribue à l'objectif 7 ("Lire et modifier les permissions Unix"). Il relie les droits aux notions de propriétaire et de groupe, et à la sécurité des accès.

### Chapitre 07 : Archivage et compression

Résumé : distinction entre archivage et compression, utilisation de `tar` pour créer, lister, mettre à jour et extraire une archive, compression et décompression avec `gzip` et `bzip2`.

Portée pédagogique : contribue à l'objectif 8 ("Archiver et compresser avec `tar`, `gzip` et `bzip2`"). Il fait pratiquer la sauvegarde et la restauration d'une arborescence complète.

### Chapitre 08 : Redirections et pipes

Résumé : flux standard `stdin`, `stdout` et `stderr`, redirections, `/dev/null`, pipes et duplication de sortie avec `tee`.

Portée pédagogique : contribue à l'objectif 9 ("Rediriger les flux et enchaîner les commandes avec des pipes"). Il montre comment composer des commandes simples pour construire des traitements plus complexes.

### Chapitre 09 : Les processus

Résumé : observation des processus avec `ps`, `pstree`, `top` et `pgrep`, envoi de signaux avec `kill`, mesure avec `time`, gestion des travaux en arrière-plan avec `jobs`, `bg` et `fg`.

Portée pédagogique : contribue à l'objectif 10 ("Gérer les processus, les variables d'environnement et les alias") pour la partie consacrée aux processus. Il fait observer, interrompre et relancer des traitements sur une machine Linux.

### Chapitre 10 : L'environnement du shell

Résumé : multiplexeur `screen`, variables locales et variables d'environnement, `export` et `unset`, principales variables du shell, alias et personnalisation de `~/.bashrc`.

Portée pédagogique : contribue à l'objectif 10 ("Gérer les processus, les variables d'environnement et les alias") pour les variables et les alias, et prolonge l'objectif 3 ("Se connecter, se repérer dans une session et trouver de l'aide") avec la persistance des sessions.

### Référentiels et documentation

- Fiche France Compétences RNCP42463 : https://www.francecompetences.fr/recherche/rncp/42463/
- Fiche France Compétences RNCP37680 : https://www.francecompetences.fr/recherche/rncp/37680/
- Pages de manuel (`man`), aide intégrée (`--help`) et documentations des distributions citées dans le cours.

## 11. Mise à jour

- Date de dernière mise à jour : 7 décembre 2026.
- Version du cours : v1.0.3.
- Référentiel RNCP consulté le 7 décembre 2026 : fiche RNCP42463 (https://www.francecompetences.fr/recherche/rncp/42463/) et fiche RNCP37680 (https://www.francecompetences.fr/recherche/rncp/37680/).
