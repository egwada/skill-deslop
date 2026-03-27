# Exemples avant/après (français)

## Exemple 1 : Ouverture de remplissage + contraste binaire (billet de blog)

**Avant :**
> "Voici la réalité : la plupart des pipelines bioinformatiques échouent en production. Non pas parce que le code est mauvais. Parce que les données sont mauvaises. Laissez cela infuser."

**Après :**
> "La plupart des pipelines bioinformatiques échouent en production. Le code tourne. Ce sont les données qui ne correspondent pas aux hypothèses inscrites dans le pipeline."

**Changements :** Suppression de l'ouverture de remplissage, de la structure binaire et de la béquille d'emphase. Le problème spécifique est nommé.

---

## Exemple 2 : "Il est intéressant de noter" + "malgré ces défis" (article scientifique)

**Avant :**
> "Il est intéressant de noter que ces résultats ont d'importantes implications pour la façon dont nous naviguons les défis de l'ensemblage de prévisions à l'avenir. Malgré ces défis, ce travail contribue de manière significative à la littérature croissante, mettant en lumière la nécessité d'une évaluation continue et soulignant l'importance d'une évaluation robuste."

**Après :**
> "Si les classements individuels des modèles sont instables selon la géographie et le temps, les méthodes d'ensemble pondérant les modèles selon leurs performances passées n'améliorent pas nécessairement les approches à poids égaux."

**Changements :** Suppression de la transition de remplissage, du déclaratif vague, de la formule "malgré ces défis" et des deux participes présents superficiels. Remplacement par l'implication spécifique des résultats.

---

## Exemple 3 : Inflation des enjeux + "paysage" (article scientifique)

**Avant :**
> "Dans le paysage génomique en rapide évolution d'aujourd'hui, le séquençage ARN à cellule unique a fondamentalement reconfiguré notre façon d'appréhender l'hétérogénéité cellulaire. Ce changement de paradigme a des implications profondes pour notre compréhension des maladies."

**Après :**
> "Le séquençage ARN à cellule unique révèle des profils d'expression spécifiques aux types cellulaires que les méthodes en vrac moyennent. Dans les tumeurs, cette distinction est déterminante : les sous-populations résistantes rares visibles en données à cellule unique disparaissent dans les profils en vrac."

**Changements :** Suppression de "paysage", "changement de paradigme", "fondamentalement" et de l'affirmation vague sur les enjeux. Remplacement par un exemple concret expliquant pourquoi la méthode importe.

---

## Exemple 4 : Voix passive + fausse agence (section Discussion)

**Avant :**
> "Il a été observé que les performances du modèle se dégradaient aux horizons de prévision les plus longs. L'incertitude augmentait naturellement à mesure que la fenêtre de prédiction s'élargissait. Ces résultats ont émergé de notre analyse de 54 prévisions au niveau régional."

**Après :**
> "Nous avons observé une dégradation des performances du modèle aux horizons les plus longs. Chaque semaine supplémentaire d'anticipation ajoutait environ 15 % au WIS moyen. Ce pattern est apparu dans les 54 prévisions régionales."

**Changements :** L'acteur est nommé ("nous"). Suppression de la fausse agence ("l'incertitude augmentait naturellement", "les résultats ont émergé") et remplacement par des affirmations précises avec un chiffre.

---

## Exemple 5 : Question rhétorique auto-posée (billet de blog)

**Avant :**
> "Et si je vous disais que la plupart des pipelines bioinformatiques échouent en production ? Le résultat ? Du temps de calcul gaspillé et des erreurs silencieuses. Le pire ? Personne ne vérifie les sorties intermédiaires. Voici pourquoi c'est important :"

**Après :**
> "La plupart des pipelines bioinformatiques échouent en production, et les défaillances sont discrètes. Le FASTQ passe le contrôle qualité. L'alignement s'exécute. Mais la version du génome de référence a changé entre deux lancements, et les appels de variants dérivent sans avertissement."

**Changements :** Suppression de la mise en scène rhétorique et des trois questions auto-posées. Remplacement par un scénario d'échec précis que le lecteur peut visualiser.

---

## Exemple 6 : Nominalisation + construction impersonnelle (rapport)

**Avant :**
> "La réalisation de l'évaluation des performances a permis l'identification des principales limitations du système. La mise en place d'un protocole de validation s'avère nécessaire pour le traitement des cas limites."

**Après :**
> "Nous avons évalué les performances et identifié trois limitations : le modèle diverge sur les entrées de longueur supérieure à 512 tokens, échoue sur les caractères non-ASCII, et sature la mémoire au-delà de 32 requêtes simultanées. Nous devons définir un protocole de validation pour ces cas."

**Changements :** Suppression des nominalisations ("la réalisation de", "la mise en place de", "le traitement de"). L'acteur est nommé. Les limitations vagues sont remplacées par trois problèmes précis.

---

## Exemple 7 : Distance narratrice + déclaratif vague (billet de blog)

**Avant :**
> "Personne n'a conçu l'état actuel du partage de données génomiques. Les raisons sont structurelles. C'est véritablement difficile, et les implications sont significatives."

**Après :**
> "Vous héritez d'un système de partage de données génomiques qui a grandi par accrétion : dbGaP pour l'accès contrôlé, GEO pour l'expression, SRA pour les séquences brutes, ClinVar pour les variants. Chacun résout un problème. Aucun ne communique avec les autres sans code de jonction sur mesure."

