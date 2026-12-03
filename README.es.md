# React TypeScript Starter

[English](README.md) · [README de ejemplo](EXAMPLE_README.md)

Base para aplicaciones React 19 y TypeScript. El repositorio incluye Vite, ESLint, SCSS, React Router y Redux Toolkit con hooks de estado tipados, además de un cliente HTTP básico y un generador de componentes.

## Inicio rápido

Usa Node.js **22.12+ o 24** y npm. Haz un fork si quieres conservar la relación con el repositorio original en GitHub o clónalo en una carpeta nueva:

```sh
git clone https://github.com/David-H-Afonso/react-ts-starter.git my-web-app
cd my-web-app
npm install
npm run dev -- --host localhost
```

Abre **http://localhost:5173**. La plantilla puede arrancar sin API. Para publicar en tu propio repositorio, cambia primero `origin` para que apunte a él.

## Adaptar a tu proyecto

1. Actualiza el nombre del paquete en `package.json` y el título y metadatos de `index.html`. Sustituye las rutas y pantallas de la plantilla por las de tu aplicación.
2. Organiza los elementos comunes en `src/components/elements/`, las pantallas en `src/components/` y la navegación y los diseños en `src/navigation/` y `src/layouts/`.
3. Mantén los slices, selectores y hooks tipados de Redux en `src/store/`. El alias `@/` apunta a `src/`.
4. Si necesitas una API, define las rutas en `src/environments/apiRoutes.ts` y llámalas desde `src/services/`, usando `src/utils/customFetch.ts` como base.
5. Utiliza [EXAMPLE_README.md](EXAMPLE_README.md) como guía de redacción; sustituye los ejemplos por las funciones, instalación y licencia de tu aplicación.

El origen de la API de desarrollo está en `src/environments/dev/environment.dev.ts`. Para producción, define el `VITE_API_URL` público en `.env.local` antes de compilar o adapta `src/environments/prod/environment.prod.ts`. Los adaptadores aceptan `window.API_BASE_URL` y `window.ENV.VITE_API_URL` si el entorno de ejecución los proporciona. Las variables de Vite son públicas; los secretos se guardan en el backend.

## Comandos

| Comando | Uso |
| --- | --- |
| `npm run dev` | Iniciar Vite en desarrollo |
| `npm run lint` | Ejecutar ESLint |
| `npm run build` | Comprobar TypeScript y generar `dist/` |
| `npm run preview` | Servir la compilación en local |
| `npm run create -- --element Badge` | Generar la base de un elemento |
| `npm run create -- --component Library` | Generar la base de un componente de funcionalidad |

La plantilla no incluye un script `npm test`; añade un ejecutor y pruebas al adaptarla. Para alojamiento estático, configura `base` en Vite si sirves en una subruta y la redirección a la SPA si usas rutas con historial. Si fallan las importaciones, revisa `tsconfig.app.json` y los alias de `vite.config.ts`.

Comunica problemas de la plantilla en [GitHub](https://github.com/David-H-Afonso/react-ts-starter/issues). El código usa la licencia [MIT](LICENSE.md).
