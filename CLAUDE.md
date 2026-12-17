# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Qué es este proyecto

Arcade Vault es una plataforma para jugar online y competir por la mayor cantidad de puntos. Se desarrolla con Spec Driven Design: primero se escribe la spec (`/spec`), después se implementa (`/spec-impl`), siguiendo las prácticas de https://github.com/Klerith/fernando-skills (`npx skills@latest add Klerith/fernando-skills`).

Estado actual: scaffold de create-next-app; todavía no hay código de dominio.

## Stack técnico

- **Framework**: Next.js 16.5.3 (App Router, Turbopack) · React 19.3.1
- **Lenguaje**: TypeScript 5, `strict`, alias `@/*` → raíz del repo
- **Estilos**: Tailwind CSS 4.3.3, cargado por el loader `@tailwindcss/turbopack` en `next.config.ts` (no hay `postcss.config`). Tokens de tema en `app/globals.css` con `@theme inline`
- **Calidad**: ESLint 10 flat config (`eslint-config-next` core-web-vitals + typescript)
- **Tests**: no configurados todavía

## Next.js 16: leer antes de escribir código

Esta versión tiene cambios incompatibles con lo que sabés de Next.js. Antes de usar una API, leé la guía en `node_modules/next/dist/docs/` (`index.md`, `llms.txt`, `app/`, `architecture/`, `messages/`). Particularidades ya presentes en el repo:

- `next.config.ts` activa `cacheComponents: true` y `partialPrefetching: true`: el modelo de caché/rendering es el de Cache Components; revisar la doc antes de usar fetch, `"use cache"`, datos dinámicos o Suspense.
- Los tipos de props de layouts/páginas son globales generados (`LayoutProps<"/">`, `PageProps<...>`), no se declaran a mano.
- `AGENTS.md` lo escribe y regenera `next dev`; no editarlo, commitearlo tal cual.

## Comandos típicos

```bash
npm run dev     # servidor de desarrollo (http://localhost:3000)
npm run build   # build de producción (también sirve como chequeo de tipos)
npm run start   # sirve el build
npm run lint    # ESLint
```

No hay script de tests.

## Estructura

```
app/       rutas del App Router (layout.tsx, page.tsx, globals.css)
public/    assets estáticos
specs/     specs de Spec Driven Design, una por feature (a crear)
```

## Convenciones de código

- **Idioma**: identificadores y nombres de archivo en inglés; textos visibles de la UI en español; documentación y specs en español.

## Convenciones de Git

- **Rama principal**: `main`
- **Trabajo**: una rama por feature, integrada por MR hacia `main`
- **Commits**: convencionales (`feat:`, `fix:`, `docs:`, `chore:` …)

## Qué NO hacer

- No agregar dependencias nuevas sin preguntar antes.
- No editar `AGENTS.md` (ver arriba).

## Pendientes de documentar

- Persistencia, autenticación y framework de tests: aún no decididos.
- `app/layout.tsx` conserva `lang="en"` y la metadata del scaffold.
