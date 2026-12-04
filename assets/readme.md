# Sitio web TTG — GitHub Pages

## Archivos
- `index.html`: sitio web completo.
- `logo-ttg.png`: logotipo corporativo que aparece en el sitio.
- `favicon-ttg.png` y `favicon-ttg-192.png`: icono de TTG para la pestaña del navegador y dispositivos.

## Publicar en GitHub Pages
1. Abre tu repositorio de GitHub.
2. Selecciona **Add file → Upload files**.
3. Arrastra los cuatro archivos de esta carpeta (no subas la carpeta como un archivo ZIP).
4. Si ya existe un `index.html`, acepta reemplazarlo.
5. Pulsa **Commit changes**.
6. Abre **Settings → Pages**.
7. En **Build and deployment**, selecciona **Deploy from a branch**.
8. Selecciona la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
9. Espera la publicación y abre la URL que GitHub Pages muestra en esa misma sección.

## Cómo agregar tu video al final del HTML

### Opción A — subir el MP4 al repositorio
1. Exporta tu video como MP4 (H.264 recomendado).
2. En GitHub, abre la raíz del repositorio y selecciona **Add file → Upload files**.
3. Sube el archivo con este nombre exacto: `video-ttg.mp4`.
4. Confirma con **Commit changes**.
5. El reproductor que está al final de la sección **Página 3: Video Corporativo** encontrará automáticamente `video-ttg.mp4`.

**Importante:** GitHub recomienda mantener los repositorios pequeños. Si el video es pesado, utiliza la opción B en vez de subirlo al repositorio.

### Opción B — YouTube (recomendado para videos grandes)
1. Sube el MP4 a tu canal de YouTube.
2. En la visibilidad, elige **No listado** si quieres compartirlo solo con quienes tengan el enlace.
3. Copia el enlace del video.
4. Abre el sitio publicado, entra en **Página 3: Video Corporativo** y baja hasta **Reproductor Integrado**.
5. Pega el enlace en el campo de video y pulsa **Cargar enlace**.
6. Para que quede publicado para todos permanentemente, pega ese mismo enlace en el HTML antes de subirlo o configura la URL por defecto indicada en el código (busca `input-video-url`). La carga desde el campo en la página es una vista previa y no modifica GitHub.

### Opción C — Google Drive
1. Sube el video a Drive.
2. Cambia el acceso general a **Cualquier persona con el enlace — Lector**.
3. Copia el enlace para compartir.
4. Pégalo en el campo del reproductor y pulsa **Cargar enlace**.
5. Para que sea permanente, conserva el enlace en el HTML y vuelve a subir `index.html`.

## Cómo se verá el favicon
El HTML ya referencia `favicon-ttg.png` y `favicon-ttg-192.png`. Mantén esos archivos en la misma carpeta raíz que `index.html`. Si el navegador sigue mostrando el icono anterior, realiza una recarga forzada o espera a que se actualice la caché.

## Personalizar contenido
El sitio presenta a TTG como una empresa ficticia de proyecto académico. Revisa los textos legales y los requisitos institucionales con las fuentes oficiales citadas antes de entregar, porque los trámites pueden variar según la actividad específica y la normativa vigente.
