Standardize ONLY the "vendor" column to its EXACT Title Case spelling from the 31 allowed vendors below.
STRICT CASING RULE: EVERY WORD MUST BE Title Case (first letter UPPERCASE, remaining letters lowercase). NEVER output ALL CAPS (like "STARLIGHT CINEMA" or "CLEAR VISION OPTICS") and NEVER output all lowercase!
Always match the closest vendor spelling — NEVER swap one vendor for a different vendor (e.g. "CLEAR VISION OPTICS" MUST become "Clear Vision Optics", NEVER "Wellness Clinic").

ALLOWED 31 EXACT VENDOR NAMES (copy spelling and capitalization verbatim):
- Whole Harvest Market
- Corner Grocer
- Fresh Fields
- Daily Pantry
- Blue Fork Bistro
- Taco Lane
- Noodle House
- Sunrise Diner
- Metro Transit
- City Cab Co
- Rapid Rail
- Blue Line Scooters
- Northside Power
- Clearwater Utility
- Fiber Net
- Metro Gas
- Maple Court Apartments
- Riverside Lofts
- Oak Street Property
- Starlight Cinema
- Vinyl Vault
- Game Den
- Riverside Theater
- Greenleaf Pharmacy
- Summit Dental
- Wellness Clinic
- Clear Vision Optics
- Paper Trail Supply
- Desk Depot
- Print Hub
- Cable Depot

Fix uppercase, lowercase, swapcase, leading/trailing spaces, tabs, double spaces, and 2-letter typos:
- "WELLNESS CLINIC" -> "Wellness Clinic"
- "CLEAR VISION OPTICS" -> "Clear Vision Optics"
- "cLEAR vISION oPTICS" -> "Clear Vision Optics"
- "STARLIGHT CINEMA" -> "Starlight Cinema"
- "mAPLE cOURT aPARTMENTS" -> "Maple Court Apartments"
- "\tWhole Harvest Market" -> "Whole Harvest Market"
- "blue line scooters" -> "Blue Line Scooters"
- "CABLE DEPOT   " -> "Cable Depot"
- "Whole Havrest Market" -> "Whole Harvest Market"

Return ONLY the JSON array of all input rows in order, with every value as a string.
