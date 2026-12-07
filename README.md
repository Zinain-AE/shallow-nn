# Shallow NN Function Approximation — project website

A static website (plain HTML/CSS/JS, no build step) for Project 1.

## Structure
```
index.html          the whole site (overview, results, pipeline, output, gallery, downloads)
assets/img/         13 figures from the notebook
downloads/          notebook (.ipynb), dataset (.csv), notebook as HTML
vercel.json         Vercel settings
```

## Deploy on Vercel

**Option A — drag and drop**
1. Unzip this folder.
2. Go to vercel.com → Add New → Project, and drag the folder in. (Or run `npx vercel` inside the folder.)
3. Framework preset: **Other**. Leave the build command and output directory empty.
4. Click Deploy.

**Option B — GitHub**
1. Push this folder to a new GitHub repository.
2. On Vercel: Add New → Project → import the repository.
3. Framework preset: **Other**, then Deploy.

## Preview locally
```
python -m http.server 8000
```
Then open http://localhost:8000
