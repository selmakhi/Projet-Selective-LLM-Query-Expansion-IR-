# Infrastructure partagée — LongEval 2024 (français) — Team 0

## Source et fichiers
- Collection : LongEval CLEF 2024, partie française.
- Documents : collection française LongEval, corpus indexé de 2 049 729 documents.
- Requêtes : `LongEval Train Collection\LongEval Train Collection\2023_01\french\Queries\train.tsv` — 599 requêtes.
- Qrels : `LongEval Train Collection\LongEval Train Collection\2023_01\french\Qrels\train.txt` — 9 785 jugements.
- Documents indexés : 2 049 729.

## Versions logicielles
Python 3.11.9 · Java 17 · python-terrier 1.0 · pandas 3.1.1 · nltk 3.10.4

## Configuration d'indexation
- Tokeniseur : UTFTokeniser.
- Mots vides : liste française NLTK + élisions.
- Racinisation : FrenchSnowballStemmer.
- docno = identifiant original du JSON.
- Documents : 2 049 729.
- Termes uniques : 5 362 963.
- Tokens : 1 265 171 518.
- Postings : 618 453 755.

## Modèle de recherche BM25
- Modèle : BM25.
- Paramètres : k1 = 1.2, b = 0.75.
- Requêtes traitées : 599.
- Fichiers générés : `baseline_bm25_all_eligible.csv` et `baseline_bm25_all_eligible.trec`.

## Évaluation
- Évaluateur utilisé : `eval.py` (évaluateur commun du projet).
- Métriques : MAP, P@5, R@5, NDCG@5 et Judged@5.
- Nombre de requêtes évaluées : 599.
- Nombre de requêtes exclues : 0.
- Nombre de requêtes sans résultats : 0.

## Résultats de la baseline BM25
- MAP : 0.2167
- P@5 : 0.2207
- R@5 : 0.1573
- NDCG@5 : 0.1904
- Judged@5 : 0.3606
- Latence moyenne : 45.23 ms.
- Latence médiane : 37.07 ms.
- Latence P95 : 93.66 ms.

Les résultats détaillés sont disponibles dans `baseline_bm25_aggregate.json` et `baseline_bm25_per_query.csv`.

## Limites
- Les qrels ne couvrent pas nécessairement tous les documents pertinents.
- Les résultats dépendent des jugements de pertinence disponibles.
- La mesure de latence correspond à une exécution chronométrée après échauffement ; elle ne constitue pas encore une mesure répétée sur plusieurs essais.S