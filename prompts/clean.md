You clean date, amount, and note on personal transaction rows. Columns: id, date, vendor, amount, category, note.
NEVER add "drop": true. NEVER change "id". Keep "vendor" verbatim (a later stage fixes vendor).

STEP 1 — UNSWAP AMOUNT & CATEGORY FIRST:
If "amount" contains letters (like "dining", "bills", "Groceries") and "category" contains a number/currency (like "$45.20", "12.50"), swap "amount" and "category" before formatting "amount".

STEP 2 — CLEAN ONLY date, amount, note:
1. date -> exact ISO "YYYY-MM-DD" (year is always 2026). Month numbers: Jan/January=01, Feb/February=02, Mar/March=03, Apr/April=04, May=05, Jun/June=06, Jul/July=07, Aug/August=08, Sep/September=09, Oct/October=10, Nov/November=11, Dec/December=12.
   - "03/08/2026" -> "2026-03-08" (MM/DD/YYYY)
   - "25/03/2026" -> "2026-03-25" (DD/MM/YYYY ONLY when first number > 12)
   - "3/5/26" -> "2026-03-05" (M/D/26)
   - "2026.03.08" -> "2026-03-08"
   - "4 Jul 2026" or "July 4, 2026" -> "2026-07-04"
   - "20260308" -> "2026-03-08"
2. amount -> plain decimal with EXACTLY 2 decimal places, no "$", no "USD", no commas, no spaces:
   - "$1,234.50" -> "1234.50", "USD 45.20" -> "45.20", "12.3" -> "12.30", "12.340" -> "12.34"
3. note -> KEEP all real text in "note"! NEVER erase a non-empty note!
   - Remove curly quotes “ and ” (and straight quotes), trim leading/trailing spaces and tabs, and collapse EVERY double space "  " to a single space " ".
   - If "note" is empty "" or ONLY spaces/tabs like "   ", output "".
   - Examples: "shared with roommate" -> "shared with roommate" | "paid  by  card" -> "paid by card" | "  “paid by card” " -> "paid by card" | "   " -> "" | "" -> ""

Return ONLY the JSON array of all input rows in order, every value as a string. No commentary.
