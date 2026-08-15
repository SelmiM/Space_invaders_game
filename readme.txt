#  Space Invaders – Projet Python / Tkinter

## Présentation
Ce projet consiste à développer une version simplifiée du jeu **Space Invaders** en **Python** avec **Tkinter**.
L'objectif est de mettre en pratique les notions étudiées en cours (CM, TD et TP), notamment :
- Gestion des événements
- Animation graphique
- Programmation orientée objet
- Manipulation de fichiers JSON

# Présentation générale
Le projet est organisé autour de plusieurs classes qui interagissent pour reproduire les principales mécaniques du jeu.
Le jeu s'exécute dans une fenêtre **Tkinter de 600 × 800 pixels** affichant :
-  les aliens
-  le vaisseau du joueur
-  les projectiles
-  le score
L'animation est réalisée grâce à la méthode **`after()`** de Tkinter, permettant une mise à jour fluide de l'affichage sans bloquer l'interface.

# Architecture logicielle

##  Classe `Alien`
Représente un alien avec :
- ses coordonnées ;
- une image (ou un rectangle par défaut) ;
- une animation d'explosion ;
- une *bounding box* utilisée pour les collisions.
Fonctionnalités :
- déplacement horizontal ;
- descente progressive ;
- destruction lors d'un impact avec un projectile.

##  Classe `Bullet`
Représente les projectiles du joueur.
Fonctionnalités :
- déplacement vertical vers le haut ;
- détection des collisions ;
- suppression après un impact ou lorsqu'ils sortent de l'écran ;
- ajout de points au score.
Le projectile est dessiné avec :
python
create_oval()

##  Classe `Defender`
Représente le vaisseau contrôlé par le joueur.
Fonctionnalités :
- positionnement en bas de l'écran ;
- déplacement horizontal au clavier ;
- limitation du nombre de projectiles simultanés ;
- tir avec la touche **Espace**.
Le vaisseau utilise une image (`def.gif`) ou un rectangle par défaut.

## Classe `Fleet`
Gère l'ensemble des aliens.
Fonctionnalités :
- création d'une flotte de **5 × 10 aliens** ;
- déplacement horizontal ;
- changement automatique de direction ;
- descente progressive ;
- détection du **Game Over** ;
- gestion des collisions avec les projectiles ;
- animation des explosions à partir des images GIF.

##  Classe `Game`
Il s'agit du moteur principal du jeu.
Elle est responsable de :
- la création du canvas ;
- l'affichage du score ;
- l'instanciation du `Defender` ;
- l'instanciation de la `Fleet` ;
- la gestion du clavier ;
- les différentes boucles d'animation.

##  Classe `SpaceInvaders`
Point d'entrée du programme.
Elle assure :
- la création de la fenêtre Tkinter ;
- le lancement du jeu grâce à :
python
mainloop()

#Relations entre les classes
L'application repose sur une architecture orientée objet.
Les principales relations sont :
- **Composition**
  - `Game` → `Defender`
  - `Game` → `Fleet`
  - `Game` → `Score`
- **Agrégation**
  - `Resultat` → `Score`
- **Collaboration**
  - `Bullet` ↔ `Fleet`
  - `Defender` ↔ `Score`
- **Référence croisée**
  - `Fleet` → `Game` (affichage du score final)

##  Gestion du score
Une classe **Score** a été développée afin de gérer :
- le pseudo du joueur ;
- le score courant ;
- l'affichage du score en temps réel ;
- l'ajout de points ;
- l'affichage du score final.
Cette classe conserve une référence vers le canvas afin d'actualiser automatiquement le score affiché.

###  Sauvegarde des scores
La classe **Resultat** assure la persistance des données dans un fichier **JSON**.
Méthodes principales :
- `to_file()` : sauvegarde des scores dans `scores.json`
- `from_file()` : recharge les anciens scores en recréant les objets `Score`
Cette architecture permet de conserver un historique des parties et pourra être utilisée ultérieurement pour afficher un classement des meilleurs scores.

##  Animation d'explosion
Ajout d'une animation utilisant **`explosion.gif`** lorsqu'un alien est touché par un projectile.

##  Image personnalisée du Defender
Ajout de l'image **`def.gif`** pour représenter le vaisseau du joueur.

##  Game Over
Affichage d'un message **"Game Over"** lorsque les aliens atteignent une zone critique en bas de l'écran.

## Auteurs
- **Selmi Manar**
