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
| Adresse du dépôt Git | https://github.com/Mendrika13/Mbala |

**Légende des statuts :** `À faire` · `En cours` · `Terminé` · `Bloqué`

---

## Prérequis : niveau 1 validé

- [X] Inscription, connexion et déconnexion fonctionnent (mot de passe haché)
- [X] Les rôles et la protection des routes fonctionnent
- [X] Les clients : liste, détail, création, modification et suppression avec confirmation
- [X] La base SQLite se recrée à partir de `schema.sql` et `seed.sql`
- [X] Le `README` permet de lancer le projet

**Points du niveau 1 encore fragiles à corriger avant de continuer :** Page erreur.

---

## Vue d'ensemble

| # | Étape | Statut | Date de fin |
|---|---|---|---|
| 1 | Produits et catégories | Termine | … |
| 2 | Commandes et lignes de commande | Termine | … |
| 3 | Tri, recherche et filtres | Termine | … |
| 4 | Formulaires complets | Termine | … |
| 5 | Suppression logique et suppression définitive | Termine | … |
| 6 | Tableau de bord | Termine | … |
| 7 | Profil et paramètres | Termine | … |
| 8 | Navigation et retours à l'utilisateur | À faire | … |
| 9 | Design finalisé | À faire | … |
| 10 | Jalon final et démonstration | À faire | … |

---

## Étape 1 : Produits et catégories

| Fonction | Fait | Date | Réalisé par (ETU 1, ETU 2 ou les deux) |
|---|---|---|---|
| Tables `Category` et `Product` ajoutées au schéma | [X] | 09/12/2026 | ETU 1 |
| Liste des produits avec leur catégorie | [X] | 09/12/2026 | ETU 1 |
| Détail d'un produit | [X] | 09/12/2026 | ETU 1 |
| Création et modification d'un produit (prix, stock, catégorie) | [X] | 11/12/2026 | ETU 1 |
| Droits : lecture pour l'utilisateur, écriture pour le gestionnaire | [X] | 11/12/2026 | les deux |

**Choix de modélisation justifiés (clés étrangères, contraintes sur le prix et le stock) :**

Cles etrangeres relient: commande - client - utilisateur.
commande - produit
produit - categorie

ON DELETE RESTRICT: empeche la suppression de client, utilisateur, produit, categorie encore utilise. 

ON DELETE CASCADE Suppression automatique des lignes quand commande est supprime definitivement.
…

---

## Étape 2 : Commandes et lignes de commande

| Fonction | Fait | Date | Réalisé par (ETU 1, ETU 2 ou les deux) |
|---|---|---|---|
| Tables `Order` et `OrderLine` ajoutées au schéma | [X] | 09/12/2026 | les deux |
| Création d'une commande avec plusieurs lignes | [X] | 09/12/2026 | ETU 2 |
| Prix unitaire copié dans la ligne (`unit_price`) | [X] | 09/12/2026 | ETU 2 |
| Total de la commande recalculé à chaque modification des lignes | [X] | 09/12/2026 | ETU 2 |
| Statuts (draft, validated, delivered, cancelled) et changements de statut | [X] | 09/12/2026 | ETU 2 |
| Liste et détail d'une commande avec le client et les lignes | [X] | 09/12/2026 | ETU 2 |
| Un utilisateur ne modifie que ses propres commandes | [X] | 09/12/2026 | ETU 2 |
| Annulation d'une commande par le gestionnaire | [X] | 09/12/2026 | ETU 2 |

**Explication en 3 lignes : comment le total d'une commande est calculé et pourquoi le prix unitaire est copié :**

Envoie de formulaire (produit, quantite) : Serveur lit le prix dans produit (products) le copie dans order_items.unit_price elle calcule chaque commande (si echec une ligne = annulation)
Modification commande en attente: Stock modifier, nouvelle enregistrement, recalcule prix. 

