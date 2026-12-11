# Vision Produit et expression des besoins — Gestion des cours

## 1. Présentation du projet

**Nom du projet :** Application de gestion des cours
**Type :** Application web de gestion et de consultation des cours
**Objectif de l'atelier :** définir la valeur du produit, ses utilisateurs cibles, les besoins prioritaires et le périmètre de sa première version.

L'application permet de consulter la liste des cours et à un administrateur d'en ajouter. Les cours sont associés à un formateur et à une matière.

Le modèle de données du projet s'appuie sur trois entités principales :

- **Cours** : entité principale, avec un titre, une description et une durée.
- **Formateur** : personne qui encadre un ou plusieurs cours.
- **Matière** : permet de classifier les cours.

**Périmètre technique connu du projet :** interface en HTML, JavaScript et Tailwind CSS ; backend en PHP ; communication avec Fetch API ; stockage dans une base de données MySQL, avec PDO.

## 2. Vision Produit

### 2.1. Vision

> Pour les personnes qui souhaitent découvrir les cours disponibles, l'application de gestion des cours permet de consulter une liste claire. Elle permet également à l'administrateur d'ajouter des cours et de les associer à un formateur et à une matière.

### 2.2. Valeur apportée

- **Pour le visiteur :** consulter les cours et leurs informations principales.
- **Pour l'administrateur :** ajouter des cours avec leur durée, leur formateur et leur matière.

### 2.3. Problème auquel le produit répond

Sans une liste centralisée, il peut être difficile de connaître les cours proposés et les informations qui leur sont associées. L'application rassemble les cours dans un même espace et facilite leur consultation et leur gestion.

## 3. Personas

Les Personas ci-dessous sont des profils fictifs utilisés pour représenter les utilisateurs cibles. Ils servent de base de travail et pourront être validés ou ajustés après des échanges avec de vrais utilisateurs.

### 3.1. Persona 1 — Amine, visiteur

| Élément | Description |
|---|---|
| Profil | Amine, 22 ans, étudiant qui cherche à se renseigner sur les cours proposés. |
| Rôle | Visiteur de l'application. |
| Objectifs | Parcourir les cours disponibles et consulter leurs informations principales. |
| Besoins | Une liste facile à lire avec le titre et la description de chaque cours. |
| Contraintes | Il souhaite consulter rapidement les informations sans demander une liste manuellement. |
| Attentes | Des informations lisibles et des résultats compréhensibles. |

**Phrase représentative :** « Je veux consulter facilement les cours disponibles et leurs descriptions. »

### 3.2. Persona 2 — Sara, administratrice

| Élément | Description |
|---|---|
| Profil | Sara, 30 ans, responsable de la gestion des cours. |
| Rôle | Administratrice de l'application. |
| Objectifs | Ajouter des cours avec leurs informations et leurs associations. |
| Besoins | Un formulaire clair pour saisir le titre, la description, la durée, le formateur et la matière. |
| Contraintes | Les données saisies doivent être valides et les associations doivent correspondre à des éléments existants. |
| Attentes | Une gestion simple et des messages qui indiquent clairement le résultat d'une action. |

**Phrase représentative :** « Je veux ajouter facilement des cours complets et correctement classés. »

## 4. User Stories

Une User Story décrit un besoin du point de vue de la personne qui utilise le produit. Elle respecte le modèle :

