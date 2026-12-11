# Atelier Scrum — Créer, estimer et ordonner le Product Backlog

**Projet : Gestion des cours**
**Module : M5 — C.351**  
**Thème : Product Backlog, Story Points, MoSCoW, DoR et DoD**

---

## 1. Objectif de l'atelier

L'objectif est de transformer les besoins de l'application de gestion des cours en User Stories organisées, estimées et priorisées. Ce travail permet à l'équipe de savoir quelles fonctionnalités apporteront le plus de valeur et quelles conditions doivent être respectées avant de commencer ou de terminer une story.

Le projet est organisé autour de trois entités principales :

- **Cours** : entité principale, avec un titre, une description et une durée.
- **Formateur** : personne qui encadre un cours.
- **Matière** : catégorie à laquelle appartient un cours.

**Périmètre technique connu :** HTML, JavaScript et Tailwind CSS pour l'interface ; PHP pour le backend ; Fetch API pour la communication ; PDO avec une base de données MySQL pour le stockage.

Les rôles « Visiteur » et « Administrateur » utilisés dans les exemples ci-dessous sont des rôles fonctionnels proposés pour rédiger les stories. Ils sont à confirmer selon le périmètre final du projet.

## 2. Notions fondamentales

### 2.1 Product Backlog

Le Product Backlog est une liste ordonnée et évolutive de tout ce qui peut être nécessaire pour améliorer le produit : fonctionnalités, corrections et améliorations.

Le Product Owner est responsable de son contenu, de sa clarté et de son ordonnancement. Il tient compte de la valeur métier, des besoins des utilisateurs, des risques et des dépendances. Le backlog peut évoluer pendant le projet.

### 2.2 User Story

Une User Story exprime un besoin du point de vue d'un utilisateur. Une formulation simple est :

> En tant que **[rôle]**, je veux **[besoin]** afin de **[valeur / objectif]**.

Une story doit être accompagnée de critères d'acceptation qui permettent de vérifier le résultat attendu.

### 2.3 Story Points et suite de Fibonacci

Les Story Points mesurent l'effort **relatif** d'une User Story. L'équipe compare les stories selon leur complexité, la quantité de travail, les incertitudes et les vérifications nécessaires.

Pour cet atelier, l'échelle utilisée est :

| Story Points | Interprétation indicative |
|---:|---|
| 1 | Très simple, peu d'incertitude |
| 2 | Simple |
| 3 | Effort moyen |
| 5 | Complexe, plusieurs éléments à traiter |
| 8 | Très complexe ou incertaine ; à examiner et éventuellement découper |

La suite de Fibonacci (1, 2, 3, 5, 8) augmente progressivement les écarts entre les estimations. Plus une story est incertaine, moins l'équipe doit prétendre connaître précisément son effort.

**Les Story Points ne sont pas des heures ni des jours.** Ils ne donnent pas une durée ferme. Après plusieurs Sprints, l'équipe peut observer sa vélocité, c'est-à-dire le nombre de points réellement terminés par Sprint, pour mieux préparer les Sprints suivants.

### 2.4 Méthode MoSCoW

MoSCoW classe les besoins selon leur importance pour une version du produit :

| Priorité | Signification | Règle de décision |
|---|---|---|
| **Must Have** | Indispensable | Sans cette story, le produit ne répond pas à son objectif minimum. |
| **Should Have** | Important | Forte valeur, mais le produit peut fonctionner sans elle au départ. |
| **Could Have** | Souhaitable | Amélioration utile si la capacité le permet. |
| **Won't Have (pour cette version)** | Non retenu maintenant | Hors du périmètre de la version actuelle ; peut être réévalué plus tard. |

Le **MVP (Minimum Viable Product)** est une première version minimale utilisable qui apporte une valeur réelle. Il contient les fonctionnalités indispensables, et non toutes les idées possibles.

### 2.5 DoR et DoD

- **DoR — Definition of Ready :** conditions à respecter pour qu'une User Story soit suffisamment claire et préparée avant son entrée dans un Sprint.
- **DoD — Definition of Done :** conditions de qualité à respecter pour considérer une User Story comme terminée et intégrée au produit.

La DoR répond à : **« Peut-on commencer cette story ? »**  
La DoD répond à : **« Le travail est-il réellement terminé ? »**

## 3. Product Backlog de gestion des cours

Les estimations ci-dessous sont des estimations initiales proposées pour l'exercice. En Scrum, elles doivent être discutées et validées par l'équipe qui réalisera le travail. L'ordre tient compte de la priorité MoSCoW, de la valeur métier et des dépendances.

| Ordre | ID | User Story | Valeur métier | Estimation | MoSCoW |
|---:|---|---|---|---:|---|
| 1 | US01 | En tant que visiteur, je veux consulter la liste des cours afin de découvrir les cours disponibles. | Donner accès aux cours enregistrés. | 3 SP | Must |
| 2 | US02 | En tant qu'administrateur, je veux ajouter un cours afin d'enrichir le catalogue. | Permettre la création de cours complets. | 5 SP | Must |
| 3 | US03 | En tant qu'administrateur, je veux sélectionner le formateur et la matière d'un cours afin de préciser ses relations. | Garantir une classification complète des cours. | 2 SP | Must |
| 4 | US04 | En tant qu'administrateur, je veux modifier les informations d'un cours afin de corriger ou actualiser ses données. | Maintenir des informations fiables. | 3 SP | Should |
| 5 | US05 | En tant qu'administrateur, je veux supprimer un cours afin de retirer un cours qui ne doit plus apparaître. | Garder le catalogue à jour. | 2 SP | Should |
| 6 | US06 | En tant que visiteur, je veux filtrer les cours par matière afin de trouver plus facilement un cours qui m'intéresse. | Faciliter la découverte des cours. | 3 SP | Should |
| 7 | US07 | En tant que visiteur, je veux consulter les cours d'un formateur afin de connaître ses interventions. | Faciliter l'exploration des cours par formateur. | 2 SP | Could |
| 8 | US08 | En tant que visiteur, je veux rechercher des cours par mot-clé afin de trouver rapidement un besoin précis. | Accélérer la recherche dans le catalogue. | 5 SP | Won't Have — version actuelle |

