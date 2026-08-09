# Cartera — Gestión de préstamos personales

App para gestionar clientes, préstamos, cobranza semanal, billeteras multimoneda,
ingresos/egresos y estadísticas.

Los datos se guardan en el **localStorage del navegador**: quedan solo en el
dispositivo/navegador donde se use la app (no hay backend ni base de datos
compartida). Si borras los datos del sitio o cambias de navegador, se vuelve a
generar la demo con datos de ejemplo.

## Probar en tu computadora

```bash
npm install
npm run dev
```

Abre la URL que te muestre la terminal (normalmente http://localhost:5173).

## Desplegar en Netlify

**Opción rápida (arrastrar y soltar), sin usar terminal:**

1. En tu computadora, dentro de esta carpeta, corre:
   ```bash
   npm install
   npm run build
   ```
   Esto genera una carpeta `dist/`.
2. Entra a [app.netlify.com/drop](https://app.netlify.com/drop) y arrastra la
   carpeta `dist/` completa. Netlify te da una URL en segundos.

**Opción con repositorio (recomendada para seguir iterando):**

1. Sube esta carpeta a un repositorio de GitHub/GitLab.
2. En Netlify: "Add new site" → "Import an existing project" → conecta el
   repositorio.
3. Build command: `npm run build` — Publish directory: `dist`
   (ya viene configurado en `netlify.toml`, Netlify lo detecta solo).
4. Deploy. Cada vez que subas cambios al repositorio, Netlify vuelve a
   desplegar automáticamente.

## Estructura

- `src/App.jsx` — toda la aplicación (vistas, lógica de negocio, estilos).
- `src/main.jsx` — punto de entrada de React.
- `src/index.css` — reseteo mínimo (el resto de los estilos vive dentro de
  `App.jsx`, inyectados como CSS-in-JS).

## Próximos pasos posibles

- Login/autenticación real y datos compartidos entre dispositivos requieren un
  backend con base de datos (por ejemplo Supabase, Firebase, o un servidor
  propio) — el localStorage actual es solo local a cada navegador.
