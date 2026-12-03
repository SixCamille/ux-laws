---
name: ux-laws
description: Auditer, concevoir ou améliorer une interface web ou produit à l'aide de principes de psychologie cognitive issus de Laws of UX, puis traduire ces principes en décisions concrètes, accessibles et vérifiables. À utiliser pour les parcours, l'architecture d'information, les composants, la hiérarchie visuelle et les revues UX ; pas pour un simple travail de marque sans enjeu d'usage.
---

# UX Laws

Utiliser les lois UX comme des heuristiques de décision, jamais comme des preuves universelles ni comme une checklist à appliquer mécaniquement.

## Démarche

1. Identifier l'utilisateur principal, son objectif, le contexte d'usage et l'étape critique du parcours. Si ces éléments manquent, formuler les hypothèses qui permettent d'avancer.
2. Examiner l'interface, le contenu ou le code avant de recommander une solution. Distinguer clairement les faits observés, les hypothèses et les préférences esthétiques.
3. Choisir seulement les 3 à 5 principes qui expliquent le mieux les frictions ou les décisions importantes. Lire [references/laws.md](references/laws.md) pour sélectionner et appliquer les principes.
4. Traduire chaque principe en changement précis : quoi modifier, pour qui, bénéfice attendu, compromis possible et manière de vérifier le résultat.
5. Prioriser selon l'impact sur la tâche, la fréquence du problème, sa gravité et l'effort de correction. Ne pas donner la priorité à un détail visuel s'il masque un problème de contenu, de navigation ou d'accessibilité.
6. Vérifier au minimum la compréhension sans instruction, la navigation clavier, les états de focus et d'erreur, le contraste, les cibles tactiles, le responsive et les performances perçues.

## Forme des livrables

Pour un audit, présenter un tableau ou une liste compacte avec :

- observation et preuve ;
- principe UX pertinent ;
- conséquence probable pour l'utilisateur ;
- recommandation concrète ;
- priorité et critère de validation.

Pour une conception ou une implémentation, expliciter brièvement les principes qui ont influencé les choix structurants. Préserver les conventions, composants et contraintes techniques existants sauf si leur changement est justifié par une friction réelle.

## Direction visuelle inspirée de Laws of UX

Lorsque l'utilisateur demande cette inspiration, lire [references/visual-language.md](references/visual-language.md). Reprendre l'esprit éditorial et pédagogique, pas l'identité du site : ne pas copier ses textes, illustrations, logo, composition exacte ni palette exacte.

Le style visuel ne doit jamais réduire la lisibilité, la clarté des affordances ou l'accessibilité. Les contenus et fonctions essentiels doivent rester compréhensibles sans animation et, pour un site statique, sans JavaScript.

## Garde-fous

- Une loi UX signale un risque ou une opportunité ; elle ne prouve pas qu'un utilisateur précis se comportera ainsi.
- Ne pas invoquer plusieurs lois comme arguments décoratifs pour la même préférence.
- Ne pas transformer la loi de Miller en limite rigide de sept éléments : réduire la charge et regrouper de façon signifiante selon le contexte.
- Ne pas utiliser uniquement la couleur, le mouvement ou la position pour transmettre une information.
- Quand les enjeux ou l'incertitude sont élevés, proposer un test utilisateur, une mesure comportementale ou une comparaison avant/après.
- Citer [Laws of UX](https://lawsofux.com/) comme inspiration générale lorsque le livrable expose ses sources.
