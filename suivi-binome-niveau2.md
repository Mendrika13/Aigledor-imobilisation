# Suivi d'avancement du binôme : niveau 2 

> Fichier à remplir au fil du projet et à rendre au format Markdown.
> Garder la structure telle quelle : remplacer uniquement les champs `…` et cocher les cases `[x]`.
> L'usage de l'IA est autorisé. Chaque usage se déclare dans la section « Usage de l'IA » et chaque code généré doit être compris, testé et expliqué par les deux membres.

## Identité du binôme

| Champ | Valeur |
|---|---|
| Membre 1 (user git) | Fabio (identifiant GitHub à compléter) |
| ETU 1 (numéro étudiant du membre 1) | 4309 |
| Membre 2 (user git) | Mendrika13 |
| ETU 2 (numéro étudiant du membre 2) | 4182 |
| Contexte choisi (gargote, papeterie, autre) | Application de vente de vêtements |
| Nom du projet | Mbala |
| Adresse du dépôt Git | https://github.com/Mendrika13/Mbala.git |

**Légende des statuts :** `À faire` · `En cours` · `Terminé` · `Bloqué`

---

## Prérequis : niveau 1 validé

- [x] Inscription, connexion et déconnexion fonctionnent (mot de passe haché)
- [x] Les rôles et la protection des routes fonctionnent
- [x] Les clients : liste, détail, création, modification et suppression avec confirmation
- [x] La base SQLite se recrée à partir de `schema.sql` et `seed.sql`
- [x] Le `README` permet de lancer le projet

**Points du niveau 1 encore fragiles à corriger avant de continuer :** La page d'erreur « Accès refusé » (`errors/403.twig`) n'existait pas : elle a été ajoutée avec les commandes. Le schéma s'appelle `migrations/001_schema.sql` et le jeu de données `database/seed.sql` (recréation avec `php database/init.php`).

---

## Vue d'ensemble

| # | Étape | Statut | Date de fin |
|---|---|---|---|
| 1 | Produits et catégories | À compléter (Fabio) | … |
| 2 | Commandes et lignes de commande | Terminé | 2026-12-09 |
| 3 | Tri, recherche et filtres | Terminé | 2026-12-09 |
| 4 | Formulaires complets | En cours | … |
| 5 | Suppression logique et suppression définitive | Terminé | 2026-12-11 |
| 6 | Tableau de bord | Terminé | 2026-12-11 |
| 7 | Profil et paramètres | À compléter (Fabio) | … |
| 8 | Navigation et retours à l'utilisateur | À compléter (Fabio) | … |
| 9 | Design finalisé | À compléter (Fabio) | … |
| 10 | Jalon final et démonstration | À faire | … |

---

## Étape 1 : Produits et catégories

| Fonction | Fait | Date | Réalisé par (ETU 1, ETU 2 ou les deux) |
|---|---|---|---|
| Tables `Category` et `Product` ajoutées au schéma | [ ] | … | … |
| Liste des produits avec leur catégorie | [ ] | … | … |
| Détail d'un produit | [ ] | … | … |
| Création et modification d'un produit (prix, stock, catégorie) | [ ] | … | … |
| Droits : lecture pour l'utilisateur, écriture pour le gestionnaire | [ ] | … | … |

**Choix de modélisation justifiés (clés étrangères, contraintes sur le prix et le stock) :**

Les clés étrangères relient chaque commande à un cxlient et à un utilisateur, chaque ligne à une commande et à un produit, et chaque produit à une catégorie. Elles garantissent qu’une commande ne peut pas référencer une donnée inexistante. Les règles ON DELETE RESTRICT empêchent la suppression d’un client, utilisateur, produit ou catégorie encore utilisé, tandis que ON DELETE CASCADE supprime automatiquement les lignes lorsque leur commande est supprimée définitivement. Les contraintes price >= 0, stock >= 0, quantity > 0 et subtotal >= 0 empêchent les prix négatifs, les stocks négatifs et les quantités nulles ou négatives. Enfin, le prix est copié dans order_items.unit_price afin de conserver le montant réellement payé même si le prix du produit évolue ensuite.

