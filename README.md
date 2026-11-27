# Luma — Guerreras del aprendizaje
Juego educativo estático móvil, sin dependencias ni backend. Fan project no oficial, ilustraciones vectoriales originales. No contiene música ni imágenes oficiales.

## Publicar en GitHub Pages
1. Crear repositorio público `luma-kpop` en GitHub.
2. Descomprimir el ZIP y subir los archivos **dentro** de la carpeta a la raíz del repositorio (index.html debe estar en la raíz).
3. Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
4. Abrir la URL que GitHub muestra, normalmente `https://TU-USUARIO.github.io/luma-kpop/`.
5. En Android: Chrome → menú → Instalar aplicación o Agregar a pantalla de inicio. En iOS: Safari → Compartir → Añadir a pantalla de inicio.

## Desarrollo local
`npx serve .` o `python -m http.server 8080` desde la carpeta. Abrir localhost. No hace falta compilar. Para publicar cambios al service worker, incrementar CACHE en sw.js.

## Funciones
Nueve mundos; retos aleatorios; lectura, sílabas, números hasta 100, sumas/restas hasta 5 o 10, orientación, inglés básico, lógica, dibujo y repaso. Voz mediante Web Speech API: depende del navegador y voces instaladas; puede necesitar internet. No evalúa pronunciación. Puntos por descubrir respuestas con o sin ayuda, más dos por terminar una misión; sin pérdidas, límite de tiempo o rachas obligatorias. Progreso y apodo opcional en localStorage; no sincroniza dispositivos. Modo offline tras primera carga exitosa; voz offline no garantizada. Panel familiar y exportación JSON. No recopila datos en servidor ni solicita permisos de micrófono.

Para uso público/comercial considera sustituir nombres de personajes de franquicias por personajes propios y revisar derechos.

## Versión 2
index.html incluye CSS y JS directamente para que funcione incluso al abrirlo sin servidor. style.css y app.js son copias editables: si los modificas, reemplaza sus bloques en index.html. Publica todos los archivos para habilitar PWA. Si hay una versión previa instalada, recarga el sitio después de publicar; el service worker usa caché v2.
