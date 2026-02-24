## Stack
- Astro + Tailwind (via `@tailwindcss/vite`)
- Node.js (ESM: `"type": "module"`)
- Estado global: `nanostores`
- Paquetes: **npm**

## Requisitos
- Node.js **18+** recomendado
- npm (incluido con Node)

## Instalación

### macOS/Linux
```bash
git clone <URL_DEL_REPO>
cd CapyPay-App
npm install
```

### Windows (PowerShell)
```powershell
git clone <URL_DEL_REPO>
cd CapyPay-App
npm install
```

## Variables de entorno (Frontend)
Este frontend usa variables desde el código con `import.meta.env.*`.

Variable principal:
- `PUBLIC_API_URL` = URL base del backend (ej: `http://localhost:3000/api`)

### Crear `.env`

#### macOS/Linux
```bash
# crea el archivo si no existe
touch .env
```

#### Windows (PowerShell)
```powershell
# crea el archivo si no existe
New-Item -Path .env -ItemType File -Force
```

Ejemplo mínimo de `.env`:
```env
PUBLIC_API_URL=http://localhost:3000/api
```

> En Astro, las variables con prefijo `PUBLIC_...` se exponen al navegador.

## Desarrollo

### macOS/Linux
```bash
npm run dev
```

### Windows (PowerShell)
```powershell
npm run dev
```

Astro normalmente levanta en:
- http://localhost:4321

## Build

### macOS/Linux
```bash
npm run build
```

### Windows (PowerShell)
```powershell
npm run build
```

## Preview

### macOS/Linux
```bash
npm run preview
```

### Windows (PowerShell)
```powershell
npm run preview
```