# SIGIH – Canevas d'exécution du projet (conformité au génie logiciel)

Ce document décrit **comment** le projet SIGIH doit être mené, livrable par livrable, pour respecter les règles du génie logiciel enseignées dans le cours *Ingénierie des Logiciels* (Chapitres 0 à 4).
Il ne décrit pas *ce que fait* le système : cela est défini par les deux documents de référence ci-dessous.

---

## 0. Objet, documents de référence et consignes à l'IA

### 0.1 Documents de référence

| Code | Document | Rôle |
|---|---|---|
| **CDC** | Cahier des charges SIGIH (version réduite, niveau B) | Besoins, exigences fonctionnelles (EF), règles de gestion (RG), exigences non fonctionnelles (ENF), périmètre, démarche |
| **SPEC** | Spécification fonctionnelle détaillée SIGIH (V1) | Acteurs, droits, données, calculs, comportement précis de chaque EF, écrans, API, scénario de validation |
| **UML** | `SIGIH_Diagramme_Classes_Reduit.puml` | Diagramme de classes de conception |
| **CANEVAS** | Ce document | Processus, livrables, qualité, tests, configuration, gestion de projet |

### 0.2 Hiérarchie en cas de contradiction

1. CDC et SPEC décrivent le **contenu fonctionnel** ; en cas de contradiction entre eux, **ne pas trancher** : le signaler dans `docs/QUESTIONS.md` et attendre la décision de l'équipe.
2. UML doit être conforme à SPEC (section 4 de SPEC). S'il diverge, corriger UML et le noter dans le journal des modifications (section 7).
3. CANEVAS gouverne uniquement le **processus**. Il n'autorise jamais à ajouter, retirer ou modifier une fonctionnalité.

### 0.3 Consignes impératives à l'IA

1. **Suivre les phases dans l'ordre** (section 4). Ne pas écrire de code applicatif avant la fin de la phase Élaboration (jalon G2), sauf le prototype d'architecture (livrable D17).
2. **Ne rien deviner.** Toute ambiguïté, absence d'information ou contradiction est consignée dans `docs/QUESTIONS.md` (format en annexe A.12) et traitée selon la règle la plus restrictive (refuser l'action, ne pas inventer une règle).
3. **Ne rien ajouter hors périmètre.** La liste « Won't » (SPEC §11.2) est interdite d'implémentation.
4. **Chaque livrable cité ici doit exister** à la fin du projet, dans l'arborescence de la section 11, versionné et relié aux exigences (traçabilité, section 5).
5. **À chaque jalon** (G1, G2, G3a, G3b, G3c, G4), produire un **rapport de jalon** (annexe A.10) puis **s'arrêter et attendre la validation humaine** (MOA/équipe) avant de passer à la phase suivante.
6. **Tests avant code** (section 8) : pour chaque exigence, écrire les tests d'abord.
7. **Langue :** documents, messages, interface en français ; code et identifiants techniques selon SPEC §0.8.

### 0.4 Vocabulaire des rôles de ce canevas

