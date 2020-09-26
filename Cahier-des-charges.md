# Unity - [Jeu de rôle] - Aetherion
## Table des matières
[TOC]
## Cahier des charges
### Objectifs
#### Résumé
Créer une application WebGL fonctionnant sur navigateur (afin que celle-ci soit disponible au plus grand nombre d'utilisateurs) permettant de créer des parties de jeux de rôles (JDR) personnalisées (avec ses propres règles) au travers d'un éditeur et d'y jouer en ligne sur une table de jeu virtuelle.
#### Objectifs principaux (MVP)
##### Plateformes
WebGL (afin que l'application soit disponible au plus grand nombre d’utilisateurs)
##### Modèle économique
Application gratuite
##### Splash Screen
Au lancement de l'application, le logo "Aetherion" apparaît suivi de celui de "Random Mode".
##### Logo Aetherion
Design du logo : Un cercle représentant une pièce d'or contenant les lettres A et E collées ensembles avec la partie droite du A qui divise le milieu de cercle en deux en diagonale. Les lettres suivent le pourtour du cercle et sont collées à celui-ci. Le E ferme presque la boucle à droite, mais pas totalement.
##### Logo Random Mode
Voir pour une nouvelle version du logo "Random Mode" avec les "O" qui seraient des dés avec des nombres dedans. Les deux "O" seraient rapprochés l'un de l'autre comme s'ils avaient été jetés ensemble.
##### Jeu en ligne
Lorsqu'un utilisateur lance une partie de JDR, il obtient par défaut le rôle de Maître du jeu (MJ) et un lien internet unique est générée. Celui-ci, partagé avec d'autres utilisateurs, permet à ces derniers d'accéder à la partie.

Chaque utilisateur rejoignant la partie à l'aide du lien généré précédemment voit apparaître son pseudo à l'écran et obtient par défaut le rôle de Spectateur.

Pour plus d'informations à ce sujet, voir le chapitre "Définition des rôles".
##### Définition des rôles
##### Qu'est-ce qu'un rôle ?
Un rôle est un ensemble de droits d'accès regroupés sous un appellation spécifique. Par exemple : Maître du jeu, Joueur ou Spectateur.
##### Spectateur
* Voir la partie (vue des joueurs)
* Utiliser la règle (cachée à la vue des autres utilisateurs)
##### Joueur
* Modifier sa fiche de personnage
* Utiliser la barre d'actions rapides
* Lancer des dés
* Utiliser la règle
* Déplacer son personnage (avec un cliqué-déposé de la souris ou les touches fléchées)
* Modifier le volume sonore personnel
##### Maître du jeu
* Modifier le rôle d'un utilisateur
* Utiliser la barre d'actions rapides
* Lancer des dés
* Utiliser la règle
* Placer des éléments sur la carte
* Créer des modèles d'éléments
* Déplacer des éléments de la carte
* Supprimer des éléments de la carte
* Afficher/cacher des éléments de la carte à la vue des autres utilisateurs (clic-droit -> cacher)
* Changer d'instance (passer d'une carte à une autre)
* Lancer des effets sonores (BGM, BGS, ME, SE)
* Modifier le volume sonore général
* Entraver un joueur (voix, écriture, mouvement, interaction, etc.)
* Rendre muet/donner la parole à un utilisateur
* Expulser un utilisateur
* Bannir un utilisateur

Pour plus d'informations à ce sujet, voir le chapitre "Spécifications".
##### Interface en jeu
Dans une partie, chaque joueur a accès à un (en haut à droite de l'écran par défaut). Celui-ci comprend les entrées suivantes :
* Paramètres (MJ, Joueur, Spectateur)
    * Audio
        * Réglages de l'audio général (MJ)
        * Réglage de l'audio personnel (Joueur, Spectateur)
    * Jeu
        * Raccourcis
* Personnages (MJ, Joueur, Spectateur)
    * Personnage 1
        * Aperçu
            * Progression
            * Attributs
            * Caractéristiques
            * Biographie
        * Inventaire
            * Équipement
            * Sac
            * Bourse
        * Compétences
    * Personnage 2
        * Aperçu
        * Inventaire
        * Compétences
    * Etc.
* Instances (MJ, Joueur, Spectateur)
    * Permet de faire passer un utilisateur (indépendemment d'un autre) d'une instance (carte) à une autre (MJ)
    * Permet à un joueur de sélectionner une carte déjà visitée afin de la revoir ou de sélectionner une carte dans laquelle l'un de ses personnage se trouve (utile lorsqu'on joue plusieurs personnages à la fois)
    * Permet de sélectionner les options suivantes : (MJ)
* Éléments (MJ)
    * Permet de placer des éléments dans la partie (arbres, rivières, créatures, murs, etc.)
* Dés (MJ, Joueur)
    * Possibilité de choisir les types de dés à lancer ainsi que leur nombre
* Bloc-notes (MJ, Joueur, Spectateur)
    * Créer une nouvelle note
* Assistance (MJ, Joueur, Spectateur)
    * Règles du jeu
    * Signaler un problème
* Quitter (MJ, Joueur, Spectateur)
    * Quitter la partie
        * Message de confirmation : "Êtes-vous sûr de vouloir retourner à l'écran d'accueil ?" (Choix : "Oui" ou "Non")

Première itération :
![](https://i.imgur.com/vnNEOFB.jpeg)

Deuxième itération :
![](https://i.imgur.com/Dv1WOmC.png)

Troisième itération :
![](https://i.imgur.com/217UeFt.jpg)
Plus c'est sombre, plus cela correspond à une couche de l'interface qui est reculée. Plus c'est clair, plus cela correspond à une couche de l'interface qui est avancée.

Quatrième itération :
![](https://i.imgur.com/knFRFrn.jpg)

##### Environnement graphique
Assets graphiques en 3D vue de dessus (effet 2D). Carte quadrillée sur laquelle on peut accrocher les éléments du décor.

Chaque joueur possède en principe un personnage représenté à l'écran. Quelques jauges de couleur apparaissent au-dessus du personnage afin d'avoir un aperçu direct de certaines informations vitales (comme les points de vie ou les points d'énergie par exemple). Lorsque le personnage est sélectionné, une barre d'actions rapides apparaît en bas de l'écran et permet d'interagir plus facilement avec l'environnement.

Pour plus d'informations concernant ce sujet, voir le chapitre "Barre d'actions rapides".
##### Système de combat
Lorsque c'est le tour d'un joueur, les cases représentant la portée de déplacement de son personnage s'illuminent. Il y a plusieurs variantes de couleurs : 
1. Déplacement possible (case franchissable et chemin libre - vert)
2. Déplacement impossible (case franchissable mais chemin bloqué - rouge)
3. Déplacement impossible (case infranchissable - transparent)
5. Attaque possible (Portée de l'arme - jaune)

Un turn order est défini en haut à droite de l'écran en fonction de l'initiative des personnages. Le carré qui est plus grand que les autres représente le personnage qui est entrain de jouer. Les flèches latérales permettent de naviguer sur les autres personnages lorsqu'il y a plus de 5 combattants.
##### Barre d'actions rapides
Au bas de l'écran est affichée une barre contenant des cases dans lesquelles il est possible d'ajouter des actions (interactions, compétences, macros, etc.). Voici une liste de quelques actions possibles : 
* Attaquer (attaque avec l'arme équipée)
* Changer d'arme (ouvre un menu d'accès rapide avec l'arme à équiper)
* Utiliser une compétence (choisir une compétence au préalable)
    * La portée de la compétence (si elle en a une) est représentée par des cases qui s'illuminent
    * Si une cible est nécessaire, il doit cliquer dessus pour utiliser la compétence
    * Fonctionne comme une macro : Les jets de dés et les calculs s'effectuent automatiquement pour les éléments concernés
* Utiliser un objet (choisir un objet au préalable)
##### Éditeur
Mettre en place un éditeur permettant aux utilisateurs de créer leurs propres parties de JDR personnalisées (avec leurs propres règles).

Possibilité de créer un module de règles. Dedans, il est possible de créer des variables, de leur associer un nom et une valeur fixe ou calculée. Une variable est automatiquement nommée et fonctionne comme une fonction à laquelle on peut faire appel. Si le nom de cette fonction est modifiée, son nom sera modifié partout où elle apparaît.

Possibilité de sauvegarder sa campagne en cours de création qui viendra s'afficher dans sa réserve dans l'onglet "Projets". Une fois qu'il est satisfait du résultat, il peut exporter sa campagne. Ainsi, elle apparaîtra dans l'onglet "Campagnes".

En jeu, le MJ peut insérer des modules de règles complémentaires en pleine partie sans que cela n'ait d'impact majeur sur le fonctionnement du jeu.

Pour plus d'informatinos à ce sujet, voir le chapitre "Spécifications".
##### Intégrations
Discord (pour la connexion et l'utilisation du chat textuel/vocal)
#### Objectifs secondaires
##### Améliorations du menu en jeu - Nouvelles fonctionnalités
* Paramètres
    * Interface
        * Taille (petite, normale, grande)
        * Thème (clair, sombre)
        * Réduire les icônes du menu dans un seul bouton "Menu" qui déploie  les icônes quand on clique dessus
        * Modifier les couleurs de l'aide à la portée
        * Afficher/faire disparaître les couleurs de l'aide à la portée
        * Activer/Désactiver les effets visuels
            * Exemples : Tremblements de la caméra, animations de compétences, etc.
* Connaissances
    * Le MJ peut préparer à l'avance des fiches représentant des connaissances qu'il peut distribuer aux joueurs.
* Dés
    * Lancers de dés avancés (dés explosifs, etc.)
* Bloc-Notes
    * Possibilité de mettre en forme le texte (Markdown)
    * Possibilité d'afficher ou de cacher le Markdown (tout en continuant la mise en forme, comme sur Microsoft Word par exemple)
    * Possibilité de classer ses notes dans une arborescence
    * Notes visibles que par l'utilisateur qui les écrit
* Enregistrer
    * Permet d'enregistrer la partie sous forme de vidéo et de l'exporter sur diverses plateformes (comme YouTube par exemple)
##### Amélioration de l'éditeur - Gestionnaire de scénario
Donner la possibilité à l'utilisateur de créer son scénario directement au sein de l'éditeur afin de faciliter la gestion de la partie pour le MJ.
##### Amélioration de l'éditeur - Gestionnaire de parties
Mettre à disposition de l'utilisateur des banques de ressources libres de droits afin qu'il puisse directement les télécharger et les utiliser dans son projet.

Améliorer les possibilités de créations de règles.

Permettre de créer des campagnes à plusieurs en simultané.

Créer un assistant de création de règles permettant d'intégrer des règles standardisées pas à pas.

Ajouter des tutoriels vidéo+texte/image intégrés à l'application.

Créer un système de partage des campagnes en ligne où les gens peuvent rechercher une campagne, mettre en favoris, commenter, etc.

Donner la possibilité de taguer la partie comme ayant du contenu explicite.
##### Boutique
Mettre à disposition des utilisateurs une boutique permettant de partager les parties et les personnages créés.
##### Système d'authentification
Créer un système d'authentification en ligne.
*Première itération du menu de connexion*
![](https://i.imgur.com/64X7MiQ.jpg)
*Deuxième itération du menu de connexion (parce qu'un thème sombre c'est mieux !)*
![](https://i.imgur.com/xJA0Fl5.jpg)
##### Site internet
Créer un site internet avec un système d'authentification (le même que pour l'application) permettant d'accéder à son compte, à blog, un forum et à la boutique.
##### Amélioration du système de combat
Ajouter un minuteur personnalisable par le MJ lors des phases de combat. Le joueur doit terminer son action durant le minuteur sans quoi le tour passe au personnage suivant.
##### Compatibilité manettes
Rendre l'application utilisable à l'aide d'une manette.
##### Nouvelles intégrations
Ajout de nouvelles intégrations : 
* Twitch (pour la connexion et l'utilisation du chat textuel/vocal et du streaming)
* Google (pour la connexion et le téléchargement des parties sur YouTube)
* Facebook (pour la connexion)
##### Ajout de nouvelles plateformes
Rendre l'application disponible sur de nouvelles plateformes.
##### Amélioration du modèle économique
Proposer aux utilisateurs l'achats d'améliorations diverses pour leur compte afin de rentabiliser les frais de l'application et d'éventuellement se faire un bénéfice.
##### Amélioration du Splash Screen
Ajouter des animations pour Aetherion et Random Mode.
##### Salle d'attente
Lorsqu'on commence une partie, il y a celui qui a créé la partie qui est par défaut Maître du jeu. Il peut désigner plusieurs maîtres du jeu si nécessaire. Chaque joueur qui rejoint apparaît dans une fenêtre avec son image de profil et son nom de compte. Chaque personnage doit indiquer qu'il est prêt. Lorsque cela est fait, un compte à rebours commence et une fois arrivé à 0, la partie se lance.
#### Règles du jeu
##### Les attributs
Les attributs mesurent les aptitudes physiques, mentales et spéciales des personnages et sont représentés par un nombre de points pouvant aller de 1 à 20 (pour un total de 60) que les joueurs peuvent répartir lors de la création de leur personnage. Plus le nombre de points d'un attribut est élevé, plus son efficacité l'est également.

Les attributs sont comptés au nombre de 7 et sont séparés en 3 catégories distinctes : 
* Les attributs physiques
    * La force
        * Détermine l'aptitude du personnage à effectuer des actions requérant de la force.
        * Chaque point dépensé dans cet attribut augmente de 1 point la vie, les dégâts physiques, les dégâts physiques en mêlée et la charge.
    * La dextérité
        * Détermine l'aptitude du personnage à effectuer des actions requérant de la dextérité.
        * Chaque point dépensé dans cet attribut augmente de 1 point la vie, les dégâts physiques à distance et la vitesse.
    * La vitalité
        * Détermine l'aptitude du personnage à effectuer des actions requérant de la vitalité.
        * Chaque point dépensé dans cet attribut augmente de 3 points la vie.
* Les attributs mentaux
    * L'acuité
        * Détermine l'aptitude du personnage à effectuer des actions requérant de l'acuité.
        * Chaque point dépensé dans cet attribut augmente de 1 point l'énergie, les dégâts magiques et l'initiative.
    * Le charisme
        * Détermine l'aptitude du personnage à effectuer des actions requérant du charisme.
        * Chaque point dépensé dans cet attribut augmente de 1 point l'énergie, les dégâts magiques et la négociation.
    * La volonté
        * Détermine l'aptitude du personnage à effectuer des actions requérant de la volonté.
        * Chaque point dépensé dans cet attribut augmente de 3 points l'énergie.
* Les attributs spéciaux
    * La chance
        * Détermine l'aptitude du personnage à effectuer des actions requérant de la chance.
        * Il ne possède pas de valeur fixe, celle-ci étant déterminée par le résultat du lancer de dé.
##### Les combinaisons d'attributs
Parfois, plusieurs attributs sont nécessaires à l'exécution d'une action. Dans ce cas, suivez les étapes suivantes : 
1. Déterminez le seuil des attributs combinés
    * Choisissez les attributs à utiliser
    * Additionnez le nombre de points des attributs utilisés
    * Divisez le résultat par le nombre d'attributs utilisés
    * Arrondissez-le à l'entier le plus proche de 10
2. Déterminez le résultat combiné obtenu
    * Lancez autant de dés que vous utilisez d'attributs
    * Additionnez les nombres obtenus sur les dés
    * Divisez le résultat par le nombre d'attributs utilisés
    * Arrondissez-le à l'entier le plus proche de 10
Si le résultat obtenu est compris dans le seuil des attributs combinés, c'est une réussite. Autrement, c'est un échec.
##### Réussites et échecs
Chaque attribut possède un nombre de points. Le seuil est déterminé par le nombre maximum de chaque catégorie. À noter que pour l'attribut "Chance", le seuil est variable.

Lorsqu'un dé est jeté, une réussite est considérée lorsque le nombre affiché sur celui-ci est inférieur au seuil de l'attribut utilisé. Si le nombre affiché sur le dé est égal au seuil de l'attribut utilisé, c'est une réussite critique. À noter que pour l'attribut "Chance", la réussite critique est fixée à 20.

L'échec est considéré lorsque le nombre affiché sur le dé est supérieur au seuil de l'attribut utilisé et inférieur à son nombre maximum de points. Si le nombre affiché sur le dé est égal au nombre maximum de points de l'attribut, c'est un échec critique. À noter que pour l'attribut "Chance", l'échec critique est fixé à 1.

Les conséquences d'une réussite critique ou d'un échec critique sont laissées au libre arbitre du MJ.
##### Les caractéristiques
###### La vie
Détermine l'état physique du personnage.
Lorsque la vie atteint 0 points, le personnage est "Inconscient". Cela signifie qu'il ne peut plus agir.
Lorsque la vie perd le double des points de vie maximum, le personnage est "Mort". Cela signifie qu'il est éliminé de la partie.
Les points de vie de base sont calculés en fonction du nombre de points distribués dans les attributs physiques : 
* Force (+1)
* Dextérité (+1)
* Vitalité (+3)
###### L'énergie
Détermine l'état mental du personnage.
Lorsque l'énergie atteint 0 points, le personnage ne peut plus utiliser de sorts qui en consomment.
Les points d'énergie de base sont déterminés en fonction du nombre de points distribués dans les attributs mentaux : 
* Acuité (+1)
* Charisme (+1)
* Volonté (+3)
###### Les points de destin
En fonction des circonstances, des points de destin peuvent être obtenus. Ceux-ci permettent les effets suivants : 
* Dépensés avant d'avoir effectué une action
    * Augmentez de 2 points le résultat de votre prochain jet de dé.
* Dépensé après avoir effectué une action
    * Augmentez de 1 point le résultat de votre jet de dé.
###### Les points d'action
Détermine le nombre d'actions qu'il est possible d'effectuer par tour. Il n'est possible d'attaquer qu'une fois par main. Chaque attaque et chaque déplacement de 1 case consomme 1 point d'action. Il est possible de se déplacer avant et après une attaque.
###### Les dégâts physiques en mêlée
Détermine les dégâts physiques bruts infligés en mêlée.
###### Les dégâts physiques à distance
Détermine les dégâts physiques bruts infligés à distance.
###### Les dégâts magiques
Détermine les dégâts magiques bruts infligés.
###### L'initiative
Détermine l'ordre dans lequel le personnage pourra agir.
###### La négociation
Permet d'augmenter passivement le prix de revente des objets ou de diminuer le prix d'achat auprès de la plupart des vendeurs.
##### Les parades
Les parades sont des compétences défensives qui s'exécutent après une attaque adverse. Par défaut, une seule parade par tour est autorisée. Chaque parade coûte un point d'action.
###### Déviation
Permet de parer une attaque sur un jet de force.
###### Esquive
Permet de parer une attaque sur un jet de dextérité.
###### Blocage
Permet de parer une attaque sur un jet de constitution.
##### Les compétences
###### Les atouts
Les atouts sont des compétences passives.
* Ambidextre
    * Permet d’utiliser une deuxième arme principale en main secondaire afin d’effectuer une attaque supplémentaire par tour.
* Combattant
    * Permet d’agir avant l’adversaire paré au prochain tour après une déviation réussie.
* Pied-agile
    * Permet de se désengager d’un adversaire sans subir d’attaque d’opportunité après une esquive réussie.
* Contre-attaquant
    * Permet d’effectuer une contre-attaque après un blocage réussi.
* Opportuniste
    * Permet d’effectuer des attaques d’opportunité : À chaque fois qu’un adversaire tente de se dégager d’un combat en mêlée, vous pouvez à nouveau effectuer une attaque.
* Assassin
    * Doublez les dégâts infligés lors d’une attaque furtive réussie.
* Tisse-destin
    * À chaque réussite critique, un point de destin est gagné.
* Défenseur
    * Permet d’effectuer une parade supplémentaire par tour.
* Berserker
    * Permet d’agir un tour supplémentaire lorsque le statut « Inconscient » est censé survenir.
* Chanceux
    * En cas d’échec sur un jet de chance, vous pouvez relancer les dés une fois.
* Érudit
    * Indisponible pour l’instant.
##### Les objets
###### Les armures
* Ensemble d’armure lourde
    * +0 d’armure contre les dégâts perforants, +1 d’armure contre les dégâts contondants, +2 d’armure contre les dégâts tranchants (varie en fonction de la qualité)
* Ensemble d’armure intermédiaire
    * +0 d’armure contre les dégâts contondants, +1 d’armure contre les dégâts tranchants +2 d’armure contre les dégâts perforants (varie en fonction de la qualité)
* Ensemble d’armure légère
    * +0 d’armure contre les dégâts tranchants, +1 d’armure contre les dégâts perforants +2 d’armure contre les dégâts contondants (varie en fonction de la qualité
* Bouclier
    * Il existe différents types de boucliers permettant d'ajouter des protections dans plusieurs types de dégâts.
###### Les armes
* Arme de mêlée tranchante
    * Inflige des dégâts tranchants en mêlée basés sur un jet de force.
* Arme de mêlée contondante
    * Inflige des dégâts contondants en mêlée basés sur un jet de force.
* Arme de mêlée perforante
    * Inflige des dégâts perforants en mêlée basés sur un jet de force.
* Arme de trait tranchante
    * Inflige des dégâts tranchants à distance basés sur un jet de dextérité.
* Arme de trait contondante
    * Inflige des dégâts contondants à distance basés sur un jet de dextérité.
* Arme de trait perforante
    * Inflige des dégâts perforants à distance basés sur un jet de dextérité.
* Arme de jet tranchante
    * Inflige des dégâts tranchants à distance basés sur un jet de force et de dextérité.
* Arme de jet contondante
    * Inflige des dégâts contondants à distance basés sur un jet de force et de dextérité.
* Arme de jet perforante
    * Inflige des dégâts perforants à distance basés sur un jet de force et de dextérité.
###### Les munitions
* Flèche
* Carreau
* Couteau de lancer
* Bille
###### Les consommables
* Potion de régénération vitale
    * Soigne x points de vie (x étant 1x la qualité de l'objet). Ajoute 1 malus de 1 point pendant 1 jour à la force, la dextérité ou la vitalité sur un jet de dé à 6 faces (1 = force, 2 = dextérité, 3 = vitalité).
* Potion de régénération énergétique
    * Soigne x points d'énergie (x étant 1x la qualité de l'objet). Ajoute 1 malus de 1 point pendant 1 jour à la accuité, le charisme ou la volonté sur un jet de dé à 6 faces (1 = accuité, 2 = charisme, 3 = volonté).

#### Règles à développer ultérieurement
- Durabilité, réparations et objets brisés
- Résistance et immunité
- Avantage
- Matériaux
- Matériel
- Qualité/rareté/puissance des objets
- Compétences actives
- Postures (à voir)
- Les outils
- Les instruments
- Les augmentations
- Les accessoires
- Les statuts (régénération, dégénération, etc.)
- Les monnaies
- L'artisanat (métiers)
- Les babioles
## Spécifications
### Menu
Une fois dans l'application, apparaît le menu principal du jeu. Il est composé comme suit : 
![](https://i.imgur.com/1bnJH80.png)


* Jouer
    * Continuer
        * Permet de charger une sauvegarde de campagne en cours
        * Est grisé lorsqu'aucune campagne n'a été lancée
    * Rejoindre
        * Ouvre une fenêtre avec toutes les parties ouvertes en cours
        * On peut entrer un mot de passe et le nom d'une partie pour les parties qui sont fermées au public
    * Commencer
        * Lance une campagne possédée créée achetée ou téléchargée
    * Retour
        * Retour au menu précédent
* Réserve
    * Mes campagnes
        * Ouvre une fenêtre avec toutes les campagnes créées ou téléchargées
    * Mes personnages
        * Ouvre une fenêtre avec tous les personnages créés ou téléchargés
    * Mes projets
        * Ouvre une fenêtre avec tous les projets créés
    * Retour
        * Retour au menu précédent
* Paramètres
    * Permet de modifier diverses options de l'application.
* Quitter
    * Quitte l'application

Notes :
* En bas à droite de l'écran se trouve un petit menu à la "Blizzard" avec sa liste d'amis et un serveur textuel/vocal (intégration Discord).
* À chaque fois qu'on survol un menu, une petite description s'affiche en-dessous de celui-ci expliquant à quoi sert ce menu (par exemple, si on sélectionne "Continuer" ça sera écrit quelque chose du genre : "Continuez une campagne en cours.")
* Derrière le menu se trouve une couleur unie (dégradé) en attendant de trouver mieux
* Le menu est situé à gauche de l'écran. En bas à droite il y a le chat avec la liste d'amis
### Rôles
#### Modifier le rôle d'un utilisateur de la partie
Le Maître du Jeu a la possibilité de modifier le rôle d'un utilisateur qui a rejoint la partie. Pour ce faire, le MJ doit sélectionner l'utilisateur en question, faire un clic-droit (ouvre un menu déroulant), survoler "Rôles" puis sélectionner le rôle souhaité pour cet utilisateur (Maître du jeu, Joueur ou Spectateur).
## Planning
| Date | Catégorie | Description |
| -------- | -------- | -------- |
| 05.09.2020 | Réunion | Première discussion sur le projet, cahier des charges, spécifications, planning |
| 26.09.2020 | Test | Fin des tests sur les différentes possiblités, création d'un plan |
| idle | Code | Finir MVP|
## Questions
* **Plateaux dynamique ?**
Des animations pour rendre le jeu plus vivant. Génération procédurale de donjon. 
* **Multijoueurs**
    * **Combien de joueurs ?**
    minimum : 1, maximum : 8
    * **Serveur Client side (hôte/client)?**
    Serveur externe avec client / hôte
    * **Tour par tour ?**
    Gestion du tour par le maître du jeu. Il choisit qui joue et les joueurs terminent leur tour manuellement.
* **Edition du jeu ?**
    * Module>Catégorie>Attribut>Caractéristique
    * Personnage>Équipement

Les attributs ont un minimum et un maximum éditables.

![](https://i.imgur.com/1NhOIkA.png)

Création d'un dé avec minimum et maximum. Des dés avec des valeurs par pas  variable (ex: 0, 2, 4, 6, 8, 10)

Map éditable avec grille. Plusieurs maps (avec instance). Il possible d'avoir plusieurs layers (ex: Sims)

Affichage de notes et événements pour le maître du jeu. Qui est invisible aux joueurs.
* **Edition de la fiche (en jeu)**
    - Gestion des attributs
        - Le joueur met ses points
        - Le mj met les points pour les joueurs
        - Aléatoire (différente règle possible)
    - Bio
    - Image
    - DLC (éditeur de personnage)
    - Equipement de départ (à définir)
* Comment gagner / perdre ?
mj décide de l'impact de la partie. 
* Chat textuel / vocal ?
Sur le long terme pourquoi pas (intégration discord ?). Historique des événements de la partie.
(Twitch interaction)
* Système de partage du jeu / code
Github LFS
* Des logiciels/framework a utilisé de préférences ? Se mettre d'accord sur les versions.
github et ses fonctionnalités.
Unity 2020.1.4f1
## Séances
### 05.09.2020
Présent : Nathan, Etienne
**Prévu**
* Création du cahier des charges
* Création des spécifications
* Séparation des tâches
* Questions
* Plannifications
* Activités à faire pour la prochaine fois
**Effectué**
* Explication sur l'éditeur de jeu de rôle [Roll20](https://roll20.net/)
* Discussion sur les différents rôles des joueurs
* Discussion sur la gestion des variables (catégories, attributs, caractéristiques)
* Répondre au question
* Explication de github et des ses fonctionnalités
* Téléchargement et mise en place d'unity
* Création d'une organisation Unity [Random Mode](https://id.unity.com/en/organizations/random-mode)
**À faire**
* Etienne:
    * Faire le cahier des charges
* Nathan:
    * faire le Github
        * Créer le projet Unity
            * Ajouter les plugins
        * Mettre au propre les informations de la scéance et les mettre sur le Wiki
        * Commencer la séparation des tâches


- [ ] test