Set ONLY the "category" column to the EXACT lowercase category matching each row's "vendor" using this exact lookup table (ignore any old synonym or blank category; the vendor ALWAYS determines the category):

- Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry -> groceries
- Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner -> dining
- Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters -> transport
- Northside Power, Clearwater Utility, Fiber Net, Metro Gas -> utilities
- Maple Court Apartments, Riverside Lofts, Oak Street Property -> rent
- Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater -> entertainment
- Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics -> health
- Paper Trail Supply, Desk Depot, Print Hub, Cable Depot -> office

Allowed values (exact lowercase): groceries, dining, transport, utilities, rent, entertainment, health, office.
Return ONLY the JSON array of all input rows in order, with every value as a string.
