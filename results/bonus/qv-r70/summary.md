# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.07 | 1.00 | 947 | 16387 | live |
| base-tool-few | tool | few | 0.29 | 0.27 | 1.00 | 1916 | 13581 | live |
| base-sql-few | sql | few | 0.29 | 0.10 | 0.70 | 471 | 1744 | live |
| adapted-tool-zero | tool | zero | 0.94 | 0.92 | 1.00 | 1052 | 3523 | live |
| adapted-sql-few | sql | few | 0.41 | 0.35 | 0.98 | 471 | 1244 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9167
 },
 "tokens_per_solved": {
  "base_best": 13581,
  "adapted": 3523
 },
 "regression": {
  "contract": "sql",
  "base": 0.1,
  "adapted": 0.35,
  "delta": 0.25
 }
}
```
