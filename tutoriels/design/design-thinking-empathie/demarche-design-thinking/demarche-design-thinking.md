# Atelier Design Thinking — De la compréhension du besoin au test d'une solution

**Projet support :** plateforme de cours

**Sujet :** démarche Design Thinking et modèle du Double Diamant
**Publics à étudier :** visiteurs qui recherchent des cours et administrateurs qui les gèrent

> Les exemples d'utilisateurs et de besoins de cette fiche sont des hypothèses de travail tirées du périmètre connu du projet. Ils ne constituent pas des résultats d'entretiens. Il faut les vérifier auprès d'utilisateurs réels avant de prendre des décisions de conception.

## 1. Objectifs de l'atelier

À la fin de l'atelier, vous pourrez :

- décrire les cinq modes du Design Thinking et leur caractère itératif ;
- distinguer la recherche du bon problème de la recherche d'une solution ;
- représenter les deux diamants et leurs mouvements de divergence et de convergence ;
- appliquer la démarche à la plateforme de cours, de la recherche utilisateur au test d'un prototype.

## 2. Design Thinking : une démarche centrée sur l'humain

Le Design Thinking est une démarche de résolution de problèmes qui commence par la compréhension des personnes concernées. L'équipe confronte ses idées aux besoins observés, imagine plusieurs réponses possibles, puis apprend en testant des prototypes.

Une démarche centrée sur la technique peut commencer par les technologies disponibles ou par une solution déjà choisie (« nous allons créer telle fonctionnalité »). Une démarche centrée sur l'utilisateur commence plutôt par des questions : qui rencontre une difficulté, dans quel contexte, et que cherche-t-il à accomplir ? La technologie est ensuite choisie pour répondre au problème retenu.

Les cinq phases ci-dessous sont des modes de travail, pas des étapes obligatoirement linéaires. Les résultats d'un test peuvent amener à prototyper autrement, à reformuler le problème ou à recueillir de nouvelles observations.

## 3. Les cinq phases

| Phase | Question principale | Activités possibles | Résultat attendu |
|---|---|---|---|
| **1. Empathie** | Qui sont les personnes concernées et que vivent-elles ? | Entretiens, observation, écoute des besoins et du contexte. | Observations et besoins documentés, sans solution présupposée. |
| **2. Définition** | Quel problème important pouvons-nous traiter ? | Regrouper les observations, repérer les besoins et formuler un point de vue. | Un problème ciblé, formulé du point de vue d'un utilisateur. |
| **3. Idéation** | Quelles réponses différentes pourrait-on essayer ? | Générer plusieurs idées, puis discuter leurs avantages et limites. | Un éventail d'idées et une ou plusieurs pistes à prototyper. |
| **4. Prototypage** | Comment rendre une idée concrète et testable rapidement ? | Esquisser un écran, créer un parcours papier ou une maquette simple. | Un prototype assez réaliste pour susciter des retours. |
| **5. Test** | Comment les utilisateurs comprennent-ils et utilisent-ils cette proposition ? | Donner une tâche, observer sans guider, recueillir les réactions. | Des apprentissages qui confirment, nuancent ou remettent en cause la piste. |

**Cycle simplifié :**

```text
EMPATIE → DÉFINITION → IDÉATION → PROTOTYPAGE → TEST
    ↑           ↑             ↑             │
    └───────────┴─────────────┴─────────────┘
          itérer selon les apprentissages
```

Le retour n'est pas nécessairement au début du cycle : l'équipe revient à la phase qui répond le mieux à ce qu'elle vient d'apprendre.

## 4. Le Double Diamant

Le Design Council représente le processus d'innovation en quatre moments. Chaque diamant s'élargit pour explorer plusieurs possibilités (**divergence**), puis se resserre pour faire un choix informé (**convergence**).

```text
RECHERCHER LE BON PROBLÈME
Problème flou
     │
    / \       Découvrir — DIVERGER : explorer les besoins possibles
   /   \
   \   /      Définir — CONVERGER : cadrer le problème retenu
    \ /
     │
Problème ciblé
     │
    / \       Développer — DIVERGER : explorer plusieurs solutions
   /   \
   \   /      Délivrer — CONVERGER : tester, améliorer et choisir la suite
    \ /
     │
Solution testée et améliorée
```

| Diamant | Moment du Double Diamant | Mouvement | Décision / résultat |
|---|---|---|---|
| **1 — Problème** | **Découvrir (Discover)** | Divergence : élargir l'enquête et comprendre les personnes, le contexte et les difficultés possibles. | Un ensemble d'observations et de problèmes potentiels. |
| **1 — Problème** | **Définir (Define)** | Convergence : synthétiser les observations et choisir le problème à traiter. | Un problème clairement cadré. |
| **2 — Solution** | **Développer (Develop)** | Divergence : ouvrir plusieurs réponses, les combiner et créer des pistes. | Des idées et prototypes candidats. |
| **2 — Solution** | **Délivrer (Deliver)** | Convergence : tester à petite échelle, écarter ou améliorer les options et retenir une suite d'action. | Une solution éprouvée à ce stade, avec des améliorations identifiées. |

