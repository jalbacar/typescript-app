# Node.js + TypeScript + Express Starter

Servidor web minimalista con Node.js, TypeScript y Express, listo para desarrollo con recarga automática, compilación a producción, y calidad de código con ESLint + Prettier.

## Requisitos
- Node.js >= 18 (recomendado 18, 20 o 22)
- npm >= 8

## Estructura del proyecto
```
.
├─ src/
│  └─ server.ts            # Punto de entrada del servidor Express
├─ dist/                   # Salida compilada (se genera tras `npm run build`)
├─ .env.example            # Plantilla de variables de entorno
├─ .eslintrc.json          # Configuración de ESLint
├─ .eslintignore           # Ignorados para ESLint
├─ .prettierrc.json        # Configuración de Prettier
├─ .prettierignore         # Ignorados para Prettier
├─ tsconfig.json           # Configuración de TypeScript
├─ package.json            # Scripts y dependencias
└─ README.md
```

## Instalación
```bash
npm install
```

## Configuración de variables de entorno
Copia la plantilla y ajusta los valores según necesites:
```bash
# Windows (PowerShell)
copy .env.example .env
# macOS/Linux
cp .env.example .env
```
Variables principales:
- `PORT`: Puerto donde correrá el servidor (por defecto `3000`).
- `NODE_ENV`: `development` | `production`.

## Scripts disponibles
- `npm run dev`: Inicia el servidor en modo desarrollo con recarga automática (ts-node-dev).
- `npm run build`: Compila TypeScript a JavaScript en `dist/` (tsc).
- `npm start`: Ejecuta el build compilado desde `dist/server.js`.
- `npm run lint`: Analiza el código con ESLint.
- `npm run lint:fix`: Aplica correcciones automáticas de ESLint.
- `npm run format`: Formatea el proyecto con Prettier.
- `npm run format:check`: Verifica que el formateo cumple con Prettier.

## Desarrollo
```bash
npm run dev
```
El servidor arrancará (por defecto) en:
```
http://localhost:3000
```

## Compilación y ejecución en producción
```bash
npm run build
npm start
```
Asegúrate de haber generado `dist/` con `npm run build` antes de ejecutar `npm start`.

## Endpoint de prueba
- GET `/`

Ejemplo con curl:
```bash
curl http://localhost:3000/
# { "message": "¡Bienvenido a la API de Node.js con TypeScript y Express!" }
```

## Calidad de código
- ESLint: configurado con `@typescript-eslint` y `plugin:prettier/recommended`.
- Prettier: reglas de estilo (comillas simples, punto y coma, ancho de línea 100, etc.).

Ejecutar linter y formateador:
```bash
npm run lint
npm run lint:fix
npm run format
npm run format:check
```

## Archivos de configuración relevantes
- `tsconfig.json`: salida en `dist/`, `rootDir` en `src/`, `strict` activado, `esModuleInterop` y `sourceMap` activados.
- `.eslintrc.json`: reglas recomendadas de TypeScript y Prettier; ignora `dist/` y `node_modules/`.
- `.prettierrc.json`: preferencia de estilo consistente en todo el repo.

## Notas y resolución de problemas
- Error: "Cannot find module '.../dist/server.js'" al ejecutar `npm start`.
  - Solución: ejecuta primero `npm run build` para generar `dist/`.

- Advertencia de ESLint sobre versión de TypeScript (si ves algo como "SUPPORTED TYPESCRIPT VERSIONS ... YOUR TYPESCRIPT VERSION: 5.x"):
  - Opción A (rápida): continuar; es solo una advertencia y normalmente todo funciona.
  - Opción B (alinear versiones): fija TypeScript a una versión soportada por `@typescript-eslint` (p. ej. 5.3.x) o actualiza las versiones de `@typescript-eslint/*` cuando haya soporte para tu TS actual.
  - Para fijar TS a 5.3.x: `npm install -D typescript@~5.3.3`

- Regla `@typescript-eslint/no-unused-vars`:
  - Si defines middlewares con la firma `(err, req, res, next)` y no usas `next`, ESLint marcará variable no usada. Puedes:
    - Usar `_next` como nombre, o
    - Desactivar la regla para esa línea con `// eslint-disable-next-line @typescript-eslint/no-unused-vars`.

## Mejoras opcionales
- Script `clean` y limpieza previa al build:
  - Añadir `"clean": "rimraf dist"` y cambiar `build` a `"npm run clean && tsc"`.
- Hooks de pre-commit con Husky + lint-staged para ejecutar `eslint`/`prettier` automáticamente.
  - Puedo configurarlo si lo deseas.

## Licencia
MIT
