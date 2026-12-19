# MBALA

**Cahier des charges fonctionnel et technique**

*Application de gestion d'une boutique de vêtements — version alignée sur le cahier des charges ITUniversity (décembre 2026)*

| Élément              | Contenu                                                                             |
|--------------------------|-----------------------------------------------------------------------------------------|
| **Nature du projet**     | Application web de gestion d'une boutique de vêtements : clients, produits et commandes |
| **Cadre**                | Projet académique en binôme, ITUniversity                                               |
| **Technologies**         | PHP 8.4 · FlightPHP (squelette officiel) · SQLite/PDO · Twig · HTML · CSS · JavaScript  |
| **Périmètre commercial** | Commande saisie dans l'application par un employé — aucun paiement en ligne             |

## 1. Présentation générale

Mbala est la boutique de vêtements choisie par le binôme comme contexte concret du cahier des charges ITUniversity. L'application est un **outil de gestion interne** : les employés enregistrent les clients et saisissent leurs commandes, le gestionnaire administre le catalogue et le stock, et l'administrateur gère les comptes et les droits.

Le projet suit le cadre général de l'énoncé : socle CRUD protégé par une authentification, quatre rôles, dix besoins fondamentaux (authentification, autorisation, navigation, liste, détail, formulaire, suppression, tableau de bord, profil, retour utilisateur) et trois niveaux de réalisation.

### 1.1 Objectifs

- Gérer les clients de la boutique : liste, fiche détaillée, création, modification, suppression avec confirmation.
- Gérer un catalogue de vêtements organisé en catégories, avec taille, couleur, prix et stock.
- Permettre aux employés de saisir des commandes composées de lignes, avec contrôle du stock.
- Garantir que chaque rôle n'accède qu'aux pages et actions qui lui sont réservées, avec vérification côté serveur.
- Offrir un tableau de bord avec quelques indicateurs clés et un graphique.
- Appliquer une organisation de code maintenable fondée sur le squelette FlightPHP officiel.

### 1.2 Rôles

| Rôle       | Description et possibilités                                                                                                                                                                                                         |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Visiteur       | Personne non connectée. Peut voir la page d'accueil, s'inscrire et se connecter. N'a accès à aucune donnée de gestion.                                                                                                                  |
| Utilisateur    | Employé de la boutique qui saisit les commandes. Consulte, crée et modifie les clients ; consulte les produits ; crée des commandes et suit les siennes ; peut annuler une de ses commandes encore « En attente » ; modifie son profil. |
| Gestionnaire   | Responsable de l'activité. Dispose des droits de l'Utilisateur, voit toutes les commandes et change leur statut, supprime (logiquement) des clients, gère catégories, produits et stocks, consulte le tableau de bord.                  |
| Administrateur | Responsable des comptes et des droits. Crée, désactive les comptes et modifie les rôles ; dispose des droits de gestion complets ; consulte le journal des actions (niveau 3).                                                          |

### 1.3 Droits par rôle

| Action                                                          | Visiteur | Utilisateur | Gestionnaire | Administrateur |
|---------------------------------------------------------------------|--------------|-----------------|------------------|--------------------|
| S'inscrire, se connecter                                            | Oui          | —               | —                | —                  |
| Modifier son profil et son mot de passe                             | Non          | Oui             | Oui              | Oui                |
| Consulter la liste et la fiche des clients                          | Non          | Oui             | Oui              | Oui                |
| Créer et modifier un client                                         | Non          | Oui             | Oui              | Oui                |
| Supprimer un client (suppression logique)                           | Non          | Non             | Oui              | Oui                |
| Consulter produits et catégories                                    | Non          | Oui             | Oui              | Oui                |
| Créer, modifier, archiver produits et catégories ; ajuster le stock | Non          | Non             | Oui              | Oui                |
| Créer une commande                                                  | Non          | Oui             | Oui              | Oui                |
| Consulter les commandes                                             | Non          | Les siennes     | Toutes           | Toutes             |
| Annuler une commande « En attente »                                 | Non          | Les siennes     | Toutes           | Toutes             |
| Changer le statut d'une commande                                    | Non          | Non             | Oui              | Oui                |
| Consulter le tableau de bord                                        | Non          | Non             | Oui              | Oui                |
| Gérer les comptes et les rôles                                      | Non          | Non             | Non              | Oui                |
| Consulter le journal des actions (niveau 3)                         | Non          | Non             | Non              | Oui                |