---

## Étape 2 : Commandes et lignes de commande

| Fonction | Fait | Date | Réalisé par (ETU 1, ETU 2 ou les deux) |
|---|---|---|---|
| Tables `Order` et `OrderLine` ajoutées au schéma | [x] | 2026-12-09 | les deux |
| Création d'une commande avec plusieurs lignes | [x] | 2026-12-09 | ETU 2 |
| Prix unitaire copié dans la ligne (`unit_price`) | [x] | 2026-12-09 | ETU 2 |
| Total de la commande recalculé à chaque modification des lignes | [x] | 2026-12-09 | ETU 2 |
| Statuts (draft, validated, delivered, cancelled) et changements de statut | [x] | 2026-12-09 | ETU 2 |
| Liste et détail d'une commande avec le client et les lignes | [x] | 2026-12-09 | ETU 2 |
| Un utilisateur ne modifie que ses propres commandes | [x] | 2026-12-09 | ETU 2 |
| Annulation d'une commande par le gestionnaire | [x] | 2026-12-09 | ETU 2 |

Remarque sur les statuts : le projet utilise des statuts en français, `en_attente` (draft), `confirmee` (validated), `preparee`, `livree` (delivered) et `annulee` (cancelled). Le changement se fait dans un seul sens, une étape à la fois (en attente → confirmée → préparée → livrée). Une commande ne peut être annulée que si elle est « en attente », et le stock est alors restitué. Les tables `Order` et `OrderLine` s'appellent `orders` et `order_items`.

**Explication en 3 lignes : comment le total d'une commande est calculé et pourquoi le prix unitaire est copié :**

