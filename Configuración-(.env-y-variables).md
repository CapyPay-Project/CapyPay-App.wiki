## Archivos
- `.env` (local): **NO** se commitea
- `.env.*` (opcional): por entorno (ej. `.env.production`) si el equipo lo necesita

## Variables

### `PUBLIC_API_URL` (requerida)
**Descripción:** URL base del backend consumido por el frontend.

**Ejemplos:**
- Desarrollo:
  ```env
  PUBLIC_API_URL=http://localhost:3001
  ```
- Staging:
  ```env
  PUBLIC_API_URL=https://api-staging.tudominio.com
  ```
- Producción:
  ```env
  PUBLIC_API_URL=https://api.tudominio.com
  ```

## Reglas / buenas prácticas
- Nunca subir secretos reales al repositorio.
- Si se agrega una variable nueva:
  1) documentarla aquí
  2) (ideal) agregarla a `.env.example`
  3) actualizar la página de **Despliegue** si aplica