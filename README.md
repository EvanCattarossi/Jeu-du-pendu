🎮 Jeu du Pendu – JavaScript (Vanilla)
📌 Description du projet

Ce projet est une implémentation complète du jeu du pendu en JavaScript vanilla, utilisant la manipulation du DOM, des tableaux, des conditions, des boucles, et une gestion d’état globale.

Le jeu choisit aléatoirement un mot parmi une liste prédéfinie, puis permet au joueur de deviner lettre par lettre (ou le mot entier) jusqu’à gagner ou épuiser ses essais.

Ce projet est idéal pour :

comprendre la logique algorithmique

pratiquer le JavaScript côté client

manipuler le DOM

gérer des événements utilisateur

structurer un jeu simple

🧠 Règles du jeu

Un mot est choisi aléatoirement au démarrage

Le joueur dispose de 2 × longueur du mot essais

Le joueur peut :

proposer une lettre

proposer le mot entier

Une lettre déjà testée compte comme une erreur

Une erreur réduit le nombre d’essais restants

Le joueur gagne quand toutes les lettres sont trouvées

Le joueur perd quand il n’a plus d’essais

🗂️ Structure générale du code

Le code est organisé autour de :

variables globales pour stocker l’état du jeu

fonctions utilitaires pour la logique

fonctions de fin de partie

gestion des événements DOM

📚 Liste des mots (randWord)
var randWord = ["BECODE", "EMPATHIE", "UTILISATEUR", ...];


Tableau contenant tous les mots possibles

Tous les mots sont en MAJUSCULES

Un mot est choisi aléatoirement à chaque partie

La longueur minimale acceptée est 3 caractères

Les espaces sont interdits

🌐 Éléments DOM utilisés
Variable	Élément HTML attendu	Rôle
uiInput	#prompt	Champ de saisie
uiTry	#try_show	Affichage du mot caché
uiRestart	#restart	Bouton recommencer
uiAlert	#alert	Messages d’erreur / succès
uiSend	#send	Bouton valider
uiList	#try_list	Historique des essais

⚠️ Tous ces IDs doivent exister dans le HTML

🔢 Variables globales (état du jeu)
Variable	Description
targetArray	Lettres du mot à trouver
foundArray	Lettres trouvées (_ par défaut)
targetWord	Mot complet (solution)
targetReveal	Mot affiché avec espaces
targetLength	Longueur du mot
winCount	Nombre de lettres trouvées
tryNumb	Nombre total d’essais
failNumb	Nombre d’erreurs
leftTry	Essais restants
alreadyTested	Lettres déjà proposées
playerInput	Saisie du joueur
⚙️ Fonctions principales
initialize()

📍 Fonction de démarrage

Choisit un mot aléatoire

Initialise les tableaux

Empêche l’autocomplétion

Place le curseur dans l’input

initialize();

strToArray(argStr)

📍 Initialisation / rafraîchissement du mot

Transforme le mot en tableau de lettres

Vérifie les contraintes (longueur, espaces)

Initialise foundArray

Met à jour l’affichage

Utilisée :

au démarrage

à chaque tentative pour rafraîchir l’affichage

guessLetter()

📍 Fonction centrale du jeu

Elle :

récupère la saisie utilisateur

gère toutes les exceptions :

saisie vide

espace

mot entier

lettre déjà testée

vérifie si la lettre est correcte

met à jour :

le mot affiché

les compteurs

les messages

déclenche gameWin() si victoire

addInList(arg)

📍 Ajout de la saisie à l’historique

Crée un <li>

Ajoute la lettre ou le mot testé

Permet au joueur de voir ses essais précédents

gameWin()

🏆 Fin de partie – victoire

Affiche un message de succès

Indique :

le nombre d’essais

le nombre d’erreurs

Cache les contrôles

Affiche le bouton recommencer

gameOver()

💀 Fin de partie – défaite

Affiche le mot solution

Désactive la saisie

Affiche le bouton recommencer

reset()

🔄 Redémarrage du jeu

Réinitialise toutes les variables

Nettoie le DOM

Relance initialize()

🧩 Gestion des événements
Champ de saisie (onkeyup)

Agrandit l’input si l’utilisateur tape plus d’un caractère

Améliore l’UX pour les mots complets

Bouton valider (uiSend.onclick)

Empêche le rechargement de page

Vérifie si le joueur a encore des essais

Lance guessLetter()

Bouton recommencer (uiRestart.onclick)

Relance une nouvelle partie proprement

🧪 Cas particuliers gérés

✔ Lettre correcte
✔ Lettre incorrecte
✔ Lettre déjà testée
✔ Mot entier correct
✔ Mot entier incorrect
✔ Saisie vide
✔ Espace interdit
✔ Fin de partie (win / lose)

🚀 Améliorations possibles

Ajouter un dessin du pendu

Ajouter des sons

Ajouter un clavier virtuel

Mode multijoueur

Sauvegarde du score

Responsive mobile

Animation CSS

🛠️ Technologies utilisées

HTML5

CSS3

JavaScript (Vanilla)

DOM API