**Changements :** Remplacement de la distance narratrice ("Personne n'a conçu...") par "vous". Remplacement de deux déclaratifs vagues par le problème structurel spécifique.

---

## Exemple 8 : Liste déguisée en prose (section Discussion)

**Avant :**
> "La première limitation de notre étude est la fenêtre d'évaluation relativement courte. La deuxième limitation est l'absence de référence standardisée pour tous les prévisionnistes. La troisième limitation est le risque de surapprentissage aux caractéristiques spécifiques des saisons 2021-22 et 2022-23."

**Après :**
> "Notre évaluation ne couvre que deux saisons, toutes deux marquées par la dynamique grippale post-COVID qui pourrait ne pas se généraliser. Nous n'avions pas non plus de référence standardisée : chaque prévisionniste a choisi ses propres données d'entraînement et ses propres paramètres, ce qui rend la comparaison directe difficile."

**Changements :** Suppression de la structure de liste numérotée déguisée en prose. Points connexes fusionnés. Ajout de la raison pour laquelle les limitations importent.

---

## Exemple 9 : Dilution d'un point (billet de blog)

**Avant :**
> "La reproductibilité est importante. En fait, la reproductibilité est la qualité la plus sous-estimée en biologie computationnelle. Quand vous rendez votre analyse reproductible, vous réduisez les erreurs. Moins d'erreurs signifie plus de confiance. Plus de confiance signifie une adoption plus rapide. La leçon ? Rendez-la reproductible. Les analyses irréproductibles sont l'ennemi de la science. Les meilleures publications sont les publications reproductibles."

**Après :**
> "Les analyses reproductibles détectent les erreurs plus tôt. Quand Beaulieu-Jones et Greene ont réexécuté 68 articles de la PharmacogenomicsKnowledgeBase, 40 % seulement étaient reproductibles. Ceux qui échouaient n'avaient ni code partagé ni versions de dépendances fixées."

**Changements :** Huit phrases reformulant un seul point sont devenues trois phrases avec un exemple concret et un chiffre.

---

## Exemple 10 : Accumulation d'analogies historiques (texte général)

**Avant :**
> "Apple n'a pas construit Uber. Facebook n'a pas construit Spotify. Stripe n'a pas construit Shopify. AWS n'a pas construit Airbnb. Chaque grande révolution technologique suit le même schéma."

**Après :**
> "AWS a vendu de l'infrastructure. Airbnb a construit une activité par-dessus. Cette séparation entre plateforme et produit se reproduit dans tout le secteur."

**Changements :** Un exemple concret examiné en profondeur à la place de quatre citations rapides. Le pattern spécifique est nommé.

---

## Exemple 11 : Métaphore morte (billet de blog)

**Avant :**
> "La science ouverte est un écosystème. Pour que cet écosystème prospère, il faut des acteurs qui alimentent l'écosystème. Mais l'écosystème actuel présente des déséquilibres. Certains membres de l'écosystème prennent sans donner."

**Après :**
> "La science ouverte repose sur un déséquilibre : quelques laboratoires bien dotés produisent des données et des outils que le reste du champ utilise sans contribuer en retour. Ce n'est pas de la mauvaise volonté — c'est une contrainte de financement."

**Changements :** Suppression de l'emploi répété d'"écosystème". Le déséquilibre est nommé et expliqué.

---

## Exemple 12 : Fragmentation dramatique (texte général)

**Avant :**
> "Rapidité. Qualité. Coût. Vous ne pouvez en choisir que deux. C'est tout. C'est le compromis."

**Après :**
> "Rapidité, qualité, coût : choisissez-en deux."

**Changements :** Une phrase. Pas d'emphase performative.

---

## Exemple 13 : "S'inscrire dans" + tics IA (introduction d'article)

**Avant :**
> "Ce travail s'inscrit dans la continuité des efforts visant à appréhender les dynamiques de transmission épidémique. À la croisée de la modélisation mathématique et des sciences des données, il entend mettre en lumière les facteurs qui permettent d'améliorer la précision des prévisions, contribuant ainsi à renforcer les capacités de réponse aux crises sanitaires."

**Après :**
> "Nous étudions pourquoi certains modèles de prévision épidémique performent mieux que d'autres selon la phase de l'épidémie. L'objectif est d'identifier des critères de sélection de modèles utilisables en temps réel par les décideurs de santé publique."

**Changements :** Suppression de "s'inscrit dans", "appréhender", "à la croisée de", "mettre en lumière", "permettent d'améliorer", et du participe présent de clôture. L'objet de l'étude et son objectif concret sont énoncés directement.

---

## Exemple 14 : Résumé fractal + méta-commentaire (essai)

**Avant :**
> "Dans un premier temps, nous verrons pourquoi les modèles actuels échouent. Dans un second temps, nous proposerons une alternative. Enfin, nous conclurons sur les perspectives futures. [...3000 mots plus tard...] Comme nous l'avons vu dans cet article, les modèles actuels échouent pour des raisons structurelles. L'alternative que nous avons proposée offre des perspectives prometteuses pour l'avenir."

**Après :**
> "[Le texte commence directement par le premier argument.] [...] [Le texte se termine sur le dernier point, sans récapitulatif.]"

**Changements :** Suppression de l'annonce du plan en introduction et du résumé en conclusion. Le texte avance ; le lecteur suit.
