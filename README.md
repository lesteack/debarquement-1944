# Été 1944 : l’offensive finale contre l’Allemagne

Support visuel pour un oral (moins de 10 min) sur le débarquement de Normandie et l’opération Bagration.
Site statique : un seul fichier `index.html`, sans build ni dépendance.

## Utilisation
- Scroll ou flèches ↑ ↓ du clavier pour changer d’étape
- Pastilles « Doc. X » : cliquer pour afficher la source

## Déploiement (GitHub + Vercel)
1. Créer un dépôt GitHub et y pousser ces fichiers :
   ```
   git init
   git add .
   git commit -m "Site oral 1944"
   git branch -M main
   git remote add origin https://github.com/<ton-pseudo>/<ton-depot>.git
   git push -u origin main
   ```
2. Sur vercel.com : **Add New → Project**, importer le dépôt.
3. Framework Preset : **Other**. Laisser Build Command et Output Directory vides. **Deploy**.

Chaque `git push` met ensuite le site à jour automatiquement.
