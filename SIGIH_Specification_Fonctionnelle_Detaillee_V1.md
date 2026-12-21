# SIGIH – Spécification fonctionnelle détaillée (Version 1)

Système intégré de gestion d'une industrie d'habillement.
Document source : *Cahier des charges SIGIH (version réduite, niveau B)*.
Ce document est la référence unique pour l'implémentation. Il complète le cahier des charges en fixant tous les détails (qui fait quoi, qui voit quoi, quelles données, quelles règles, quelles erreurs).

---

## 0. Règles de lecture et consignes à l'IA d'implémentation

1. **Implémenter uniquement ce qui est écrit ici.** Ne rien ajouter (pas de champ, d'écran, de statut, de rôle, de notification, de fonction « pratique » non décrits). La liste des éléments explicitement exclus est en section 11.2.
2. **Ne jamais deviner.** Si un point n'est pas couvert, ne pas inventer une règle : appliquer la règle la plus restrictive (refuser l'action) et le signaler dans un fichier `QUESTIONS.md` à la racine du projet.
3. **Les droits sont appliqués côté serveur** (API). L'interface masque les éléments non autorisés, mais ne constitue jamais la protection.
4. **Vocabulaire des droits :**
   - « **Lecture** » = peut consulter (liste et détail), ne peut rien créer, modifier, supprimer ni déclencher.
   - « **Écriture** » = peut créer, modifier et déclencher les actions décrites pour la ressource.
   - « **Aucun accès** » = l'API répond 403 et l'écran/menu n'existe pas pour ce rôle.
