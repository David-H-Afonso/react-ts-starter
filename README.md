# React TypeScript Starter

[Español](README.es.md) · [Example README](EXAMPLE_README.md)

A starting point for React 19 and TypeScript applications. The repository provides Vite, ESLint, SCSS, React Router and Redux Toolkit with typed state hooks, along with a small HTTP wrapper and a component generator.

## Quick start

Use Node.js **22.12+ or 24** and npm. Fork the repository if you want to keep a GitHub relationship to the starter, or clone it into a new directory:

```sh
git clone https://github.com/David-H-Afonso/react-ts-starter.git my-web-app
cd my-web-app
npm install
npm run dev -- --host localhost
```

Open **http://localhost:5173**. The starter can run without an API. When publishing under your own repository, change `origin` to that repository first.

## Adapt it to your project

1. Update the package name in `package.json` and the title and metadata in `index.html`. Replace the starter routes and UI with your application.
2. Organize shared elements in `src/components/elements/`, feature UI in `src/components/`, and views/layouts in `src/navigation/` and `src/layouts/`.
3. Keep Redux slices, selectors and typed hooks under `src/store/`. The `@/` alias resolves into `src/`.
4. For an API-backed app, define paths in `src/environments/apiRoutes.ts` and call them from `src/services/` using `src/utils/customFetch.ts` as a starting point.
5. Use [EXAMPLE_README.md](EXAMPLE_README.md) as a writing template; replace the examples with the features, setup and license of your app.

The development API origin is set in `src/environments/dev/environment.dev.ts`. For production, set the public `VITE_API_URL` in `.env.local` before the build or adapt `src/environments/prod/environment.prod.ts`. Runtime globals `window.API_BASE_URL` and `window.ENV.VITE_API_URL` are supported by the environment adapters when supplied by a host. Vite values are public; secrets belong on the backend.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start Vite for development |
| `npm run lint` | Run ESLint |
| `npm run build` | Check TypeScript and generate `dist/` |
| `npm run preview` | Serve the compiled build locally |
| `npm run create -- --element Badge` | Scaffold an element |
| `npm run create -- --component Library` | Scaffold a feature component |

The starter does not include an `npm test` script; add a runner and tests when adapting it. For static hosting, set Vite's `base` if serving at a subpath and configure route fallback if you use history-based routing. If imports fail, check `tsconfig.app.json` and the aliases in `vite.config.ts`.

Report starter issues on [GitHub](https://github.com/David-H-Afonso/react-ts-starter/issues). The template code is [MIT](LICENSE.md).
