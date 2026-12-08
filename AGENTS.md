# AGENTS.md — 02-react-query-issues

Visor de issues de GitHub con filtros e infinite scroll.

## Stack

- React 18.2.0
- Vite 4.4.5
- TypeScript 5.0.2
- Tailwind CSS 3.4.4
- TanStack Query 5.90.2
- React Router 6.24.1
- Axios 1.7.2

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `vite` |
| `npm run build` | `tsc && vite build` |
| `npm run lint` | `eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0` |
| `npm run preview` | `vite preview` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/issues/` | actions, hooks, components, views, interfaces |
| `src/api/` | Cliente GitHub |
| `src/router/` | Rutas |

## Arquitectura

- vista → hook (`useQuery`/`useInfiniteQuery`) → action → api.github.com.

## Convenciones

- Exportar por `index.ts`.

## Precauciones

- `VITE_GITHUB_TOKEN` queda en el bundle: solo desarrollo, permisos mínimos.
- Variables de entorno: `VITE_GITHUB_TOKEN`. No versionar valores reales.

Más detalle en [README.md](./README.md).
