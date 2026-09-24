# Branching Strategy
 
Two branch types, nothing more.
 
---
 
## The branches
 
- **`main`** — always deployable. Render's auto-deploy watches this
  branch; every push to `main` ships to production.
- **`feature/*`** — where actual work happens. Opened off `main`, merged
  back via PR once working, then deleted.