| Rôle | Qui | Responsabilités |
|---|---|---|
| **MOA** (maîtrise d'ouvrage) | Le client fictif (Direction/Gérant), représenté par l'enseignant ou la personne désignée par l'équipe | Valide les besoins, les maquettes, les jalons, la recette |
| **MOE** (maîtrise d'œuvre) | L'équipe de trois étudiants | Analyse, conception, réalisation, tests, documentation |
| **IA d'implémentation** | L'assistant qui exécute ce canevas | Produit les livrables, tient les registres, signale les doutes, **ne valide jamais seul un jalon** |
| **Product Owner** | Un membre de l'équipe désigné (peut cumuler avec développeur) | Tient le product backlog et les priorités |
| **Scrum Master** | Un autre membre désigné (peut cumuler) | Veille au respect du processus et lève les obstacles |
| **Relecteur** | Un membre de l'équipe autre que l'auteur | Réalise les revues (section 6.3) |

---

## 1. Principes du cours appliqués au projet (table de conformité)

Cette table relie chaque notion du cours à la règle appliquée et à la **preuve** qui sera remise. Elle sert de base au dossier de conformité (livrable D36).

### 1.1 Chapitre 0 – Introduction

| Notion du cours | Règle appliquée dans SIGIH | Preuve (livrable) |
|---|---|---|
| Qualité multiforme, point de vue client et fournisseur | Objectifs de qualité distincts : adéquation, ergonomie, fiabilité (client) ; maintenabilité, portabilité (équipe) | D08 Plan qualité |
| Six critères ISO/CEI 9126 (capacité fonctionnelle, fiabilité, facilité d'utilisation, efficience, maintenabilité, portabilité) et leurs sous-critères | Chaque ENF est rattachée à un critère et reçoit un objectif mesurable (section 6.2) | D08, D30 |
| CQFD (Coûts, Qualité, Fonctionnalités, Délais) | Arbitrage assumé : périmètre réduit pour protéger qualité et délais ; priorités MoSCoW | D01, D05, D35 |
| Crise du logiciel : succès / mitigé / échec | Critères de succès du projet définis dès le départ (section 9.4) ; mesurés au bilan | D35 |
| Causes de la crise : faible implication du client, besoins mal décrits, besoins évolutifs | Maquettes validées, scénario de recette, gestion des demandes de modification | D06, D05, A.7 |
| Cinq mythes du développement | Contre-mesures explicites (section 9.5) : pas de code sur énoncé vague, revues avant exécution, maintenance prévue | D03, D34 |
| Maturité des organisations (niveaux piloté, standardisé) | Pratiques « pilotées » : planification, suivi, gestion de configuration, gestion des exigences, assurance qualité | D04, D09, D05, D08 |

### 1.2 Chapitre 1 – Activités du développement

| Notion du cours | Règle appliquée | Preuve |
|---|---|---|
| Recueil des besoins (besoins bruts, buts, boîte noire) | Documenter contexte, problèmes, buts, périmètre ; les buts sont raffinés en exigences **mesurables** | CDC, D01, D05 |
| Document d'expression des besoins (rubriques) | Vérifier que le CDC couvre : positionnement, utilisateurs, services attendus, évolutions, contexte technique, contraintes d'exploitation, échéances | D01 (contrôle de conformité) |
| Maquettage des IHM | Maquettes de tous les écrans de SPEC §7, validées par le MOA avant la construction | D06 |
| Analyse et spécification : processus métier, domaine, application | Trois modèles distincts (D10, D12, D13) | D10, D12, D13 |
| Dossier de spécification, plan IEEE 830 | Contrôle de conformité du CDC + SPEC au plan IEEE 830 (section 4.1) | D01 |
| MoSCoW, stabilité des besoins | Chaque besoin porte priorité MoSCoW et stabilité (immuable / plutôt stable / plutôt volatil) | D05 |
| Défauts d'une spécification : bruit, silence, sur-spécification, contradictions, ambiguïtés, références avant, vœux pieux | Checklist de revue de la spécification (annexe A.8) | Rapports de revue D23 |
| Conception architecturale et détaillée ; patrons de conception et d'analyse | Dossier d'architecture ; patrons identifiés et justifiés | D14 |
| Implantation : tests unitaires → intégration → validation ; documentation utilisateur et installation | Plan de test, manuel, guide d'installation | D16, D31, D32 |
| Déploiement : informer précisément des limites de la livraison | Notes de version avec « limites connues » | D22 |
| Maintenance : corrective, perfective/évolutive, adaptative ; bug reports, change requests, feature requests | Plan de maintenance et gabarits de remontée | D34, A.6, A.7 |
| Vérification (interne, objective) vs validation (externe, subjective) | Vérification = revues + tests de l'équipe ; validation = recette avec le MOA | D23, D30 |
| Test : 4 éléments (objectif, cas de test, scénario, oracle) ; limites du test | Fiche de test normalisée (A.4) ; « tester ne prouve pas l'absence d'erreurs » dans le plan | D16 |
| Documentation technique, client, utilisateur | Arborescence `docs/` (section 11) | Tous |
| Gestion de projet (qualité, délais, coûts, satisfaction client) | Planning, backlog, suivi | D04, D24 |
| Gestion de configuration (identification, contrôle des changements, reconstruction, traçabilité) | Git, conventions, étiquettes de version (section 7) | D09 |
| Gestion des besoins : attributs, traçabilité amont/entre besoins/aval, versionnement, configuration | Registre des besoins et matrice (section 5) | D05, D25 |
| Contrôle qualité (statique, dynamique) et assurance qualité (plan) ; types de relectures | Revues structurées, analyse statique, tests ; plan qualité | D08, D23 |

### 1.3 Chapitre 2 – Modèles de développement

| Notion du cours | Règle appliquée | Preuve |
|---|---|---|
| Modèles linéaires (cascade, V, Y) et leurs limites (effet tunnel, big bang) | Non retenus seuls ; **idée du V conservée** : les tests sont préparés pendant les phases amont et exécutés ensuite, aux quatre niveaux (unitaire, intégration, validation/système, acceptation) | D16 |
| Prototypage | Prototype d'architecture (D17) + maquettes (D06) pour valider tôt | D06, D17 |
| **Modèle itératif et incrémental à partir d'une conception préalable** | **Modèle retenu** (section 2) ; trois incréments (CDC §12) | D04 |
| Spirale : risques humains, organisationnels, technologiques | Registre de risques revu à chaque itération | D03 |
| Agile : manifeste, principes ; clean code / craftsmanship | Pratiques agiles retenues (section 2.3) et règles de code propre (section 10) | D18 |
| Choix d'un modèle selon le projet | Justification écrite du choix | D04 (section « Choix du cycle de vie ») |

### 1.4 Chapitre 3 – Méthodes émergentes

| Notion du cours | Règle appliquée | Preuve |
|---|---|---|
| (R)UP : 4 phases (lancement, élaboration, construction, transition), jalons, itérations | Structure du canevas (section 4) | Rapports de jalon |
| (R)UP : guidage par les cas d'utilisation, centrage sur l'architecture, 4+1 vues | Modèle des cas d'utilisation ; modèles d'analyse, conception, déploiement, implantation, test (tableau 4.2) | D11 à D16 |
| (R)UP : traiter d'abord les cas risqués, critiques, représentatifs | Ordre de réalisation dans chaque incrément (section 4.3) | D04 |
| (R)UP : pilotage par les risques, gestion des exigences, maîtrise des modifications, évaluation continue de la qualité, modélisation UML | Respectivement D03, D05, A.7, D23/D21, D10–D13 | — |
| XP : valeurs et douze pratiques | Pratiques retenues / adaptées / écartées justifiées (section 2.3) | D04, D18 |
| Scrum : rôles, product backlog, sprint backlog, burndown, réunions | Version allégée pour 3 personnes (section 2.4) | D24 |

### 1.5 Chapitre 4 – Assurance qualité et tests

| Notion du cours | Règle appliquée | Preuve |
|---|---|---|
| AQL préventive vs tests (détection) | Les deux sont planifiés ; AQL = plan qualité + revues ; tests = plan de test | D08, D16 |
| Plan qualité : produit visé, objectifs mesurables, exclusions, période de validité | Contenu minimal imposé (A.9) | D08 |
| Méthodes d'évaluation : formelles, métriques, revues/inspections | Métriques (section 6.4) et revues (6.3) retenues ; méthodes formelles **écartées** (réservées aux logiciels critiques) | D08 |
| Tester = chercher des erreurs ; on ne peut pas tout tester | Tests négatifs au moins aussi nombreux que les tests nominaux ; critères d'arrêt explicites | D16 |
| Types et niveaux de test ; non-régression | Section 8.2 | D16, D21 |
| Choix des données : classes d'équivalence, cas limites, profil opérationnel | Section 8.4 | D16 |
| Couverture fonctionnelle et structurelle ; « un critère d'arrêt n'est pas une fin de test » | Section 8.5 | D21 |
| Problème de l'oracle ; assertions | Oracle automatique (assertions) ; valeurs attendues issues de SPEC §10 | A.4 |
| Difficulté psychologique (tester est destructif) | Relecteur ≠ auteur ; tests écrits avant le code | D23 |

---

## 2. Processus de développement retenu

### 2.1 Modèle de cycle de vie

**Itératif et incrémental à partir d'une conception globale préalable** (CDC §12 ; cours, chapitre 2, III.1), organisé selon les quatre phases du (R)UP :

| Phase (R)UP | Contenu pour SIGIH | Jalon |
|---|---|---|
| **Lancement** | Vision, besoins, périmètre, risques, planification, maquettes, plans (qualité, configuration) | **G1** |
| **Élaboration** | Modèles (métier, cas d'utilisation, domaine, application), architecture, plan et cahiers de test, prototype d'architecture | **G2** |
| **Construction** | 3 incréments : (1) M1+M2, (2) M3+M4, (3) M5+tableau de bord | **G3a, G3b, G3c** |
| **Transition** | Tests système, recette, manuels, installation, sauvegarde, bilan | **G4** |

### 2.2 Justification du choix (à reprendre dans D04)

- Besoins stables et bien connus (périmètre figé, CDC et SPEC écrits) : une conception globale préalable est possible.
- Taille moyenne, équipe de trois, délai limité : développement par incréments pour obtenir tôt un système qui fonctionne.
- Risque principal : la cohérence des stocks et de la facturation. Les fonctions risquées et critiques sont réalisées en premier dans chaque incrément.
- Cascade et V seuls écartés : l'effet tunnel et le « big bang » d'intégration sont trop risqués pour une petite équipe.

### 2.3 Pratiques XP

| Pratique XP | Décision | Application |
|---|---|---|
| Développement dirigé par les tests | **Retenue** | Tests écrits avant le code (section 8.6) |
| Intégration continue | **Retenue** | Pipeline automatique à chaque envoi (section 7.4) |
| Remaniement (refactoring) | **Retenue** | Après chaque test vert, sans changer le comportement |
| Conception simple, YAGNI | **Retenue** | Ne rien coder qui ne soit dans SPEC |
| Règles de codage et de nommage | **Retenue** | Section 10 |
| Livraisons fréquentes | **Retenue** | Une version étiquetée par incrément et par fin de sprint |
| Rythme soutenable | **Retenue** | Charge du sprint calibrée sur la vélocité mesurée |
| Programmation en binôme | **Adaptée** | Remplacée par la relecture croisée obligatoire (6.3) |
| Appropriation collective du code | **Adaptée** | Tout membre peut modifier tout module, via demande de fusion relue |
| Client sur site | **Adaptée** | Le MOA valide aux jalons ; scénario de recette écrit à l'avance |
| Métaphore | **Écartée** | Remplacée par le glossaire (D02) |

### 2.4 Scrum allégé (équipe de 3)

- **Product backlog** : liste des EF de SPEC §6, chacune sous forme de user story (A.5), priorisée par MoSCoW puis par risque.
- **Sprint** : durée fixée par l'équipe, **de 2 à 4 semaines** (cours : 2 à 4). Chaque incrément contient un ou plusieurs sprints. Une fois le sprint lancé, son but ne change pas, la qualité n'est pas négociable.
- **Sprint backlog** : tableau « À faire / En cours / Fait » ; une tâche est « Fait » seulement si la **Definition of Done** (A.11) est entièrement satisfaite.
- **Estimation** : points relatifs (1, 2, 3, 5, 8), jamais en jours.
- **Burndown** : graphique du sprint (points restants par jour ouvré) et du produit (points restants par sprint).
- **Réunions** : planification de sprint, point quotidien (15 minutes), revue de sprint, rétrospective. Compte rendu dans le rapport d'itération (A.10).

---

## 3. Récapitulatif des livrables

Chaque livrable porte un identifiant (D01…D36), un fichier d'arrivée (section 11), une phase et une référence au cours.

| ID | Livrable | Phase | Chap. |
|---|---|---|---|
| D01 | Document de vision et contrôle de conformité du CDC/SPEC (IEEE 830) | Lancement | 1, 3 |
| D02 | Glossaire du projet (consolidé) | Lancement | 3 |
| D03 | Registre des risques | Lancement (puis suivi) | 2, 3 |
| D04 | Plan de projet : planning, choix du cycle de vie, product backlog initial | Lancement | 1, 2 |
| D05 | Registre des besoins + matrice de traçabilité | Lancement (puis suivi) | 1 |
| D06 | Maquettes des IHM | Lancement | 1 |
| D08 | Plan qualité logiciel | Lancement | 4 |
| D09 | Plan de gestion de configuration | Lancement | 1 |
| D10 | Modèle des processus métier | Élaboration | 1 |
| D11 | Modèle des cas d'utilisation (diagramme + fiches) | Élaboration | 3 |
| D12 | Modèle du domaine | Élaboration | 1 |
| D13 | Modèle de l'application et de conception (classes, états, séquences) | Élaboration | 1, 3 |
| D14 | Dossier d'architecture (4+1 vues, déploiement, patrons) | Élaboration | 1, 3 |
| D15 | Modèle de données physique | Élaboration | 1 |
| D16 | Plan de test et cahiers de test (écrits avant le code) | Élaboration | 1, 4 |
| D17 | Prototype d'architecture | Élaboration | 2, 3 |
| D18 | Standards de codage | Élaboration | 3 |
| D20 | Code source versionné | Construction | 1 |
| D21 | Tests automatisés, rapports d'exécution et de couverture | Construction | 4 |
| D22 | Notes de version (par version) | Construction | 1 |
| D23 | Rapports de revue | Construction | 1, 4 |
| D24 | Rapports d'itération (burndown, anomalies, risques, rétrospective) | Construction | 3 |
| D25 | Mise à jour de la traçabilité | Construction | 1 |
| D26 | Documentation de l'API (OpenAPI) | Construction | 1 |
| D30 | Rapports de tests système et procès-verbal de recette | Transition | 1, 4 |
| D31 | Manuel utilisateur par rôle + aide en ligne | Transition | 1 |
| D32 | Guide d'installation et paquet de déploiement | Transition | 1 |
| D33 | Procédure de sauvegarde et de restauration | Transition | 1 |
| D34 | Plan de maintenance et registre des évolutions futures | Transition | 1 |
| D35 | Bilan de projet | Transition | 0 |
| D36 | Dossier de conformité au génie logiciel (table section 1 complétée par les preuves) | Transition | 0–4 |

---

## 4. Phases, activités et critères de sortie

### 4.1 Phase Lancement (jalon G1)

**Entrées :** CDC, SPEC, UML.
**Activités et livrables :**

1. **D01 – Contrôle de conformité et vision.**
   - Vérifier que CDC + SPEC couvrent le plan **IEEE 830** : (1) Introduction : but, portée (ce que le système fait et ne fait pas), définitions, références, vue d'ensemble ; (2) Description générale : perspective, fonctions, **caractéristiques des utilisateurs**, contraintes, hypothèses et dépendances ; (3) Besoins spécifiques : interfaces externes, gestion des données, exigences qualité ; (4) références bibliographiques ; (5) annexes ; (6) table des matières. Ajouter aussi : budget et planning prévisionnel, déploiement/exploitation/maintenance, formation, **responsabilités MOA et MOE**.
   - Vérifier les rubriques du document d'expression des besoins : positionnement stratégique, utilisateurs (nombre total et simultané, localisation, compétences), services attendus et priorités, évolutions prévisibles, contexte technique, contraintes d'exploitation, échéances.
   - Produire la liste des **écarts** et les combler dans un **document complémentaire** (sans modifier CDC ni SPEC), ou les consigner dans `QUESTIONS.md`.
   - Rédiger la vision (1 à 2 pages) : problème, buts, périmètre, fonctionnalités principales, contraintes.
   - Vérifier que chaque **but** est raffiné en exigences **mesurables et vérifiables** (exemple du cours : « facile à utiliser » → « fonctions utilisables après une formation de 3 heures » et « pas plus de 2 erreurs par utilisateur et par jour »). Toute exigence non mesurable est signalée.
2. **D02 – Glossaire :** consolider les termes de CDC et SPEC ; aucun terme utilisé avec deux sens.
3. **D03 – Registre des risques :** classés **humains, organisationnels, technologiques** ; probabilité, impact, mesure, responsable (annexe A.3). Reprendre ceux du CDC §10 et en ajouter si nécessaire.
4. **D04 – Plan de projet :** découpage en phases, incréments (CDC §12), sprints, planning avec dates **à fournir par l'équipe** (si absentes : `QUESTIONS.md`), choix justifié du cycle de vie (2.2), product backlog initial.
5. **D05 – Registre des besoins :** section 5.
6. **D06 – Maquettes :** une maquette basse fidélité par écran de SPEC §7 (format libre : wireframe image, HTML statique ou schéma textuel), avec la liste des actions et des données affichées ; **validation MOA obligatoire**.
7. **D08 – Plan qualité :** section 6.
8. **D09 – Plan de configuration :** section 7.

**Critères de sortie G1 :**
- [ ] D01 à D09 existent ; aucun écart IEEE 830 non traité ou non consigné.
- [ ] Toutes les EF et ENF figurent dans le registre des besoins avec priorité MoSCoW.
- [ ] Les maquettes de tous les écrans sont validées par le MOA.
- [ ] `QUESTIONS.md` ne contient aucune question bloquante sans réponse.

### 4.2 Phase Élaboration (jalon G2)

**Objectif :** stabiliser les besoins, concevoir, préparer les tests, valider l'architecture.

**Activités et livrables (correspondance avec les modèles du (R)UP) :**

| Modèle (R)UP | Livrable | Contenu exigé |
|---|---|---|
| Modèle des besoins | **D10** Processus métier | Diagramme d'activités du flux « modèle → paiement » avec acteurs (qui fait quoi, quand) |
| Modèle des cas d'utilisation | **D11** | Un diagramme de cas d'utilisation par rôle ; **une fiche par cas** (A.2), un cas par EF ; acteurs conformes à SPEC §2 |
| Modèle d'analyse | **D12** Domaine | Diagramme de classes **sans opérations** : concepts métier, attributs, associations |
| Modèle de conception | **D13** Application | Diagramme de classes avec opérations, classes frontière et contrôleur (UML corrigé et complété) ; **diagrammes d'états** (ordre de fabrication, commande, facture, paiement, conformes à SPEC §5) ; **diagrammes de séquence** : clôture d'ordre, livraison, émission de facture, enregistrement d'un paiement |
| Modèle de déploiement | **D14** | Nœuds : navigateur, serveur web/application, base de données ; flux ; sécurité |
| Modèle d'implantation | **D14** | Composants et structure du code (section 11), dépendances entre applications Django |
| Modèle de test | **D16** | Plan de test et cahiers de test (section 8) |
| — | **D15** Données | Schéma physique (tables, clés, contraintes d'unicité et d'intégrité de SPEC §4) |
| — | **D17** Prototype d'architecture | Squelette exécutable de bout en bout : connexion (EF1.1) + droits (EF1.3) + une tranche verticale simple (EF2.1) + pipeline d'intégration continue + premier test de chaque niveau |
| — | **D18** Standards de codage | Section 10 |

**Dossier d'architecture (D14) – contenu minimal :** vues 4+1 (besoins, analyse, conception, déploiement, implantation, tests) ; justification des choix techniques (Next.js, Django REST Framework, PostgreSQL, JWT, WeasyPrint/ReportLab) reliée aux ENF ; **patrons de conception** identifiés et justifiés (au minimum : couche de services, organisation modulaire en couches ; tout autre patron utilisé doit être nommé avec problème et solution) ; description des composants et de leurs relations.

**Cohérence obligatoire des modèles :** toute entité, tout attribut, tout statut, toute multiplicité de D12, D13, D15 et UML doit correspondre à SPEC §4 et §5. Produire une **table d'écarts** (vide en fin de phase).

**Critères de sortie G2 :**
- [ ] D10 à D18 existent et sont cohérents entre eux et avec SPEC (table d'écarts vide).
- [ ] Au moins 80 % des cas d'utilisation sont détaillés ; 100 % pour les cas de priorité Must.
- [ ] Le cahier de test couvre 100 % des EF de priorité H (au moins un test nominal et un test d'erreur chacune).
- [ ] Le prototype d'architecture s'exécute et son pipeline est vert.
- [ ] Revue structurée de la spécification et des modèles réalisée (A.8) ; défauts corrigés ou consignés.
- [ ] Validation MOA/équipe du dossier d'architecture.

### 4.3 Phase Construction (jalons G3a, G3b, G3c)

La construction se fait **par incrément** (CDC §12). Chaque incrément livre un produit **testé, documenté et exécutable**.

| Incrément | Modules | EF | Jalon |
|---|---|---|---|
| 1 | M1, M2 | EF1.1 à EF1.4, EF2.1 à EF2.4 | **G3a** |
| 2 | M3, M4 | EF3.1 à EF3.6, EF4.1 à EF4.7 | **G3b** |
| 3 | M5 + tableau de bord + tests d'ensemble | EF5.1 à EF5.8, EF6.1 à EF6.3 | **G3c** |

**Ordre de réalisation dans un incrément (cours : traiter d'abord le risqué, le critique, le représentatif) :**
1. Fonctions qui modifient le stock ou les montants (atomicité, règles RG7, RG8, RG11 à RG16).
2. Fonctions qui dépendent de la précédente.
3. Consultations, listes, filtres, PDF, tableau de bord.
4. EF de priorité F (EF4.7) en dernier, **seulement si** toutes les EF H et M sont terminées.

**Micro-processus de chaque user story (obligatoire) :**
1. Relire l'EF dans SPEC §6 et les RG liées.
2. Écrire les **tests d'abord** (nominal, erreurs, droits, limites) ; vérifier qu'ils échouent.
3. Implémenter le minimum pour les faire passer (backend, puis frontend conforme à la maquette).
4. Remanier sans changer le comportement.
5. Lancer **tous** les tests (non-régression) ; ils doivent être verts.
6. Faire relire par le relecteur (6.3).
7. Fusionner avec un message de commit référencé (section 7.2).
8. Mettre à jour la traçabilité (D25), l'API (D26) et la documentation utilisateur de la fonction.
9. Vérifier la Definition of Done (A.11) avant de passer la tâche à « Fait ».

**Livrables de chaque incrément :** code étiqueté (D20), tests et rapports (D21), notes de version (D22), rapports de revue (D23), rapport d'itération (D24), traçabilité à jour (D25), API documentée (D26).

**Critères de sortie G3x :**
- [ ] Toutes les EF H et M de l'incrément : Definition of Done satisfaite.
- [ ] Tous les tests de l'incrément et des incréments précédents sont verts (non-régression).
- [ ] Objectifs de couverture atteints (8.5), sans que cela prouve la fin du test.
- [ ] Aucune anomalie bloquante ouverte ; anomalies restantes listées dans les notes de version (« limites connues »).
- [ ] Revue des parties critiques par le relecteur effectuée.
- [ ] Démonstration au MOA, retour consigné.

### 4.4 Phase Transition (jalon G4)

**Activités et livrables :**
1. **D30 – Tests système et recette :** exécuter les tests système (SPEC complet) puis la **recette** avec le MOA : le **scénario de validation de SPEC §10** est exécuté pas à pas et chaque chiffre attendu est vérifié ; produire le procès-verbal de recette signé (ou non) par le MOA.
2. **D31 – Manuel utilisateur :** un chapitre par rôle (Administrateur, Direction, Responsable production et stock, Commercial/Comptable), avec captures ou descriptions d'écran, procédures pas à pas, messages d'erreur fréquents. Une **aide en ligne** minimale (page « Aide » par rôle) est intégrée à l'interface.
3. **D32 – Installation :** guide pas à pas et paquet de déploiement reproductible (script ou conteneurs, au choix de l'équipe) ; procédure de création du premier administrateur (SPEC §9.3).
4. **D33 – Sauvegarde et restauration** de la base (ENF4), testée une fois.
5. **D34 – Maintenance :** plan (trois formes : corrective, perfective/évolutive, adaptative), gabarits de remontée (A.6, A.7), registre des évolutions futures issu de la liste « Won't » (SPEC §11.2).
6. **D35 – Bilan :** CQFD (coûts, qualité, fonctionnalités, délais) prévus vs réalisés ; classification **succès / mitigé / échec** selon 9.4 ; métriques (6.4) ; leçons apprises.
7. **D36 – Dossier de conformité :** la table de la section 1 complétée, pour chaque ligne, par le lien vers la preuve (fichier, section).

**Critères de sortie G4 :**
- [ ] Recette réalisée, procès-verbal produit.
- [ ] D30 à D36 existent.
- [ ] Une personne autre que l'auteur a installé le système en suivant uniquement D32 et exécuté le scénario de SPEC §10.
- [ ] Utilisateurs informés des limites de la livraison (notes de version).

---

## 5. Gestion des besoins et traçabilité

### 5.1 Registre des besoins (D05)

Un fichier `docs/besoins/registre_besoins.md` (ou `.csv`) contenant **une ligne par EF et par ENF**, avec les attributs du cours :

| Attribut | Contenu |
|---|---|
| Identifiant | `EFx.y` ou `ENFn` (identiques à CDC/SPEC) |
| Nom | Intitulé court |
| Description | Renvoi à SPEC §6 (ne pas recopier) |
| Source | Besoin `Bn`, problème `Pn`, section du CDC |
| Priorité | MoSCoW : Must (H), Should (M), Could (F), Won't |
| Criticité | 1 (faible), 2 (moyenne), 3 (forte : stock, montants, sécurité) |
| Stabilité | Immuable, plutôt stable, plutôt volatil (justifiée en une phrase) |
| Version du besoin | Numéro incrémenté à chaque modification |
| Incrément | 1, 2 ou 3 |

Correspondance de priorité : **H = Must, M = Should, F = Could** ; la liste « Won't » reprend SPEC §11.2.

### 5.2 Matrice de traçabilité (D05, mise à jour D25)

Fichier `docs/besoins/matrice_tracabilite.md`, une ligne par exigence :

`Exigence → Source (amont) → RG liées → Cas d'utilisation → Classes → Écran(s) → Endpoint(s) → Tests → Commit/version → Statut`

- **Traçabilité amont :** d'où vient le besoin (problème, besoin du CDC).
- **Entre besoins :** liens entre exigences (ex. EF4.5 dépend de EF4.4).
- **Aval :** conception, code, tests.
- **Statut :** À faire / En cours / Fait / Vérifié (tests verts + revue) / Validé (MOA).

**Règle :** aucune exigence n'est « Fait » sans cellule « Tests » renseignée ; aucun test n'existe sans exigence associée.

### 5.3 Versionnement des besoins et changements

- Chaque modification d'un besoin crée une **nouvelle version** (numéro, date, auteur, motif) dans le registre.
- Une **configuration de besoins** = ensemble cohérent de versions (une par besoin) associé à une version du logiciel.
- Toute demande de changement suit le gabarit A.7 : analyse d'impact (modèles, code, tests, planning), décision MOA, puis mise à jour de **CDC, SPEC, UML** avant tout code.
- **Après le jalon G2, tout ajout de fonctionnalité est refusé** sauf décision écrite du MOA ; sinon il est inscrit dans le registre des évolutions futures.

---

## 6. Assurance et contrôle de la qualité

### 6.1 Plan qualité (D08) – contenu minimal

Produit visé : SIGIH V1 ; objectifs de qualité **mesurables** (6.2) ; exclusions (méthodes formelles, certification) ; période de validité (du lancement à la recette) ; activités de prévention (revues, standards, tests écrits d'avance) et de contrôle (analyse statique, tests, recette) ; responsabilités ; métriques à collecter (6.4).

### 6.2 Objectifs de qualité par critère (ISO/CEI 9126)

Les valeurs ci-dessous sont des **propositions** : l'équipe les valide ou les modifie au jalon G1. Chaque ligne a une méthode de vérification.

| Critère (ENF) | Sous-critères | Objectif mesurable | Vérification |
|---|---|---|---|
| **Capacité fonctionnelle** (ENF1, ENF2) | Aptitude, exactitude, sécurité | 100 % des EF H et M implémentées ; 0 écart de calcul sur les jeux d'essai de SPEC §10 ; 100 % des routes protégées par la matrice des droits | Matrice de traçabilité ; tests T-FAC, T-SEC |
| **Fiabilité** (ENF3, ENF4) | Maturité, tolérance aux fautes, possibilité de récupération | Aucun état incohérent après une opération interrompue (transactions atomiques) ; restauration de la base réussie une fois | Tests d'atomicité ; test de restauration |
| **Facilité d'utilisation** (ENF5, ENF6) | Compréhension, apprentissage, exploitation | Un utilisateur formé 3 heures exécute les fonctions de son rôle ; commande client saisissable en un nombre minimal de clics ; messages d'erreur en français et clairs | Essai avec un utilisateur n'ayant pas participé au projet ; revue des écrans |
| **Efficience** (ENF7, ENF8) | Comportement vis-à-vis du temps et des ressources | Écrans courants en moins de 3 s ; 10 utilisateurs simultanés sans dégradation notable | Test de performance et de charge léger (T-PERF) |
| **Maintenabilité** (ENF9, ENF10) | Analyse, modification, stabilité, test | Architecture en couches ; paramètres hors code ; couverture de tests selon 8.5 ; aucune duplication importante de logique métier | Analyse statique ; revue d'architecture |
| **Portabilité** (ENF11) | Installation, adaptation | Fonctionnement sur navigateurs courants ; installation par un tiers à partir du seul guide | Test d'installation (G4) |

### 6.3 Revues et inspections (contrôle statique)

Techniques du cours, à utiliser selon l'artefact :

| Technique | Efficacité (cours) | Usage dans SIGIH |
|---|---|---|
| Autocorrection | Faible | Interdite comme seule vérification |
| **Relecture croisée** | Plus efficace | **Obligatoire** : tout code fusionné est relu par un membre autre que l'auteur |
| Revue informelle (walkthrough) | Moyenne | Revue des maquettes et des manuels |
| **Revue structurée** (check-list + secrétaire) | Plus efficace | **Obligatoire** aux jalons G1, G2 (spécification, modèles) et pour la logique critique (stock, production, facturation, droits) |

Chaque revue produit un **rapport** (A.8) : artefact, relecteur, checklist appliquée, défauts (gravité, localisation), décision (accepté / corrections / refusé). Les checklists sont en annexe A.8.

**Rôle de l'IA :** elle prépare la checklist, applique l'analyse statique automatique (qualité de code, sécurité) et les tests, et **liste ses doutes**. L'IA **ne remplace pas** le relecteur humain.

### 6.4 Métriques

| Famille (cours) | Métriques collectées |
|---|---|
| **Produit** | Couverture de tests (instructions, branches) ; nombre d'anomalies par EF et par gravité ; nombre de tests (nominaux / négatifs) ; indicateurs de complexité fournis par l'outil d'analyse |
| **Processus** | Vélocité (points par sprint) ; burndown de sprint et de produit ; nombre de demandes de modification ; taux d'échec du pipeline |
| **Ressources** | Heures passées par membre et par activité ; écart prévu / réel par incrément |

Collecte à chaque sprint, présentée dans le rapport d'itération.

---

## 7. Gestion de configuration (D09)

### 7.1 Outil et structure

Dépôt **Git**. Identifier et versionner : code, tests, fichiers de configuration, scripts, **et tous les documents** (`docs/`, y compris CDC, SPEC, UML, modèles, manuels).

### 7.2 Branches, commits, versions

- Branches : `main` (versions livrées, protégée), `develop` (intégration), `feature/EFx.y-description`, `fix/ANOMALIE-n`, `docs/...`.
- Aucun envoi direct sur `main` ni sur `develop` : passage par demande de fusion avec relecture et pipeline vert.
- **Message de commit :** `EFx.y: verbe à l'infinitif + objet` (ex. `EF3.2: enregistrer une entrée de matières`) ; pour les corrections `FIX-n: …` ; pour les documents `DOC: …`. Un commit = une intention.
- **Étiquettes de version :** `v0.1` (fin incrément 1), `v0.2` (incrément 2), `v0.3` (incrément 3), `v1.0` (après recette). Chaque étiquette est accompagnée des notes de version (D22) et de la configuration de besoins correspondante (5.3).

### 7.3 Contrôle des changements

Un changement de code est lié à une exigence, une anomalie ou une demande de modification (A.6, A.7). Pas de changement « orphelin ».

### 7.4 Reconstruction et intégration continue

Le système doit pouvoir être **reconstruit à partir du dépôt seul**. Le pipeline automatique exécute à chaque envoi : installation, analyse statique, tests unitaires et d'intégration, mesure de couverture ; un pipeline rouge **bloque la fusion**.

### 7.5 Journal des modifications des documents

Fichier `docs/journal_modifications.md` : date, document, version, modification, motif, auteur, décision. Toute modification de CDC, SPEC ou UML y est enregistrée.

---

## 8. Stratégie de test (D16, D21)

### 8.1 Principes (cours, chapitre 4)

- Tester, c'est **exécuter le logiciel, en maîtrisant les entrées, en vérifiant que le comportement est celui attendu**, dans l'intention de **trouver des erreurs**.
- Le test **ne prouve pas** l'absence d'erreurs ; il peut seulement en révéler.
- Tout test comporte quatre éléments : **objectif**, **cas de test** (données d'entrée), **scénario** (suite d'actions), **oracle** (résultat attendu). Fiche en annexe A.4.
- Le nombre de tests **négatifs** (erreurs, refus, limites, droits) doit être **au moins égal** au nombre de tests nominaux.

### 8.2 Niveaux et types

| Niveau | Objet | Quand | Outils (exemples) |
|---|---|---|---|
| **Unitaire** | Fonctions, méthodes de modèles et de services | Pendant le codage (avant le code) | Framework de test du langage |
| **Intégration** | Interactions entre services, base de données, API | À chaque incrément | Tests d'API avec base de test |
| **Système / validation** | Système complet vs SPEC | Phase Transition | Tests de bout en bout |
| **Acceptation (recette)** | Système complet vs besoins du MOA | Fin Transition | Scénario SPEC §10 |
| **Non-régression** | Tous les tests précédents | À chaque fusion | Pipeline automatique |

Types complémentaires : **fonctionnel** (boîte noire, à partir de SPEC) ; **structurel** (boîte blanche, à partir du code) ; **sécurité** (droits) ; **robustesse** (entrées invalides) ; **performance et charge** ; **conformité** (messages, formats, références).

### 8.3 Tests obligatoires (liste minimale)

Chaque ligne devient au moins un test automatisé, identifié et tracé à son exigence.

| ID | Objet | Exigence / règle |
|---|---|---|
| T-STK-01 | Une sortie supérieure au stock est refusée, l'état n'est pas modifié | RG7 |
| T-STK-02 | Chaque mouvement porte quantité avant/après cohérentes, utilisateur, origine ; il est immuable | RG8 |
| T-STK-03 | Alerte : aucune alerte si seuil = 0 ; alerte si quantité = seuil ; alerte si quantité < seuil | RG9, EF3.4 |
| T-STK-04 | Entrée manuelle refusée sur un produit fini ou une matière inactive | EF3.2 |
| T-STK-05 | Ajustement négatif refusé s'il rend le stock négatif ; motif obligatoire | EF3.5 |
| T-OF-01 | Besoins de l'ordre 50 × (M, Bleu) + 30 × (L, Bleu) : tissu 144, fil 8, bouton 640 | RG10, SPEC §10 |
| T-OF-02 | Lancement refusé si une matière manque (message listant les manquants) ; aucune consommation créée | RG10, EF4.3 |
| T-OF-03 | Le lancement ne modifie pas le stock | EF4.3 |
| T-OF-04 | Déclaration de consommation : stock diminué, valeur réelle cumulée, mouvement `SORTIE_PRODUCTION` | EF4.4 |
| T-OF-05 | Clôture : exige au moins une consommation ; crée `ENTREE_PRODUCTION` ; irréversible | EF4.5, RG11 |
| T-OF-06 | Annulation possible seulement en `PLANIFIE` | RG11, EF4.6 |
| T-OF-07 | Création refusée si modèle inactif, sans variante ou sans ligne de nomenclature | RG4 |
| T-VTE-01 | Confirmation refusée si stock de produits finis insuffisant | RG12 |
| T-VTE-02 | Sans réservation : deux commandes confirmées sur le même stock ; la seconde livraison est refusée | RG12 |
| T-VTE-03 | Livraison atomique : si une ligne est insuffisante, aucune sortie n'est enregistrée | RG13 |
| T-VTE-04 | Commande confirmée non modifiable ; commande livrée non annulable | §5.4 SPEC |
| T-FAC-01 | Facture de 365 000 FCFA HT à 19,25 % : TVA 70 263, TTC 435 263 (arrondi demi supérieur, un seul arrondi) | RG17, SPEC §5.2 |
| T-FAC-02 | Une seule facture non annulée par commande ; réémission possible après annulation | RG14 |
| T-FAC-03 | Paiement de 235 264 refusé (solde 235 263) ; statuts EMISE → PARTIELLEMENT_PAYEE → PAYEE | RG15 |
| T-FAC-04 | Annulation d'un paiement recalcule le statut ; facture annulable seulement si EMISE | RG14, EF5.6 |
| T-FAC-05 | Facture immuable après émission | RG14 |
| T-SEC-01 | **Matrice des droits** : pour chaque rôle et chaque route de SPEC §8, réponse attendue (200 ou 403) ; test généré à partir de la matrice | EF1.3 |
| T-SEC-02 | Mot de passe à changer : toute route sauf `me`, `logout`, `changer-mot-de-passe` répond 403 | RG3, EF1.4 |
| T-SEC-03 | Compte désactivé refusé immédiatement ; impossible de désactiver son compte ou le dernier administrateur | RG1, EF1.2 |
| T-SEC-04 | CC ne reçoit ni seuil, ni nomenclature, ni matières ; DIR n'a aucun droit d'écriture | SPEC §3 |
| T-SEC-05 | Identifiant unique insensible à la casse ; mot de passe d'au moins 8 caractères | EF1.2 |
| T-DASH-01 | Chaque rôle reçoit uniquement ses blocs ; ADM reçoit 403 | EF6.3 |
| T-DASH-02 | Indicateurs : ventes du mois, total facturé, reste à encaisser calculés selon SPEC | EF6.2 |
| T-REF-01 | Références uniques, format conforme, séquence annuelle, génération concurrente sans doublon | SPEC §4.2 |
| T-ATO-01 | Atomicité : une erreur au milieu de EF4.5, EF5.4 ou EF5.5 n'enregistre rien | ENF3 |
| T-PERF-01 | Écrans courants en moins de 3 s ; 10 utilisateurs simultanés | ENF7, ENF8 |
| T-ACC-01 | **Scénario de recette SPEC §10** exécuté intégralement, chiffres exacts | Recette |

### 8.4 Choix des données de test

- **Classes d'équivalence** et **valeurs limites** pour chaque champ (SPEC §4) : valeur valide typique, minimale, maximale, juste en dessous / au-dessus, vide, de mauvais type.
- **Cas limites métier :** quantité = stock exactement ; quantité = stock + 1 ; seuil = quantité ; montant payé = TTC ; paiement égal au solde moins 1.
- **Profil opérationnel :** plus une fonction est critique ou utilisée, plus elle reçoit de tests : priorité aux fonctions de stock, de production et de facturation.
- Jeux de données **versionnés** dans `tests/fixtures/`, incluant ceux de SPEC §10.

### 8.5 Critères d'arrêt et couverture

| Couverture | Objectif proposé |
|---|---|
| **Fonctionnelle** (à partir de SPEC) | 100 % des EF H et M ont au moins un test nominal et un test d'erreur ; chaque RG a au moins un test |
| **Structurelle** (à partir du code) | Services métier (stock, production, ventes, facturation) : instructions ≥ 80 % et branches ≥ 70 % ; reste du code : instructions ≥ 60 % |
| **Défauts** | Tendance du nombre d'anomalies trouvées par sprint suivie dans D24 |

**Rappel du cours à inscrire dans le plan de test :** atteindre un critère de couverture **ne signifie pas** que le test est fini ni que toutes les erreurs sont trouvées ; tant que le critère n'est pas atteint, le test n'est pas fini. Les cas non couverts sont analysés (code mort, cas manquant).

### 8.6 Développement dirigé par les tests et oracle

- Les tests sont écrits **avant** le code (cycle : test rouge → code minimal → test vert → remaniement).
- **Oracle automatique :** assertions dans les tests ; valeurs attendues calculées **à la main** à partir de SPEC (§5, §10), jamais recopiées depuis le code testé.
- Pour tout test dont le résultat attendu est incertain, écrire la question dans `QUESTIONS.md` plutôt que de choisir.

### 8.7 Gestion des anomalies

Chaque anomalie : rapport (A.6), gravité (bloquante, majeure, mineure), exigence concernée, cause, correction, **test de non-régression ajouté**. Aucune anomalie n'est corrigée sans test qui la reproduit.

---

## 9. Gestion de projet (D04, D24, D35)

### 9.1 Planification

Phases, incréments, sprints, jalons avec dates. Estimation en points ; capacité d'un sprint calculée sur la vélocité mesurée. Les dates calendaires sont **fournies par l'équipe** ; ne pas les inventer.

### 9.2 Rapport d'itération (fin de chaque sprint)

Contenu : but du sprint et résultat ; stories terminées / non terminées ; burndown ; anomalies ouvertes / fermées ; métriques (6.4) ; risques mis à jour ; décisions ; **rétrospective** (ce qui a bien marché, moins bien, actions d'amélioration).

### 9.3 Gestion des risques

Le registre (D03) est revu à chaque sprint : nouveaux risques, probabilité et impact réévalués, mesures appliquées. Rappel des trois familles du cours (humains, organisationnels, technologiques).

### 9.4 Critères de succès du projet (classification du cours)

| Résultat | Définition |
|---|---|
| **Succès** | Livré dans les délais, sans dépassement du budget (temps de l'équipe) et avec **toutes** les fonctionnalités de priorité H et M de V1 |
| **Mitigé** | Livré et opérationnel, mais avec moins de fonctionnalités que prévu ou un dépassement notable des délais |
| **Échec** | Abandonné ou livré et non utilisable |

Le bilan (D35) classe le projet selon ces définitions, chiffres à l'appui.

### 9.5 Contre-mesures aux mythes du développement

| Mythe (cours) | Règle |
|---|---|
| Un énoncé vague suffit pour commencer à coder | Aucun code avant G2 (sauf prototype) ; spécification relue |
| Les besoins changent, mais le logiciel est flexible | Coût d'un changement estimé dans A.7 ; gel du périmètre après G2 |
| Quand le programme tourne, c'est fini | Maintenance prévue (D34) ; documentation à jour |
| Impossible de vérifier la qualité avant l'exécution | Revues de la spécification, des modèles et du code |
| Ajouter des programmeurs accélère un projet en retard | En cas de retard : réduire le périmètre (Could puis Should) plutôt que surcharger l'équipe |

---

## 10. Standards de conception et de codage (D18)

### 10.1 Architecture

Architecture en couches imposée par ENF9 : **frontend** (Next.js) → **API** (Django REST Framework) → **services métier** → **accès aux données** (ORM, PostgreSQL). Une application Django par module (M1 à M5) et une pour le tableau de bord. Les règles métier résident dans les **services** (jamais dans les vues, ni dans le frontend). Les dépendances entre modules suivent UML.

### 10.2 Règles de code propre

- Noms explicites, en français sans accents pour les termes métier (conformes à SPEC) ; pas d'abréviations obscures.
- Fonctions courtes, une seule responsabilité ; pas de logique dupliquée.
- Pas de valeurs « magiques » : constantes et paramètres de configuration (SPEC §9.2).
- Gestion explicite des erreurs avec les codes et messages de SPEC §6 et §8.
- Aucune donnée sensible en clair dans le code ni dans le dépôt.
- Pas de code mort, pas de fonctionnalité non spécifiée (YAGNI).
- Commentaires pour expliquer le **pourquoi** (renvoi à l'exigence ou à la règle de gestion : `# RG7`), pas le **quoi**.
- Formatage et analyse statique automatiques, bloquants dans le pipeline.

### 10.3 Données

Migrations versionnées ; contraintes d'intégrité (unicité, clés étrangères, valeurs non négatives) **dans la base** en plus du code ; verrouillage des lignes d'articles pendant les mouvements de stock (SPEC §6 EF3.6).

---

## 11. Arborescence du dépôt et fichiers attendus

```
sigih/
├── docs/
│   ├── reference/            CDC, SPEC, UML (versionnés)
│   ├── QUESTIONS.md
│   ├── journal_modifications.md
│   ├── 01_lancement/         D01 vision et conformité, D02 glossaire, D03 risques, D04 plan, D06 maquettes, D08 plan qualité, D09 plan de configuration
│   ├── besoins/              registre_besoins, matrice_tracabilite (D05, D25)
│   ├── 02_elaboration/       D10 à D18
│   ├── 03_construction/      D22 notes de version, D23 revues, D24 rapports d'itération, D26 API
│   ├── 04_transition/        D30 recette, D31 manuel, D32 installation, D33 sauvegarde, D34 maintenance, D35 bilan, D36 conformité
│   └── jalons/               rapports G1, G2, G3a, G3b, G3c, G4
├── backend/                  Django + DRF (applications m1_admin … m5_ventes, tableau_de_bord)
├── frontend/                 Next.js + Tailwind CSS
├── tests/                    unitaires, intégration, système, fixtures
├── .github/ ou équivalent    pipeline d'intégration continue
└── README.md                 présentation, installation rapide, liens vers docs/
```

---

## Annexe A – Gabarits

### A.1 Registre des risques (D03)

| ID | Famille (humain / organisationnel / technologique) | Description | Probabilité (1-3) | Impact (1-3) | Mesure | Responsable | État |
|---|---|---|---|---|---|---|---|

### A.2 Fiche de cas d'utilisation (D11)

- **Identifiant / nom :** UCx – … (lié à EFx.y)
- **Acteur principal / secondaires :** (rôles de SPEC §2)
- **But :**
- **Préconditions :**
- **Scénario nominal :** étapes numérotées
- **Scénarios alternatifs et d'erreur :** (messages de SPEC §6)
- **Postconditions :**
- **Règles de gestion :** RGn
- **Écran(s) et endpoint(s) :**

### A.3 Fiche de risque détaillée (si nécessaire)

Risque, cause, conséquence, indicateur d'alerte, plan de réduction, plan de secours.

### A.4 Fiche de test (D16)

| Champ | Contenu |
|---|---|
| Identifiant | T-… |
| Niveau / type | unitaire, intégration, système, acceptation ; fonctionnel, structurel, sécurité… |
| Exigence / règle | EFx.y, RGn |
| **Objectif** | Ce qui est vérifié |
| **Cas de test** | Données d'entrée (jeu de données référencé) |
| **Scénario** | Suite d'actions |
| **Oracle** | Résultat attendu, **justifié par une section de SPEC** |
| Résultat obtenu / statut | Réussi / Échoué ; date ; version testée |

### A.5 User story et backlog (D04)

`En tant que <rôle SPEC>, je veux <action> afin de <but>.`
Champs : identifiant (EFx.y), priorité MoSCoW, estimation (points 1-2-3-5-8), critères d'acceptation = « Traitement », « Résultat » et « Erreurs » de SPEC §6 pour cette EF, dépendances, incrément, état.

### A.6 Rapport d'anomalie (D34, 8.7)

Identifiant, date, version, exigence concernée, étapes pour reproduire, résultat obtenu, résultat attendu (source SPEC), gravité, auteur, correction, test de non-régression, état.

### A.7 Demande de modification / d'extension

Identifiant, demandeur, description, justification, exigences et livrables impactés, **coût estimé** (points) et effet sur le planning, décision du MOA (acceptée, refusée, reportée en évolution future), version des besoins créée, date.

### A.8 Rapport de revue et checklists (D23)

**En-tête :** artefact, version, relecteur, date, technique (relecture croisée, walkthrough, revue structurée), décision.

**Checklist – spécification et besoins** (défauts du cours) :
- [ ] **Bruit :** aucun élément inutile qui masque l'essentiel
- [ ] **Silence :** aucune caractéristique importante non décrite
- [ ] **Sur-spécification :** pas d'éléments de solution dans les besoins
- [ ] **Contradictions :** aucune entre CDC, SPEC, UML
- [ ] **Ambiguïtés :** un seul sens possible pour chaque phrase ; termes du glossaire
- [ ] **Références avant :** aucune information utilisée avant sa définition
- [ ] **Vœux pieux :** aucune exigence irréalisable ou non vérifiable
- [ ] Chaque exigence est mesurable, vérifiable, tracée

**Checklist – modèles (UML)** :
- [ ] Classes, attributs, types, multiplicités, énumérations conformes à SPEC §4
- [ ] Statuts et transitions conformes à SPEC §5
- [ ] Rôles et droits conformes à SPEC §3
- [ ] Modèle du domaine ⊂ modèle de l'application ; pas d'élément d'implantation dans le domaine

**Checklist – code :**
- [ ] Conforme à l'EF et aux RG citées ; aucune fonctionnalité en plus
- [ ] Contrôle des droits côté serveur
- [ ] Validation des entrées ; messages d'erreur conformes
- [ ] Opérations multi-tables atomiques ; verrous sur le stock
- [ ] Noms, taille des fonctions, absence de duplication
- [ ] Tests présents (nominal, erreurs, droits, limites) et verts
- [ ] Aucune donnée sensible en clair

### A.9 Contenu du plan qualité

Produit visé ; objectifs mesurables (6.2) ; exclusions ; période de validité ; activités de prévention et de contrôle ; techniques de revue ; métriques ; rôles ; critères d'acceptation des livrables.

### A.10 Rapport de jalon / rapport d'itération

- Jalon, date, phase, version
- Livrables produits (liste avec liens)
- Critères de sortie : cochés, avec preuve
- Écarts, anomalies, risques ouverts
- Questions en attente (`QUESTIONS.md`)
- Métriques (6.4)
- **Demande de décision :** « Valider le jalon et passer à la phase suivante ? » (l'IA s'arrête ici)

### A.11 Definition of Done (une tâche n'est « Fait » que si tout est coché)

- [ ] Comportement conforme à SPEC §6 (traitement, résultat, erreurs, droits)
- [ ] Tests écrits avant le code ; nominaux, négatifs, droits, limites ; **tous verts**
- [ ] Non-régression : toute la suite de tests est verte
- [ ] Analyse statique sans erreur ; pipeline vert
- [ ] Relecture par un membre autre que l'auteur effectuée
- [ ] Écran conforme à la maquette validée (D06)
- [ ] Traçabilité (D25) et API (D26) à jour ; documentation utilisateur de la fonction rédigée
- [ ] Commit référencé à l'EF ; fusion par demande relue
- [ ] Aucune question ouverte dans `QUESTIONS.md` pour cette EF

### A.12 Format de `QUESTIONS.md`

| ID | Date | Document et section concernés | Question ou contradiction | Règle provisoire appliquée (la plus restrictive) | Décision (MOA/équipe) | Date de décision |
|---|---|---|---|---|---|---|