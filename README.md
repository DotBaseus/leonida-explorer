# Leonida Explorer

PWA estática en español para GitHub Pages. Sin instalación de dependencias ni compilación.

## Publicación

1. Descomprime el ZIP y abre la carpeta `leonida-explorer`.
2. En https://github.com/DotBaseus/leonida-explorer usa **Add file → Upload files**. Sube el contenido de la carpeta a la raíz de `main` (no el ZIP ni una carpeta contenedora). Conserva `.nojekyll` si usas Git; no es imprescindible para estos archivos si la carga web lo oculta.
3. Guarda los cambios. En **Settings → Pages → Build and deployment**, elige **Deploy from a branch**, **main**, **/(root)** y **Save**.
4. Espera al despliegue correcto en Actions. Abre https://dotbaseus.github.io/leonida-explorer/ .
5. En iPhone, abre en Safari → Compartir → Añadir a pantalla de inicio. Deja terminar la primera carga y comprueba el mensaje «App y mapa preparados para uso sin conexión».

Documentación: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Incluye

- Mapa oficial de Rockstar (2805 × 3840) con zoom, arrastre, pellizco y teclado (+, −, flechas, 0). Sin puntos de hallazgos ficticios.
- Cinco fichas editoriales de vehículos/botines con enlaces, requisitos y límites de verificación. Filtro inicial: capítulo 1. Los capítulos 2 y desconocidos quedan excluidos de ese filtro.
- Perfil PS5: confirma plataforma del juego, no pruebas independientes de cada hallazgo en PS5.
- Progreso de fichas y notas personales en localStorage. Exportación JSON con alternativa de texto seleccionable e importación combinada, validada y limitada a 3 MB.
- Caché sin conexión de la aplicación, datos y mapa. Los sitios externos necesitan internet.

## Fuentes y certeza

Consultadas el **6 de diciembre de 2026**. Rockstar confirma lanzamiento el 19/11/2026 en PS5 y Xbox Series X|S: https://www.rockstargames.com/VI/out-now .

Mapa descargado desde el cuadro «Mapa de Leónida y póster del arte de la portada» de https://www.rockstargames.com/VI/media/artwork-wallpapers . Imagen original: https://www.rockstargames.com/VI/_next/static/media/Leonida_Map_Poster.08ir77j-.26ny.jpg?akim=1&imdensity=1&imwidth=3840 . © Rockstar Games. No se concede una licencia sobre sus materiales por incluirlos en este proyecto; se mantiene su atribución y enlace oficial.

Las fichas resumen https://allgtaworld.com/guides/gta-6-rare-cars y https://allgtaworld.com/guides/gta-6-kenton-treasure . Son fuentes secundarias con informes de terceros, no hallazgos comprobados personalmente. No se reutiliza ninguna ubicación de la conversación anterior. No hay coordenadas de botines/vehículos verificadas incorporadas. El mapa externo https://gtaaddict.com/gta-6/map/ es un recurso comunitario independiente.

`data.json` conserva fuentes, fecha, condiciones y `position: null`. No rellenes posiciones a partir de nombres de zonas. Para añadir marcadores en el futuro se necesita evidencia puntual, versión del juego, plataforma, capítulo, permiso de uso de los datos y correspondencia con los píxeles de esta imagen. El contenedor `#markers` está preparado; el renderizado de puntos se deja deliberadamente sin activar hasta disponer de datos verificados.

## Datos personales y copias

No hay cuentas, analítica, servicios remotos de guardado ni conexión a PS5. El navegador puede borrar localStorage/caché. Exporta periódicamente. La importación añade completados y combina notas por ID; ante un ID repetido conserva la nota local. El porcentaje mide las cinco fichas, no el 100% del juego. No se exportan preferencias visuales ni el mapa.

## Desarrollo y actualizaciones

Sirve esta carpeta por HTTP local para desarrollar (no abras index.html mediante file://). En producción se necesita HTTPS. Todos los recursos usan rutas relativas para funcionar bajo `/leonida-explorer/`.

Tras modificar archivos, aumenta el sufijo de `CACHE` en `sw.js`. El trabajador nuevo espera a que se cierren las pestañas anteriores; cierra la app y vuelve a abrirla para actualizar. La activación solo elimina cachés con prefijo `leonida-explorer-`, nunca las de otros proyectos.

Archivos: index.html, style.css, app.js, data.json, manifest.webmanifest, sw.js, mapa-oficial.jpg, icon.svg, icon-192.png, icon-512.png y .nojekyll.

Proyecto de fans independiente, sin afiliación a Rockstar Games ni Take-Two.
