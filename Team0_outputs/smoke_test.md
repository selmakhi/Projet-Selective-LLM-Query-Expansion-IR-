# Smoke test
_Mis à jour le 2026-12-04 — baseline BM25 avec l'évaluateur commun._

## Vérifications

| Vérification | Résultat |
|---|---|
| Documents indexés = documents du corpus | 2 049 729 / 2 049 729 (OK) |
| docno récupérés (200 tirés au hasard) | 200/200 |
| QID lus correctement | OK (599 requêtes, 599 éligibles) |
| Racinisation | Recouvrement top-10 = 10/10 |
| Mots vides | Recouvrement top-10 = 0/10 |

## Métriques BM25 (k1=1.2, b=0.75)

Évaluation réalisée avec l'évaluateur commun `eval.py`.

| Métrique | Valeur |
|---|---:|
| MAP | 0.2167 |
| P@5 | 0.2207 |
| R@5 | 0.1573 |
| NDCG@5 | 0.1904 |
| Judged@5 | 0.3606 |
| Nombre de requêtes évaluées | 599 |
| Requêtes exclues | 0 |
| Requêtes sans résultats | 0 |

## Latence BM25

| Mesure | Valeur |
|---|---:|
| Moyenne | 45.23 ms |
| Médiane | 37.07 ms |
| P95 | 93.66 ms |

Les résultats détaillés sont enregistrés dans :
- `baseline_bm25_aggregate.json`
- `baseline_bm25_per_query.csv`
- `baseline_bm25_all_eligible.csv`
- `baseline_bm25_all_eligible.trec`

**Remarque :** la latence correspond à une exécution chronométrée après échauffement. Elle n'est pas encore une moyenne de plusieurs essais indépendants.