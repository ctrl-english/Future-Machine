# 🚀 The Future Machine

Jeu pédagogique en ligne pour travailler la différence entre **will** et **be going to** (expression du futur en anglais). Application en un seul fichier, sans installation ni dépendance : elle fonctionne entièrement dans le navigateur de l'élève.

## 🎮 Les 5 mini-jeux

| Jeu | Objectif |
| --- | --- |
| 🔮 Le tri des prophéties | Ranger 10 phrases dans la bonne boule de cristal (décision spontanée, promesse, opinion, projet, indice visible) |
| 🔀 Mélange temporel | Reconstituer 5 phrases en remettant les mots dans le bon ordre |
| ✍️ La machine à écrire | Choisir la bonne forme du futur entre deux propositions, sur 8 phrases |
| ⚡ Quiz éclair | 10 questions en 20 secondes chacune |
| 🧠 Mémo du futur | Retrouver les 5 paires de phrases le plus vite possible |

Le tout est complété par un **Mémo des règles** consultable avant de jouer, un système d'étoiles (jusqu'à 15 ★) et un rapport de résultats envoyé au professeur.

## 📤 Rapport des résultats

Après avoir joué à toutes les épreuves, l'élève peut envoyer son rapport (scores, étoiles, prénom, classe) : la ligne arrive automatiquement dans l'onglet de cette machine du tableur Google « Rapports des machines ». L'adresse du déploiement se règle dans `REPORT_CONFIG.sheetUrl`, la clé de la machine dans `REPORT_CONFIG.machine` (voir ci-dessous).

## ▶️ Utilisation

Ouvrir simplement `index.html` depuis n'importe quel hébergement statique (GitHub Pages, etc.) ou l'adresse donnée par le professeur. Les scores et le prénom du joueur sont gardés dans le stockage local du navigateur : rien n'est envoyé tant que l'élève ne clique pas sur « Envoyer mon rapport ».

## ✏️ Personnaliser l'exercice

Tout le contenu pédagogique se trouve dans les blocs de données au début de `index.html`, modifiables librement :

- `QUIZ_DATA` : les 10 questions du quiz, avec les options et l'explication (`why`) affichée après la réponse
- `SORT_ROLES` et `SORT_DATA` : les rôles (boules de cristal) et les phrases du jeu de tri
- `MEMORY_DATA` : les 5 paires du mémoire
- `SCRAMBLE_DATA` : les 5 phrases à reconstituer
- `FILL_DATA` : les 8 phrases de la machine à écrire
- `REPORT_CONFIG.sheetUrl` : l'adresse du déploiement Apps Script qui écrit les rapports dans le tableur
- `REPORT_CONFIG.machine` : la clé de cette application (onglet du tableur)

L'onglet de chaque machine est créé automatiquement dans le tableur au premier envoi : rien à préparer.

## 🔧 Technique

- Un seul fichier HTML (structure, styles et moteur de jeu inclus), aucun framework ni dépendance externe
- Stockage local du navigateur pour les records et le joueur
- Envoi du rapport vers Google Sheets (Apps Script attaché au tableur « Rapports des machines »)

## 📄 Licence

Distribué sous licence [MIT](LICENSE).
