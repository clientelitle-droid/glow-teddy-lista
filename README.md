# Glow Teddy Editor 🧸

Editor web progresivo (PWA) para importar, ordenar, depurar y exportar listas M3U.

## Estado
Primera versión funcional de la interfaz y edición local. Importación desde archivo, importación URL sujeta a CORS, búsqueda, filtros, edición, eliminación, deduplicación exacta, guardado local y exportación M3U.

## Publicación en GitHub Pages
El workflow de GitHub Actions publica el contenido estático de este repositorio. En GitHub, revisa Settings → Pages y selecciona GitHub Actions como origen si Pages no queda habilitado automáticamente.

## Límites importantes
- Los filtros de contenido adulto e inglés son heurísticos; revisa manualmente antes de exportar.
- La app no comprueba todavía si los streams funcionan ni mide su calidad real.
- No publica automáticamente listas de terceros. Redistribuye únicamente canales y enlaces para los que tengas autorización.
- Los datos de trabajo se guardan en el almacenamiento local del navegador de este dispositivo.