> **En tant que** [type d'utilisateur], **je veux** [fonctionnalité], **afin de** [bénéfice recherché].

Les User Stories suivantes décrivent le périmètre de l'application et ses évolutions possibles. Les rôles fonctionnels sont proposés pour l'exercice et ne supposent pas la présence d'un système d'authentification.

### US01 — Consulter la liste des cours

**User Story :**  
En tant que visiteur, je veux consulter la liste des cours afin de découvrir les cours disponibles.

**Critères d'acceptation :**

1. La liste affiche les cours enregistrés dans la base de données.
2. Chaque élément présente au minimum le titre et la description du cours.
3. Si aucun cours n'est enregistré, un message indique que la liste est vide.
4. Si les données ne peuvent pas être chargées, un message d'erreur compréhensible est affiché.

**Priorité :** Haute — MVP.

### US02 — Ajouter un cours

**User Story :**  
En tant qu'administrateur, je veux ajouter un cours afin d'enrichir la liste des cours disponibles.

**Critères d'acceptation :**

1. L'administrateur peut saisir le titre, la description, la durée, le formateur et la matière du cours.
2. Le titre contient entre 4 et 100 caractères et la description est renseignée sans dépasser 500 caractères.
3. La durée est un nombre entier supérieur à zéro.
4. Après un ajout valide, le cours est enregistré et apparaît dans la liste.
5. Un message indique clairement le succès ou l'échec de l'opération.

**Priorité :** Haute — MVP.

### US03 — Associer un cours à un formateur et à une matière

**User Story :**  
En tant qu'administrateur, je veux associer un cours à un formateur et à une matière afin de préciser qui l'encadre et comment il est classé.

**Critères d'acceptation :**

1. Le formulaire propose les formateurs et les matières existants.
2. L'administrateur doit sélectionner un formateur et une matière avant l'enregistrement.
3. Le backend vérifie que les identifiants sélectionnés existent.
4. Si aucune option n'est disponible ou si une sélection est invalide, un message compréhensible est affiché.

**Priorité :** Haute — MVP.

### US04 — Modifier un cours

**User Story :**  
En tant qu'administrateur, je veux modifier les informations d'un cours afin de corriger ou d'actualiser ses données.

**Critères d'acceptation :**

1. L'administrateur peut sélectionner un cours existant et modifier ses informations.
2. Les mêmes validations que lors de la création sont appliquées.
3. Après l'enregistrement, les nouvelles informations apparaissent dans la liste.

**Priorité :** Moyenne — évolution.

### US05 — Supprimer un cours

**User Story :**  
En tant qu'administrateur, je veux supprimer un cours afin de retirer un cours qui ne doit plus apparaître.

**Critères d'acceptation :**

1. L'administrateur peut sélectionner un cours existant à supprimer.
2. Une confirmation est demandée avant la suppression.
3. Après confirmation, le cours n'apparaît plus dans la liste.

**Priorité :** Moyenne — évolution.

### US06 — Filtrer les cours par matière

**User Story :**  
En tant que visiteur, je veux filtrer les cours par matière afin de trouver plus facilement ceux qui m'intéressent.

**Critères d'acceptation :**

1. Le visiteur peut choisir une matière parmi celles disponibles.
2. La liste n'affiche que les cours associés à la matière sélectionnée.
3. Le visiteur peut réinitialiser le filtre pour consulter tous les cours.

**Priorité :** Moyenne — évolution.

### US07 — Consulter les cours d'un formateur

**User Story :**  
En tant que visiteur, je veux consulter les cours associés à un formateur afin de découvrir les cours qu'il encadre.

**Critères d'acceptation :**

1. Le visiteur peut sélectionner un formateur existant.
2. La liste affiche les cours associés à ce formateur.
3. Un état compréhensible est affiché si aucun cours ne lui est associé.

**Priorité :** Basse — évolution.

### US08 — Rechercher un cours par mot-clé

**User Story :**  
En tant que visiteur, je veux rechercher un cours par son titre afin de le retrouver rapidement.

**Critères d'acceptation :**

1. Le visiteur peut saisir tout ou une partie du titre.
2. La liste affiche les cours dont le titre correspond à la recherche.
3. Un message indique qu'aucun résultat n'a été trouvé si la recherche ne correspond à aucun cours.

**Priorité :** À réévaluer — hors du périmètre initial.

## 5. Définition du MVP

Le **MVP (Minimum Viable Product)** est la première version utilisable du produit. Il contient les fonctionnalités indispensables pour apporter une première valeur aux utilisateurs et vérifier que la solution répond à leur besoin.

### 5.1. Fonctionnalités incluses dans le MVP

| Fonctionnalité | Utilisateur concerné | Valeur apportée |
|---|---|---|
| Consulter la liste des cours | Visiteur | Découvrir les cours disponibles. |
| Ajouter un cours | Administrateur | Enrichir la liste avec de nouveaux cours. |
| Associer un formateur et une matière | Administrateur | Décrire et classifier correctement chaque cours. |

### 5.2. Fonctionnalités reportées aux versions futures

| Fonctionnalité future | Raison du report |
|---|---|
| Modification des cours | La création et la consultation constituent le premier périmètre ; la modification pourra être ajoutée ensuite. |
| Suppression des cours | À traiter après définition des règles de suppression et de conservation des données. |
| Filtrage par matière et par formateur | Amélioration de la navigation à planifier selon les besoins des utilisateurs. |
| Recherche par mot-clé | À évaluer après les premiers retours sur la consultation de la liste. |
| Gestion des comptes et des droits d'accès | À définir si l'application doit distinguer plusieurs catégories d'utilisateurs. |

**Limite du MVP :** le périmètre initial couvre la consultation des cours et leur ajout avec les informations et associations nécessaires. La modification, la suppression, la recherche et les filtres sont des évolutions possibles.

## 6. Synthèse

La vision de l'application est de simplifier la consultation et la gestion des cours. Les deux Personas principaux sont le visiteur, qui consulte la liste, et l'administrateur, qui ajoute les cours. Les User Stories décrivent le périmètre initial et les évolutions possibles ; leurs critères d'acceptation permettent de vérifier leur réalisation.

Le MVP se concentre sur la consultation des cours et leur ajout avec un formateur et une matière. La modification, la suppression, les filtres et la recherche pourront être étudiés dans les versions suivantes.

## 7. Vérification des critères de l'atelier

- [x] Vision Produit claire et orientée vers la valeur utilisateur.
- [x] Deux Personas distincts avec objectifs, besoins et contraintes.
- [x] Huit User Stories rédigées avec la syntaxe demandée.
- [x] Au moins deux critères d'acceptation vérifiables pour chaque User Story.
- [x] Fonctionnalités du MVP distinguées des évolutions futures.
