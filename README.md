# FlightDocs

PWA iPhone : scan des documents de vol → PDF nommés → partage vers Outlook.
Version courante : voir l'en-tête de l'app et le CHANGELOG en haut de `index.html`.

## Contenu
- `index.html` — l'application complète (un seul fichier)
- `manifest.webmanifest`, `icons/` — installation sur l'écran d'accueil
- `vercel.json` — pas de cache pour que les mises à jour arrivent vite
- `CLAUDE.md` — contexte détaillé pour Claude Code

## Déployer (GitHub + Vercel)
```bash
git init && git add . && git commit -m "FlightDocs v1.3"
gh repo create flightdocs --private --source=. --push
```
Puis, dans Vercel : *Add New → Project → importer le dépôt*. Framework : **Other**, aucune commande de build, dossier de sortie à la racine. Vercel fournit un lien HTTPS.

## Installer sur iPhone
Ouvrir le lien dans **Safari** → Partager → « Sur l'écran d'accueil ».

## Mettre à jour
Modifier `index.html` (en incrémentant `APP_VERSION` et le CHANGELOG), puis `git commit` et `git push` : Vercel redéploie seul.
