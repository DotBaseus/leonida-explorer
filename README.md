# Leonida Explorer · Guía de partida

PWA estática en español, preparada para GitHub Pages. Revisión: 9 de diciembre de 2026.

## Contenido y límites

Las ocho secciones son Mapa, Vehículos, Botines, Equipamiento, Desbloqueos, Rutas, Perdibles y Mi partida. El catálogo conserva las 21 fichas originales, sus descripciones, instrucciones, prioridades y búsquedas de videoguías. Los enlaces originales a YouTube son búsquedas, no vídeos concretos verificados.

Esta edición recupera el catálogo original completo, pero **no es una guía exhaustiva ni íntegramente verificada del juego**. Las fichas distinguen Reportado, Discrepancia y Pendiente. Reportado significa que existe una fuente publicada; no significa prueba personal en PS5. Los capítulos heredados se identifican como originales y pueden requerir corrección. La lista de perdibles tampoco es exhaustiva.

El mapa utiliza el póster de Rockstar con zoom, arrastre y referencias regionales seleccionables. Los botones abren las fichas de cada región; **no representan posiciones exactas de objetos**. No hay coordenadas de hallazgos verificadas ni fotografías verificadas de variantes. Los módulos quedan preparados sin imágenes o marcadores ficticios. Las rutas son listas de paradas editables, sin navegación GPS ni cálculo de distancias.

Configuración inicial: PS5, hasta capítulo 1, spoilers permitidos. Los vehículos exclusivos y botines tienen prioridad editorial. Cambia a Todos / sin confirmar para consultar fichas de capítulos posteriores o desconocidos.

## Pictogramas y filtros del mapa

🏎️ vehículos, 💰 botines, 💎 alto valor, 🔐 cajas fuertes, 🎒 equipo, 🏠 garajes/refugios, ⚠️ perdibles, 📍 tu posición manual, ✓ completado. Las categorías sin fichas documentadas permanecen vacías.

En una ficha, pulsa Situar mi hallazgo en el mapa y selecciona el punto que hayas observado al jugar. Se guarda como ubicación personal con borde discontinuo; no se convierte en ubicación verificada. Puedes moverlo o quitarlo. Al pulsar su pictograma se abre su ficha. Tu posición se indica manualmente con 📍; no utiliza GPS. También puedes desplazar el mapa con flechas y pulsar Enter para colocar el punto en el centro.

Los filtros Superior a $5.000 y Superior a $10.000 son estrictos, se aplican solo a botines de valor reportado y excluyen valores desconocidos y venta de vehículos. El centro de investigación incluye un valor nominal de billetes marcados; su ficha separa ese importe del efectivo. No es una promesa de ingreso neto. Las posiciones personales se incluyen en la exportación JSON.

## Durante la partida

1. Selecciona una región o busca un nombre, lugar o código.
2. Abre la ficha y revisa su estado de verificación y requisitos.
3. Marca Conseguido, escribe notas y añade ingresos reales. Se guardan en este navegador.
4. Añade fichas a Mi ruta y ordena las paradas con Subir.
5. En Mi partida, exporta una copia JSON. Importar fusiona hallazgos y rutas; ante notas o ingresos duplicados conserva los locales.

Los ingresos acumulados suman únicamente lo anotado en hallazgos conseguidos; no representan el saldo del juego. El progreso no se sincroniza con PS5 ni entre dispositivos. Borrar los datos del navegador elimina el guardado: exporta antes. El progreso de la primera PWA se conserva como copia anterior; identificadores distintos no se convierten en equivalencias inventadas.

## Publicar en GitHub Pages

1. Descomprime el ZIP y sube los archivos interiores a la raíz de `DotBaseus/leonida-explorer`, sustituyendo los del mismo nombre.
2. En Settings → Pages, selecciona Deploy from a branch, rama main y carpeta /(root).
3. Espera al despliegue de Pages en Actions.
4. Abre https://dotbaseus.github.io/leonida-explorer/ y comprueba las ocho pestañas.

No necesita compilación, claves ni servidor de aplicación. Los archivos usan rutas relativas para funcionar dentro de /leonida-explorer/.

## Instalación y actualizaciones

Abre la web con conexión y espera a Modo sin conexión preparado. Usa Instalar aplicación o Añadir a pantalla de inicio en un navegador compatible. Las fuentes y videoguías externas requieren conexión.

Después de una actualización, abre la web con conexión, cierra todas sus pestañas y ventanas instaladas y vuelve a abrirla. Esto permite activar la caché nueva sin interrumpir una sesión. El guardado local se conserva. Al modificar archivos aumenta la versión CACHE en sw.js.

## Fuentes

- Lanzamiento y plataformas: https://www.rockstargames.com/VI/out-now
- Póster oficial: https://www.rockstargames.com/VI/media/artwork-wallpapers
- Localizaciones reportadas: https://teamup.pro/g/gta6/locations
- Recopilación de vehículos: https://gta6.oana-art.com/vehicles.html
- Lista de Randy: https://www.powerpyx.com/gta-6-randys-wish-list-car-locations-walkthrough/
- Vehículos raros: https://allgtaworld.com/guides/gta-6-rare-cars

Cada ficha incluye su fuente cuando existe y conserva por separado el contenido original pendiente. Rockstar anuncia disponibilidad desde el 19 de noviembre de 2026 para PS5 y Xbox Series X|S; consultado el 9 de diciembre de 2026.

## Archivos

index.html, guide.css, guide.js y guide.json forman la aplicación actual. manifest.webmanifest y sw.js aportan instalación y caché sin conexión. mapa-oficial.jpg e iconos son recursos locales. app.js, style.css y data.json son archivos de la edición anterior conservados por compatibilidad documental; no se cargan en esta versión.

Guía independiente y no afiliada. Cartografía y marcas pertenecen a Rockstar Games y sus titulares; el póster mantiene su atribución. No se concede una licencia nueva sobre recursos de terceros.
