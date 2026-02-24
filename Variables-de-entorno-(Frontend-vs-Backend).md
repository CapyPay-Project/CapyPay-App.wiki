## Frontend (CapyPay-App)
El frontend (Astro) usa variables accesibles desde el código como:

- `import.meta.env.PUBLIC_API_URL`

Archivo típico local:
- `.env` (no se commitea)

Ejemplo:
```env
PUBLIC_API_URL=http://localhost:3000
```

> En Astro, las variables con prefijo `PUBLIC_` se exponen al navegador.

## Backend (repo backend)
El backend usa variables vía `process.env.*` (Node).

Ejemplo:
```env
PORT=3000
SUPABASE_URL=...
SUPABASE_KEY=...
```

## Reglas
- Secretos privados (p.ej. service role keys) **solo backend**.
- El frontend solo debe exponer lo estrictamente necesario (idealmente solo URLs y flags públicos).