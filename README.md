# Gatsby and DatoCMS Portfolio Demo

This repository preserves a Gatsby portfolio example originally credited to Dato SRL. `package.json` names Stefano Verna as author, and the MIT license credits Dato SRL (2020). The project demonstrates how a Gatsby site can build pages from content fetched through DatoCMS; this repository does not claim authorship of the upstream demo.

## How the code is organized

| Path | Role |
| --- | --- |
| `gatsby-config.js` | Loads `.env`, configures the DatoCMS source plugin with `DATO_API_TOKEN`, and enables Sass, React Helmet, and Markdown transforms. |
| `gatsby-node.js` | Queries work slugs and creates one `/works/<slug>` page per DatoCMS work item. |
| `src/pages/index.js` | Queries works in position order and renders a masonry grid with cover images, titles, and excerpts. |
| `src/pages/about.js` | Queries the DatoCMS about page, including SEO tags, image, title, subtitle, and Markdown biography. |
| `src/templates/work.js` | Renders each work page with SEO metadata, gallery slider, description, and cover image. |
| `src/components/layout.js` | Supplies shared navigation, social links, mobile menu, and DatoCMS-driven site metadata. |
| `src/styles/` | Defines the Sass layout and component styles. |
| `datocms.json` | Describes the DatoCMS project template and static build settings. |

## Content flow

Gatsby reads the `DATO_API_TOKEN` environment variable and fetches content through `gatsby-source-datocms`. The page queries select portfolio works, about-page content, social profiles, images, and SEO fields. `gatsby-node.js` turns work slugs into routes during the build. The output is a static site generated into `public/`; no DatoCMS content is bundled in this repository.

## Running the demo

The upstream instructions below describe `npm install`, a local `.env` file containing a read-only DatoCMS token, `npm run develop`, and `npm run build`. Keep the token local: `.env` is ignored by Git. The dependency list targets Gatsby 2 and React 16; this README does not claim a current successful build or an active deployment. There is no test script in `package.json`.

## Original upstream documentation
# Gatsby Portfolio Website

This repo contains a static website written with [GatsbyJS](https://www.gatsbyjs.org/), integrated with content coming from [DatoCMS](https://www.datocms.com).

![Preview](preview.png)

[See the live demo](https://demo-datocms-gatsby.netlify.com/)

If you want to use try this out yourself, you first need to set up a project on DatoCMS which will host your data.

You can [sign up for a free account](https://dashboard.datocms.com/signup) and then you can simply click this button:

[![Deploy with DatoCMS](https://dashboard.datocms.com/deploy/button.svg)](https://dashboard.datocms.com/projects/new-from-template/static-website/gatsby-portfolio)

## Repo usage

First, install the dependencies of this project:

```
npm install
```

Add an `.env` file containing the read-only API token of your DatoCMS site:

```
echo 'DATO_API_TOKEN=abc123' >> .env
```

Then, to run this website in development mode (with live-reload):

```
npm run develop
```

To build the final, production ready static website:

```
npm run build
```

The final result will be saved in the `public` directory.

## About

The goal of this project is to show how easily you can create static sites using the content (text, images, links, etc.) stored on [DatoCMS](https://www.datocms.com). This project is configured to fetch data from a specific administrative area using [the API DatoCMS provides](https://www.datocms.com/docs/content-management-api).

You can find further information about how to integrate DatoCMS with Gatsby in [our documentation](https://www.datocms.com/docs/static-generators/gatsbyjs).

This websites uses:

- [GatsbyJS](https://github.com/gatsbyjs/gatsby) as website generator;
- [gatsby-source-datocms](https://github.com/datocms/gatsby-source-datocms) to integrate the website with DatoCMS.
