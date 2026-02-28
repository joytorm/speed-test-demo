# CLAUDE.md — Speed Test Demo

## Sobre el proyecto
Web de test de velocidad de internet. Mide velocidad de descarga, subida y latencia (ping).
Stack: Next.js 16 (App Router), TypeScript, Tailwind CSS 4.

## Reglas
- Todo en español (UI labels, comments cuando sea necesario)
- Componentes en `src/components/`
- Lógica de tests en `src/lib/`
- Páginas en `src/app/`
- Usar Tailwind utilities, no CSS modules
- Mobile-first, responsive
- Sin dependencias externas innecesarias — vanilla JS para la lógica de speed test
- Los tests de velocidad se miden descargando/subiendo blobs contra un endpoint o CDN

## Stack
- Next.js 16 App Router
- TypeScript
- Tailwind CSS 4
- No ORM, no DB (todo client-side, localStorage para historial)
