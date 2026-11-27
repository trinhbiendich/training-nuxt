# training-nuxt

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Nuxt.js](https://img.shields.io/badge/Nuxt.js-2.14-00DC82?logo=nuxt.js&logoColor=white)](https://nuxtjs.org)
[![Vue.js](https://img.shields.io/badge/Vue.js-2.6-4FC08D?logo=vue.js&logoColor=white)](https://vuejs.org)
[![BootstrapVue](https://img.shields.io/badge/BootstrapVue-2.21-563D7C?logo=bootstrap&logoColor=white)](https://bootstrap-vue.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com)

A Nuxt.js 2 single-page application (SPA) for browsing and searching stock market news articles and embedded financial documents. Built with Vue 2, BootstrapVue, Tailwind CSS, Axios, PWA Workbox caching, and dynamic sitemap generation.

## Key Features

- **Article Listing & Pagination**: Fetches paginated articles (`limit=15`) from a configurable REST API endpoint (`/articles`) with numbered page navigation and loading states.
- **Keyword & Ticker Search**: Supports searching stock market news by keyword or ticker symbol directly from the article list.
- **Article Detail & Document Embeds**: Renders full HTML article content along with attached documents displayed in embedded `<iframe>` viewers via dynamic `/bai-viet/*` routes (and `?path=` query fallback).
- **Dynamic Sitemap Generation**: Automatically builds a gzipped XML sitemap using `@nuxtjs/sitemap` from the `/articles` API response.
- **PWA & Client-Side Storage**: Configured with `@nuxtjs/pwa` (Workbox `NetworkFirst` offline caching) and `@nuxtjs/localforage` IndexedDB stores (`images`, `fileSystem`).
- **Reusable Common Components**: Includes a shared navigation header (`Header.vue`) as well as reusable gallery (`galleries/`) and user item (`UserItem/`) components for media previews and link downloads.
- **Static Deployment Ready**: Includes `nuxt generate`, GitHub Pages publishing via `push-dir`, and Apache `.htaccess` rewrite rules for `/bai-viet/*` routes.

## Tech Stack

- **Framework**: [Nuxt.js 2](https://nuxtjs.org) (`ssr: false`) & Vue 2
- **UI & Styling**: BootstrapVue, Bootstrap 4, Tailwind CSS (`@nuxtjs/tailwindcss`), `@nuxtjs/style-resources`, Font Awesome, Material Icons
- **HTTP & Utilities**: `@nuxtjs/axios`, `vue-underscore`, `file-saver`, `rxjs`
- **PWA, Storage & SEO**: `@nuxtjs/pwa`, `@nuxtjs/localforage`, `@nuxtjs/sitemap`
- **Deployment**: `push-dir` (`gh-pages`)

## Project Structure

```text
training-nuxt/
├── assets/                 # Icons, SVGs, and Sass stylesheets
├── components/
│   ├── article/            # Article list (List.vue) and detail viewer (Detail.vue)
│   └── common/             # Navbar Header, media galleries, and UserItem components
├── layouts/
│   └── default.vue         # Default layout wrapping Header and <Nuxt />
├── middleware/             # Nuxt route middleware directory
├── pages/
│   ├── index.vue           # Home page displaying article list or ?path= detail view
│   └── baiviet/index.vue   # Dynamic /bai-viet/* article detail page
├── plugins/
│   ├── axios.js            # Axios request headers and 400 error redirect interceptor
│   ├── underscore.js       # vue-underscore registration
│   └── vue-gtag.js         # Google Tag plugin definition
├── server-middleware/
│   └── logger.js           # Custom Nuxt server middleware stub
├── static/                 # Favicon, robots.txt, .htaccess rewrites, static CSS/JSON/images
├── nuxt.config.js          # Main Nuxt configuration (port 6969, modules, routes, sitemap)
├── nuxt.config.js.example  # Reference Nuxt configuration template
└── package.json            # Dependencies and Yarn/npm scripts
```

## Prerequisites

- **Node.js** (LTS compatible with Nuxt 2.14, e.g., Node 14–16)
- **Yarn** (recommended, lockfile `yarn.lock` included) or npm

## Getting Started

1. **Clone the repository and install dependencies:**

   ```bash
   git clone https://github.com/trinhbiendich/training-nuxt.git
   cd training-nuxt
   yarn install
   ```

2. **Configure the API base URL (optional):**

   The backend API URL is configured in `nuxt.config.js` under `publicRuntimeConfig.axios.baseURL` (and used by the `sitemap.routes` fetcher):

   ```js
   publicRuntimeConfig: {
     axios: {
       baseURL: 'https://stock.bolacmuito.xyz',
       // baseURL: 'http://localhost:8888',
     },
   }
   ```

   Update this value if you want to point to a local or custom backend serving `/articles`.

3. **Run the development server:**

   ```bash
   yarn dev
   ```

   The application runs at `http://localhost:6969` (configured via `server.port` in `nuxt.config.js`).

## Available Scripts

| Command | Description |
| --- | --- |
| `yarn dev` / `yarn loc` | Start the Nuxt development server with hot reload on port `6969` |
| `yarn build` | Build the application for production |
| `yarn start` | Launch the production server |
| `yarn generate` | Build and generate static output into `dist/` |
| `yarn deploy` | Publish the `dist/` directory to the `gh-pages` branch via `push-dir` |

For detailed explanation on how Nuxt works, check out the [Nuxt.js documentation](https://nuxtjs.org).

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
