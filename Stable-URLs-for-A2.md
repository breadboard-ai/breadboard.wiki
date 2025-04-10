The current problems we're experiencing stem from the fact that A2 paths change based on the environment (prod/dev) and the prod deployment of A2 requires a special user "@shared". The problem with the former is two-fold: 1) to push to prod, we have to manually adjust all URLs in the BGL files to point to a different location, which is super-fiddly and 2) there may be duplicates or triplicates of A2 steps/tools appearing in user menu. The problem with the latter is that as we move closer to the unique IDs for BGL, we need the user IDs less and less.


