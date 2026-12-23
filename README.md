# Pinnacle warehouse inventory

Warehouse inventory app for Pinnacle Interiors: stock, site returns, tools, site deliveries, projects and employees.

- Front end: `index.html` (static, served by GitHub Pages)
- Data, logins and files: Supabase project `warehouse-inventory`
- The Supabase publishable key in `index.html` is meant to be public; access is enforced by row-level security and user roles.

## Updates
Open apps check for a new version on load, every 5 minutes and when brought back to the screen, and reload themselves (not while a form is open). This works by comparing `<meta name="build">`, so bump it on every change (a local pre-commit hook can do this automatically).