5. **Termes normatifs :** « doit » = obligatoire ; « peut » = autorisé mais pas obligatoire ; « ne peut pas » = interdit (l'API refuse).
6. **Codes de traçabilité :** `EFx.y` = exigence fonctionnelle, `RGn` = règle de gestion du cahier des charges. Chaque spécification de la section 6 les cite.
7. **Pile technique imposée :** backend Django + Django REST Framework, base PostgreSQL, authentification JWT (SimpleJWT), frontend Next.js + Tailwind CSS, PDF via WeasyPrint ou ReportLab. Une application Django par module (M1 à M5), plus une application de tableau de bord.
8. **Langue :** interface, messages d'erreur et PDF en **français**. Noms des champs, des routes et des valeurs d'énumération : français, sans accents, en `snake_case` (champs, routes) et `MAJUSCULES_AVEC_UNDERSCORE` (valeurs d'énumération).

---

## 1. Périmètre

### 1.1 Flux métier unique couvert

Modèle → nomenclature → stock de matières → ordre de fabrication → produit fini en stock → commande client → livraison → facture → paiement.

### 1.2 Modules

| Code | Module | Contenu |
|---|---|---|
| M1 | Administration et sécurité | Utilisateurs, 4 rôles prédéfinis, authentification, droits |
| M2 | Produits et nomenclatures | Modèles, variantes (taille, couleur), nomenclatures |
| M3 | Gestion des stocks | Articles, mouvements de stock, seuil d'alerte |
| M4 | Production | Ordres de fabrication, besoins en matières, consommations, entrée des produits finis |
| M5 | Ventes et facturation | Clients, commandes, livraison, factures, paiements |
| — | Tableau de bord (écran transversal) | Indicateurs par domaine |

---

## 2. Acteurs

### 2.1 Acteurs utilisateurs du système (4 rôles)

Un utilisateur possède **un seul rôle**, attribué à la création du compte et **jamais modifiable** ensuite (RG2).

| Code du rôle (valeur) | Libellé affiché | Abréviation dans ce document | Responsabilités |
|---|---|---|---|
| `ADMINISTRATEUR` | Administrateur | **ADM** | Crée les comptes, les active ou les désactive. N'a aucun accès aux données métier. |
| `DIRECTION_GERANT` | Direction / Gérant | **DIR** | Consulte (lecture seule) toutes les données métier et le tableau de bord complet. Ne modifie rien. |
| `RESPONSABLE_PRODUCTION_STOCK` | Responsable production et stock | **RPS** | Gère modèles, variantes, nomenclatures, articles, stocks, ordres de fabrication, consommations. |
| `COMMERCIAL_COMPTABLE` | Commercial / Comptable | **CC** | Gère clients, commandes, livraisons, factures, paiements. Consulte le catalogue des modèles et le stock de produits finis. |

### 2.2 Acteurs non-utilisateurs (ne se connectent pas)

| Acteur | Traitement dans le système |
|---|---|
| **Client** | Pas un utilisateur : c'est une donnée (entité `Client`) saisie par CC. Aucun portail client. |
| **Système** | Acteur « automatique » : calculs, génération des références, mises à jour de stock déclenchées par une action d'un utilisateur, détermination des statuts. Il n'agit jamais seul (pas de tâche planifiée en V1). |
| **Équipe de développement (MOE)** | Hors système. Crée le premier compte administrateur (section 9.3) et modifie les paramètres de configuration (section 9.2). |

---

## 3. Matrice des droits

Légende : « — » = aucun accès. Une cellule « Lecture » ou « Écriture » est définie au point 0.4.

| Ressource / fonction | ADM | DIR | RPS | CC |
|---|---|---|---|---|
| **Comptes utilisateurs** (liste, créer, activer/désactiver) | Écriture | — | — | — |
| **Changer son propre mot de passe** | Oui | Oui | Oui | Oui |
| **Modèles et variantes** | — | Lecture | Écriture | Lecture |
| **Nomenclatures** | — | Lecture | Écriture | — |
| **Articles de stock** | — | Lecture (tous) | Écriture | Lecture, **produits finis uniquement**, champs limités (3.1) |
| **Mouvements de stock** (historique) | — | Lecture | Lecture | — |
| **Entrées de matières et ajustements de stock** | — | — | Écriture | — |
| **Ordres de fabrication** (besoins, consommations, écarts) | — | Lecture | Écriture | — |
| **Clients** | — | Lecture | — | Écriture |
| **Commandes clients** | — | Lecture | — | Écriture |
| **Factures** (PDF inclus) | — | Lecture | — | Écriture |
| **Paiements** | — | Lecture | — | Écriture |
| **Tableau de bord** | — (aucun) | Blocs « Stock et production » **et** « Ventes » | Bloc « Stock et production » | Bloc « Ventes » |

### 3.1 Précisions

- **CC et articles :** CC voit uniquement les articles de type `PRODUIT_FINI`, avec les champs `reference`, `designation`, `unite_stock`, `quantite_en_stock`. CC ne voit ni `seuil_alerte`, ni l'état d'alerte, ni les mouvements, ni les articles `MATIERE_PREMIERE`.
- **CC et modèles :** CC voit les modèles et leurs variantes, y compris la quantité en stock de chaque variante, mais **pas** la nomenclature.
- **DIR :** lecture seule partout. Toute route d'écriture appelée par DIR répond 403.
- **ADM :** aucune route métier (M2 à M5, tableau de bord) n'est accessible. ADM ne peut ni modifier ni consulter les mots de passe.
- **Compte désactivé :** ne peut plus s'authentifier (RG1) ; ses jetons existants sont refusés dès la requête suivante.
- **Mot de passe à changer :** tant que `changement_mdp_obligatoire = true`, toute route sauf `auth/me`, `auth/logout` et `auth/changer-mot-de-passe` répond 403 avec le code `MOT_DE_PASSE_A_CHANGER`.

### 3.2 Menus de navigation par rôle

| Rôle | Entrées de menu (dans cet ordre) |
|---|---|
| ADM | Utilisateurs |
| DIR | Tableau de bord, Modèles, Articles, Mouvements de stock, Ordres de fabrication, Clients, Commandes, Factures |
| RPS | Tableau de bord, Modèles, Articles, Mouvements de stock, Ordres de fabrication |
| CC | Tableau de bord, Modèles, Articles (produits finis), Clients, Commandes, Factures |

Tous les rôles ont aussi « Changer mon mot de passe » et « Déconnexion ». Page d'accueil après connexion : ADM → `/utilisateurs` ; les autres → `/tableau-de-bord`.

---

## 4. Modèle de données

### 4.1 Conventions de types

| Type | Définition |
|---|---|
| UUID | Identifiant unique généré par le système, jamais saisi. |
| Texte(n) | Chaîne d'au plus n caractères ; les espaces en début/fin sont supprimés ; une chaîne vide est considérée comme absente. |
| Entier | Nombre entier. |
| Quantité | Décimal(14,3) (3 décimales). |
| Montant | Entier positif ou nul, exprimé en **FCFA (XAF)**, sans décimales. |
| Date / DateHeure | ISO 8601. Stockage en UTC. Affichage dans le fuseau **Africa/Douala (UTC+1)**. « Aujourd'hui » = la date dans ce fuseau. |
| Booléen | `true` / `false`. |

Affichage : montants avec espace comme séparateur de milliers (ex. `1 250 000 FCFA`) ; quantités sans zéros inutiles à droite (ex. `144`, `1,8`).

### 4.2 Références générées par le système

Toutes les références sont **générées automatiquement**, uniques, immuables, jamais réutilisées, même après désactivation ou annulation. Génération atomique (verrou) pour éviter les doublons.

| Entité | Format | Exemple |
|---|---|---|
| Modèle | `MOD-` + numéro à 4 chiffres | `MOD-0001` |
| Variante | référence du modèle + `-V` + numéro à 2 chiffres par modèle (01, 02, …) | `MOD-0001-V01` |
| Article matière première | `MAT-` + numéro à 4 chiffres | `MAT-0001` |
| Article produit fini | = référence de la variante | `MOD-0001-V01` |
| Client | `CLI-` + numéro à 4 chiffres | `CLI-0001` |
| Ordre de fabrication | `OF-` + année + `-` + numéro à 4 chiffres | `OF-2027-0001` |
| Commande client | `CMD-` + année + `-` + numéro à 4 chiffres | `CMD-2027-0001` |
| Facture | `FAC-` + année + `-` + numéro à 4 chiffres | `FAC-2027-0001` |
| Paiement | `PAI-` + année + `-` + numéro à 4 chiffres | `PAI-2027-0001` |

Les numéros sont séquentiels sans trou voulu ; pour OF, CMD, FAC, PAI, la séquence repart à 0001 chaque 1er janvier. Si un numéro dépasse 9999, la largeur augmente.

### 4.3 Énumérations

| Énumération | Valeurs |
|---|---|
| `Role` | `ADMINISTRATEUR`, `DIRECTION_GERANT`, `RESPONSABLE_PRODUCTION_STOCK`, `COMMERCIAL_COMPTABLE` |
| `TypeArticle` | `MATIERE_PREMIERE`, `PRODUIT_FINI` |
| `TypeMouvementStock` | `ENTREE_MANUELLE`, `ENTREE_PRODUCTION`, `SORTIE_PRODUCTION`, `SORTIE_VENTE`, `AJUSTEMENT_POSITIF`, `AJUSTEMENT_NEGATIF` |
| `OrigineMouvement` | `ORDRE_FABRICATION`, `COMMANDE_CLIENT`, `MANUEL` |
| `StatutOrdreFabrication` | `PLANIFIE`, `EN_COURS`, `TERMINE`, `ANNULE` |
| `StatutCommandeClient` | `BROUILLON`, `CONFIRMEE`, `LIVREE`, `ANNULEE` |
| `StatutFacture` | `EMISE`, `PARTIELLEMENT_PAYEE`, `PAYEE`, `ANNULEE` |
| `ModePaiement` | `ESPECES`, `VIREMENT`, `CHEQUE`, `MOBILE_MONEY`, `AUTRE` |
| `StatutPaiement` | `ENREGISTRE`, `ANNULE` |

### 4.4 Entités

Dans les tableaux : « Oblig. » = Oui si le champ est obligatoire ; « Modif. » indique qui et quand peut le modifier après création.

#### 4.4.1 Utilisateur (M1)

| Champ | Type | Oblig. | Contraintes / Remarques |
|---|---|---|---|
| `id` | UUID | auto | |
| `identifiant` | Texte(50) | Oui | Unique (insensible à la casse), 3 à 50 caractères parmi `a-z 0-9 . _ -`. Stocké en minuscules. Sert à la connexion. Jamais réutilisable, même si le compte est désactivé. Non modifiable. |
| `nom` | Texte(100) | Oui | Non modifiable. |
| `prenom` | Texte(100) | Oui | Non modifiable. |
| `email` | Texte(150) | Non | Format e-mail valide si renseigné. Informatif. Non modifiable. |
| `telephone` | Texte(20) | Non | Informatif. Non modifiable. |
| `mot_de_passe_hash` | — | auto | Haché (hachage Django). Jamais renvoyé par l'API. |
| `role` | Role | Oui | Non modifiable. |
| `actif` | Booléen | auto | `true` à la création. Modifiable par ADM uniquement (activer/désactiver). |
| `changement_mdp_obligatoire` | Booléen | auto | `true` à la création ; passe à `false` au premier changement de mot de passe réussi. |
| `date_creation` | DateHeure | auto | |
| `date_derniere_connexion` | DateHeure | auto | `null` tant que jamais connecté. |

#### 4.4.2 Modèle (M2)

| Champ | Type | Oblig. | Contraintes / Remarques |
|---|---|---|---|
| `id` | UUID | auto | |
| `reference` | Texte | auto | Voir 4.2. |
| `nom` | Texte(150) | Oui | Unique (insensible à la casse). Modifiable par RPS. |
| `description` | Texte(1000) | Non | Modifiable par RPS. |
| `actif` | Booléen | auto | `true` à la création. |
| `date_creation`, `date_modification` | DateHeure | auto | |

#### 4.4.3 VarianteModele (M2)

| Champ | Type | Oblig. | Contraintes / Remarques |
|---|---|---|---|
| `id` | UUID | auto | |
| `modele` | réf. Modèle | Oui | Non modifiable. |
| `taille` | Texte(20) | Oui | Texte libre. |
| `couleur` | Texte(30) | Oui | Texte libre. |
| `reference_variante` | Texte | auto | Voir 4.2. |

Contrainte d'unicité : couple (`modele`, `taille`, `couleur`), insensible à la casse.
Chaque variante possède **exactement un** article de stock de type `PRODUIT_FINI`, créé automatiquement avec elle (voir 4.4.5).

#### 4.4.4 Nomenclature et LigneNomenclature (M2)

`Nomenclature` : une et une seule par modèle, créée automatiquement (vide) avec le modèle. Champs : `id`, `modele`, `date_creation`, `date_modification`.

`LigneNomenclature` :

| Champ | Type | Oblig. | Contraintes |
|---|---|---|---|
| `id` | UUID | auto | |
| `nomenclature` | réf. | Oui | |
| `article` | réf. ArticleStock | Oui | Doit être de type `MATIERE_PREMIERE` et actif au moment de l'ajout. |
| `quantite_necessaire` | Quantité | Oui | Strictement > 0. Exprimée dans l'unité de l'article, **pour une (1) pièce**, quelle que soit la variante (la nomenclature est commune à toutes les variantes du modèle). |

Unicité : couple (`nomenclature`, `article`).

#### 4.4.5 ArticleStock (M3)

| Champ | Type | Oblig. | Contraintes / Remarques |
|---|---|---|---|
| `id` | UUID | auto | |
| `reference` | Texte | auto | Voir 4.2. |
| `designation` | Texte(150) | Oui | Pour un produit fini, générée : `<nom du modèle> - <taille> - <couleur>`, non modifiable manuellement. |
| `type_article` | TypeArticle | Oui | Non modifiable. Un article saisi manuellement est toujours `MATIERE_PREMIERE`. Un `PRODUIT_FINI` n'est créé que par la création d'une variante. |
| `unite_stock` | Texte | Oui | Valeur de la liste fermée des unités (9.2). Toujours `pièce` pour un produit fini. Modifiable seulement s'il n'existe aucun mouvement pour l'article. |
| `quantite_en_stock` | Quantité | auto | ≥ 0 en permanence (RG7). **Modifiée uniquement par un mouvement de stock** (jamais en écriture directe). Initiale : 0. |
| `seuil_alerte` | Quantité | Oui | ≥ 0. Défaut 0 (= pas d'alerte). Modifiable par RPS. |
| `variante` | réf. Variante | Non | Renseigné uniquement pour un `PRODUIT_FINI` (relation 1-1). |
| `actif` | Booléen | auto | Pertinent uniquement pour `MATIERE_PREMIERE` (`true` à la création). Pour un `PRODUIT_FINI`, toujours `true` ; la disponibilité à la vente/fabrication dépend de l'état du modèle. |
| `date_creation` | DateHeure | auto | |

**Calcul « en alerte » :** un article est *en alerte* si `seuil_alerte > 0` **et** `quantite_en_stock <= seuil_alerte` (RG9).

#### 4.4.6 MouvementStock (M3)

Entité **immuable** : jamais modifiée ni supprimée, y compris par erreur.

| Champ | Type | Oblig. | Contraintes |
|---|---|---|---|
| `id` | UUID | auto | |
| `article` | réf. | Oui | |
| `type_mouvement` | TypeMouvementStock | Oui | |
| `quantite` | Quantité | Oui | Strictement > 0 (toujours positive ; le sens vient du type). |
| `quantite_avant`, `quantite_apres` | Quantité | auto | Stock de l'article avant et après le mouvement. |
| `date_mouvement` | DateHeure | auto | Horodatage serveur (RG8). |
| `utilisateur` | réf. Utilisateur | auto | Utilisateur qui a déclenché l'action (RG8). |
| `motif` | Texte(255) | selon type | Obligatoire (3 à 255 caractères) pour `AJUSTEMENT_POSITIF` / `AJUSTEMENT_NEGATIF` ; facultatif pour `ENTREE_MANUELLE` ; généré automatiquement pour les autres types (ex. « Consommation OF-2027-0001 »). |
| `origine` | OrigineMouvement | auto | `MANUEL` pour entrée manuelle et ajustement ; `ORDRE_FABRICATION` pour `SORTIE_PRODUCTION` et `ENTREE_PRODUCTION` ; `COMMANDE_CLIENT` pour `SORTIE_VENTE` (RG8). |
| `origine_id`, `origine_reference` | UUID, Texte | auto | Identifiant et référence du document d'origine ; `null` si `MANUEL`. |

Sens : `ENTREE_*` et `AJUSTEMENT_POSITIF` **augmentent** le stock ; `SORTIE_*` et `AJUSTEMENT_NEGATIF` **diminuent** le stock.

#### 4.4.7 OrdreFabrication, LigneOrdreFabrication, ConsommationMatiere (M4)

`OrdreFabrication` :

| Champ | Type | Oblig. | Contraintes |
|---|---|---|---|
| `id` | UUID | auto | |
| `reference` | Texte | auto | |
| `modele` | réf. Modèle | Oui | Non modifiable après création. |
| `date_creation` | DateHeure | auto | |
| `date_echeance` | Date | Oui | ≥ aujourd'hui à la création et à toute modification. |
| `statut` | StatutOrdreFabrication | auto | `PLANIFIE` à la création. |
| `observation` | Texte(500) | Non | |
| `cree_par` | réf. Utilisateur | auto | |
| `date_lancement`, `date_cloture` | DateHeure | auto | `null` tant que non applicable. |

`LigneOrdreFabrication` :

| Champ | Type | Oblig. | Contraintes |
|---|---|---|---|
| `id` | UUID | auto | |
| `ordre` | réf. | Oui | |
| `variante` | réf. Variante | Oui | Doit appartenir au modèle de l'ordre. |
| `quantite_prevue` | Entier | Oui | ≥ 1 (nombre de pièces). |
| `quantite_produite` | Entier | auto | `null` jusqu'à la clôture ; saisi à la clôture (≥ 0). |

Unicité : couple (`ordre`, `variante`). Un ordre possède au moins 1 ligne.

`ConsommationMatiere` (une ligne par matière nécessaire, créée **au lancement**) :

| Champ | Type | Contraintes |
|---|---|---|
| `id` | UUID | auto |
| `ordre` | réf. | |
| `article` | réf. ArticleStock | Matière première. Unicité (`ordre`, `article`). |
| `quantite_prevue` | Quantité | Calculée au lancement et figée (copie du besoin à cet instant). |
| `quantite_reelle` | Quantité | Cumul des consommations déclarées. Initiale 0. |

#### 4.4.8 Client (M5)

| Champ | Type | Oblig. | Contraintes |
|---|---|---|---|
| `id` | UUID | auto | |
| `reference` | Texte | auto | |
| `nom` | Texte(100) | Oui | Nom du client (personne) ou nom du contact. |
| `prenom` | Texte(100) | Non | |
| `raison_sociale` | Texte(150) | Non | |
| `telephone` | Texte(20) | Oui | |
| `email` | Texte(150) | Non | Format e-mail valide si renseigné. |
| `adresse` | Texte(255) | Oui | |
| `actif` | Booléen | auto | `true` à la création. |
| `date_creation` | DateHeure | auto | |

#### 4.4.9 CommandeClient et LigneCommandeClient (M5)

`CommandeClient` :

| Champ | Type | Oblig. | Contraintes |
|---|---|---|---|
| `id` | UUID | auto | |
| `reference` | Texte | auto | |
| `client` | réf. Client | Oui | Client actif. Modifiable seulement en `BROUILLON`. |
| `date_commande` | DateHeure | auto | |
| `date_livraison_prevue` | Date | Oui | ≥ date de la commande. |
| `adresse_livraison` | Texte(255) | Oui | Préremplie avec l'adresse du client, modifiable en `BROUILLON`. |
| `montant_total_ht` | Montant | auto | = somme des `montant_ligne_ht`. Recalculé à chaque modification de ligne. |
| `statut` | StatutCommandeClient | auto | `BROUILLON` à la création. |
| `observation` | Texte(500) | Non | |
| `date_livraison_reelle` | Date | auto | `null` tant que non livrée. |
| `cree_par` | réf. Utilisateur | auto | |

`LigneCommandeClient` :

| Champ | Type | Oblig. | Contraintes |
|---|---|---|---|
| `id` | UUID | auto | |
| `commande` | réf. | Oui | |
| `variante` | réf. Variante | Oui | Variante d'un modèle actif. |
| `quantite_commandee` | Entier | Oui | ≥ 1. |
| `prix_unitaire_ht` | Montant | Oui | > 0, **hors taxe**, saisi manuellement (aucun prix par défaut n'existe). |
| `montant_ligne_ht` | Montant | auto | = `quantite_commandee × prix_unitaire_ht`. |

Unicité : couple (`commande`, `variante`). Une commande possède au moins 1 ligne.

#### 4.4.10 Facture (M5)

| Champ | Type | Oblig. | Contraintes |
|---|---|---|---|
| `id` | UUID | auto | |
| `reference` | Texte | auto | |
| `commande` | réf. | Oui | Commande au statut `LIVREE`. |
| `date_emission` | Date | auto | Aujourd'hui. |
| `date_echeance` | Date | Oui | ≥ `date_emission`. Défaut : `date_emission` + délai de paiement (9.2). |
| `montant_ht` | Montant | auto | = `montant_total_ht` de la commande. |
| `taux_tva` | Décimal(5,2) | auto | Copie du paramètre TVA au moment de l'émission (figé). |
| `montant_tva`, `montant_ttc` | Montant | auto | Formules en 5.2. |
| `montant_paye` | Montant | auto | Somme des paiements `ENREGISTRE`. |
| `statut` | StatutFacture | auto | `EMISE` à l'émission. |
| `emise_par` | réf. Utilisateur | auto | |

**Solde restant** = `montant_ttc − montant_paye` (calculé, non stocké obligatoirement).
Une facture n'a **pas de lignes propres** : son détail est celui de la commande. Elle est **immuable** dès l'émission (RG14) : aucun champ n'est modifiable ; seul l'état change par annulation ou par paiement.

#### 4.4.11 Paiement (M5)

| Champ | Type | Oblig. | Contraintes |
|---|---|---|---|
| `id` | UUID | auto | |
| `reference` | Texte | auto | |
| `facture` | réf. | Oui | |
| `date_paiement` | Date | Oui | ≤ aujourd'hui et ≥ `date_emission` de la facture. |
| `montant` | Montant | Oui | > 0 et ≤ solde restant de la facture au moment de l'enregistrement (RG15). |
| `mode_paiement` | ModePaiement | Oui | |
| `reference_transaction` | Texte(100) | Non | |
| `observation` | Texte(255) | Non | |
| `statut` | StatutPaiement | auto | `ENREGISTRE` à la création. |
| `enregistre_par` | réf. Utilisateur | auto | |
| `date_enregistrement` | DateHeure | auto | |

Un paiement n'est **jamais modifié** : en cas d'erreur, il est annulé puis ressaisi.

---

## 5. Calculs et cycles de vie

### 5.1 Calculs de production et de stock

- **Besoin en matière** pour un ordre de fabrication et une matière *m* :
  `besoin(m) = Σ sur les lignes de l'ordre ( quantite_prevue de la ligne × quantite_necessaire de m dans la nomenclature du modèle )`.
  Les matières sans ligne de nomenclature ne sont pas concernées.
- **Disponible(m)** = `quantite_en_stock` de l'article *m* (aucune réservation n'existe).
- **Manquant(m)** = `max(0, besoin(m) − disponible(m))`.
- **Écart de consommation(m)** = `quantite_reelle − quantite_prevue` ; positif = surconsommation.
  **Écart en %** = `écart / quantite_prevue × 100`, arrondi à 1 décimale (la quantité prévue est toujours > 0).

### 5.2 Calculs financiers

- `montant_ligne_ht = quantite_commandee × prix_unitaire_ht`.
- `montant_total_ht (commande) = Σ montant_ligne_ht`.
- `montant_tva = arrondi_demi_superieur( montant_ht × taux_tva / 100 )` (arrondi à l'entier de FCFA le plus proche, 0,5 arrondi vers le haut). **Un seul arrondi, calculé sur le total**, pas ligne par ligne.
- `montant_ttc = montant_ht + montant_tva`.
- **Statut de la facture** après chaque enregistrement ou annulation de paiement (si la facture n'est pas `ANNULEE`) : soit `P = Σ montants des paiements ENREGISTRE` :
  - `P = 0` → `EMISE` ;
  - `0 < P < montant_ttc` → `PARTIELLEMENT_PAYEE` ;
  - `P = montant_ttc` → `PAYEE`.
- **Facture « en retard » (affichage uniquement, pas un statut)** : statut `EMISE` ou `PARTIELLEMENT_PAYEE` et `date_echeance < aujourd'hui`.

### 5.3 Cycle de vie : ordre de fabrication

| De | Vers | Action | Qui | Conditions |
|---|---|---|---|---|
| (création) | `PLANIFIE` | EF4.1 | RPS | Voir EF4.1 |
| `PLANIFIE` | `EN_COURS` | EF4.3 Lancer | RPS | Matières disponibles (RG10) |
| `PLANIFIE` | `ANNULE` | EF4.6 Annuler | RPS | — |
| `EN_COURS` | `TERMINE` | EF4.5 Clôturer | RPS | Voir EF4.5 |

Aucune autre transition n'existe. `TERMINE` et `ANNULE` sont des états finaux, sans modification possible (RG11). Un ordre `EN_COURS` ne peut pas être annulé.

### 5.4 Cycle de vie : commande client

| De | Vers | Action | Qui | Conditions |
|---|---|---|---|---|
| (création) | `BROUILLON` | EF5.2 | CC | |
| `BROUILLON` | `CONFIRMEE` | EF5.3 Confirmer | CC | Stock suffisant (RG12) |
| `BROUILLON` | `ANNULEE` | EF5.8 | CC | |
| `CONFIRMEE` | `LIVREE` | EF5.4 Livrer | CC | Stock suffisant (RG12) ; livraison totale (RG13) |
| `CONFIRMEE` | `ANNULEE` | EF5.8 | CC | |

`LIVREE` et `ANNULEE` sont finaux. Une commande `LIVREE` ne peut pas être annulée.

### 5.5 Cycle de vie : facture

| De | Vers | Déclencheur | Qui |
|---|---|---|---|
| (émission) | `EMISE` | EF5.5 | CC |
| `EMISE` | `PARTIELLEMENT_PAYEE` / `PAYEE` | Enregistrement d'un paiement (5.2) | CC |
| `PARTIELLEMENT_PAYEE` | `PAYEE` / `EMISE` | Enregistrement / annulation d'un paiement (5.2) | CC |
| `PAYEE` | `PARTIELLEMENT_PAYEE` / `EMISE` | Annulation d'un paiement (5.2) | CC |
| `EMISE` | `ANNULEE` | EF5.5 (annulation de facture) | CC |

`ANNULEE` est final. L'annulation d'une facture est possible **uniquement** si le statut est `EMISE` (donc si aucun paiement `ENREGISTRE` n'existe) (RG14).

### 5.6 Cycle de vie : paiement

`ENREGISTRE` → `ANNULE` (par CC, EF5.6). `ANNULE` est final.

---

## 6. Spécifications fonctionnelles détaillées

Gabarit commun à chaque exigence : **Priorité**, **Peut agir**, **Lecture seule**, **Aucun accès**, **Préconditions**, **Données saisies**, **Traitement**, **Résultat**, **Erreurs**, **Règles liées**.
Les messages d'erreur sont donnés entre guillemets et sont affichés tels quels. Codes HTTP : 400 données invalides ; 401 non authentifié ; 403 droit refusé ; 404 introuvable ; 409 règle de gestion violée.
Les opérations qui modifient plusieurs données (stock, statuts, totaux) s'exécutent dans **une seule transaction atomique** : tout réussit ou rien n'est enregistré (ENF3).

### Module M1 – Administration et sécurité

#### EF1.1 — Authentifier un utilisateur (H)

- **Peut agir :** toute personne disposant d'un compte actif (route publique).
- **Données saisies :** `identifiant`, `mot_de_passe`.
- **Traitement :**
  1. Rechercher l'utilisateur par `identifiant` (insensible à la casse).
  2. Si introuvable ou mot de passe incorrect → refus.
  3. Si le compte est inactif → refus (RG1).
  4. Sinon : générer la session (jetons JWT), mettre à jour `date_derniere_connexion`.
- **Résultat :** jetons + `{id, identifiant, nom, prenom, role, changement_mdp_obligatoire}`. Si `changement_mdp_obligatoire = true`, l'interface redirige vers `/mot-de-passe` et ne propose rien d'autre.
- **Session :** elle expire après **30 minutes sans activité** ; l'utilisateur est renvoyé vers `/connexion`. Le mécanisme exact (durée de vie du jeton d'accès, rafraîchissement) est laissé à l'implémentation tant que ce comportement est respecté. La déconnexion invalide le jeton de rafraîchissement.
- **Erreurs :** 401 « Identifiant ou mot de passe incorrect. » ; 403 « Ce compte est désactivé. Contactez l'administrateur. ». Aucun verrouillage après tentatives échouées n'est prévu.
- **Règles :** RG1, RG3.

#### EF1.2 — Créer un compte, l'activer ou le désactiver, attribuer un rôle (H)

- **Peut agir :** ADM uniquement. **Lecture seule :** aucun autre rôle. **Aucun accès :** DIR, RPS, CC.
- **Création — données saisies :** `identifiant`, `nom`, `prenom`, `email` (opt.), `telephone` (opt.), `role` (parmi les 4 valeurs), `mot_de_passe_initial` (au moins 8 caractères).
- **Création — traitement :** vérifier l'unicité de l'identifiant ; créer le compte avec `actif = true`, `changement_mdp_obligatoire = true`.
- **Création — erreurs :** 400 « Cet identifiant est déjà utilisé. » ; 400 « Le mot de passe doit contenir au moins 8 caractères. »
- **Après création :** ADM ne peut **rien modifier** d'autre que l'état actif/inactif (RG2) : ni nom, ni rôle, ni mot de passe. Il n'existe **aucune réinitialisation ni récupération de mot de passe**. En cas de mot de passe perdu : désactiver le compte, puis créer un nouveau compte avec un **nouvel** identifiant.
- **Désactiver / activer :** bouton avec confirmation. Un compte désactivé ne peut plus se connecter, son historique reste visible (documents, mouvements) (RG1). Réactivation possible.
- **Interdits :** 409 « Vous ne pouvez pas désactiver votre propre compte. » ; 409 « Il doit rester au moins un administrateur actif. » (désactiver le dernier ADM actif). Aucune suppression de compte.
- **Liste :** colonnes identifiant, nom, prénom, rôle, actif, dernière connexion ; recherche texte (identifiant, nom, prénom) ; filtres rôle et actif.
- **Règles :** RG1, RG2.

#### EF1.3 — Restreindre chaque fonction selon le rôle (H)

- **Peut agir :** le système, à chaque requête.
- **Traitement :** vérifier le rôle de l'utilisateur authentifié par rapport à la matrice (section 3) ; appliquer la restriction de champs de CC (3.1) ; refuser si l'utilisateur est inactif ou doit changer son mot de passe.
- **Résultat :** accès autorisé ou 403 « Vous n'avez pas le droit d'effectuer cette action. ». Le menu (3.2) n'affiche que les entrées permises.
- **Règles :** RG2.

#### EF1.4 — Changer son mot de passe (M)

- **Peut agir :** tout utilisateur connecté, uniquement pour **son propre** compte.
- **Données saisies :** `ancien_mot_de_passe`, `nouveau_mot_de_passe`, `confirmation`.
- **Traitement :** vérifier l'ancien mot de passe ; le nouveau a au moins 8 caractères, est différent de l'ancien et égal à la confirmation ; enregistrer le haché ; mettre `changement_mdp_obligatoire = false`.
- **Obligatoire** à la première connexion (l'interface bloque tout autre écran) ; **facultatif** ensuite à tout moment.
- **Erreurs :** 400 « L'ancien mot de passe est incorrect. » ; 400 « Le nouveau mot de passe doit contenir au moins 8 caractères. » ; 400 « Le nouveau mot de passe doit être différent de l'ancien. » ; 400 « La confirmation ne correspond pas. »
- **Règles :** RG3.

### Module M2 – Produits et nomenclatures

#### EF2.1 — Créer, modifier, désactiver un modèle (H)

- **Peut agir :** RPS. **Lecture seule :** DIR, CC. **Aucun accès :** ADM.
- **Création — données saisies :** `nom`, `description` (opt.). Le système génère la référence, crée la nomenclature vide, `actif = true`.
- **Modification :** `nom`, `description`.
- **Désactiver :** possible à tout moment, avec confirmation. Effets : le modèle ne peut plus être choisi pour un **nouvel** ordre de fabrication ni pour une **nouvelle** ligne de commande ; les documents existants ne sont pas touchés ; le stock reste consultable. **Réactiver :** possible.
- **Suppression :** il n'existe **aucune suppression** de modèle (RG5).
- **Erreurs :** 400 « Un modèle portant ce nom existe déjà. »
- **Règles :** RG5.

#### EF2.2 — Gérer les variantes d'un modèle (H)

- **Peut agir :** RPS. **Lecture seule :** DIR, CC.
- **Création — données saisies :** `taille`, `couleur`. Le système génère `reference_variante` et crée l'article produit fini associé (`designation` générée, `unite_stock = pièce`, `quantite_en_stock = 0`, `seuil_alerte = 0`) (RG6).
- **Modification (`taille`, `couleur`) et suppression :** autorisées **seulement si la variante n'a jamais été utilisée**, c'est-à-dire : aucune ligne d'ordre de fabrication, aucune ligne de commande, aucun mouvement de stock sur son article. La suppression supprime aussi l'article produit fini associé.
- **Erreurs :** 400 « Cette variante existe déjà pour ce modèle. » ; 409 « Cette variante est déjà utilisée et ne peut plus être modifiée ni supprimée. »
- **Règles :** RG4, RG5, RG6.

#### EF2.3 — Définir la nomenclature d'un modèle (H)

- **Peut agir :** RPS. **Lecture seule :** DIR. **Aucun accès :** CC, ADM.
- **Ajouter une ligne :** `article` (matière première active) et `quantite_necessaire` > 0, par pièce.
- **Modifier une ligne :** `quantite_necessaire` uniquement. **Supprimer une ligne :** autorisé à tout moment (y compris la dernière).
- **Portée des changements :** ils s'appliquent aux ordres **non encore lancés** (le calcul des besoins relit la nomenclature) ; un ordre déjà lancé garde ses quantités figées (`quantite_prevue` des consommations).
- **Erreurs :** 400 « Cette matière figure déjà dans la nomenclature. » ; 400 « Seule une matière première active peut figurer dans une nomenclature. » ; 400 « La quantité doit être supérieure à 0. »
- **Règles :** RG4.

#### EF2.4 — Consulter le catalogue des modèles (M)

- **Peut consulter :** DIR, RPS, CC. **Aucun accès :** ADM.
- **Liste :** référence, nom, nombre de variantes, actif ; recherche (référence, nom) ; filtre actif (par défaut : actifs seulement).
- **Détail :** informations du modèle ; tableau des variantes (référence, taille, couleur, **quantité en stock**) ; nomenclature (désignation matière, unité, quantité par pièce) **visible uniquement par DIR et RPS**.
- Actions d'écriture visibles pour RPS uniquement.

### Module M3 – Gestion des stocks

#### EF3.1 — Créer et modifier les articles de stock avec leur seuil (H)

- **Peut agir :** RPS. **Lecture seule :** DIR (tous les articles) ; CC (produits finis, champs limités, 3.1).
- **Création (matière première uniquement) — données saisies :** `designation`, `unite_stock` (liste fermée), `seuil_alerte` (≥ 0, défaut 0). Le système fixe `type_article = MATIERE_PREMIERE`, génère la référence, `quantite_en_stock = 0`, `actif = true`.
- **Modification :** `designation` (matières), `seuil_alerte` (matières et produits finis), `unite_stock` (matières, seulement si aucun mouvement). `type_article`, `reference`, `quantite_en_stock` ne sont jamais modifiables ; les articles produits finis ne peuvent pas être créés ou supprimés ici.
- **Désactiver (matières seulement) :** refusé tant que l'article figure dans la nomenclature d'un **modèle actif** ; sinon permis (le stock reste consultable). Un article inactif ne peut plus recevoir d'entrée manuelle ni être ajouté à une nomenclature. **Réactiver :** possible. Aucune suppression d'article.
- **Liste :** référence, désignation, type, unité, quantité, seuil, indicateur « En alerte » ; recherche ; filtres type, actif, en alerte. (CC : voir 3.1.)
- **Erreurs :** 409 « Cette matière figure dans la nomenclature d'un modèle actif et ne peut pas être désactivée. » ; 409 « L'unité ne peut plus être modifiée : des mouvements existent. »
- **Règles :** RG6, RG9.

#### EF3.2 — Enregistrer une entrée de matières (H)

- **Peut agir :** RPS. **Lecture seule :** DIR (via l'historique).
- **Données saisies :** `article` (matière première **active**), `quantite` (> 0), `motif` (opt., ex. nom du fournisseur ou numéro de bon).
- **Traitement :** créer un `MouvementStock` `ENTREE_MANUELLE` (origine `MANUEL`) et augmenter `quantite_en_stock`.
- **Erreurs :** 400 « Seule une matière première active peut recevoir une entrée. » ; 400 « La quantité doit être supérieure à 0. »
- **Règles :** RG7, RG8.

#### EF3.3 — Consulter le stock et l'historique des mouvements (H)

- **Peut consulter :** DIR et RPS (stock de tous les articles + historique des mouvements) ; CC (stock des produits finis seulement, sans historique).
- **Stock :** liste de l'EF3.1.
- **Historique d'un article / de tous :** colonnes date, article, type, quantité (signée : `+` pour une entrée, `−` pour une sortie), quantité avant, quantité après, motif, origine (référence du document), utilisateur ; tri du plus récent au plus ancien ; filtres article, type de mouvement, période ; recherche par référence d'origine. Lecture seule, aucune modification possible (RG8).

#### EF3.4 — Signaler les articles sous leur seuil d'alerte (H)

- **Peut consulter :** DIR, RPS.
- **Traitement :** un article est *en alerte* selon 4.4.5. Le signalement est un **indicateur visuel** (badge « Sous le seuil ») dans la liste des articles et la liste dans le tableau de bord (EF6.1). **Aucun** e-mail, SMS, notification ni blocage n'est prévu.
- **Règles :** RG9.

#### EF3.5 — Enregistrer un ajustement manuel de stock (M)

- **Peut agir :** RPS (articles de tous types). **Lecture seule :** DIR (via l'historique).
- **Données saisies :** `article`, `sens` (`POSITIF` ou `NEGATIF`), `quantite` (> 0), `motif` (obligatoire, 3 à 255 caractères).
- **Traitement :** créer un mouvement `AJUSTEMENT_POSITIF` ou `AJUSTEMENT_NEGATIF` (origine `MANUEL`) et mettre à jour le stock.
- **Erreurs :** 400 « Le motif est obligatoire. » ; 409 « Stock insuffisant : l'ajustement rendrait le stock négatif. »
- **Règles :** RG7, RG8.

#### EF3.6 — Mettre à jour automatiquement le stock lors de la production et de la vente (H)

- **Acteur :** le système, déclenché par une action de RPS ou de CC. Aucune saisie spécifique. L'utilisateur qui déclenche l'action est enregistré sur le mouvement.
- **Les trois seuls déclencheurs :**
  1. **EF4.4** (déclaration de consommation) → `SORTIE_PRODUCTION` sur la matière.
  2. **EF4.5** (clôture d'un ordre) → `ENTREE_PRODUCTION` sur l'article produit fini de chaque variante produite.
  3. **EF5.4** (livraison d'une commande) → `SORTIE_VENTE` sur l'article produit fini de chaque ligne.
- **Contrôle commun :** avant toute sortie, vérifier que `quantite_en_stock ≥ quantité demandée`, sinon refuser (RG7). Pendant l'opération, **verrouiller** les lignes d'articles concernées (ordre d'identifiant croissant) pour éviter les écarts en cas d'accès simultanés.
- **Règles :** RG7, RG8, RG11, RG13.

### Module M4 – Production

#### EF4.1 — Créer un ordre de fabrication (H)

- **Peut agir :** RPS. **Lecture seule :** DIR. **Aucun accès :** CC, ADM.
- **Données saisies :** `modele`, `date_echeance`, `observation` (opt.), lignes (au moins 1) : `variante` du modèle + `quantite_prevue` (entier ≥ 1), une ligne par variante.
- **Préconditions :** le modèle est actif ; il possède **au moins une variante et au moins une ligne de nomenclature** (RG4).
- **Traitement :** créer l'ordre au statut `PLANIFIE` avec sa référence.
- **Modification :** tant que `PLANIFIE` uniquement : `date_echeance`, `observation`, ajout/modification/suppression de lignes (au moins 1 ligne doit rester). Le modèle ne peut pas être changé (annuler puis recréer).
- **Erreurs :** 409 « Ce modèle n'a pas de variante. » ; 409 « Ce modèle n'a pas de nomenclature. » ; 409 « Ce modèle est désactivé. » ; 400 « La date d'échéance ne peut pas être dans le passé. » ; 400 « Cette variante figure déjà dans l'ordre. » ; 409 « Cet ordre n'est plus modifiable. »
- **Règles :** RG4, RG5.

#### EF4.2 — Calculer les besoins en matières et vérifier leur disponibilité (H)

- **Peut agir :** RPS. **Lecture seule :** DIR.
- **Déclenchement :** bouton « Vérifier la disponibilité » sur un ordre `PLANIFIE`. **Aucune donnée n'est enregistrée** : c'est un calcul à la demande.
- **Résultat :** tableau par matière : désignation, unité, besoin, disponible, manquant, état (`OK` si manquant = 0, sinon `MANQUANT`) selon 5.1. Une synthèse indique « Lancement possible » ou « Lancement impossible : n matière(s) insuffisante(s) ».
- Pour un ordre `EN_COURS` ou `TERMINE`, l'écran affiche à la place les quantités prévues figées et les quantités réelles (voir EF4.7).
- **Règles :** RG10.

#### EF4.3 — Lancer un ordre de fabrication (H)

- **Peut agir :** RPS. **Lecture seule :** DIR.
- **Préconditions :** statut `PLANIFIE` ; modèle actif ; RG4 revérifié ; **manquant = 0 pour toutes les matières** (recalcul au moment du lancement).
- **Traitement (atomique) :** pour chaque matière nécessaire, créer une `ConsommationMatiere` (`quantite_prevue` = besoin calculé, `quantite_reelle` = 0) ; passer le statut à `EN_COURS` ; renseigner `date_lancement`. **Aucun mouvement de stock, aucune réservation** n'est créé à ce stade.
- **Résultat :** ordre `EN_COURS`, lignes de consommation visibles.
- **Erreurs :** 409 « Matières insuffisantes : <désignation> (manquant : <quantité> <unité>), … » ; 409 « Seul un ordre planifié peut être lancé. »
- **Règles :** RG4, RG10.

#### EF4.4 — Enregistrer la consommation réelle de matières (H)

- **Peut agir :** RPS. **Lecture seule :** DIR.
- **Préconditions :** ordre `EN_COURS`.
- **Données saisies :** `article` (parmi les matières des consommations de l'ordre), `quantite` (> 0). Plusieurs déclarations successives sont possibles pour la même matière ; elles s'additionnent. Dépasser la quantité prévue est autorisé.
- **Traitement (atomique) :** vérifier le stock suffisant ; créer un `MouvementStock` `SORTIE_PRODUCTION` (origine `ORDRE_FABRICATION`, référence de l'ordre) ; diminuer le stock ; augmenter `quantite_reelle` de la consommation.
- **Une déclaration n'est ni modifiable ni supprimable.** Pour corriger une erreur de saisie : ajustement manuel (EF3.5) avec un motif citant la référence de l'ordre ; la valeur `quantite_reelle` de l'ordre n'est alors pas modifiée.
- **Erreurs :** 409 « Stock insuffisant pour <désignation> : disponible <quantité> <unité>. » ; 400 « Cette matière ne fait pas partie de l'ordre. » ; 409 « L'ordre n'est pas en cours. »
- **Règles :** RG7, RG8, RG11.

#### EF4.5 — Clôturer un ordre et ajouter les produits finis au stock (H)

- **Peut agir :** RPS. **Lecture seule :** DIR.
- **Préconditions :** ordre `EN_COURS` ; au moins une consommation avec `quantite_reelle > 0`.
- **Données saisies :** pour chaque ligne de l'ordre, `quantite_produite` (entier ≥ 0, préremplie avec `quantite_prevue`) ; au moins une ligne > 0. Produire plus que prévu est autorisé. Confirmation obligatoire (action irréversible).
- **Traitement (atomique) :** pour chaque ligne avec `quantite_produite > 0`, créer un `MouvementStock` `ENTREE_PRODUCTION` (origine `ORDRE_FABRICATION`) sur l'article produit fini de la variante et augmenter son stock ; enregistrer `quantite_produite` ; statut `TERMINE` ; `date_cloture`.
- **Erreurs :** 409 « Aucune consommation de matière n'a été déclarée. » ; 400 « Au moins une quantité produite doit être supérieure à 0. » ; 409 « L'ordre n'est pas en cours. »
- **Règles :** RG11.

#### EF4.6 — Annuler un ordre de fabrication (M)

- **Peut agir :** RPS. **Lecture seule :** DIR.
- **Préconditions :** statut `PLANIFIE` uniquement (RG11). Confirmation obligatoire.
- **Traitement :** statut `ANNULE`, définitif, sans effet sur le stock (aucune réservation, aucun mouvement n'existe avant le lancement).
- **Erreurs :** 409 « Seul un ordre planifié peut être annulé. »
- **Règles :** RG11.

#### EF4.7 — Comparer consommation réelle et consommation prévue (F – optionnel, à implémenter en dernier)

- **Peut consulter :** DIR, RPS. **Aucun accès :** CC, ADM.
- **Disponible pour :** ordres `EN_COURS` et `TERMINE`.
- **Affichage :** par matière : prévue, réelle, écart, écart en % (5.1). Lecture seule.

### Module M5 – Ventes et facturation

#### EF5.1 — Gérer la fiche des clients (H)

- **Peut agir :** CC. **Lecture seule :** DIR. **Aucun accès :** RPS, ADM.
- **Création :** `nom`, `prenom` (opt.), `raison_sociale` (opt.), `telephone`, `email` (opt.), `adresse`. Référence générée, `actif = true`.
- **Modification :** tous ces champs. **Désactiver / réactiver :** possible ; un client inactif ne peut plus être choisi pour une **nouvelle** commande ; ses documents restent consultables. Aucune suppression.
- **Fiche client :** coordonnées + historique de ses commandes (référence, date, montant HT, statut) et de ses factures (référence, TTC, statut).
- **Liste :** référence, nom, raison sociale, téléphone, actif ; recherche (référence, nom, raison sociale, téléphone) ; filtre actif.
- **Règles :** (aucune RG spécifique).

#### EF5.2 — Créer une commande client (H)

- **Peut agir :** CC. **Lecture seule :** DIR.
- **Données saisies :** `client` (actif), `date_livraison_prevue`, `adresse_livraison` (préremplie), `observation` (opt.), lignes (au moins 1) : `variante` (d'un modèle **actif**), `quantite_commandee` (entier ≥ 1), `prix_unitaire_ht` (> 0). Une ligne par variante.
- **Traitement :** calculer les montants de ligne et le total HT (5.2) ; créer la commande au statut `BROUILLON`. Aucune vérification de stock à ce stade.
- **Modification :** tant que `BROUILLON` uniquement : client, date de livraison prévue, adresse, observation, lignes (ajout, modification, suppression ; au moins 1 ligne doit rester). Le total est recalculé à chaque changement.
- **Erreurs :** 400 « Ce client est désactivé. » ; 400 « Ce modèle est désactivé. » ; 400 « Cette variante figure déjà dans la commande. » ; 400 « La date de livraison prévue ne peut pas précéder la date de commande. » ; 409 « Cette commande n'est plus modifiable. »

#### EF5.3 — Confirmer une commande après vérification du stock (H)

- **Peut agir :** CC. **Lecture seule :** DIR. Confirmation d'action requise.
- **Préconditions :** statut `BROUILLON` ; client actif ; modèles des variantes actifs ; **pour chaque ligne, `quantite_en_stock` de l'article produit fini ≥ `quantite_commandee`** (RG12).
- **Traitement :** statut `CONFIRMEE`. **Aucune réservation de stock** : le stock n'est pas bloqué et sera revérifié à la livraison.
- **Après confirmation :** la commande n'est plus modifiable.
- **Erreurs :** 409 « Stock insuffisant : <modèle - taille - couleur> (demandé : x, disponible : y), … » ; 409 « Seule une commande en brouillon peut être confirmée. »
- **Règles :** RG12.

#### EF5.4 — Enregistrer la livraison d'une commande (H)

- **Peut agir :** CC. **Lecture seule :** DIR. Confirmation obligatoire.
- **Préconditions :** statut `CONFIRMEE`.
- **Données saisies :** `date_livraison_reelle` (défaut : aujourd'hui ; ≥ date de la commande, ≤ aujourd'hui).
- **Traitement (atomique) :** revérifier le stock de **toutes** les lignes (RG12) ; créer un `MouvementStock` `SORTIE_VENTE` par ligne (origine `COMMANDE_CLIENT`) et diminuer les stocks ; statut `LIVREE`. **La livraison est totale** : toutes les lignes, toutes les quantités, en une fois (RG13). Il n'y a ni bon de livraison ni livraison partielle.
- **Erreurs :** 409 « Stock insuffisant : <détail par variante>. La livraison n'a pas été enregistrée. » ; 409 « Seule une commande confirmée peut être livrée. »
- **Règles :** RG7, RG12, RG13.

#### EF5.5 — Émettre la facture d'une commande livrée (H)

- **Peut agir :** CC. **Lecture seule :** DIR.
- **Préconditions :** commande `LIVREE` ; aucune facture non annulée n'existe pour cette commande (RG14).
- **Données saisies :** `date_echeance` (défaut : aujourd'hui + délai de paiement ; ≥ aujourd'hui).
- **Traitement :** `montant_ht` = total HT de la commande ; `taux_tva` = paramètre actuel ; calculer TVA et TTC (5.2) ; créer la facture au statut `EMISE`, `date_emission` = aujourd'hui, `montant_paye = 0`. Elle est **immuable** (RG14).
- **Annuler une facture (même exigence) :** CC, avec confirmation, uniquement si le statut est `EMISE` (aucun paiement `ENREGISTRE`). Statut `ANNULEE`, définitif. Une nouvelle facture peut alors être émise pour la même commande.
- **Erreurs :** 409 « Seule une commande livrée peut être facturée. » ; 409 « Cette commande est déjà facturée. » ; 409 « Une facture comportant des paiements ne peut pas être annulée. Annulez d'abord les paiements. » ; 400 « La date d'échéance ne peut pas être dans le passé. »
- **Règles :** RG13, RG14, RG17.

#### EF5.6 — Enregistrer les paiements et suivre les impayés (H)

- **Peut agir :** CC. **Lecture seule :** DIR.
- **Enregistrer un paiement — préconditions :** facture `EMISE` ou `PARTIELLEMENT_PAYEE`.
- **Données saisies :** `date_paiement`, `montant`, `mode_paiement`, `reference_transaction` (opt.), `observation` (opt.).
- **Traitement :** créer le paiement `ENREGISTRE` ; recalculer `montant_paye` et le statut de la facture (5.2). Le paiement est **saisi manuellement** ; aucune vérification auprès d'une banque ou d'un service Mobile Money n'est faite (RG16).
- **Annuler un paiement :** CC, avec confirmation, si le paiement est `ENREGISTRE` ; il passe à `ANNULE` (définitif) ; la facture est recalculée (5.2). Aucune modification d'un paiement n'existe.
- **Suivi des impayés :** la liste des factures affiche référence, client, date d'émission, échéance, TTC, payé, solde, statut, badge « En retard » (5.2) ; filtres : statut, « impayées » (statut `EMISE` ou `PARTIELLEMENT_PAYEE`), « en retard », période d'émission ; recherche par référence ou client ; total des soldes de la liste filtrée.
- **Erreurs :** 400 « Le montant doit être supérieur à 0. » ; 409 « Le montant dépasse le solde restant (<solde> FCFA). » ; 400 « La date de paiement ne peut pas être dans le futur. » ; 400 « La date de paiement ne peut pas précéder la date d'émission de la facture. » ; 409 « Cette facture ne peut plus recevoir de paiement. »
- **Règles :** RG15, RG16.

#### EF5.7 — Imprimer ou exporter une facture en PDF (M)

- **Peut agir :** CC et DIR (génération et téléchargement ; aucune modification).
- **Contenu du PDF (A4, français) :** nom, adresse et téléphone de l'entreprise (paramètres 9.2) ; référence, date d'émission, date d'échéance ; coordonnées du client (raison sociale, nom, adresse, téléphone) ; référence de la commande ; tableau des lignes de la commande (désignation `<modèle> - <taille> - <couleur>`, quantité, prix unitaire HT, montant HT) ; total HT, taux de TVA, TVA, total TTC ; total payé et solde restant ; liste des paiements enregistrés (date, mode, montant). Une facture `ANNULEE` porte un filigrane « ANNULÉE ».
- **Génération :** à la demande, non archivée (le fichier n'est pas conservé sur le serveur). Nom du fichier : `<référence>.pdf`.

#### EF5.8 — Annuler une commande non livrée (M)

- **Peut agir :** CC. **Lecture seule :** DIR.
- **Préconditions :** statut `BROUILLON` ou `CONFIRMEE`. Confirmation obligatoire.
- **Traitement :** statut `ANNULEE`, définitif ; aucun effet sur le stock (aucune réservation n'existe).
- **Erreurs :** 409 « Une commande livrée ou déjà annulée ne peut pas être annulée. »

### Tableau de bord (écran transversal)

Les valeurs sont calculées à chaque affichage ; un bouton « Actualiser » recharge. Aucun historique, aucun graphique en V1.

#### EF6.1 — Afficher les articles sous seuil, les ordres en cours et les commandes à livrer (H)

- **Bloc « Stock et production » (DIR, RPS) :**
  - *Articles sous seuil* : nombre + liste (référence, désignation, quantité, seuil), 10 premiers triés par désignation, lien « Voir tout » vers la liste des articles filtrée « en alerte ».
  - *Ordres de fabrication en cours* : nombre + liste (référence, modèle, échéance) des ordres `EN_COURS`, 10 premiers triés par échéance croissante, lien « Voir tout ».
- **Bloc « Ventes » (DIR, CC) :**
  - *Commandes à livrer* : nombre + liste (référence, client, date de livraison prévue, montant HT) des commandes `CONFIRMEE`, 10 premières triées par date de livraison prévue croissante, lien « Voir tout ».

#### EF6.2 — Afficher les ventes du mois, le total facturé et le reste à encaisser (M)

- **Bloc « Ventes » (DIR, CC) :**
  - *Ventes du mois* = somme des `montant_ttc` des factures non `ANNULEE` dont `date_emission` est dans le mois civil en cours.
  - *Total facturé* = somme des `montant_ttc` de toutes les factures non `ANNULEE`.
  - *Reste à encaisser* = somme des soldes restants des factures `EMISE` et `PARTIELLEMENT_PAYEE`.
- **Précision sur la trésorerie :** ces chiffres ne représentent pas le solde d'une caisse ou d'un compte bancaire.

#### EF6.3 — Limiter les indicateurs selon le rôle (M)

- DIR voit les deux blocs. RPS voit uniquement « Stock et production ». CC voit uniquement « Ventes ». ADM n'a pas de tableau de bord. L'API ne renvoie jamais les données d'un bloc non autorisé.

---

## 7. Écrans

Tout écran affiche, en haut, le menu du rôle (3.2). Les listes sont paginées par 20, triées par défaut du plus récent au plus ancien, avec recherche et filtres décrits dans les exigences. Les actions irréversibles ou structurantes (désactiver, annuler, lancer, clôturer, livrer, émettre/annuler une facture, annuler un paiement) demandent une **confirmation**. Les champs obligatoires sont signalés ; les erreurs s'affichent près du champ ou en bandeau. Les boutons d'écriture ne sont pas affichés aux rôles en lecture seule.

| Écran | Route | Rôles | Contenu principal |
|---|---|---|---|
| Connexion | `/connexion` | public | EF1.1 |
| Changer le mot de passe | `/mot-de-passe` | tous | EF1.4 |
| Tableau de bord | `/tableau-de-bord` | DIR, RPS, CC | EF6.1 à EF6.3 |
| Utilisateurs (liste + création) | `/utilisateurs`, `/utilisateurs/nouveau` | ADM | EF1.2 |
| Modèles (liste) | `/modeles` | DIR, RPS, CC | EF2.4 |
| Nouveau modèle | `/modeles/nouveau` | RPS | EF2.1 |
| Détail modèle (variantes, nomenclature) | `/modeles/[id]` | DIR, RPS, CC (CC sans nomenclature) | EF2.1 à EF2.4 |
| Articles (liste) | `/articles` | DIR, RPS, CC (produits finis) | EF3.1, EF3.3, EF3.4 |
| Nouvel article (matière) | `/articles/nouveau` | RPS | EF3.1 |
| Détail article + historique | `/articles/[id]` | DIR, RPS | EF3.1, EF3.3 |
| Mouvements de stock | `/stock/mouvements` | DIR, RPS | EF3.3 |
| Nouvelle entrée de matières | `/stock/entrees/nouveau` | RPS | EF3.2 |
| Nouvel ajustement | `/stock/ajustements/nouveau` | RPS | EF3.5 |
| Ordres de fabrication (liste) | `/ordres-fabrication` | DIR, RPS | EF4.1 |
| Nouvel ordre | `/ordres-fabrication/nouveau` | RPS | EF4.1 |
| Détail ordre (besoins, consommations, clôture, écarts) | `/ordres-fabrication/[id]` | DIR, RPS | EF4.2 à EF4.7 |
| Clients (liste, nouveau, détail) | `/clients`, `/clients/nouveau`, `/clients/[id]` | DIR, CC | EF5.1 |
| Commandes (liste, nouvelle, détail) | `/commandes`, `/commandes/nouvelle`, `/commandes/[id]` | DIR, CC | EF5.2, EF5.3, EF5.4, EF5.8 |
| Factures (liste, détail avec paiements) | `/factures`, `/factures/[id]` | DIR, CC | EF5.5, EF5.6, EF5.7 |

Seules les routes d'un rôle autorisé sont accessibles ; sinon, redirection vers la page d'accueil du rôle avec le message « Vous n'avez pas le droit d'accéder à cette page. »

---

## 8. API REST

Préfixe : `/api/v1/`. Format JSON. Authentification : en-tête `Authorization: Bearer <jeton>` sauf `auth/login`. Les listes acceptent `?page=` (20 par page), `?recherche=` et les filtres décrits plus haut.
Erreur : `{ "code": "<CODE_EN_MAJUSCULES>", "message": "<message en français>", "details": { champ: [messages] } }`.
« Rôles » = rôles autorisés ; tout autre rôle reçoit 403.

| Méthode et route | Rôles | Exigence |
|---|---|---|
| `POST auth/login` | public | EF1.1 |
| `POST auth/refresh` | connecté | EF1.1 |
| `POST auth/logout` | connecté | EF1.1 |
| `GET auth/me` | connecté | EF1.1 |
| `POST auth/changer-mot-de-passe` | connecté | EF1.4 |
| `GET utilisateurs` ; `POST utilisateurs` ; `GET utilisateurs/{id}` | ADM | EF1.2 |
| `POST utilisateurs/{id}/activer` ; `POST utilisateurs/{id}/desactiver` | ADM | EF1.2 |
| `GET modeles` ; `GET modeles/{id}` | DIR, RPS, CC | EF2.4 |
| `POST modeles` ; `PATCH modeles/{id}` ; `POST modeles/{id}/activer` ; `POST modeles/{id}/desactiver` | RPS | EF2.1 |
| `POST modeles/{id}/variantes` ; `PATCH variantes/{id}` ; `DELETE variantes/{id}` | RPS | EF2.2 |
| `GET modeles/{id}/nomenclature` | DIR, RPS | EF2.3, EF2.4 |
| `POST modeles/{id}/nomenclature/lignes` ; `PATCH nomenclature/lignes/{id}` ; `DELETE nomenclature/lignes/{id}` | RPS | EF2.3 |
| `GET articles` ; `GET articles/{id}` | DIR, RPS ; CC (liste produits finis, champs limités) | EF3.1, EF3.3 |
| `POST articles` ; `PATCH articles/{id}` ; `POST articles/{id}/activer` ; `POST articles/{id}/desactiver` | RPS | EF3.1 |
| `GET mouvements` ; `GET articles/{id}/mouvements` | DIR, RPS | EF3.3 |
| `POST mouvements/entrees` | RPS | EF3.2 |
| `POST mouvements/ajustements` | RPS | EF3.5 |
| `GET ordres-fabrication` ; `GET ordres-fabrication/{id}` | DIR, RPS | EF4.1 |
| `POST ordres-fabrication` ; `PATCH ordres-fabrication/{id}` | RPS | EF4.1 |
| `GET ordres-fabrication/{id}/besoins` | DIR, RPS | EF4.2 |
| `POST ordres-fabrication/{id}/lancer` | RPS | EF4.3 |
| `POST ordres-fabrication/{id}/consommations` | RPS | EF4.4 |
| `POST ordres-fabrication/{id}/cloturer` | RPS | EF4.5 |
| `POST ordres-fabrication/{id}/annuler` | RPS | EF4.6 |
| `GET ordres-fabrication/{id}/ecarts` | DIR, RPS | EF4.7 |
| `GET clients` ; `GET clients/{id}` | DIR, CC | EF5.1 |
| `POST clients` ; `PATCH clients/{id}` ; `POST clients/{id}/activer` ; `POST clients/{id}/desactiver` | CC | EF5.1 |
| `GET commandes` ; `GET commandes/{id}` | DIR, CC | EF5.2 |
| `POST commandes` ; `PATCH commandes/{id}` | CC | EF5.2 |
| `POST commandes/{id}/confirmer` | CC | EF5.3 |
| `POST commandes/{id}/livrer` | CC | EF5.4 |
| `POST commandes/{id}/annuler` | CC | EF5.8 |
| `POST commandes/{id}/facture` | CC | EF5.5 |
| `GET factures` ; `GET factures/{id}` | DIR, CC | EF5.6 |
| `POST factures/{id}/annuler` | CC | EF5.5 |
| `GET factures/{id}/pdf` | DIR, CC | EF5.7 |
| `POST factures/{id}/paiements` | CC | EF5.6 |
| `POST paiements/{id}/annuler` | CC | EF5.6 |
| `GET tableau-de-bord` | DIR, RPS, CC (réponse filtrée par rôle) | EF6.1 à EF6.3 |

Les lignes (nomenclature, ordre, commande) sont aussi transmises dans le corps de `POST` / `PATCH` de leur document parent, selon l'exigence concernée.

---

## 9. Exigences transversales

### 9.1 Règles techniques

- **Transactions :** chaque action qui touche plusieurs tables (EF3.2, EF3.5, EF4.3, EF4.4, EF4.5, EF5.3, EF5.4, EF5.5, EF5.6) est atomique (ENF3).
- **Concurrence :** les lignes d'`ArticleStock` impactées par un mouvement sont verrouillées pendant la transaction ; la génération des références est protégée contre les doublons.
- **Pas de suppression physique** de données métier, sauf : variantes jamais utilisées (EF2.2), lignes de nomenclature (EF2.3), lignes d'un ordre en `PLANIFIE` et d'une commande en `BROUILLON`.
- **Horodatage :** tous les enregistrements automatiques portent la date/heure serveur.
- **Sécurité :** mots de passe hachés, HTTPS en production, contrôle des droits côté serveur, protections standard de Django (CSRF/XSS/injection SQL) (ENF2).
- **Performance :** écrans courants affichés en moins de 3 secondes ; 10 utilisateurs simultanés (ENF7, ENF8).
- **Journal d'audit :** il n'existe **pas** de journal d'audit en V1. La traçabilité repose sur : `MouvementStock` (qui, quand, quoi, pourquoi), les champs `cree_par`, `emise_par`, `enregistre_par`, `date_creation` et les statuts.

### 9.2 Paramètres de configuration (fichier ou variables d'environnement ; aucune interface en V1)

| Paramètre | Valeur initiale |
|---|---|
| `TAUX_TVA` | `19.25` (en %) |
| `DELAI_PAIEMENT_JOURS` | `30` |
| `DUREE_INACTIVITE_SESSION_MINUTES` | `30` |
| `LONGUEUR_MINIMALE_MOT_DE_PASSE` | `8` |
| `TAILLE_PAGE` | `20` |
| `UNITES_STOCK` (liste fermée) | `pièce`, `m`, `kg`, `g`, `bobine`, `rouleau`, `boîte`, `litre` |
| `ENTREPRISE_NOM`, `ENTREPRISE_ADRESSE`, `ENTREPRISE_TELEPHONE` | à renseigner par l'équipe |
| `FUSEAU_HORAIRE` | `Africa/Douala` |

### 9.3 Premier administrateur

Aucune interface ne crée le premier compte. Fournir une commande de gestion (`manage.py creer_administrateur_initial`) qui crée un compte `ADMINISTRATEUR` (identifiant et mot de passe initial passés en arguments, `changement_mdp_obligatoire = true`).

### 9.4 Sauvegarde

Fournir une procédure documentée de sauvegarde et restauration de la base PostgreSQL (`pg_dump` / `pg_restore`) (ENF4). Aucune interface.

---

## 10. Scénario de validation de bout en bout

Ce scénario sert de test d'acceptation et de démonstration. Il doit s'exécuter sans erreur ; les chiffres sont à reproduire exactement.

1. **ADM** crée 3 comptes : `rps1` (RPS), `cc1` (CC), `dir1` (DIR). Chacun change son mot de passe à la première connexion.
2. **RPS** crée 3 matières : « Tissu coton bleu » (unité `m`, seuil 50), « Fil blanc » (`bobine`, seuil 5), « Bouton » (`pièce`, seuil 100). Il enregistre des entrées : tissu 200, fil 20, boutons 1000.
3. **RPS** crée le modèle « Chemise homme classique », variantes (M, Bleu) et (L, Bleu), et la nomenclature par pièce : tissu 1,8 ; fil 0,1 ; bouton 8.
4. **RPS** crée un ordre : 50 × (M, Bleu) + 30 × (L, Bleu). **Besoins :** tissu 144, fil 8, bouton 640 → tous disponibles → il **lance** l'ordre (statut `EN_COURS`, stock inchangé).
5. **RPS** déclare les consommations : tissu 150, fil 8, bouton 640. **Stock :** tissu 50 (en alerte, car 50 ≤ seuil 50), fil 12, bouton 360. **Écart tissu :** +6 (+4,2 %).
6. **RPS** clôture : 50 (M, Bleu) et 28 (L, Bleu). **Stock produits finis :** 50 et 28. Statut `TERMINE`.
7. **CC** crée un client, puis une commande : 20 × (M, Bleu) à 12 000 FCFA HT ; 10 × (L, Bleu) à 12 500 FCFA HT. **Total HT : 365 000.** Il la **confirme** (stock suffisant), puis la **livre**. **Stock :** 30 et 18.
8. **CC** émet la facture : HT 365 000 ; TVA 19,25 % = **70 263** (70 262,5 arrondi vers le haut) ; **TTC 435 263**.
9. **CC** enregistre un paiement de 200 000 → statut `PARTIELLEMENT_PAYEE`, solde 235 263. Un paiement de 235 264 est refusé. Un paiement de 235 263 → statut `PAYEE`, solde 0.
10. **Tableau de bord :** DIR voit les deux blocs ; RPS voit uniquement stock/production (tissu en alerte) ; CC voit uniquement ventes (ventes du mois 435 263, reste à encaisser 0) ; ADM n'a pas de tableau de bord.
11. **Vérifications de droits :** DIR ne peut rien créer (403) ; RPS ne peut pas voir `/clients` (403) ; CC ne voit ni la nomenclature ni les matières ; ADM n'accède à aucune route métier.

---

## 11. Précisions ajoutées et exclusions

### 11.1 Précisions ajoutées par rapport au cahier des charges

Le cahier des charges laisse ces points ouverts ; cette spécification les tranche. **Toute divergence future doit être corrigée dans les deux documents.**

1. Champ `identifiant` de connexion distinct de l'e-mail et du téléphone (RG1 parle d'« identifiant unique »).
2. Formats de références (4.2) et génération automatique.
3. Session : expiration après 30 minutes d'inactivité (ENF2 ne donnait pas de durée).
4. Mot de passe : minimum 8 caractères ; changement volontaire possible à tout moment ; pas de réinitialisation (RG3).
5. **Annulation d'un paiement** (statut `ANNULE`) : ajoutée dans EF5.6 pour permettre de corriger une erreur et rendre possible l'annulation d'une facture (RG14).
6. **Statut `BROUILLON` de la commande** : nécessaire pour distinguer création (EF5.2) et confirmation (EF5.3).
7. **Statut `ANNULEE` de la facture** et possibilité d'émettre une nouvelle facture après annulation (RG14).
8. **« En retard » d'une facture** : simple affichage calculé, pas un statut.
9. **Clôture d'un ordre** : exige qu'au moins une consommation ait été déclarée (cohérence du stock de matières).
10. **Droits de lecture** : DIR en lecture seule sur toutes les données métier ; CC en lecture sur les modèles et les produits finis ; ADM sans accès métier (le cahier ne détaillait que « consulte le tableau de bord » pour DIR).
11. **Article produit fini créé automatiquement** avec chaque variante ; règles de modification/suppression d'une variante inutilisée (RG5, RG6).
12. **Alerte de seuil** active seulement si `seuil_alerte > 0`.
13. **TVA :** 19,25 % en paramètre ; montants en FCFA entiers ; un seul arrondi (demi supérieur) sur le total.
14. **Consommations :** déclarations cumulatives, non modifiables ; correction par ajustement (EF3.5).
15. **Unités de stock :** liste fermée, configurable (ENF10).

### 11.2 Explicitement hors périmètre (ne pas implémenter)

Fournisseurs et achats (demandes, commandes d'achat, approbation) ; contrôle qualité ; ressources humaines, présences, paie ; gammes opératoires et temps standards ; coût de revient et marge ; lots, emplacements, positions de stock, réservations de stock, inventaires ; planning de production, alertes de retard de production, suivi par étape (coupe, couture…), ateliers ; devis ; bons de livraison, livraison partielle ; remises sur lignes de commande ; plusieurs taux de TVA ; factures d'avoir ; image d'un modèle ; prix par défaut d'un modèle ; journal d'audit ; notifications (e-mail, SMS) ; rapports, exports Excel/CSV, export comptable ; archivage des PDF ; récupération de mot de passe ; verrouillage de compte ; comptabilité générale ; maintenance des machines ; commerce en ligne ; multi-sites ; portail client ; vérification automatique des paiements bancaires ou Mobile Money ; graphiques.