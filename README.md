# Blog Frontend — React + Vite

Sitio público y panel de administración del blog profesional de carrera (Aplicaciones Web, UPCHIAPAS 2026).

- **API:** https://github.com/jezvleeschower-cloud/blog-api ([documentación](https://github.com/jezvleeschower-cloud/blog-api/blob/main/docs/API.md))
- **Documentación en Figma (sistema de diseño, pantallas, flujos):** https://www.figma.com/design/QUCJw8oZ3izXPaOmMagzG3
- **En producción:** https://184-193-179-194.sslip.io · panel en `/panel`

## Stack
React 19 · Vite · TypeScript · React Router · TanStack Query · React Hook Form + Zod · TipTap 3 · DOMPurify ·
highlight.js · sonner · Vitest + Testing Library · nginx (producción)

## Vistas
**Públicas:** `/` blog (búsqueda, etiquetas, paginación) · `/blog/:slug` · `/proyectos` · `/carrera` · `/sobre-mi` ·
`/grep` (buscador estilo terminal, atajo `/`). Modo claro/oscuro, SEO y Open Graph, accesible y responsive.

**Panel `/panel`** (se carga bajo demanda): métricas con gráficas · posts con editor WYSIWYG y autoguardado ·
proyectos · carrera · etiquetas · media · ajustes y generación del sitio estático.

```
src/
├── features/          # blog, projects, career, about, grep, site
│   └── admin/         # auth, layout, metrics, posts, editor, media, projects, career, tags, settings
├── components/        # piezas reutilizables del sitio público
├── lib/               # cliente API, tipos, saneado HTML, beacon de métricas
├── hooks/
├── styles/
└── test/              # 37 pruebas (Vitest)
nginx/                 # plantilla: proxy a la API, CSP, caché y gzip
```

## Desarrollo
Requiere la API corriendo (por defecto en `http://localhost:8080`).

```bash
npm install
npm run dev            # http://localhost:5173 (reenvía /public /media /auth /admin a la API)
```

Si la API está en otra dirección: crea `.env.local` con `API_PROXY_TARGET=http://otra-direccion:8080`.

## Comandos
| | |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Comprobación de tipos + build de producción |
| `npm test` | Pruebas (Vitest) |
| `npm run preview` | Vista previa del build |

## Docker (producción)
```bash
docker build -t blog-frontend .
docker run -p 5173:80 -e API_UPSTREAM=http://host.docker.internal:8080 -e METRICS_PUBLIC_URL= blog-frontend
```

| Variable | Por defecto | Uso |
|---|---|---|
| `API_UPSTREAM` | `http://backend:8080` | Dónde reenvía nginx `/public`, `/media`, `/auth` y `/admin` |
| `METRICS_PUBLIC_URL` | (vacío) | Origen del colector de métricas permitido en la CSP |

## Seguridad
HTML de los posts saneado otra vez con DOMPurify · CSP sin scripts en línea · access token solo en memoria ·
sesión que se renueva una vez ante 401 · enlaces solo `http(s)`/`mailto` · redirección del login solo a `/panel`.
