# GymControl

Demo frontend para administrar un gimnasio pequeño. Funciona sin backend y guarda cambios en `localStorage` del navegador.

## Ejecutar localmente

```bash
npm install
npm run dev
```

Para validar la compilación de producción:

```bash
npm run build
```

## Publicar en Vercel

1. Sube esta carpeta a un repositorio de GitHub (o impórtala directamente en Vercel).
2. En Vercel selecciona el repositorio. Detectará Vite automáticamente.
3. Usa `npm run build` como comando de build y `dist` como directorio de salida.
4. No necesitas variables de entorno ni base de datos para esta demo.

La información es ficticia y queda guardada únicamente en el navegador de cada persona que visite la demo.
