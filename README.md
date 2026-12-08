# 02-react-query-issues

Visor de issues de GitHub con filtros e infinite scroll.

## Stack

- React 18.2.0
- Vite 4.4.5
- TypeScript 5.0.2
- Tailwind CSS 3.4.4
- TanStack Query 5.90.2
- React Router 6.24.1
- Axios 1.7.2

## Arquitectura

- vista → hook (`useQuery`/`useInfiniteQuery`) → action → api.github.com.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/issues/` | actions, hooks, components, views, interfaces |
| `src/api/` | Cliente GitHub |
| `src/router/` | Rutas |

## Puesta en marcha

```bash
npm install
cp .env.template .env   # completar valores
npm run dev
```

### Variables de entorno

Definidas a partir de `.env.template`:

- `VITE_GITHUB_TOKEN`

## Scripts

| Comando | Ejecuta |
|---|---|
| `npm run dev` | `vite` |
| `npm run build` | `tsc && vite build` |
| `npm run lint` | `eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0` |
| `npm run preview` | `vite preview` |

## Notas

- `VITE_GITHUB_TOKEN` queda en el bundle: solo desarrollo, permisos mínimos.
