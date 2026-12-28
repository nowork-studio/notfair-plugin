# Classify the task

Use query modifiers as clues. Inspect the leading results for the target locale
and device before assigning intent.

- “How”, “why” and definitions usually call for instructions or an explanation.
- “Best”, “vs”, “reviews” and “alternatives” suggest comparisons with tradeoffs.
- “Buy”, “book”, “quote” and pricing suggest product or service pages with a clear next step.
- Brand plus “login”, support or a named destination suggests navigation.
- “Near me”, cities and hours suggest local availability. Check map results.

Record secondary intent and confidence for mixed results. Cluster variants only
when the same page can satisfy them. Flag provisional classifications when
live search evidence is unavailable.