## 2. Périmètre fonctionnel

### 2.1 Fonctionnalités par besoin

| Besoin           | Fonctionnalités dans Mbala                                                                                 |
|----------------------|----------------------------------------------------------------------------------------------------------------|
| Authentification     | Inscription, connexion, déconnexion ; mot de passe haché ; réinitialisation du mot de passe (niveau 3).        |
| Autorisation         | Quatre rôles ; pages et actions réservées selon le rôle ; propriété des commandes ; contrôles côté serveur.    |
| Navigation           | Menu adapté au rôle, une adresse par écran, page d'accueil, page 404.                                          |
| Liste                | Listes des clients, produits et commandes avec pagination, tri, recherche et filtres côté serveur.             |
| Détail               | Fiche d'un client avec ses commandes ; fiche d'une commande avec ses lignes ; fiche produit avec sa catégorie. |
| Formulaire           | Création et modification de clients, produits, catégories, commandes, avec validation côté serveur.            |
| Suppression          | Suppression avec confirmation ; suppression logique pour les éléments liés à l'historique.                     |
| Tableau de bord      | Trois indicateurs au maximum et un graphique, avec leur période.                                               |
| Profil et paramètres | Modification du profil et du mot de passe, avec vérification de l'ancien mot de passe.                         |
| Retour utilisateur   | Messages de succès et d'erreur, indicateur de chargement, état « liste vide ».                                 |

### 2.2 Niveaux de réalisation

- **Niveau 1, socle :** inscription, connexion, rôles, gestion des clients (liste, détail, formulaire, suppression).
- **Niveau 2, complet :** catégories, produits et commandes, tri, recherche, filtres, tableau de bord, profil.
- **Niveau 3, avancé :** mot de passe oublié par e-mail, historique, corbeille, journal des actions (AuditLog).

### 2.3 Fonctionnalités exclues

- Paiement en ligne, passerelle bancaire, remboursement ou facturation fiscale automatisée.
- Boutique en ligne publique avec panier pour les clients finaux : les clients de Mbala sont des fiches gérées par les employés.
- Application mobile native.
- Gestion logistique avancée ou suivi des livraisons, sauf ajout validé ultérieurement.

## 3. Description des processus

### 3.1 Connexion et accès

1. Le visiteur s'inscrit : le compte créé reçoit le rôle « Utilisateur » ; le rôle ne peut jamais être choisi dans le formulaire.
2. Il se connecte avec son e-mail et son mot de passe ; en cas d'échec, le message reste neutre (« identifiants incorrects ») et le nombre de tentatives est limité.
3. À chaque requête sur une route protégée, le serveur vérifie la session, puis le rôle, puis, si nécessaire, la propriété de la ressource.
4. Une adresse inexistante ou un identifiant inconnu affiche la page 404.

### 3.2 Saisie d'une commande

1. L'employé choisit un client existant (ou le crée) et ajoute des lignes : un produit et une quantité.
2. Le serveur vérifie que chaque quantité est un entier supérieur à zéro, que le produit est actif et que le stock est suffisant.
3. Le serveur crée la commande et ses lignes en conservant le prix unitaire du moment, puis calcule le total à partir des prix enregistrés, sans faire confiance au navigateur.
4. Le serveur décrémente les stocks concernés ; le statut initial est « En attente ».
5. Si une étape échoue, rien n'est enregistré (transaction). Un message de succès ou d'erreur est affiché et le double envoi du formulaire est empêché.

### 3.3 Annulation d'une commande

- Un Utilisateur n'annule que ses propres commandes ; un Gestionnaire ou un Administrateur peut annuler toutes les commandes.
- L'annulation n'est possible que si le statut est « En attente ».
- L'annulation et la restitution des quantités en stock se font dans une seule transaction, et une seule fois.

### 3.4 Suppression

- Toute suppression demande une confirmation.
- Un client ou un produit déjà lié à des commandes n'est jamais effacé physiquement : il est marqué supprimé ou archivé, et l'historique reste consultable.
- Le sort des données liées (blocage, cascade ou mise à NULL) est décidé et justifié pour chaque relation.

### 3.5 Listes