**Test réalisé pour vérifier la règle des droits (exemple : un utilisateur ouvre la commande d'un autre) et résultat :**

employes - commandes/3: Accès refusé
employes - /commandes/3/modifier: Accès refusé
Liste de l'emplye n'affiche que ses propres commandes.
Actions status refusees par rooute (seule gestionnaire) pas seulement masquees dans la page.

---

## Étape 3 : Tri, recherche et filtres

| Fonction | Fait | Date | Réalisé par (ETU 1, ETU 2 ou les deux) |
|---|---|---|---|
| Tri par colonne sur l'ensemble des données (côté serveur) | [X] | 2026-12-09 | les deux |
| Recherche textuelle avec délai de déclenchement | [X] | 2026-12-09 | ETU 2 |
| Filtres (statut, date, catégorie) | [X] | 2026-12-09 | les deux |
| Paramètres de tri, de recherche et de filtre conservés dans l'adresse | [X] | 2026-12-09 | les deux |
| Message clair quand aucun résultat ne correspond | [X] | 2026-12-09 | ETU 2 |

**Explication en 3 lignes : chemin d'un filtre depuis la page jusqu'à la requête SQL :**

commandes envoie filtre a l'adresse. 
OrderControler lit et valide. Order ajoute le requete. requete ORDER BY et LIMIT/OFFSET renvoies 10 lignes. cela suit au reload.

…

**Test avec un grand nombre de lignes (nombre utilisé, temps constaté) :** …

 Test Fictif avec 50000 commande: 
Liste triée par total (page 1)
Recherche texte « Rabe »
Comptage avec filtre statut + dates
16.7 ms
20.3 ms
9.4 ms

---

## Étape 4 : Formulaires complets

- [X] Message d'erreur affiché près du champ concerné
- [X] Saisie conservée après une erreur
- [X] Protection contre le double envoi (bouton désactivé ou jeton)
- [X] Validation côté serveur au moins aussi stricte que côté client
- [ ] Règles de validation de chaque formulaire listées dans le tableau ci-dessous

| Formulaire | Règles de validation | Message d'erreur affiché |
|---|---|---|
| Commande (creation) : client | Obligatoire, identifiant entier positif d'un client existant | « Choisissez un client. » |
| Commande (creation et modification) : lignes | Au moins un article | « Ajoutez au moins un article. » |
| Commande : produit d'une ligne | Produit choisi, existant, non archivé et non supprime | « Choisissez un produit. » / « Ce produit n’est plus disponible. » |
| Commande : quantité d'une ligne | Entier supérieur ou égal à 1, et quantité totale du produit inférieure ou égale au stock disponible | « La quantité doit être un entier supérieur ou égal à 1. » / « La quantité totale dépasse le stock disponible (N). » |
| Commande : notes | 500 caractères maximum | « Les notes ne peuvent pas dépasser 500 caractères. » |
| Commande (création) : double envoi | Jeton à usage unique en session (champ caché `submission_token`) et bouton désactivé après le premier clic | « Le formulaire de commande a expiré. Rechargez la page avant de réessayer. » / « Cette commande a déjà été enregistrée. » |
| Client : nom | Obligatoire, de 2 à 150 caractères | « Le nom doit contenir entre 2 et 150 caractères. » |
| Client : téléphone | Obligatoire, de 6 à 40 caractères, format `+` facultatif puis chiffres, espaces, points, tirets ou parenthèses | « Saisissez un téléphone valide (6 à 40 caractères). » |
| Client : e-mail | Facultatif, adresse valide, 180 caractères maximum | « Saisissez une adresse e-mail valide (180 caractères maximum). » |
| Client : adresse | 255 caractères maximum | « L’adresse ne peut pas dépasser 255 caractères. » |
| Client : notes | 500 caractères maximum | « Les notes ne peuvent pas dépasser 500 caractères. » |

---

## Étape 5 : Suppression logique et suppression définitive

- [X] Champ `deleted_at` présent sur les entités concernées
- [X] La suppression normale remplit `deleted_at` au lieu d'effacer la ligne
- [X] Les listes et les recherches ignorent les lignes supprimées
- [X] Suppression définitive réservée à l'administrateur
- [X] Règle appliquée aux données liées (blocage, cascade ou autre) documentée

**Règle choisie pour les données liées et justification :**

Commandes : la suppression logique (`deleted_at`) n'est autorisée au gestionnaire et à l'administrateur que si la commande est déjà **annulée** (« Seule une commande annulée peut être supprimée. »). Ainsi le stock a déjà été restitué à l'annulation, et les commandes livrées, qui forment l'historique des ventes et le chiffre d'affaires, ne peuvent pas disparaître. Une commande supprimée logiquement quitte les listes, les recherches, le tableau de bord et son adresse de détail, mais reste dans la page « Corbeille » réservée à l'administrateur, qui peut la restaurer ou la supprimer définitivement (uniquement si elle est déjà supprimée logiquement, en transaction). La suppression définitive d'une commande supprime aussi ses lignes (`order_items` avec `ON DELETE CASCADE`) et ne touche pas au stock. Clients : la suppression est logique (archivage), les commandes du client restent intactes (la clé étrangère `orders.customer_id` est en `RESTRICT`, donc le client n'est jamais effacé physiquement tant qu'il a des commandes). Produits : les lignes de commande gardent le nom et le prix du produit (copies), et la clé étrangère `order_items.product_id` est en `RESTRICT` ; un produit supprimé logiquement n'est plus proposé dans une nouvelle commande.

---

## Étape 6 : Tableau de bord

| Fonction | Fait | Date | Réalisé par (ETU 1, ETU 2 ou les deux) |
|---|---|---|---|
| Commandes du jour | [X] | 10/12/2026 | ETU 2 |
| Chiffre d'affaires | [X] | 10/12/2026 | ETU 2 |
| Commandes en attente | [X] | 10/12/2026 | ETU 2 |
| Choix de la période | [X] | 10/12/2026 | ETU 2 |
| Graphique d'évolution adapté à la donnée |[X] | 10/12/2026 | ETU 2 |
| Totaux identiques à ceux des listes | [X] | 10/12/2026 | ETU 2 |

**Type de graphique choisi et justification :** Diagramme en barres chiffre d'affaire journalier. Faciliter de comparaison.

**Requête SQL principale du tableau de bord (à coller) :**

```sql
periode
SELECT COUNT(*) AS commandes_periode
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.deleted_at IS NULL
  AND o.created_at >= :date_from
  AND o.created_at <= :date_to;

en attente
SELECT COUNT(*) AS commandes_en_attente
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.deleted_at IS NULL
  AND o.status = 'en_attente'
  AND o.created_at >= :date_from
  AND o.created_at <= :date_to;

chiffre
SELECT COALESCE(SUM(o.total_amount), 0) AS chiffre_affaires
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.deleted_at IS NULL
  AND o.status <> 'annulee'
  AND o.created_at >= :date_from
  AND o.created_at <= :date_to;

jour
SELECT COUNT(*) AS commandes_du_jour
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.deleted_at IS NULL
  AND o.created_at >= :today_from
  AND o.created_at <= :today_to;

SELECT
    COUNT(*) AS commandes_periode,

    SUM(
        CASE
            WHEN o.status = 'en_attente' THEN 1
            ELSE 0
        END
    ) AS commandes_en_attente,

    COALESCE(
        SUM(
            CASE
                WHEN o.status <> 'annulee' THEN o.total_amount
                ELSE 0
            END
        ),
        0
    ) AS chiffre_affaires,

    SUM(
        CASE
            WHEN o.created_at >= :today_from
             AND o.created_at <= :today_to THEN 1
            ELSE 0
        END
    ) AS commandes_du_jour

FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.deleted_at IS NULL
  AND o.created_at >= :date_from
  AND o.created_at <= :date_to;
```

---

## Étape 7 : Profil et paramètres

- [X] Modification du nom et de l'e-mail
- [X] Changement de mot de passe avec saisie de l'ancien
- [X] Aucun champ « rôle » accepté dans une requête de profil
- [X] Test réalisé pour vérifier que le rôle ne peut pas être modifié depuis le profil

**Résultat du test :** …

---

## Étape 8 : Navigation et retours à l'utilisateur

- [X] Fil d'Ariane sur les écrans de détail et de formulaire
- [X] Retour arrière et rafraîchissement sans perte de contexte
- [X] Message de succès et d'erreur après chaque action
- [X] Indicateur de chargement ou retour visuel après une action
- [X] État « liste vide » avec consigne
- [X] Aucune trace technique affichée à l'utilisateur
- [X] Messages accompagnés d'un texte ou d'une icône, pas seulement de la couleur

**Écrans testés avec le bouton « retour » du navigateur et le rafraîchissement :** …

Modification Nom email mot de passe exige l'ancien mot de passe (OK)
role inchanger meme avec role=administrateur (OK)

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

- [X] Dépôt Git propre, avec un historique de commits lisible
- [X] `README` à jour (installation, lancement, comptes de démonstration)
- [X] `schema.sql` et `seed.sql` à jour
- [X] Maquettes et charte ajoutées au dépôt
- [X] Note de recherche complète, sources incluses

**Scénario de démonstration réalisé sans erreur :**

- [X] S'inscrire, puis se connecter
- [X] Créer un client avec une erreur volontaire dans le formulaire, puis la corriger
- [X] Créer une commande de deux lignes pour ce client
- [X] Filtrer et trier la liste des commandes, puis ouvrir le détail de l'une d'elles
- [X] Tenter une action interdite avec un compte utilisateur et obtenir un refus clair
- [X] Supprimer un élément avec confirmation et vérifier le comportement des données liées
- [X] Consulter le tableau de bord et vérifier la cohérence des totaux avec les listes
- [X] Changer son mot de passe en saisissant l'ancien

**Adresse du dernier commit : …**

Commit d58f3e4

## Usage de l'IA

Une ligne par usage significatif (génération de code, correction d'erreur, explication, idée de conception).

| Étape | Outil utilisé | Demande faite (résumée) | Vérification effectuée | Modifications apportées au résultat |
|---|---|---|---|---|
| … | … | … | … | … |

**Un exemple où la réponse de l'IA était fausse ou inadaptée, et la façon de le repérer :**

…

**Une notion comprise grâce à l'IA et expliquée ici avec les mots du binôme :**

…

---

## Journal de séance

Une ligne par séance de travail.

| Date | Durée | Réalisé | Reste à faire | Blocages |
|---|---|---|---|---|
| … | … | … | … | … |

---

## Répartition globale du travail

| Membre | Principales contributions |
|---|---|
| Membre 1 (ETU 1) | … |
| Membre 2 (ETU 2) | … |

---

## Bilan du binôme

**Points réussis :** …

**Difficultés principales du projet :** …

**Notions apprises sur les fondamentaux du web (routes, données envoyées, accès à la base) :** …

**Points à reprendre avec l'enseignant :** …
