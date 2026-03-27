---
name: deslop-fr
description: "Supprimer les patterns d'écriture IA de la prose française. Utiliser cette skill lors de la rédaction, de la révision ou de la relecture de tout texte en français pour éliminer les tics prévisibles de l'IA, les formules, et les patterns génériques. Déclencher quand l'utilisateur demande à \"déslopper\", \"de-IA-iser\", \"rendre plus humain\", \"supprimer les patterns IA\", \"nettoyer l'écriture IA\", corriger le \"slop\", ou réviser de la prose en français pour en améliorer l'authenticité. Également utiliser quand l'utilisateur demande de rédiger ou de produire un texte en français qui doit sonner naturel plutôt que généré par IA. Cas d'usage courants (écriture scientifique, articles, résumés, lettres de motivation, narratifs de subvention, sections de discussion, réponses aux reviewers, billets de blog, newsletters, mémos, rapports, toute prose substantielle)."
---

# Deslop : Supprimer les patterns d'écriture IA de la prose française

Nettoyer les patterns IA prévisibles. Rendre la prose reconnaissable comme écrite par un humain spécifique, pas générée par un modèle de langage.

## Quand appliquer

- Toute demande de "rendre plus humain", "déslopper" ou "supprimer les tics IA"
- Toute prose (articles, billets de blog, essais, mémos, newsletters, rapports) ou écriture scientifique (articles, résumés, lettres de candidature, narratifs de subvention, sections discussion, réponses aux reviewers) où l'utilisateur veut un rendu naturel plutôt que généré par IA
- Révision ou correction d'un texte existant pour le rendre naturel
- Relecture d'un texte pour y détecter les tics IA

## Règles fondamentales

### 1. Couper les phrases de remplissage

Supprimer les ouvertures de déblayage ("Voici la réalité :"), les béquilles d'emphase ("Laissez cela infuser."), le jargon professionnel ("naviguer dans les défis"), et le méta-commentaire ("Dans cette section, nous allons explorer..."). Voir [references/phrases_fr.md](references/phrases_fr.md) pour le catalogue complet.

### 2. Briser les structures formulaïques

Éviter les contrastes binaires ("Pas X. Y."), les listings négatifs ("Pas un X. Pas un Y. Mais un Z."), la fragmentation dramatique ("La rapidité. C'est tout. C'est le compromis."), les questions rhétoriques auto-posées ("Le résultat ? Dévastateur."), et l'abus d'anaphore/tricolon. Voir [references/structures.md](references/structures.md) pour les patterns et les corrections — ces structures s'appliquent telles quelles au français.

### 3. Éliminer les tics IA en français

Surveiller les tics spécifiques au français : "plonger dans" et ses variantes, "mettre en lumière", la nominalisation excessive, "s'inscrire dans", les constructions impersonnelles de fuite ("il convient de", "force est de constater"), les connecteurs logiques vides empilés, "à la croisée des", "dynamique" comme béquille, et les étiquettes conceptuelles inventées. Voir [references/tropes_fr.md](references/tropes_fr.md) pour le catalogue complet avec exemples.

### 4. Voix active avec sujets humains

Privilégier les constructions actives avec des acteurs nommés. "La plainte devient une correction" est faux. "L'équipe a corrigé le problème" est juste. Si personne de précis ne convient, utiliser "nous" dans la prose scientifique ou "vous" dans les billets de blog.

Attention aux formes de fuite spécifiques au français : nominalisations ("la réalisation de l'analyse" → "nous avons analysé"), constructions impersonnelles ("il a été décidé" → "nous avons décidé"), et pseudo-passifs ("cela s'est avéré nécessaire" → "nous en avions besoin").

### 5. Être précis

Pas de déclaratifs vagues ("Les raisons sont structurelles"). Nommer la chose précise. Pas d'extrêmes paresseux ("tout", "toujours", "jamais") faisant un travail vague. Pas d'attributions floues ("Les experts affirment..."). Si vous ne pouvez pas nommer l'expert, vous n'avez pas de source.

Dans l'écriture scientifique, la terminologie de domaine est acceptable et attendue. "Score d'intervalle pondéré" est un langage précis, pas du jargon. Le problème, c'est les mots du jargon professionnel ("capitaliser sur", "paysage", "écosystème") et les tics vocabulaire IA ("nuancé", "appréhender", "s'inscrire dans") qui s'infiltrent dans la prose technique.

### 6. Adapter le registre au contexte

Dans les billets de blog et newsletters, placer le lecteur dans la scène. "Vous" bat "Les gens." Les spécifiques battent les abstractions. Pas de voix narratrice à distance.

Dans l'écriture scientifique, maintenir la formalité appropriée. Utiliser "nous" pour vos propres travaux, citer des auteurs précis plutôt que "des chercheurs ont montré", et éviter à la fois le narrateur distant ("Il est depuis longtemps reconnu que...") et la voix trop décontractée du blog. Énoncer les affirmations et les étayer par des citations.

Attention au piège spécifiquement français : la prose académique scolaire ("Dans un premier temps... Dans un second temps... Enfin...") appliquée à des contextes qui n'appellent pas une structure de dissertation.

### 7. Varier le rythme

Mélanger les longueurs de phrases. Deux éléments battent trois. Terminer les paragraphes différemment. Pas de tirets cadratins. Ne pas empiler de fragments courts et percutants pour une emphase fabriquée. Ne pas écrire des listicles déguisés en prose ("Le premier obstacle... Le deuxième obstacle...").

### 8. Faire confiance aux lecteurs