- Pagination, tri, recherche et filtres sont exécutés côté serveur, dans la requête SQL, sans charger toutes les lignes.
- Le tri porte sur l'ensemble des données, pas seulement sur la page affichée.
- Une liste sans résultat affiche un message clair ; les filtres sont conservés au retour depuis une fiche.

## 4. Règles de gestion

| Réf. | Règle                                                                                                                                       |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| RG-01    | Le mot de passe est haché avec password_hash() et vérifié avec password_verify() ; il n'est jamais stocké en clair ni renvoyé dans une réponse. |
| RG-02    | Le message d'échec de connexion ne révèle pas si l'e-mail existe ; le nombre de tentatives de connexion est limité.                             |
| RG-03    | Le rôle n'est jamais accepté depuis un formulaire d'inscription ou de profil ; seul l'Administrateur peut le modifier.                          |
| RG-04    | Les rôles et la propriété des ressources sont vérifiés côté serveur pour chaque route protégée ; masquer un bouton ne protège rien.             |
| RG-05    | Toute quantité commandée est un entier supérieur à zéro et ne dépasse pas le stock disponible.                                                  |
| RG-06    | Le prix et le total d'une commande sont calculés côté serveur ; le prix unitaire est conservé dans la ligne de commande.                        |
| RG-07    | La création d'une commande, de ses lignes et la décrémentation du stock forment une opération atomique (transaction).                           |
| RG-08    | Le statut initial d'une commande est « En attente ».                                                                                            |
| RG-09    | L'annulation n'est autorisée que pour une commande « En attente » et restitue le stock une seule fois.                                          |
| RG-10    | Un client ou un produit lié à une commande n'est jamais supprimé physiquement : suppression logique ou archivage.                               |
| RG-11    | Un identifiant inexistant provoque une page 404 ; une liste vide affiche un message.                                                            |
| RG-12    | Les données sont validées côté serveur ; la saisie est conservée après une erreur ; le double envoi est évité.                                  |
| RG-13    | Changer le mot de passe exige l'ancien ; changer l'adresse e-mail demande une confirmation.                                                     |
| RG-14    | Aucun paiement n'est effectué dans le périmètre de cette version.                                                                               |

## 5. Architecture technique retenue

Le projet utilise le squelette officiel flightphp/skeleton. Le code métier est organisé dans app/, conformément à l'autoload PSR-4 du squelette (App\\ → app/).

### 5.1 Organisation des dossiers

| Dossier / fichier | Responsabilité dans Mbala                                                                            |
|-----------------------|----------------------------------------------------------------------------------------------------------|
| public/               | Point d'entrée web (index.php) et ressources publiques : CSS, JavaScript, images.                        |
| app/Controller/       | Contrôleurs : reçoivent les requêtes, vérifient les entrées, coordonnent les opérations.                 |
| app/Model/            | Modèles et accès aux données : users, customers, categories, products, orders, order_items.              |
| app/Middleware/       | Contrôles avant certaines routes : authentification, rôles, jeton CSRF.                                  |
| app/Utils/            | Services et utilitaires : configuration, connexion à la base, validation.                                |
| app/config/           | Configuration, initialisation de FlightPHP, services et définition des routes.                           |
| app/views/            | Templates Twig : pages publiques, clients, produits, commandes, tableau de bord, profil, administration. |
| migrations/           | Scripts versionnés qui créent ou font évoluer le schéma de la base.                                      |
| database/             | Fichier SQLite local (non versionné) et scripts de données de démonstration.                             |
| tests/                | Tests automatisés des règles importantes.                                                                |
| vendor/, .env         | Dépendances Composer et configuration locale : jamais versionnés, jamais modifiés à la main.             |

### 5.2 Cycle de traitement d'une requête

1. Le navigateur envoie une requête vers public/index.php.
2. Le point d'entrée charge app/config/bootstrap.php (autoload Composer, environnement, configuration, services).
3. app/config/routes.php associe l'URL et la méthode HTTP à un contrôleur.
4. Les middlewares appliquent les contrôles (session, rôle, CSRF).
5. Le contrôleur appelle les modèles, qui lisent ou écrivent dans SQLite via PDO.
6. Le contrôleur renvoie une vue Twig ou une réponse adaptée.

### 5.3 Adaptations du squelette

