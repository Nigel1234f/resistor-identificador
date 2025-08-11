# Resistor Identificador

Página web que usa la cámara y OpenCV.js para detectar bandas de color en resistencias y calcular su valor.

## Archivos
- `index.html` - aplicación principal (HTML + CSS + JS).
- `manifest.json` - manifiesto PWA.
- `sw.js` - service worker simple para cache (opcional).
- `README.md` - este archivo.

## Cómo publicar en GitHub Pages (pasos rápidos)
1. Entra a tu repo en GitHub.
2. Sube los archivos del ZIP a la raíz del repositorio.
3. Ve a *Settings → Pages* y elige la rama `main` y la carpeta `/ (root)`.
4. Guarda y en pocos minutos tu sitio debería estar en:
   `https://TU_USUARIO.github.io/NOMBRE_DEL_REPO/index.html`

## Notas
- Para que la cámara funcione en móviles, abre la URL por HTTPS (GitHub Pages ya lo hace).
- Si OpenCV falla a cargar por CDN, puedes descargar `opencv.js` y subirlo al repo, o usar otra CDN.
- Si deseas que yo suba los archivos directamente al repo (requiere que me des permisos o que me invites como colaborador), dime y te explico cómo dar acceso seguro.