**Pourquoi séparer les deux diamants ?** Une équipe peut parfaitement exécuter une solution à un problème mal compris. Le premier diamant évite de confondre une demande initiale avec le besoin réel ; le second évite de s'arrêter à la première idée. Cette séparation réduit le risque de construire efficacement la mauvaise chose.

### Correspondance avec les cinq phases

Les deux modèles se complètent, mais ne sont pas un découpage strictement équivalent :

- **Empathie** contribue surtout à **Découvrir**.
- **Définition** correspond principalement à **Définir**.
- **Idéation** et **Prototypage** contribuent surtout à **Développer**.
- **Test** contribue surtout à **Délivrer**.
- Les tests peuvent aussi révéler un problème mal compris : on retourne alors à **Découvrir** ou à **Définir**. Le prototypage et les tests précoces peuvent également se chevaucher.

## 5. Mise en pratique — plateforme de cours

### Phase 1 — Empathie : recueillir des observations

**Personnes à rencontrer :**

- des personnes qui cherchent ou consultent des cours ;
- un administrateur qui ajoute et organise les cours.

**Méthode proposée :** mener quelques entretiens courts et, si possible, observer une personne accomplir sa tâche habituelle. Demander des exemples concrets plutôt que de suggérer une fonctionnalité.

**Questions ouvertes possibles :**

- « Racontez-moi la dernière fois où vous avez cherché un cours. »
- « Quelles informations vous ont aidé à décider si le cours vous intéressait ? »
- « Qu'est-ce qui vous a pris du temps ou vous a posé problème ? »
- À un administrateur : « Comment ajoutez-vous un cours aujourd'hui ? Où les erreurs sont-elles les plus fréquentes ? »

Noter les mots employés, les étapes, les difficultés et les contournements. Ne pas traiter une préférence déclarée comme une preuve d'usage : demander à la personne de décrire un exemple récent.

### Phase 2 — Définition : cadrer un besoin

Après la recherche, regrouper les observations par thèmes et distinguer les faits des interprétations. Une formulation provisoire, à vérifier, pourrait être :

> Une personne qui explore les cours a besoin de comprendre rapidement le contenu et la catégorie d'un cours, car elle ne sait pas encore lequel correspond à son objectif.

**Question « Comment pourrions-nous… ? » provisoire :**

> Comment pourrions-nous aider une personne à repérer les cours pertinents sans la submerger d'informations ?

Cette formulation est un point de départ, pas une conclusion issue d'entretiens déjà réalisés. Il faut la modifier si les observations révèlent un besoin plus important.

### Phase 3 — Idéation : ouvrir le champ des réponses

Générer plusieurs possibilités avant de choisir. Pour le besoin provisoire, les pistes à discuter pourraient inclure :

- présenter les cours sous forme de fiches avec titre, résumé, durée et matière ;
- permettre un filtre par matière ;
- proposer une recherche par titre ;
- afficher une fiche détaillée accessible depuis chaque cours ;
- guider l'administrateur avec un formulaire clair et des validations explicites.

Évaluer ensuite les idées selon le besoin confirmé, leur facilité de compréhension et leur faisabilité. Ne pas choisir une fonction uniquement parce qu'elle est techniquement intéressante.

### Phase 4 — Prototypage : rendre une piste visible

Créer une maquette basse fidélité, sur papier ou dans un outil de prototypage, du parcours de consultation :

1. une page de liste des cours ;
2. une fiche ou un écran de détail montrant les informations disponibles ;
3. si la recherche le justifie, un filtre ou une recherche.

Le prototype sert à apprendre. Il n'a pas besoin d'être connecté à une base de données ni d'être visuellement finalisé.

### Phase 5 — Test : observer et apprendre

Faire essayer la maquette à des personnes correspondant au public visé, sans leur expliquer où cliquer. Exemple de consigne :

> « Trouvez un cours qui pourrait vous intéresser et dites-moi ce que vous aimeriez savoir avant de le choisir. »

Observer si la personne trouve un cours, comprend les informations et sait quoi faire ensuite. Demander ensuite ce qui était clair, ce qui manquait et ce qui l'a surprise. Noter les observations sans défendre le prototype, puis décider s'il faut l'améliorer, tester une autre idée ou revoir le problème.

**À documenter après les essais :** nombre de participants, tâches testées, observations, difficultés, changements décidés et questions qui restent ouvertes. Ne pas inventer de résultats si les tests n'ont pas encore eu lieu.

## 6. Synthèse à retenir

- **Empathie et Découvrir :** comprendre avant de supposer.
- **Définition et Définir :** choisir le bon problème, pas seulement reformuler une solution demandée.
- **Idéation et Développer :** explorer plusieurs réponses possibles.
- **Prototypage et Test/Délivrer :** rendre les idées testables, apprendre à petite échelle et améliorer.
- **Itération :** revenir en arrière est une réponse normale à une nouvelle observation, pas un échec.

## 7. Références

- Stanford d.school, [Design Thinking Bootleg](https://dschool.stanford.edu/resources/design-thinking-bootleg) — cinq modes et outils de conception.
- Design Council, [The Double Diamond](https://www.designcouncil.org.uk/our-work/skills-learning/the-double-diamond/) — phases Discover, Define, Develop et Deliver.