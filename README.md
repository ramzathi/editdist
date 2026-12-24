# editdist

Levenshtein distance: the number of single-character inserts, deletes, and replacements that turn one string into another.

The implementation keeps one row of the matrix, so it is meant for short strings such as names and identifiers.

```python
from editdist import distance, closest, within, farthest, by_distance, within_any, beyond, nearest_distance, tied, only_closest, spread_of, nearest_count, far_count, even_spread, any_tied, exact_match_in, all_within, beyond_count

distance("kitten", "sitting")  # 3
closest("kitten", ["sitting", "kit"])
within("kitten", "kit", 3)  # True
farthest("kitten", ["sitting", "kit"])  # "sitting"
```

```bash
python -m unittest test_editdist.py
```

MIT
