# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.10 | 0.07 | 1.00 | 946 | 17387 | live |
| base-tool-few | tool | few | 0.29 | 0.27 | 1.00 | 1918 | 13700 | live |
| base-sql-few | sql | few | 0.28 | 0.15 | 0.65 | 471 | 1780 | live |
| adapted-tool-zero | tool | zero | 0.94 | 0.88 | 1.00 | 1052 | 3540 | live |
| adapted-sql-few | sql | few | 0.36 | 0.22 | 0.96 | 471 | 1412 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.8833
 },
 "tokens_per_solved": {
  "base_best": 13700,
  "adapted": 3540
 },
 "regression": {
  "contract": "sql",
  "base": 0.15,
  "adapted": 0.2167,
  "delta": 0.0667
 }
}
```