- Conserver public/index.php, app/config/bootstrap.php et app/config/routes.php.
- Remplacer progressivement les routes, contrôleurs, modèles et vues de démonstration « posts » par les modules Mbala.
- Ne pas utiliser les migrations de démonstration des posts comme schéma Mbala ; créer les migrations des tables métier.
- Ajouter ou retirer des dépendances uniquement avec Composer.

## 6. Modèle de données prévisionnel

Les entités sont celles de l'énoncé : User, Customer, Category, Product, Order, OrderLine, plus AuditLog au niveau avancé. Les attributs détaillés, les types, les clés, les contraintes et le schéma dessiné sont produits à l'étape 5 du suivi.

| Entité              | Données principales et rôle                                                                        |
|-------------------------|--------------------------------------------------------------------------------------------------------|
| users                   | Compte d'un employé : nom, e-mail unique, mot de passe haché, rôle, état du compte, dates.             |
| customers               | Client de la boutique : nom, coordonnées, dates, marque de suppression logique.                        |
| categories              | Catégorie de vêtements (par exemple hauts, pantalons, robes) : nom, description.                       |
| products                | Article : nom, description, catégorie, taille, couleur, prix, stock, état actif ou archivé.            |
| orders                  | Commande : client, employé qui l'a saisie, date, statut, total calculé côté serveur.                   |
| order_items (OrderLine) | Ligne : commande, produit, nom conservé, prix unitaire au moment de la commande, quantité, sous-total. |
| audit_logs (niveau 3)   | Journal : utilisateur, action, élément concerné, date.                                                 |

### 6.1 Relations

- Un client passe plusieurs commandes ; une commande appartient à un seul client.
- Une commande contient plusieurs lignes ; chaque ligne concerne un produit.
- Une catégorie regroupe plusieurs produits ; un produit appartient à une catégorie.
- Un utilisateur saisit plusieurs commandes.

Les lignes de commande conservent les informations commerciales du moment (notamment le prix unitaire) : modifier un produit plus tard ne change pas l'historique.

## 7. Routes et pages envisagées

| Zone               | Exemples de routes                                                                                                                                         | Accès                                                           |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| Accueil                | GET /                                                                                                                                                          | Public                                                              |
| Authentification       | GET/POST /inscription ; GET/POST /connexion ; POST /deconnexion ; (niveau 3) /mot-de-passe-oublie                                                              | Selon action                                                        |
| Clients                | GET /clients (paramètres page, tri, q, filtres) ; GET /clients/{id} ; GET/POST /clients/creer ; GET/POST /clients/{id}/modifier ; POST /clients/{id}/supprimer | Utilisateur et plus ; suppression : gestionnaire et plus            |
| Catégories et produits | GET /produits ; GET /produits/{id} ; GET/POST /produits/creer ; GET/POST /produits/{id}/modifier ; POST /produits/{id}/archiver ; /categories                  | Consultation : utilisateur et plus ; gestion : gestionnaire et plus |
| Commandes              | GET /commandes ; GET /commandes/{id} ; GET/POST /commandes/creer ; POST /commandes/{id}/annuler ; POST /commandes/{id}/statut                                  | Utilisateur (les siennes) ; gestionnaire et plus (toutes)           |
| Tableau de bord        | GET /tableau-de-bord                                                                                                                                           | Gestionnaire et administrateur                                      |
| Profil                 | GET/POST /profil ; POST /profil/mot-de-passe                                                                                                                   | Utilisateur connecté                                                |
| Administration         | GET /admin/utilisateurs ; POST /admin/utilisateurs/{id}/role ; POST /admin/utilisateurs/{id}/statut                                                            | Administrateur                                                      |
| Autres adresses        | Toute adresse inconnue                                                                                                                                         | Page 404                                                            |

Ces routes sont des propositions, pas des routes déjà implémentées. Les opérations qui modifient les données utilisent POST.

## 8. Tableau de bord, retour utilisateur et design

### 8.1 Tableau de bord

