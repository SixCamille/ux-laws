# Répertoire de principes UX

Cette synthèse aide à choisir un petit nombre de principes pertinents. Elle reformule les contenus de [Laws of UX](https://lawsofux.com/) pour les transformer en questions et décisions de conception.

## Décider et comprendre

### Loi de Hick et surcharge des choix

- Signal : trop d'options concurrentes ou une décision difficile dès l'entrée.
- Action : réduire, ordonner, recommander ou révéler progressivement les choix ; conserver un accès aux options secondaires.
- Vérifier : temps jusqu'au premier choix, abandons et erreurs de sélection.

### Charge cognitive, mémoire de travail et chunking

- Signal : l'utilisateur doit retenir des informations, comparer trop d'éléments ou décoder une structure dense.
- Action : externaliser la mémoire, regrouper par sens, rapprocher consigne et action, fournir des exemples et des valeurs par défaut utiles.
- Vérifier : réussite sans retour arrière ni aide externe.

### Attention sélective

- Signal : l'information importante est présente mais peu remarquée.
- Action : aligner la hiérarchie sur le but immédiat ; retirer les distractions proches de l'action principale.
- Vérifier : ce que les utilisateurs voient et comprennent en premier.

### Effet de position sérielle

- Signal : une suite ou une liste contient des éléments critiques au milieu.
- Action : placer le plus important au début ou à la fin ; segmenter les longues séries.
- Vérifier : rappel et découverte des éléments clés.

### Effet Von Restorff

- Signal : l'action clé se confond avec les actions secondaires.
- Action : créer un contraste distinctif et rare, avec une autre indication que la couleur seule.
- Vérifier : identification de l'action sans ambiguïté ni effet publicitaire.

### Rasoir d'Occam

- Signal : plusieurs solutions répondent aussi bien au besoin.
- Action : choisir celle qui demande le moins d'hypothèses, d'étapes ou d'explications, sans retirer une complexité nécessaire.
- Vérifier : nombre d'étapes, compréhension et cas limites couverts.

## Agir et naviguer

### Loi de Fitts

- Signal : cible petite, éloignée, dense ou difficile à atteindre au tactile.
- Action : agrandir la zone interactive, espacer les cibles et rapprocher l'action du contexte de travail.
- Vérifier : erreurs de clic ou de toucher, usage à une main et clavier.

### Seuil de Doherty

- Signal : l'interface semble attendre ou ne confirme pas l'action.
- Action : répondre rapidement ; sinon fournir immédiatement un retour honnête, progressif et non bloquant.
- Vérifier : latence perçue, doubles soumissions et abandon.

### Loi de Jakob et modèles mentaux

- Signal : une convention familière a été remplacée sans bénéfice clair.
- Action : conserver les modèles attendus pour navigation, formulaires et commandes ; réserver l'originalité aux endroits qui n'ajoutent pas d'apprentissage.
- Vérifier : première utilisation sans mode d'emploi.

### Paradoxe de l'utilisateur actif

- Signal : le parcours dépend d'un tutoriel ou d'une documentation préalable.
- Action : permettre d'essayer immédiatement et fournir une aide contextuelle, courte et récupérable.
- Vérifier : réussite d'un nouvel utilisateur qui ignore l'aide initiale.

### Loi de Postel

- Signal : l'entrée utilisateur échoue pour une variation prévisible de format.
- Action : accepter et normaliser les variations sûres, puis produire une sortie stable et explicite. Ne pas masquer une donnée réellement ambiguë.
- Vérifier : taux d'erreur et qualité des messages de correction.

### Loi de Tesler

- Signal : une complexité intrinsèque a simplement été déplacée vers l'utilisateur.
- Action : faire absorber au système ce qu'il peut connaître ou automatiser ; expliquer la complexité restante au bon moment.
- Vérifier : effort total sur le parcours, pas seulement nombre d'écrans.

## Structurer et percevoir

### Proximité et région commune

- Signal : relations ou séparations difficiles à comprendre.
- Action : utiliser d'abord espace, alignement et conteneurs pour exprimer les groupes avant d'ajouter des séparateurs.
- Vérifier : regroupements compris sans légende.

### Similarité

- Signal : des éléments de même fonction ont des styles différents, ou des fonctions différentes semblent identiques.
- Action : rendre les composants cohérents par rôle et différencier clairement les rôles distincts.
- Vérifier : prédiction correcte du comportement avant interaction.

### Connectivité uniforme

- Signal : une relation, un flux ou une dépendance reste implicite.
- Action : relier visuellement les éléments qui appartiennent au même processus, sans surcharger le diagramme ou la page.
- Vérifier : ordre et dépendances compris.

### Loi de Prägnanz

- Signal : forme, icône ou organisation ambiguë.
- Action : préférer des formes et structures simples, stables et immédiatement interprétables.
- Vérifier : interprétation spontanée et cohérente.

### Effet esthétique-utilisabilité

- Signal : une interface fonctionnelle inspire peu confiance ou paraît difficile avant usage.
- Action : améliorer cohérence, rythme, typographie et finition ; ne pas laisser la beauté masquer des défauts d'usage.
- Vérifier : séparer perception de qualité et réussite réelle de la tâche.

## Motiver et mémoriser

### Effet de gradient d'objectif

- Signal : un parcours long manque de progression visible.
- Action : rendre l'avancement concret, découper en étapes utiles et montrer la prochaine action.
- Vérifier : reprise et complétion sans créer de fausse urgence.

### Effet Zeigarnik

- Signal : une tâche interrompue est difficile à reprendre.
- Action : conserver l'état, signaler ce qui reste et offrir une reprise directe. Éviter les notifications culpabilisantes.
- Vérifier : temps nécessaire pour reprendre au bon endroit.

### Règle du pic et de la fin

- Signal : un parcours réussi se termine de manière neutre, confuse ou anxiogène.
- Action : soigner le moment le plus sensible et la confirmation finale ; expliquer clairement la suite.
- Vérifier : confiance et souvenir après accomplissement.

### Flow

- Signal : interruptions, difficulté irrégulière ou feedback tardif brisent la concentration.
- Action : maintenir un objectif clair, un défi adapté et un retour immédiat ; protéger la tâche principale des interruptions.
- Vérifier : continuité d'action, erreurs et interruptions.

### Principe de Pareto

- Signal : l'équipe optimise uniformément de nombreux cas peu fréquents.
- Action : concentrer d'abord l'effort sur les tâches et contenus qui produisent l'essentiel de la valeur, tout en gardant les autres accessibles.
- Vérifier : données d'usage et impact réel, pas une répartition 80/20 supposée.

## Arbitrages fréquents

- Simplifier les choix sans cacher une option nécessaire.
- Créer du contraste sans multiplier les appels visuels.
- Suivre les conventions sans rendre la marque générique.
- Afficher la progression sans transformer le parcours en tunnel rigide.
- Réduire la charge cognitive sans retirer le contrôle ou le contexte.

Quand deux principes conduisent à des solutions opposées, décider selon la tâche principale, les risques, l'accessibilité et les observations utilisateur.
