# Ikonoart

Site vitrine de la galerie Ikono Art (artistes, œuvres, expositions), bilingue anglais / japonais.
Site statique généré avec Astro à partir du contenu du CMS headless Cockpit.

## Stack

- **Astro 7** en sortie statique, avec `ClientRouter` (transitions de vue).
- **Vue 3** pour les îlots interactifs (filtre des œuvres : `ArtworkFilter.vue`, `client:load`).
- **Tailwind CSS 4** via `@tailwindcss/vite` (pas de `tailwind.config`, styles dans `src/styles/global.css`).
- **Splide** pour les carrousels (`src/js/splide-manager.js`).
- `astro-seo`, `@astrojs/sitemap`, polices `@fontsource-variable` (Inter, Noto Sans JP).
- Node ≥ 22.23.4 requis par Astro 7.4.

## Hébergement

| Partie | Où | Détails |
| --- | --- | --- |
| Front (ce repo) | Netlify | Domaine principal `https://ikono.art` (`ikonoart.com` redirige ailleurs). Build `npm run build`, sortie `dist/`. |
| Back-office | OVH, hébergement mutualisé | Cockpit CMS **2.14.1**, PHP **8.5**, base SQLite, `https://cockpit.ikono.art`. |

- La variable `COCKPIT_API_TOKEN` est **obligatoire** au build : elle est déclarée dans le schéma `env` d'`astro.config.mjs` et le build échoue sans elle. En local, copier `.env.example` en `.env`. Sur Netlify, elle est définie dans les réglages du site.
- `public/_redirects` (Netlify) envoie `/` vers `/ja` pour le Japon, et vers `/en` ailleurs.
- Cockpit 2.14.1 exige un `sec-key` d'au moins 32 caractères dans sa config. Pensez-y avant de restaurer une ancienne config.
- Avant de mettre Cockpit ou PHP à jour, sauvegardez le dossier `storage/` de Cockpit.

## Structure

- `src/pages/[lang]/…` : routes localisées (`artists`, `artworks`, `exhibitions`, pages libres `[page_slug]`, `success`). `src/pages/index.astro` est la racine.
- `src/services/cockpit.ts` : accès à l'API Cockpit (`content/items`, `content/item`). Les appels passent par un plafond de 6 requêtes simultanées, avec des retries et un backoff sur les 429 et les 5xx. **Réservé au serveur** : ce module importe le token depuis `astro:env/server`.
- `src/services/cockpitImages.ts` : helpers d'images (`getOptimizedImage`, `buildSrcSet`) sans token, importables depuis les îlots Vue. Ne jamais importer `cockpit.ts` côté client.
- `src/services/collections.ts` : fonctions métier (`getArtists`, `getArtworks`, `getExhibitions`, `getHomePage`…). Les items sont résolus depuis la collection déjà chargée (index par `_id`, mémorisé par collection et par langue), pour éviter un appel réseau par page.
- Collections Cockpit : `artist`, `artwork`, `exhibition`, `page`. Singleton : `homepage`.
- `src/i18n/` : `ui.ts`, `utils.ts` (`useTranslations`) et `locales/en.json`, `ja.json`. Les locales sont `en` (par défaut) et `ja`, avec préfixe obligatoire (`prefixDefaultLocale: true`).
- `src/types/types.ts` : types des contenus Cockpit.

## Images

- Par défaut, les images restent servies par Cockpit (`ImageCockpit.astro` / `.vue`, avec redimensionnement via l'API d'assets).
- `ImageCockpitNative.astro` optimise au build, avec `astro:assets`, uniquement les visuels au-dessus de la ligne de flottaison (accueil, portraits, couvertures d'expositions). `image.remotePatterns` autorise `cockpit.ikono.art`. N'étendez pas cette optimisation au catalogue des œuvres : elle ajouterait environ 1 Go au build.

## Points d'attention

- Le build génère environ 1000 pages. Gardez le plafond de concurrence vers Cockpit, sinon l'API répond 429.
- `compressHTML: true` est volontaire : la valeur par défaut d'Astro 7 supprime des espaces entre éléments inline.
- `i18n.routing.redirectToDefaultLocale: true` est explicite, car la valeur par défaut a changé avec Astro 6.
- Avec le `ClientRouter`, les scripts qui initialisent des composants (Splide, lightbox) doivent gérer `astro:page-load` et le nettoyage de la page précédente.
- `PasswordProtection.astro` est désactivé (commenté dans `Layout.astro`).

## Commandes

```sh
npm install
npm run dev      # http://localhost:4321
npm run build
npm run preview
```

## Conventions

- Commentaires de code et messages de commit en **français**.
- Commits au format Conventional Commits : `type(portée): description`, par exemple `fix(images): …`, `perf(collections): …`, `chore(deps): …`. Ajoutez `!` pour un changement cassant.
- Dans les commentaires, expliquez le *pourquoi* des choix non évidents, comme le fait déjà le code existant.
