# Fitness Timers

Static HTML workout timers for:
- Plan A (7-13 min)
- Plan B (~30 min)
- Plan C (~60 min)

## Publish on GitHub Pages

1. Create a new GitHub repo (for example: `fitness-timers`)
2. Push this folder to the repo:

```bash
git remote add origin https://github.com/<your-username>/fitness-timers.git
git add .
git commit -m "Add fitness timer app"
git branch -M main
git push -u origin main
```

3. In GitHub: **Settings -> Pages**
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)**

4. Open your site:
   - `https://<your-username>.github.io/fitness-timers/`

The landing page is `index.html` and links to all three plans.
