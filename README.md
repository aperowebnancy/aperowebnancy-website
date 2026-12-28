# [Apéro Web Nancy](https://aperowebnancy.netlify.app/)

Une fois par mois, les développeurs web et mobile de Nancy se retrouvent autour d'un verre.

Ce dépôt contient la page d'accueil de la communauté : une seule page, faite avec [Astro](https://astro.build/), sans JavaScript côté navigateur.
Les dates, les sujets et les inscriptions sont sur [Meetup](https://www.meetup.com/fr-fr/aperos-web-nancy/), qui fait référence. Rien de daté ne va sur ce site.

## Lancer le site

Il faut Node.js 26 et pnpm 12 (versions fixées dans `package.json`).

```bash
pnpm install
pnpm dev
```

Le site tourne sur [http://localhost:4321](http://localhost:4321).

| Commande       | Effet                              |
| -------------- | ---------------------------------- |
| `pnpm dev`     | Serveur de développement           |
| `pnpm build`   | Génère le site dans `dist`         |
| `pnpm preview` | Sert le contenu de `dist` en local |

## Modifier la page

-   `src/pages/index.astro` : le contenu
-   `src/components/SousBock.astro` : le dessin du sous-bock
-   `src/styles/global.css` : le style
-   `public` : les icônes et l'image de partage

## Mise en ligne

Netlify lance `pnpm build` et sert le dossier `dist`. `netlify.toml` contient aussi les redirections des anciennes pages : les talks vers l'historique Meetup, le reste vers l'accueil.

## L'ancien site

Le site Next.js, avec l'historique des talks de 2014 à 2021 et les fiches des speakers, est archivé sous le tag [`archive-site-nextjs`](https://github.com/aperowebnancy/aperowebnancy-website/tree/archive-site-nextjs).

## Contributors ✨

Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<!-- prettier-ignore-start -->
<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tr>
    <td align="center"><a href="https://www.kmaschta.me"><img src="https://avatars2.githubusercontent.com/u/1819833?v=4" width="100px;" alt=""/><br /><sub><b>Kmaschta</b></sub></a><br /><a href="#blog-Kmaschta" title="Blogposts">📝</a></td>
    <td align="center"><a href="https://maximerichard.dev/"><img src="https://avatars3.githubusercontent.com/u/2212144?v=4" width="100px;" alt=""/><br /><sub><b>Maxime Richard</b></sub></a><br /><a href="#infra-zyhou" title="Infrastructure (Hosting, Build-Tools, etc)">🚇</a> <a href="#a11y-zyhou" title="Accessibility">️️️️♿️</a> <a href="#blog-zyhou" title="Blogposts">📝</a> <a href="https://github.com/aperowebnancy/aperowebnancy-website/commits?author=zyhou" title="Code">💻</a> <a href="#content-zyhou" title="Content">🖋</a> <a href="https://github.com/aperowebnancy/aperowebnancy-website/commits?author=zyhou" title="Documentation">📖</a></td>
    <td align="center"><a href="http://euregan.github.io"><img src="https://avatars1.githubusercontent.com/u/6170695?v=4" width="100px;" alt=""/><br /><sub><b>Valentin Manceaux-Panot</b></sub></a><br /><a href="https://github.com/aperowebnancy/aperowebnancy-website/commits?author=Euregan" title="Documentation">📖</a></td>
    <td align="center"><a href="https://vaga.io"><img src="https://avatars2.githubusercontent.com/u/1078179?v=4" width="100px;" alt=""/><br /><sub><b>Fabien</b></sub></a><br /><a href="https://github.com/aperowebnancy/aperowebnancy-website/commits?author=vaga" title="Code">💻</a></td>
    <td align="center"><a href="http://zooly.dev"><img src="https://avatars1.githubusercontent.com/u/7328625?v=4" width="100px;" alt=""/><br /><sub><b>Hugo Torzuoli</b></sub></a><br /><a href="https://github.com/aperowebnancy/aperowebnancy-website/commits?author=HZooly" title="Code">💻</a> <a href="#blog-HZooly" title="Blogposts">📝</a></td>
    <td align="center"><a href="https://www.youtube.com/channel/UCHhdhKc4nOABGdqtEvqpsTw"><img src="https://avatars3.githubusercontent.com/u/49032117?v=4" width="100px;" alt=""/><br /><sub><b>aymericingargiola</b></sub></a><br /><a href="https://github.com/aperowebnancy/aperowebnancy-website/commits?author=aymericingargiola" title="Code">💻</a> <a href="#a11y-aymericingargiola" title="Accessibility">️️️️♿️</a></td>
    <td align="center"><a href="https://twitter.com/Luwangel"><img src="https://avatars3.githubusercontent.com/u/5584839?v=4" width="100px;" alt=""/><br /><sub><b>Adrien Amoros</b></sub></a><br /><a href="https://github.com/aperowebnancy/aperowebnancy-website/commits?author=Luwangel" title="Code">💻</a></td>
  </tr>
</table>

<!-- markdownlint-enable -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->
<!-- prettier-ignore-end -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!
