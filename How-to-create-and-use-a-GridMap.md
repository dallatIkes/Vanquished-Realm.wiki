**Outils nécessaires** : Godot, Blender

[Lien du tuto](https://www.youtube.com/playlist?list=PLda3VoSoc_TTp8Ng3C57spnNkOw3Hm_35) (vidéos 10 et 11 de la playlist)

# Partie 1 : Créer les modèles sur Blender

1. Créer un Mesh pour la texture, qu’on renomme “nomDuBloc”.

2. Créer un Mesh pour la hitbox (choisir une forme simplifiée pour faciliter les collisions).
3. **/!\ Étape très importante pour que l’importation vers Godot se fasse sans effort.** Renommer la hitbox en “nomDuBloc-colonly” (pour collision only)	puis la passer en fils de la texture (Shift + drag).
Désactiver ensuite la visibilité de la hitbox pour éditer sans encombre la texture.
4. Créer le matériau / texture du bloc (je détaille pas, c pas le but de ce tuto). Bonne pratique : quand on télécharge une texture, diminuer sa taille pour la rendre moins lourde à charger.
5. Itérer les étapes 1 à 4 pour chaque bloc à créer. Pensez à utiliser la grille de Blender pour avoir un espacement consistant entre les blocs, c’est plus clean.
6. Supprimer la caméra et la lumière qui sont ajoutées par défaut à un projet Blender.
7. Exporter le projet en glTF 2.0 (.glb).

# Partie 2 : Importer la Mesh Library dans Godot

1. Ajouter un nœud GridMap.
2. Ouvrir le fichier .glb dans Godot en temps que nouvelle scène. Si tout s’est bien passé, des nœuds CollisionShape3D sont créés automatiquement pour les hitboxes.
3. L’exporter en tant que MeshLibrary.
4. Sélectionner ce nouveau fichier .tres en tant que MeshLibrary pour le nœud GridMap.

# Partie 3 : Utiliser une GridMap

Si vous avez récupéré une GridMap toute faite, voici les principaux raccourcis à connaître pour s’en servir :

Clic gauche pour poser un bloc, clic droit pour supprimer (on peut maintenir pour chacun)

Par défaut, les blocs ne peuvent être placés qu'à la hauteur y=0 : A / E pour descendre / monter la hauteur à laquelle les blocs sont placés

(Shift +) Q / S / D pour tourner les blocs selon les différents axes (S est le plus utile car c’est la rotation autour de l’axe vertical), shift permettant de tourner en sens anti-horaire. Z permet de revenir à l’orientation par défaut.

W / X / C pour changer le plan selon lequel vous construisez (utile pour faire des murs notamment)

Shift + Clic gauche pour sélectionner une zone, puis :
* ctrl + F pour remplir avec le bloc sélectionné
* ctrl X / C pour couper / copier la zone
* suppr pour supprimer tous les blocs dans la zone
* clic droit pour annuler la sélection































