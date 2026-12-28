# [Site Web Apéro Web Nancy](https://aperowebnancy.netlify.app/)

[![Netlify Status](https://api.netlify.com/api/v1/badges/b795fee0-6ac9-434f-b4f1-245ab763f543/deploy-status)](https://app.netlify.com/sites/aperowebnancy/deploys) [![CI](https://github.com/aperowebnancy/aperowebnancy-website/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aperowebnancy/aperowebnancy-website/actions/workflows/ci.yml)

[![All Contributors](https://img.shields.io/github/all-contributors/aperowebnancy/aperowebnancy-website/main?color=orange&style=flat-square)](#contributors-) [![PRs Welcome](https://img.shields.io/badge/prs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com) [![Code of Conduct](https://img.shields.io/badge/code%20of-conduct-ff69b4.svg?style=flat-square)](https://github.com/aperowebnancy/aperowebnancy-website/blob/main/.github/CODE_OF_CONDUCT.md)
[![MIT License](https://img.shields.io/github/license/aperowebnancy/aperowebnancy-website?style=flat-square)](https://github.com/aperowebnancy/aperowebnancy-website/blob/main/LICENSE)

[![Tweet](https://img.shields.io/twitter/url/https/github.com/aperowebnancy/aperowebnancy-website.svg?style=social)](https://twitter.com/intent/tweet?text=Venez%20voir%20le%20site%20du%20Meetup%20%23aperowebnancy%20https%3a%2f%2faperowebnancy.netlify.app%f0%9f%91%8d) [![Discord](https://img.shields.io/discord/714470969418317915.svg?color=7389D8&labelColor=6A7EC2&logo=discord&logoColor=ffffff&style=flat-square)](https://discord.com/invite/Q8X8Bxq) [![Meetup](https://img.shields.io/static/v1?logo=meetup&style=flat-square&style=?style=flat-square&message=Apéro%20Web%20Nancy&color=ED1C40&labelColor=ED1C40&logoColor=ffffff&label=Meetup)](https://www.meetup.com/fr-fr/aperos-web-nancy/)

Les "Apéros Web Nancy" réunissent, une fois par mois, les développeurs Web et App Mobile de la région dans le but de partager leurs dernières trouvailles. Cette initiative existe depuis 2014.

Les dates, les sujets et les inscriptions sont sur [Meetup](https://www.meetup.com/fr-fr/aperos-web-nancy/). Entre deux apéros, la discussion continue sur [Discord](https://discord.gg/Q8X8Bxq).

Ce projet est la page d'accueil de la communauté : une seule page, qui explique ce que sont les Apéros Web Nancy et envoie vers Meetup.

## Les principaux objectifs du site

L'objectif principal est de donner envie de venir au prochain apéro, en répondant aux questions qu'on se pose avant : c'est quoi, quand, où, et comment s'inscrire.

On trouvera aussi trois autres objectifs, peut-être secondaires mais très importants :

-   encourager les développeurs à proposer des talks,
-   rassembler les liens de la communauté (Meetup, Discord, YouTube, Twitter, GitHub),
-   inviter les gens à participer au projet.

Le site ne contient **aucune date de rencontre ni aucun programme** : Meetup fait référence, et la page reste juste sans qu'on ait à la mettre à jour chaque mois.

## Mais aussi

Les rencontres ont lieu une fois par mois, et c’est très chouette. Mais ce site, c’est aussi l’occasion de mettre en pratique, les mains dans le code, des sujets abordés de manière plus formelle en talks.

Tout le code est donc disponible à tous via GitHub. N’importe qui peut y participer, et c’est ce **partage qui fait l’essence des Apéros Web Nancy**.

La page s'appuie sur [Astro](https://astro.build/), parce que... et bien il fallait choisir. Astro génère du HTML statique, et la page n'envoie pas de JavaScript au navigateur. Autour, il y a [TypeScript](https://www.typescriptlang.org/), [oxlint et oxfmt](https://oxc.rs/), et [Netlify](https://www.netlify.com/) pour la mise en ligne.

## Lancer le site

Il vous faut [Node.js](https://nodejs.org/) 26 et [pnpm](https://pnpm.io/) 12.

```bash
git clone https://github.com/aperowebnancy/aperowebnancy-website.git
cd aperowebnancy-website
pnpm install
pnpm dev
```

Le site tourne sur [http://localhost:4321](http://localhost:4321).

| Commande         | Effet                                |
| ---------------- | ------------------------------------ |
| `pnpm dev`       | Lance le serveur de développement    |
| `pnpm build`     | Génère le site dans `dist`           |
| `pnpm preview`   | Sert le contenu de `dist` en local   |
| `pnpm lint`      | Cherche les erreurs avec oxlint      |
| `pnpm format`    | Met en forme le code avec oxfmt      |
| `pnpm typecheck` | Vérifie les types avec `astro check` |

Pour modifier la page :

-   le contenu est dans `src/pages/index.astro`,
-   le style est dans `src/styles/global.css`,
-   le dessin du sous-bock est dans `src/components/SousBock.astro`,
-   les icônes et l'image de partage sont dans `public`.

Chaque pull request passe par la CI (lint, format, types, build) et reçoit un aperçu Netlify. Une fois fusionnée dans `main`, elle est mise en ligne automatiquement.

## Vous souhaitez participer ?

Merci à vous :+1:

Et c'est très simple :

-   Si vous ne savez pas trop par où commencer, vous pouvez jeter un coup d’œil aux [issues](https://github.com/aperowebnancy/aperowebnancy-website/issues).
-   Une fois que vous savez quoi faire, vous pouvez consulter [le guide du contributeur](https://github.com/aperowebnancy/aperowebnancy-website/blob/main/.github/CONTRIBUTING.md) pour vous lancer.
-   Et si vous avez d'autres idées, n'hésitez pas à créer [une nouvelle issue](https://github.com/aperowebnancy/aperowebnancy-website/issues/new/choose).

Vous préférez présenter un sujet ? 5 à 20 minutes suffisent : écrivez à [aperowebnancy+meetup@gmail.com](mailto:aperowebnancy+meetup@gmail.com).

## Inspiration

-   [CaenCamp](https://caen.camp/)
-   Paris.js
-   React MTL

## L'ancien site

Jusqu'à cette version, le site était fait avec Next.js et listait les talks et leurs intervenants, de 2014 à 2021. Son code et tout son contenu sont archivés sous le tag [`archive-site-nextjs`](https://github.com/aperowebnancy/aperowebnancy-website/tree/archive-site-nextjs).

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
