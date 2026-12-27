# ADR 007 : Taille des morceaux de l'index de recherche sémantique

Date : 07/12/2026 · Auteure : YEKHLEF Aya

## Contexte
La recherche par le sens dans MaintAI découpe les 17 documents techniques du corpus de maintenance (2 367 mots) en morceaux vectorisés via `qwen3-embedding:0.6b`. Le choix de la taille des morceaux et du chevauchement conditionne à la fois la qualité de la recherche (`hit@1` et `hit@3`) et la quantité de contexte fournie au modèle de langage local (`qwen2.5:1.5b`) sans le surcharger.

## Options étudiées

1. **Découpage en petits morceaux (30 mots, chevauchement de 7 mots — 106 morceaux, indexation en 42 s, hit@1 = 0,60, hit@3 = 0,73) :**
   - *Avantages* : informations plus ciblées, recherche potentiellement plus précise sur une phrase isolée.
   - *Inconvénients* : davantage de morceaux à indexer (106 vecteurs), risque élevé de couper des informations techniques qui doivent être comprises ensemble (procédures, seuils et consignes).

2. **Découpage en grands morceaux (150 mots, chevauchement de 37 mots — 22 morceaux, hit@3 = 0,93) :**
   - *Avantages* : conserve davantage de contexte, réduit fortement le nombre de morceaux à indexer (22 vecteurs) et améliore la recherche lorsque plusieurs informations sont liées dans une même procédure.
   - *Inconvénients* : les morceaux peuvent contenir des informations moins pertinentes pour une question très ciblée et augmentent la longueur du contexte à analyser par le LLM local.

## Décision
Nous retenons le **découpage en morceaux de 150 mots avec un chevauchement de 37 mots**, sous réserve de confirmer l'ensemble des mesures complètes d'indexation et d'évaluation (`hit@1` et temps d'indexation).

Ce choix est motivé par la nécessité de conserver suffisamment de contexte dans les documents techniques de maintenance. Les résultats observés montrent un `hit@3` de **0,93** pour la configuration de 150 mots, contre **0,73** pour celle de 30 mots, ce qui limite le risque de manquer une consigne de sécurité importante.

## Conséquences
- La recherche sémantique dispose de morceaux contenant davantage de contexte technique complet.
- Le nombre de morceaux à indexer est réduit (22 vecteurs contre 106), ce qui allège l'index stocké.
- Certaines recherches très précises peuvent être légèrement moins discriminantes si un morceau regroupe plusieurs informations distinctes (notamment dans un registre de maintenance).
- Il faudra surveiller les métriques `hit@1` et `hit@3` ainsi que les questions ratées et le temps de réponse du LLM lors de la génération complète (RAG).
- Les performances devront être réévaluées si le corpus documentaire évolue.
