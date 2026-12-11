---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  section {
    font-family: Arial, sans-serif;
    background: #ffffff;
    color: #1f2937;
    padding: 48px;
  }
  h1, h2 {
    color: #1d4ed8;
  }
  h1 {
    font-size: 2.1em;
  }
  h2 {
    font-size: 1.55em;
  }
  p, li {
    font-size: 0.92em;
  }
  section.lead {
    background: #19253f;
    color: #ffffff;
    text-align: center;
  }
  section.lead h1, section.lead h2 {
    color: #ffffff;
  }
  section.footer{
    background: #19253f;
    color: #ffffff;
  }
---

<!-- _class: lead -->
![Logo OFPPT](../../../../images/ofppt-logo.png) ![Logo SoliCode](../../../../images/solicode-logo.png)

# Vision Produit & User Stories

**Présenté par** : Elhamyani Aziza
**Encadré par** : ES-Sarraj Fouad

---

# Plan

1. Vision Produit
2. Personas cibles
3. User Stories
4. Critères d'acceptation
5. MVP et évolutions

---

# 1. Présentation du projet

- Application web de gestion et de consultation des cours
- Chaque cours possède un titre, une description et une durée
- Les cours sont associés à un formateur et à une matière

**Données principales :** Cours · Formateur · Matière  
**Technologies :** HTML, JavaScript, Tailwind CSS, PHP et MySQL (PDO)

---
<!-- uiodupodioa^poôpîpoaziopaiepoiazpazi -->

# 2. Vision Produit

> Consulter facilement les cours disponibles et permettre à l'administrateur d'en ajouter avec leurs informations et leurs associations.

**Valeur :**

- Visiteur : consulter les cours et leurs informations principales
- Administrateur : ajouter des cours complets et correctement classés

---
<!-- oz apiepoazipoaz iopazidklajsdopaz dzaiojopazza -->

# 3. Personas cibles

| Amine — Visiteur | Sara — Administratrice |
|---|---|
| 22 ans, étudiant | 30 ans, responsable de la gestion des cours |
| Consulte les cours proposés | Ajoute des cours et leurs informations |
| Veut une liste claire et facile à parcourir | Veut un formulaire clair et des données valides |

**Deux profils, deux besoins différents.**

<small>Ces rôles sont fonctionnels et ne supposent pas un système d'authentification.</small>

---

# 4. User Story : définition

Une fonctionnalité exprimée du point de vue utilisateur.

**Structure :**

> En tant que [utilisateur], je veux [action], afin de [bénéfice].

**Exemple :**

En tant qu'administrateur, je veux ajouter un cours afin d'enrichir la liste des cours disponibles.

---

# 5. User Stories — Périmètre initial

**US01 — Consulter les cours**  
Voir les cours enregistrés et leurs titres et descriptions.

**US02 — Ajouter un cours**  
Renseigner son titre, sa description et sa durée.

**US03 — Associer un cours**  
Sélectionner un formateur et une matière existants.

---

# 6. User Stories — Évolutions

**US04 — Modifier un cours**  
Corriger ou actualiser ses informations.

**US05 — Supprimer un cours**  
Retirer un cours qui ne doit plus apparaître.

**US06 — Filtrer par matière** · **US07 — Parcourir par formateur**  
**US08 — Rechercher un cours par titre**

---

# 7. Critères d'acceptation

Ils définissent comment vérifier une User Story.

**Exemple — Ajout d'un cours :**

- Le titre contient entre 4 et 100 caractères.
- La description est renseignée et ne dépasse pas 500 caractères.
- La durée est un entier supérieur à zéro.
- Le formateur et la matière sélectionnés existent.

**Un critère doit être concret et testable.**

---

# 8. MVP — Première version

**Inclus :**

- Consulter la liste des cours
- Ajouter un cours avec son titre, sa description et sa durée
- Associer le cours à un formateur et à une matière

**Objectif :** fournir une première version utile pour consulter et enrichir la liste des cours.

---
<!-- _class: footer -->
# 9. Évolutions futures

- Modification et suppression des cours
- Filtrage par matière et par formateur
- Recherche de cours par mot-clé
- Gestion des comptes et des droits d'accès

Ces fonctions pourront être priorisées après les premiers retours sur le périmètre initial.