### 3.1 Critères d'acceptation des stories du MVP

Ces critères rendent les stories Must vérifiables. Ils peuvent être détaillés avec le Product Owner avant le Sprint.

**US01 — Consulter la liste des cours (3 SP)**

- La page affiche les cours enregistrés dans la base de données.
- Chaque élément présente au minimum son titre et sa description.
- Un état compréhensible est affiché si le catalogue est vide ou si les données ne peuvent pas être chargées.

**US02 — Ajouter un cours (5 SP)**

- L'administrateur peut saisir le titre, la description, la durée, le formateur et la matière.
- Le titre contient entre 4 et 100 caractères.
- La description ne dépasse pas 500 caractères.
- La durée doit être supérieure à zéro.
- Après un ajout valide, le cours est enregistré dans la base de données.
- Le nouveau cours apparaît dans la liste.
- Un message indique le succès ou l'échec de l'opération.

**US03 — Sélectionner le formateur et la matière (2 SP)**

- Les listes proposent les formateurs et les matières existants.
- Le formulaire empêche la sélection d'une valeur vide.
- Le backend vérifie que les identifiants sélectionnés existent.
- Un message compréhensible apparaît si aucune option n'est disponible.

## 4. MVP proposé pour le Sprint 1

Pour construire une première version utilisable, le MVP proposé retient les trois stories Must :

| ID | Fonctionnalité | Points |
|---|---|---:|
| US01 | Consulter la liste des cours | 3 |
| US02 | Ajouter un cours | 5 |
| US03 | Sélectionner le formateur et la matière | 2 |
| | **Total estimé du périmètre MVP** | **10 SP** |

Ce périmètre permet de consulter les cours, d'ajouter un cours complet et de sélectionner ses relations. Les stories Should et Could pourront être prises en compte ensuite, selon la valeur et la capacité de l'équipe.

**Attention :** 10 SP est le total estimé du périmètre proposé, pas une garantie que tout pourra être terminé pendant le Sprint 1. Le Product Owner et l'équipe doivent vérifier la capacité réelle du Sprint et la DoR de chaque story avant de s'engager.

## 5. Definition of Ready (DoR)

Une User Story est considérée comme **Ready** lorsque les critères suivants sont vérifiés :

| N° | Critère vérifiable | Validation |
|---:|---|---|
| 1 | La story suit une formulation compréhensible : rôle, besoin et objectif. | ☐ |
| 2 | La valeur métier est expliquée. | ☐ |
| 3 | Les critères d'acceptation sont écrits et vérifiables. | ☐ |
| 4 | Le périmètre est clair ; les ambiguïtés importantes sont levées. | ☐ |
| 5 | Les dépendances et les données nécessaires sont identifiées. | ☐ |
| 6 | L'équipe comprend la story et peut poser ses questions. | ☐ |
| 7 | L'effort a été estimé collectivement en Story Points. | ☐ |
| 8 | La story est suffisamment petite pour être réalisée dans un Sprint. | ☐ |

**Règle :** si un critère essentiel manque, la story reste dans le Product Backlog et est clarifiée avant d'être sélectionnée pour un Sprint.

## 6. Definition of Done (DoD)

Une User Story est considérée comme **Done** uniquement lorsque les critères suivants sont vérifiés :

| N° | Critère vérifiable | Validation |
|---:|---|---|
| 1 | Le développement prévu dans la story est terminé. | ☐ |
| 2 | Tous les critères d'acceptation sont respectés. | ☐ |
| 3 | Les contrôles fonctionnels prévus ont été exécutés avec succès. | ☐ |
| 4 | Les données MySQL sont correctement lues ou mises à jour selon le besoin. | ☐ |
| 5 | Les erreurs et les cas attendus (données absentes ou invalides) sont traités. | ☐ |
| 6 | L'interface reste utilisable sur les tailles d'écran ciblées. | ☐ |
| 7 | Aucun défaut bloquant connu ne reste sur la fonctionnalité. | ☐ |
| 8 | Le code est relu et intégré à la version commune du projet. | ☐ |
| 9 | Les informations utiles à la prise en main sont mises à jour si nécessaire. | ☐ |

**Règle :** une story incomplète ou dont les critères ne sont pas vérifiés ne peut pas être déclarée Done.

## 7. Conclusion

Le Product Backlog de gestion des cours transforme les besoins en un plan de travail ordonné. Les Story Points aident l'équipe à comparer les efforts, MoSCoW permet d'identifier les fonctionnalités prioritaires et le MVP, tandis que la DoR et la DoD définissent les conditions de préparation et de qualité.

Le backlog reste évolutif : le Product Owner peut le réordonner lorsque les besoins, les retours ou les priorités changent.
