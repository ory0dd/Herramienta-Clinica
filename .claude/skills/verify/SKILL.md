---
name: verify
description: Probar la plantilla aniima (compilación, servidor y permisos de la base) antes de decir que un cambio está listo. Para quien mantiene la plantilla.
---

# Verificar aniima
1. `npm ci && npx vite build`.
2. `PORT=3999 node server.js`, abrir la página y `/api/ia/estado`. Luego pedir una dirección mal escrita (`/%`): debe responder 400 y **seguir vivo**.
3. Si tocaste una pantalla: captura a 375 y 1366 de ancho, y mírala.
4. Si tocaste `supabase/esquema.sql`: correrlo dos veces en un Postgres local y comprobar que un consultante no lee lo de otro y que alguien sin cuenta no lee nada.
5. `git status`: que no vaya `.env` ni un dato real. **Este repo es público.**
