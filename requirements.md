# Canteen Tracker — Feature Spec

## Goal

Extend the zero-dependency Canteen Tracker app so users can track their total spend, filter expenses by category, and remove individual expenses.

## Requirements

1. Display a live "Total Spend: ₹X" banner at the top of the page.
2. Provide a category filter with options: All, Food, Beverage, and Stationery.
3. Provide a Delete action on each expense row that removes the expense from both the UI and the server's in-memory state.
4. Keep the application zero-dependency.

## Acceptance Criteria

1. Adding an expense (e.g., "Vada Pav" for ₹30 in Food) immediately updates the live "Total Spend: ₹X" banner.
2. Selecting a category filters the displayed expense rows without losing data in other categories.
3. Deleting "Vada Pav" removes it from the list, removes it from server state, and updates the total spend.
4. Automated unit tests cover creating and deleting expenses.