Le formulaire envoie seulement le produit et la quantité de chaque ligne : le serveur relit le prix dans la table `products`, le copie dans `order_items.unit_price`, calcule chaque sous-total (prix × quantité) puis le total de la commande (somme des sous-totaux), le tout dans une transaction qui annule tout si une ligne échoue (stock insuffisant par exemple). Quand on modifie les lignes d'une commande « en attente », le stock des anciennes lignes est rendu, les nouvelles lignes sont enregistrées et le total est recalculé. Le prix est copié dans la ligne pour que l'historique de la commande ne change pas si le prix du produit est modifié plus tard (un produit déjà dans la commande garde son prix d'origine).

**Test réalisé pour vérifier la règle des droits (exemple : un utilisateur ouvre la commande d'un autre) et résultat :**

Connecté avec le compte utilisateur `employe@mbala.mg`, ouverture de `/commandes/3` (commande prise par un autre employé) : la page « Accès refusé » (403) s'affiche. Même résultat pour `/commandes/3/modifier`. La liste de l'employé ne contient que ses propres commandes, et les actions de statut, d'annulation et de suppression sont refusées au niveau de la route (réservées au gestionnaire et à l'administrateur), pas seulement masquées dans la page.

---

## Étape 3 : Tri, recherche et filtres

| Fonction | Fait | Date | Réalisé par (ETU 1, ETU 2 ou les deux) |
|---|---|---|---|
| Tri par colonne sur l'ensemble des données (côté serveur) | [x] | 2026-12-09 | les deux |
| Recherche textuelle avec délai de déclenchement | [x] | 2026-12-09 | ETU 2 (commandes) |
| Filtres (statut, date, catégorie) | [x] | 2026-12-09 | les deux (statut et date : ETU 2, catégorie : ETU 1) |
| Paramètres de tri, de recherche et de filtre conservés dans l'adresse | [x] | 2026-12-09 | les deux |
| Message clair quand aucun résultat ne correspond | [x] | 2026-12-09 | ETU 2 (commandes) |

**Explication en 3 lignes : chemin d'un filtre depuis la page jusqu'à la requête SQL :**

Le formulaire de la page `/commandes` envoie le filtre dans l'adresse (par exemple `?status=livree&date_from=2026-12-01`). `OrderController::index()` lit `$_GET`, nettoie et valide chaque valeur (statut connu, dates réelles), puis les transmet au modèle `Order`, dont la méthode `buildWhere()` ajoute une condition SQL par filtre actif avec des paramètres liés (`o.status = :status`, `o.created_at >= :date_from`). La requête avec `ORDER BY` (colonne choisie dans une liste blanche) et `LIMIT/OFFSET` ne renvoie que les 10 lignes de la page, et comme tous les paramètres restent dans l'adresse, ils survivent au rafraîchissement, au bouton « retour » et à la pagination.

**Test avec un grand nombre de lignes (nombre utilisé, temps constaté) :** 5 010 commandes dans la base (script `database/seed_big.php` avec 5 000 commandes ajoutées). Temps SQL mesurés : liste triée par total (page 1) 1,5 ms, recherche texte 2 ms, comptage avec filtre statut et dates 0,5 ms. La page reste fluide car seules 10 lignes sont chargées par page.

---

## Étape 4 : Formulaires complets

- [x] Message d'erreur affiché près du champ concerné
- [x] Saisie conservée après une erreur
- [x] Protection contre le double envoi (bouton désactivé ou jeton)
- [x] Validation côté serveur au moins aussi stricte que côté client
- [ ] Règles de validation de chaque formulaire listées dans le tableau ci-dessous

| Formulaire | Règles de validation | Message d'erreur affiché |
|---|---|---|
| Commande (création) : client | Obligatoire, identifiant entier positif d'un client existant | « Choisissez un client. » |
| Commande (création et modification) : lignes | Au moins un article | « Ajoutez au moins un article. » |
| Commande : produit d'une ligne | Produit choisi, existant, non archivé et non supprimé | « Choisissez un produit. » / « Ce produit n’est plus disponible. » |
| Commande : quantité d'une ligne | Entier supérieur ou égal à 1, et quantité totale du produit inférieure ou égale au stock disponible | « La quantité doit être un entier supérieur ou égal à 1. » / « La quantité totale dépasse le stock disponible (N). » |
| Commande : notes | 500 caractères maximum | « Les notes ne peuvent pas dépasser 500 caractères. » |
| Commande (création) : double envoi | Jeton à usage unique en session (champ caché `submission_token`) et bouton désactivé après le premier clic | « Le formulaire de commande a expiré. Rechargez la page avant de réessayer. » / « Cette commande a déjà été enregistrée. » |
| Client : nom | Obligatoire, de 2 à 150 caractères | « Le nom doit contenir entre 2 et 150 caractères. » |
| Client : téléphone | Obligatoire, de 6 à 40 caractères, format `+` facultatif puis chiffres, espaces, points, tirets ou parenthèses | « Saisissez un téléphone valide (6 à 40 caractères). » |
| Client : e-mail | Facultatif, adresse valide, 180 caractères maximum | « Saisissez une adresse e-mail valide (180 caractères maximum). » |
| Client : adresse | 255 caractères maximum | « L’adresse ne peut pas dépasser 255 caractères. » |
| Client : notes | 500 caractères maximum | « Les notes ne peuvent pas dépasser 500 caractères. » |
| Produit et catégorie (Fabio) | … | … |

---

## Étape 5 : Suppression logique et suppression définitive

- [x] Champ `deleted_at` présent sur les entités concernées
- [x] La suppression normale remplit `deleted_at` au lieu d'effacer la ligne
- [x] Les listes et les recherches ignorent les lignes supprimées
- [x] Suppression définitive réservée à l'administrateur
- [x] Règle appliquée aux données liées (blocage, cascade ou autre) documentée

**Règle choisie pour les données liées et justification :**

Commandes : la suppression logique (`deleted_at`) n'est autorisée au gestionnaire et à l'administrateur que si la commande est déjà **annulée** (« Seule une commande annulée peut être supprimée. »). Ainsi le stock a déjà été restitué à l'annulation, et les commandes livrées, qui forment l'historique des ventes et le chiffre d'affaires, ne peuvent pas disparaître. Une commande supprimée logiquement quitte les listes, les recherches, le tableau de bord et son adresse de détail, mais reste dans la page « Corbeille » réservée à l'administrateur, qui peut la restaurer ou la supprimer définitivement (uniquement si elle est déjà supprimée logiquement, en transaction). La suppression définitive d'une commande supprime aussi ses lignes (`order_items` avec `ON DELETE CASCADE`) et ne touche pas au stock. Clients : la suppression est logique (archivage), les commandes du client restent intactes (la clé étrangère `orders.customer_id` est en `RESTRICT`, donc le client n'est jamais effacé physiquement tant qu'il a des commandes). Produits : les lignes de commande gardent le nom et le prix du produit (copies), et la clé étrangère `order_items.product_id` est en `RESTRICT` ; un produit supprimé logiquement n'est plus proposé dans une nouvelle commande.

---

## Étape 6 : Tableau de bord

| Fonction | Fait | Date | Réalisé par (ETU 1, ETU 2 ou les deux) |
|---|---|---|---|
| Commandes du jour | [x] | 2026-12-11 | ETU 2 |
| Chiffre d'affaires | [x] | 2026-12-11 | ETU 2 |
| Commandes en attente | [x] | 2026-12-11 | ETU 2 |
| Choix de la période | [x] | 2026-12-11 | ETU 2 |
| Graphique d'évolution adapté à la donnée | [x] | 2026-12-11 | ETU 2 |
| Totaux identiques à ceux des listes | [x] | 2026-12-11 | ETU 2 |

**Type de graphique choisi et justification :** Diagramme en barres du chiffre d'affaires par jour. La donnée est une valeur par jour sur une période : les barres sont faciles à comparer d'un jour à l'autre et les jours sans commande restent visibles à zéro. Le graphique est un SVG construit côté serveur, sans bibliothèque externe, avec un titre et une description pour l'accessibilité et le tableau de données dans un bloc « Voir les données du graphique ». La période se choisit parmi aujourd'hui, 7 jours, 30 jours, ce mois, ou personnalisée, et elle est conservée dans l'adresse. Les totaux sont identiques à ceux de la liste car les cartes, le graphique et la liste `/commandes` utilisent la même méthode `Order::buildWhere()` ; chaque carte a un lien « Voir la liste » vers la liste filtrée équivalente, et la liste affiche une synthèse (nombre de commandes et chiffre d'affaires hors annulées).

**Requête SQL principale du tableau de bord (à coller) :**

```sql
-- Conditions communes (Order::buildWhere), identiques à celles de la liste /commandes
-- WHERE o.deleted_at IS NULL
--   [AND o.user_id = :uid]            (utilisateur simple : ses commandes seulement)
--   [AND o.status = :status]          (filtre facultatif)
--   AND o.created_at >= :date_from    ('AAAA-MM-JJ 00:00:00')
--   AND o.created_at <= :date_to      ('AAAA-MM-JJ 23:59:59')

-- Cartes : nombre de commandes, en attente, chiffre d'affaires (hors annulées), commandes du jour
SELECT
    COUNT(*) AS orders_count,
    SUM(CASE WHEN o.status = 'en_attente' THEN 1 ELSE 0 END) AS pending_count,
    SUM(CASE WHEN o.status <> 'annulee' THEN o.total_amount ELSE 0 END) AS revenue,
    SUM(CASE WHEN o.created_at >= :today_from AND o.created_at <= :today_to THEN 1 ELSE 0 END) AS today_count
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.deleted_at IS NULL AND o.created_at >= :date_from AND o.created_at <= :date_to;

-- Graphique : chiffre d'affaires par jour
SELECT date(o.created_at) AS day,
       SUM(CASE WHEN o.status <> 'annulee' THEN o.total_amount ELSE 0 END) AS revenue
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.deleted_at IS NULL AND o.created_at >= :date_from AND o.created_at <= :date_to
GROUP BY date(o.created_at)
ORDER BY day ASC;
```

---

## Étape 7 : Profil et paramètres

- [ ] Modification du nom et de l'e-mail
- [ ] Changement de mot de passe avec saisie de l'ancien
- [ ] Aucun champ « rôle » accepté dans une requête de profil
- [ ] Test réalisé pour vérifier que le rôle ne peut pas être modifié depuis le profil

**Résultat du test :** …

---

## Étape 8 : Navigation et retours à l'utilisateur

- [ ] Fil d'Ariane sur les écrans de détail et de formulaire
- [ ] Retour arrière et rafraîchissement sans perte de contexte
- [ ] Message de succès et d'erreur après chaque action
- [ ] Indicateur de chargement ou retour visuel après une action
- [ ] État « liste vide » avec consigne
- [ ] Aucune trace technique affichée à l'utilisateur
- [ ] Messages accompagnés d'un texte ou d'une icône, pas seulement de la couleur

**Écrans testés avec le bouton « retour » du navigateur et le rafraîchissement :** …

---

## Étape 9 : Design finalisé

- [ ] Charte d'une page (logo, couleur principale, couleur d'accent, ton des messages)
- [ ] Composants cohérents (trois niveaux de boutons au maximum, champs et tableaux homogènes)
- [ ] Contraste du texte vérifié avec un outil (valeur mesurée : …)
- [ ] Affichage correct sur téléphone
- [ ] Parcours « prendre une commande » testé auprès d'au moins une personne extérieure au binôme

**Remarques de la personne qui a testé et corrections apportées :**

…

---

## Étape 10 : Jalon final et démonstration

- [ ] Dépôt Git propre, avec un historique de commits lisible
- [ ] `README` à jour (installation, lancement, comptes de démonstration)
- [ ] `schema.sql` et `seed.sql` à jour
- [ ] Maquettes et charte ajoutées au dépôt
- [ ] Note de recherche complète, sources incluses

**Scénario de démonstration réalisé sans erreur :**

- [ ] S'inscrire, puis se connecter
- [ ] Créer un client avec une erreur volontaire dans le formulaire, puis la corriger
- [ ] Créer une commande de deux lignes pour ce client
- [ ] Filtrer et trier la liste des commandes, puis ouvrir le détail de l'une d'elles
- [ ] Tenter une action interdite avec un compte utilisateur et obtenir un refus clair
- [ ] Supprimer un élément avec confirmation et vérifier le comportement des données liées
- [ ] Consulter le tableau de bord et vérifier la cohérence des totaux avec les listes
- [ ] Changer son mot de passe en saisissant l'ancien

**Adresse du dernier commit : …**

---

## Usage de l'IA

Une ligne par usage significatif (génération de code, correction d'erreur, explication, idée de conception).

| Étape | Outil utilisé | Demande faite (résumée) | Vérification effectuée | Modifications apportées au résultat |
|---|---|---|---|---|
| 1 et 2 (schéma) | Claude | Ajouter `deleted_at` aux tables `categories`, `products` et `orders` et recréer la base | Script de contrôle des colonnes (`PRAGMA table_info`) : `deleted_at` présent dans les trois tables et absent de `order_items` | Modification faite à la main dans `migrations/001_schema.sql`, script de contrôle supprimé ensuite |
| 2 | Claude | Contrôleur, routes et vues de la liste et du détail des commandes, avec la règle « un utilisateur ne voit que ses commandes » | Connexion avec les 3 comptes de démonstration, test de `/commandes/3` avec l'employé | Ajout de la page `errors/403.twig` qui manquait |
| 2 | Claude | Formulaire de création de commande avec plusieurs lignes (JavaScript d'ajout et de retrait, total estimé) | Création avec 1 puis 2 produits, quantité supérieure au stock, stock avant et après | Remplacement complet de `orders/form.twig` après la disparition du choix du client |
| 2 | Claude | Changement de statut, annulation avec restitution du stock, modification des lignes avec recalcul du total | Tests avec les comptes gestionnaire et employé, stock avant et après annulation et modification | … |
| 3 | Claude | Filtre par date, tri par clic sur les colonnes, recherche avec délai, message sans résultat, script de test de volume | Test avec 5 010 commandes (script `seed_big.php`), temps mesurés, essais d'adresses invalides | Correction du nom du script (`seed_bid.php` renommé en `seed_big.php`) |
| 4, 5, 6 | Copilote (outil à préciser) | Validation des formulaires, suppression logique et définitive avec corbeille, tableau de bord | À compléter par Mendrika (résultats du plan de test manuel) | À compléter |

**Un exemple où la réponse de l'IA était fausse ou inadaptée, et la façon de le repérer :**

Une consigne ambiguë de l'IA pour adapter le formulaire de commande à la modification a fait disparaître le choix du client sur la page « Nouvelle commande ». On l'a repéré en ouvrant `/commandes/creer` dans le navigateur, où la liste des clients n'était plus affichée, puis corrigé en remplaçant le fichier `orders/form.twig` en entier par une version complète.

**Une notion comprise grâce à l'IA et expliquée ici avec les mots du binôme :**

Une transaction regroupe plusieurs écritures en base de données : soit elles réussissent toutes, soit aucune n'est gardée. Pour une commande, on écrit les lignes et on diminue le stock en même temps ; si le stock est insuffisant sur une ligne, tout est annulé (`ROLLBACK`) et on ne se retrouve jamais avec une commande à moitié enregistrée ou un stock faux.

---

## Journal de séance

Une ligne par séance de travail.

| Date | Durée | Réalisé | Reste à faire | Blocages |
|---|---|---|---|---|
| 2026-12-09 | … | Ajout de `deleted_at` au schéma, commandes (liste, détail, création avec plusieurs lignes, statuts, annulation, modification), tri, recherche et filtres, catalogue produits et profil (Fabio) | Validation des formulaires, suppression logique, tableau de bord | Erreur 500 sur la liste des commandes pendant l'ajout des filtres, corrigée |
| 2026-12-11 | … | Validation des formulaires avec erreurs près des champs et protection du double envoi, suppression logique et définitive des commandes avec corbeille, tableau de bord, tests unitaires | Plan de test complet, étape 10 (README, démonstration, bilan, note de recherche) | … |

---

## Répartition globale du travail

| Membre | Principales contributions |
|---|---|
| Membre 1 (ETU 1) | Catalogue (produits et catégories, corbeille du catalogue), profil, navigation (à compléter par Fabio) |
| Membre 2 (ETU 2) | Schéma des commandes avec `deleted_at`, commandes (liste, détail, création avec plusieurs lignes, statuts, annulation, modification des lignes, droits), tri, recherche et filtres des commandes, validation des formulaires de commande et de client, suppression logique et définitive des commandes avec corbeille, tableau de bord, tests unitaires |

---

## Bilan du binôme

**Points réussis :** Les commandes fonctionnent de bout en bout (création avec plusieurs lignes, prix copié, total recalculé, stock mis à jour dans une transaction), les droits sont vérifiés au niveau des routes, les listes sont rapides avec beaucoup de données, et les chiffres du tableau de bord correspondent à ceux de la liste grâce à une seule méthode de filtrage.

**Difficultés principales du projet :** Garder le stock et les totaux justes quand on crée, modifie ou annule une commande (transactions), éviter les conflits sur les fichiers partagés (menu, feuille de style, routes), comprendre une erreur 500 dont le message était caché, et gérer les dates en heure UTC.

**Notions apprises sur les fondamentaux du web (routes, données envoyées, accès à la base) :** Une route associe une adresse et une méthode (GET pour lire, POST pour modifier) à une action de contrôleur, protégée par un rôle ; les filtres voyagent dans l'adresse (GET) alors que les formulaires envoient leurs données dans le corps de la requête (POST) avec un jeton CSRF ; les requêtes SQL utilisent des paramètres liés et une liste blanche pour le tri ; le serveur ne fait jamais confiance au navigateur (prix, droits et validation sont revérifiés côté serveur).

**Points à reprendre avec l'enseignant :** Les dates `created_at` sont enregistrées en UTC (3 heures de moins qu'à Madagascar), ce qui décale parfois une commande d'un jour dans les filtres et le tableau de bord ; la carte « Commandes du jour » est calculée à l'intérieur de la période choisie (elle vaut 0 si la période personnalisée ne contient pas aujourd'hui) ; la recherche `LIKE '%texte%'` ne peut pas utiliser d'index.
