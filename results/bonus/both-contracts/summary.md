# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.07 | 1.00 | 947 | 16387 | live |
| base-tool-few | tool | few | 0.29 | 0.27 | 1.00 | 1916 | 13581 | live |
| base-sql-few | sql | few | 0.29 | 0.10 | 0.70 | 471 | 1744 | live |
| adapted-tool-zero | tool | zero | 0.97 | 0.93 | 1.00 | 1055 | 3510 | live |
| adapted-sql-few | sql | few | 0.76 | 0.67 | 1.00 | 471 | 672 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9333
 },
 "tokens_per_solved": {
  "base_best": 13581,
  "adapted": 3510
 },
 "regression": {
  "contract": "sql",
  "base": 0.1,
  "adapted": 0.6667,
  "delta": 0.5667
 }
}
```
