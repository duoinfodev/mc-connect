# Cube Inc – Landing page

Site statique : un seul fichier `index.html` (aucune compilation, aucune dépendance à installer).

## Fichiers

- `index.html` : toute la page (design, animations, image de fond intégrée)
- `og-image.jpg` : image d’aperçu quand le lien est partagé (Discord, X, etc.)

## Avant de publier : remplacer le lien Discord

Dans `index.html`, remplace `https://discord.gg/votre-lien` par ton vrai lien d’invitation (2 endroits).

- Mac / Linux : `sed -i '' 's#https://discord.gg/votre-lien#https://discord.gg/TON_CODE#g' index.html` (sous Linux, retire les `''`)
- Ou ouvre le fichier et fais Rechercher / Remplacer.

Si ton site n’est pas sur `https://mc-connect.cloud`, remplace aussi cette adresse dans la ligne `og:image`.

## Option A (recommandée) : GitHub Pages + domaine Namecheap

Gratuit, HTTPS automatique, et la mise à jour se fait à chaque `git push`.

1. Mets `index.html` et `og-image.jpg` à la racine du repository, puis `git push`.
2. Sur GitHub : **Settings → Pages**. Source : **Deploy from a branch**, branche `main`, dossier `/ (root)`. Enregistre.
3. Toujours dans Pages, champ **Custom domain** : `mc-connect.cloud`, puis Save.
4. Chez Namecheap : **Domain List → Manage → Advanced DNS** (les nameservers doivent être « Namecheap BasicDNS »). Dans Host Records :

   | Type  | Host | Valeur                |
   |-------|------|-----------------------|
   | A     | @    | 185.199.108.153       |
   | A     | @    | 185.199.109.153       |
   | A     | @    | 185.199.110.153       |
   | A     | @    | 185.199.111.153       |
   | CNAME | www  | TON-PSEUDO.github.io  |

   Supprime les anciens enregistrements en conflit sur `@` et `www` (par exemple la page de parking de Namecheap ou une « URL Redirect »).
   **Ne touche pas** à l’enregistrement `play` (celui de ton serveur Minecraft).
5. Attends 30 minutes à quelques heures. Dans Pages, coche **Enforce HTTPS** quand l’option devient disponible.

## Option B : hébergement partagé Namecheap (cPanel)

1. cPanel → **File Manager** → dossier `public_html`.
2. Envoie `index.html` et `og-image.jpg` dans ce dossier (supprime l’éventuel `index.html` ou `default.html` par défaut).
3. Ouvre ton domaine : la page s’affiche.

Pour lier ton repository GitHub, utilise cPanel → **Git™ Version Control** si ton offre l’inclut, avec `public_html` comme dossier de déploiement.

## Modifier le site plus tard

Édite `index.html`, puis `git add . && git commit -m "maj" && git push`.