- Trois indicateurs au maximum, avec leur période, choisis pour répondre aux questions du responsable de la boutique (par exemple chiffre d'affaires de la période, commandes par statut, produits en stock faible).
- Un graphique adapté à la donnée affichée, par exemple des barres pour comparer des catégories.
- Les totaux affichés doivent être identiques à ceux des listes ; les calculs lourds sont évités à chaque ouverture.

### 8.2 Retour utilisateur

- Chaque écran prévoit quatre états : chargement, succès, erreur, vide.
- Aucune trace d'erreur technique n'est affichée ; la couleur est toujours accompagnée d'un texte ou d'une icône.

### 8.3 Design d'interface

Le binôme produit : personas et parcours utilisateur, organisation du menu selon les rôles, charte graphique (couleurs, polices), grille et échelle d'espacement, contrastes et zones tactiles, composants cohérents (design system léger), états de chaque composant, maquettes et test avec quelques utilisateurs. Toute valeur chiffrée retenue (contraste, taille de zone tactile) est appuyée par une source citée.

## 9. Sécurité et qualité

- Hacher les mots de passe ; ne jamais renvoyer le hash dans une réponse ; ne jamais stocker de secret dans le code ni dans le dépôt.
- Choisir et justifier entre session et jeton pour l'authentification.
- Utiliser des requêtes PDO préparées pour toutes les données venant des utilisateurs.
- Valider les données côté serveur, même si le navigateur valide aussi.
- Protéger les formulaires POST contre les attaques CSRF avec un jeton vérifié côté serveur.
- Échapper les contenus affichés dans les vues Twig.
- Utiliser des transactions SQLite pour créer ou annuler une commande et mettre à jour le stock.
- Tester l'accès aux données d'autrui en changeant l'identifiant dans l'adresse (par exemple /commandes/12 puis /commandes/13) et vérifier le refus.
- Désactiver le mode debug et les erreurs détaillées hors développement.

## 10. Répartition des tâches en binôme

Les deux membres participent à la recherche, à la conception et à la démonstration, et chacun sait présenter l'ensemble du projet.

| Membre                              | Responsabilités principales                                                                                                                                                                                                    | Livrables attendus                                                                            |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Membre 1 : données et métier            | Modèle de données ; schema.sql, seed.sql et migrations ; modèles ; clients, catégories, produits ; commandes, stock et annulation ; listes avec pagination, tri, recherche et filtres ; tableau de bord ; tests des règles métier. | Schéma et scripts SQL ; modèles et contrôleurs métier ; tests des règles de stock et de commande. |
| Membre 2 : comptes, droits et interface | Personas, parcours et maquettes ; vues Twig, HTML, CSS, JavaScript ; inscription, connexion, profil ; middleware d'authentification et de rôles ; navigation, page 404 et retours utilisateur ; tests des accès.                   | Maquettes ; vues et styles ; contrôleurs d'authentification ; middleware ; tests des permissions. |

### 10.1 Travail commun

- Valider ensemble le modèle de données avant de développer les modules qui en dépendent.
- Définir les contrats entre contrôleurs, modèles et vues : routes, paramètres, messages.
- Intégrer régulièrement dans la branche principale après vérification, avec revue croisée du code (accès, sécurité, transactions).
- Rédiger ensemble la note de recherche : une réponse de 3 à 5 lignes par piste de l'énoncé, avec au moins une source fiable.

## 11. Plan de réalisation

| Phase                                     | Travaux                                                                                    | Critère de sortie                                                              |
|-----------------------------------------------|------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| 1\. Environnement et squelette (étapes 1 à 3) | PHP, Composer, Git, squelette FlightPHP, première route.                                       | Le serveur démarre et la route « Hello Mbala ! » répond.                           |
| 2\. Cahier des charges et recherche (étape 4) | Rôles, droits, note de recherche.                                                              | Tableau des droits validé ; pistes traitées avec sources.                          |
| 3\. Modèle de données (étape 5)               | Attributs, types, clés, contraintes, schéma, schema.sql, seed.sql, connexion PDO.              | Base SQLite créée par script et connexion testée.                                  |
| 4\. Première entité (étape 6)                 | Clients de bout en bout : liste, pagination, détail, 404, création, modification, suppression. | Le cycle complet fonctionne sur les clients.                                       |
| 5\. Authentification et rôles (étape 7)       | Inscription, connexion, déconnexion, protection des routes, test de sécurité.                  | Une action interdite est refusée côté serveur.                                     |
| 6\. Maquettes et jalon (étapes 8 et 9)        | Maquettes, états des écrans, README, dépôt propre.                                             | Liste des clients affichée depuis la base.                                         |
| 7\. Niveau 2                                  | Catégories, produits, commandes, tri, recherche, filtres, tableau de bord, profil.             | Une commande est saisie, le stock est décrémenté, le tableau de bord est cohérent. |
| 8\. Niveau 3 (si le temps le permet)          | Mot de passe oublié, historique, corbeille, journal des actions.                               | Fonctions démontrées.                                                              |
| 9\. Tests et livraison                        | Tests fonctionnels et de sécurité, correction, documentation, jeu de données de démonstration. | Critères d'acceptation validés.                                                    |

## 12. Critères d'acceptation

La démonstration attendue enchaîne : s'inscrire, créer un client et une commande, filtrer une liste, tenter une action interdite, supprimer avec confirmation, consulter le tableau de bord.

- Le projet démarre localement et les routes principales sont accessibles.
- Un visiteur ne peut accéder à aucune page de gestion ; il peut s'inscrire et se connecter.
- Un Utilisateur crée et modifie des clients, saisit une commande et ne voit que ses propres commandes.
- Le serveur refuse une quantité nulle, négative ou supérieure au stock.
- La confirmation d'une commande crée la commande et ses lignes, décrémente le stock et n'implique aucun paiement.
- L'annulation d'une commande « En attente » restitue le stock une seule fois.
- Changer l'identifiant dans l'adresse pour atteindre la commande d'un autre utilisateur est refusé.
- Un identifiant inexistant affiche la page 404 ; une liste vide affiche un message.
- La pagination, le tri, la recherche et les filtres fonctionnent côté serveur.
- La suppression demande une confirmation ; un élément lié à l'historique est archivé, pas effacé.
- Le tableau de bord affiche des chiffres cohérents avec les listes.
- Les mots de passe sont hachés, les requêtes préparées et les formulaires protégés contre le CSRF.

## 13. Gestion du code et livrables

### 13.1 Versionnement Git

- Le dépôt GitHub https://github.com/Mendrika13/Mbala est la référence partagée.
- La branche main reste fonctionnelle ; les fonctionnalités se développent dans des branches dédiées ; les commits sont courts et explicites.
- Ne pas versionner vendor/, .env, les journaux, les caches ni la base SQLite locale ; versionner composer.json, composer.lock, migrations, code, vues et documentation.

### 13.2 Livrables

- Dépôt Git avec un README expliquant l'installation et le lancement.
- Script SQL du schéma et jeu de données de démonstration.
- Maquettes de l'interface.
- Application fonctionnelle.
- Note de recherche : une réponse courte par piste, avec les sources consultées.
- Fichier de suivi d'avancement du binôme au format Markdown.

## 14. État d'avancement initial

| Élément                   | État                                                                      |
|-------------------------------|-------------------------------------------------------------------------------|
| PHP 8.4.22 et Composer 2.10.1 | Installés et opérationnels.                                                   |
| Extension pdo_sqlite          | Vérifiée avec php -m.                                                         |
| Dépôt GitHub                  | Initialisé et connecté au dépôt Mbala.                                        |
| Squelette FlightPHP           | Intégré dans le dossier Mbala ; dépendances installées avec composer install. |
| Démarrage et première route   | Page d'accueil du squelette affichée ; route « Hello Mbala ! » validée.       |
| Étapes 1 à 3 du suivi         | Terminées.                                                                    |
| Fonctionnalités métier        | À développer selon ce cahier des charges.                                     |

## 15. Points laissés ouverts et décisions à confirmer

- Correspondance entre Mbala et l'énoncé (rôles, entités) à faire valider par l'enseignant.
- Inscription ouverte à tous avec rôle « Utilisateur » par défaut, ou comptes créés uniquement par l'Administrateur.
- Catalogue consultable par les visiteurs ou réservé aux employés connectés.
- Taille et couleur portées directement par le produit, ou table de variantes si le binôme le justifie.
- Statuts définitifs des commandes et transitions autorisées.
- Coordonnées demandées pour un client et informations de livraison éventuelles.
- Choix entre session et jeton, à justifier dans la note de recherche.
- Indicateurs et graphique du tableau de bord.
- Images des produits : formats, taille, stockage.

**Fin du cahier des charges — MBALA**