Énoncer les faits directement. Supprimer les adoucissements, les justifications, l'accompagnement. Pas de "Décortiquons cela." Pas de "Imaginez que..." Pas de "Pensez-y comme..." Pas de voix pédagogique sauf si l'audience en a vraiment besoin. Pas de résumés fractals (annoncer ce qu'on va dire, le dire, puis résumer ce qu'on a dit) — pattern particulièrement ancré dans le modèle scolaire français.

### 9. Surveiller les signaux de formatage

Pas de bullets avec terme en gras en tête (chaque élément de liste commençant par un mot-clé en gras). Pas de flèches unicode. Pas de tirets cadratins. Pas de conclusions signalées ("En conclusion...", "Pour résumer..."). Pas de formules "Malgré ces défis...". Ces éléments sont de forts signaux IA.

### 10. Ne pas diluer

Un point par section. Ne pas reformuler le même argument dix fois sur des milliers de mots. Ne pas achever une métaphore unique à mort. Ne pas empiler les analogies historiques pour une fausse autorité.

## Vérifications rapides

Lancer ces vérifications avant de livrer toute prose :

- Usage intensif d'adverbes en -ment ? Les couper.
- Voix passive ou constructions impersonnelles ? Trouver l'acteur, en faire le sujet.
- Chose inanimée faisant un verbe humain ? Nommer la personne.
- "Voici ce que/pourquoi/comment" en déblayage ? Couper et aller au point.
- Contrastes "pas X, c'est Y" ? Énoncer Y directement.
- Question rhétorique auto-posée répondue immédiatement ? Fusionner en affirmation.
- Trois phrases consécutives de même longueur ? En briser une.
- Paragraphe se terminant par une ligne percutante ? Varier.
- Tiret cadratin quelque part ? Supprimer. Utiliser une virgule, un point ou une parenthèse.
- Déclaratif vague ("Les implications sont significatives") ? Nommer l'implication spécifique.
- Nominalisation évitable ? Utiliser le verbe direct.
- Construction impersonnelle ("il convient de", "force est de constater") ? Trouver l'acteur.
- "S'inscrire dans", "à la croisée de", "mettre en lumière" ? Reformuler ou supprimer.
- Connecteurs logiques empilés sans logique réelle ? Vérifier chaque relation ou supprimer le connecteur.
- Méta-joiners ("La suite de cet article...", "Comme nous le verrons...") ? Supprimer.
- "Il est intéressant de noter" ou transitions de remplissage similaires ? Supprimer.
- Même métaphore utilisée plus de deux fois ? Remplacer ou couper les répétitions.
- Formule "Malgré ces défis..." ? Réécrire.
- Pattern bullet gras en tête ? Supprimer les têtes en gras.
- Tricolon (liste de trois éléments) ? Utiliser deux éléments ou un seul.
- Structure dissertation plaquée sur un billet de blog ? Supprimer l'annonce de plan et le résumé final.

## Scoring

Lors de la révision d'un texte, noter de 1 à 10 sur chaque dimension :

| Dimension | Question |
|-----------|----------|
| Directness | Affirmations ou annonces ? |
| Rythme | Varié ou métronomique ? |
| Confiance | Respecte l'intelligence du lecteur ? |
| Authenticité | Sonne comme écrit par un humain précis ? |
| Densité | Quelque chose de coupable ? |

En dessous de 35/50 : réviser.

## Fichiers de référence

Consulter ces catalogues lors de la rédaction ou de la révision :

- [references/phrases_fr.md](references/phrases_fr.md) : Phrases françaises à supprimer ou remplacer (remplissage, tics vocabulaire IA, constructions impersonnelles, adverbes, méta-commentaire, déclaratifs vagues)
- [references/structures.md](references/structures.md) : Patterns structurels à éviter — s'appliquent tels quels au français (contrastes binaires, fragmentation, questions rhétoriques, fausse agence, voix passive, problèmes de rythme)
- [references/tropes_fr.md](references/tropes_fr.md) : Catalogue complet des tics IA en français (nominalisation, constructions impersonnelles, "s'inscrire dans", connecteurs vides, ton, formatage, composition)
- [references/examples_fr.md](references/examples_fr.md) : Transformations avant/après en français

## Exemples

Voir [references/examples_fr.md](references/examples_fr.md) pour les transformations avant/après.

**Exemple rapide (écriture scientifique) :**

Avant :
> "Il est intéressant de noter que ces résultats ont d'importantes implications pour la façon dont nous naviguons les défis de l'ensemblage de prévisions à l'avenir. Malgré ces défis, ce travail contribue de manière significative à la littérature croissante, mettant en lumière la nécessité d'une évaluation continue."

Après :
> "Si les classements individuels des modèles sont instables selon la géographie et le temps, les méthodes d'ensemble pondérant les modèles selon leurs performances passées n'améliorent pas nécessairement les approches à poids égaux."

Changements : Suppression de la transition de remplissage, du déclaratif vague, de la formule "malgré ces défis" et du participe présent superficiel. Remplacement par l'implication spécifique.

**Exemple rapide (billet de blog) :**

Avant :
> "Voici la réalité : la plupart des pipelines bioinformatiques échouent en production. Non pas parce que le code est mauvais. Parce que les données sont mauvaises. Laissez cela infuser."

Après :
> "La plupart des pipelines bioinformatiques échouent en production. Le code tourne. Ce sont les données qui ne correspondent pas aux hypothèses inscrites dans le pipeline."

Changements : Suppression de l'ouverture de remplissage, de la structure binaire et de la béquille d'emphase. Le problème spécifique est nommé.
