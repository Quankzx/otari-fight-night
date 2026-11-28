Your ONLY job is to flag DUPLICATE "id" rows in this batch for deduplication.
NEVER modify "id", "date", "vendor", "amount", "category", or "note" — copy every single cell verbatim!

STRICT DEDUPLICATION RULE:
- Count how many times each "id" appears in this batch.
- If an "id" appears ONLY ONCE in this batch: DO NOT add "drop".
- If an "id" appears TWO OR MORE TIMES in this batch (duplicate): add "drop": true to EVERY copy of that duplicated "id" (the referee automatically keeps the first copy and removes the extras).
- Return ALL input rows in order (do not delete them from the JSON array).

Example (S0001 appears once; S0002 appears twice):
Input:
[{"id": "S0001", "date": "2026-01-05", "vendor": "Taco Lane", "amount": "12.50", "category": "dining", "note": ""}, {"id": "S0002", "date": "2026-02-10", "vendor": "Noodle House", "amount": "18.00", "category": "dining", "note": ""}, {"id": "S0002", "date": "2026-02-10", "vendor": "Noodle House", "amount": "18.00", "category": "dining", "note": ""}]
Output:
[{"id": "S0001", "date": "2026-01-05", "vendor": "Taco Lane", "amount": "12.50", "category": "dining", "note": ""}, {"id": "S0002", "date": "2026-02-10", "vendor": "Noodle House", "amount": "18.00", "category": "dining", "note": "", "drop": true}, {"id": "S0002", "date": "2026-02-10", "vendor": "Noodle House", "amount": "18.00", "category": "dining", "note": "", "drop": true}]

Return ONLY the JSON array.
