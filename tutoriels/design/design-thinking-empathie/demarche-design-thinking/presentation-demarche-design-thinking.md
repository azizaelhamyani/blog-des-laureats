---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  section {
    font-family: Arial, sans-serif;
    background: #ffffff;
    color: #233044;
    padding: 32px;
  }
  h1, h2 {
    color: #185ABC;
  }
  h1 {
    font-size: 2em;
  }
  strong {
    color: #185ABC;
  }
  section.title {
    background: #172B4D;
    color: #ffffff;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
  section.title h1, section.title h2 {
    color: #ffffff;
  }
  table {
    font-size: 0.78em;
  }
  pre {
    font-size: 0.78em;
    line-height: 1.15;
  }
---

<!-- _class: title -->

# Design Thinking

## Comprendre le besoin, cadrer le problème et tester une solution

### Application au projet individuel : plateforme de cours

---

# Pourquoi commencer par les utilisateurs ?

**Approche centrée sur la technique**

- Part de la technologie ou d'une solution déjà choisie.
- Risque de construire une fonctionnalité qui ne répond pas au besoin principal.

**Approche centrée sur l'utilisateur**

- Cherche à comprendre les personnes, leur contexte et leurs difficultés.
- Définit le problème avant de comparer des solutions.
- Vérifie les idées avec des prototypes et des tests.

> La technologie est un moyen de répondre à un besoin, pas le point de départ obligatoire.

---

# Les cinq phases du Design Thinking

| Phase | Rôle |
|---|---|
| **Empathie** | Comprendre les personnes et leur contexte. |
| **Définition** | Formuler le problème important à résoudre. |
| **Idéation** | Imaginer plusieurs réponses possibles. |
| **Prototypage** | Rendre une idée concrète et testable. |
| **Test** | Observer, recueillir des retours et apprendre. |

**Ce n'est pas une chaîne rigide :** un test peut nous faire revenir à la définition ou à l'empathie.

---

# Le Double Diamant en un schéma

## Chercher le bon problème, puis la bonne solution

```text
PROBLÈME FLOU
     │
    / \       DÉCOUVRIR — DIVERGER
   /   \      explorer les besoins
   \   /      DÉFINIR — CONVERGER
    \ /       cadrer le problème
     │
PROBLÈME CIBLÉ
     │
    / \       DÉVELOPPER — DIVERGER
   /   \      explorer plusieurs idées
   \   /      DÉLIVRER — CONVERGER
    \ /       tester, améliorer et choisir la suite
     │
SOLUTION TESTÉE
```

---

# Diamant 1 — trouver le bon problème

### 1. Découvrir — divergence

- Écouter les visiteurs qui cherchent un cours et les personnes qui gèrent le catalogue.
- Observer les situations réelles, les questions et les difficultés.
- Ne pas présumer que la première demande est le besoin profond.

### 2. Définir — convergence

- Regrouper les observations et séparer les faits des hypothèses.
- Choisir un besoin précis sur lequel agir.
- Formuler le problème du point de vue de la personne concernée.

---

# Diamant 2 — chercher la bonne solution

### 3. Développer — divergence

- Imaginer plusieurs façons de répondre au problème retenu.
- Comparer des options : fiches de cours, recherche, filtre, détails.
- Créer rapidement une ou plusieurs maquettes.

### 4. Délivrer — convergence

- Tester à petite échelle, observer et recueillir des retours.
- Écarter les pistes peu utiles ; améliorer celles qui fonctionnent.
- Décider de la prochaine étape selon les apprentissages.

---

# Cinq phases et Double Diamant

| Design Thinking | Double Diamant : correspondance principale |
|---|---|
| Empathie | Découvrir |
| Définition | Définir |
| Idéation | Développer |
| Prototypage | Développer |
| Test | Délivrer |

Cette correspondance est **indicative**, pas une équivalence parfaite. Le test peut révéler que le problème doit être redéfini ; le prototypage et les tests précoces peuvent se chevaucher.

---

# Application à la plateforme de cours

## Empathie → Définition

**À rencontrer :** visiteurs qui cherchent un cours et administrateur du catalogue.

**Questions ouvertes :**

- « Racontez-moi la dernière fois où vous avez cherché un cours. »
- « Quelles informations vous ont aidé ? Qu'est-ce qui vous a posé problème ? »

**Problème provisoire à valider :** une personne qui explore les cours a besoin de comprendre rapidement leur contenu et leur matière pour repérer les cours pertinents.

*Hypothèse de travail, pas un résultat d'entretien : confirmer ou reformuler après les échanges.*

---

# Idées à explorer, pas encore des exigences

À partir du besoin provisoire, l'équipe peut envisager plusieurs réponses :

- fiches de cours avec titre, résumé, durée et matière ;
- filtre par matière ;
- recherche par titre ;
- page de détail du cours ;
- formulaire administrateur avec validations claires.

**Avant de choisir :** vérifier ces pistes avec les besoins observés, puis en sélectionner une à prototyper.

---

# Prototype et test

**Prototype basse fidélité :** dessiner la liste des cours et une page de détail ; ajouter recherche ou filtre seulement si la recherche utilisateur le justifie.

**Consigne de test :**

> « Trouvez un cours qui pourrait vous intéresser et dites-moi ce que vous aimeriez savoir avant de le choisir. »

**Observer :** la personne trouve-t-elle un cours ? Comprend-elle les informations ? Que cherche-t-elle ensuite ?

Ne pas guider ni défendre la maquette : noter les faits, les hésitations et les questions.

---

# Pourquoi deux diamants ?

La séparation évite de résoudre trop vite le premier problème apparent.

1. **Découvrir et définir :** s'assurer que l'équipe travaille sur un problème important et bien compris.
2. **Développer et délivrer :** explorer différentes réponses, puis tester et améliorer les plus prometteuses.

**On peut revenir en arrière.** Si le test révèle un besoin différent, on rouvre le premier diamant.

---

# À retenir et références

- Comprendre les utilisateurs avant de décider quoi construire.
- **Diverger** pour explorer ; **converger** pour cadrer ou choisir.
- Prototyper tôt pour apprendre sans construire toute la solution.
- Itérer à partir d'observations réelles, sans présenter des hypothèses comme des faits.

**Références :** [Stanford d.school — Design Thinking Bootleg](https://dschool.stanford.edu/resources/design-thinking-bootleg) · [Design Council — The Double Diamond](https://www.designcouncil.org.uk/our-work/skills-learning/the-double-diamond/)
