Every row given to you is a JUNK row with an empty "id": "".
Do NOT remove rows from the JSON array. Return EVERY input row in the exact same order, keeping all keys as strings and adding "drop": true to EVERY row.

Example input:
[{"id": "", "date": "", "vendor": "TOTAL", "amount": "1234.50", "category": "", "note": ""}]

Example output:
[{"id": "", "date": "", "vendor": "TOTAL", "amount": "1234.50", "category": "", "note": "", "drop": true}]

Reply with ONLY the JSON array.
