# mis-notas

Aplicación web ligera, *local-first* y configurada como **PWA (Progressive Web App)** para gestionar notas en equipo o en el móvil sin depender de bases de datos externas ni Android Studio.

## Características

* **CRUD completo de notas:** crear, leer, editar y borrar notas con guardado automático en `localStorage` (sobrevive a cierres y reinicios del equipo).
* **Editor con formato enriquecido:** barra de formato para **negrita**, **cursiva**, **subrayado** y **tamaño de texto** (con sanitización básica al guardar e importar).
* **Categorías personalizables con color:** añade, renombra, cambia el color o elimina categorías (por defecto: *Antropología*, *Linux* y *Ciberseguridad*).
* **Tipos de notas:** Puedes crear notas con texto normal o notas del tipo lista, muy útil para listas de la compra, TODO's, etc. 
* **Fijar notas (`pinned`):** las notas fijadas se mantienen arriba del todo y el contador muestra cuántas hay fijadas.
* **Redimensión vertical:** arrastra desde la esquina inferior derecha de cada nota para ajustar su alto (se guarda en `localStorage` y en el JSON).
* **Estética *post-it* y cuadrícula adaptable:** tarjetas amarillas con borde por categoría, *scrollbar* amarilla interna, cuadrícula de 4 columnas en escritorio y cierre de modales al pulsar fuera.
* **Búsqueda, filtros y orden:** filtra por texto (título, contenido o autor), categoría y orden de creación/modificación.
* **Atajo de teclado:** pulsa `+` (fuera de campos de texto) para abrir una nueva nota.
* **Exportar / Importar JSON:** respaldo completo en formato `{ app: "misNotas", version: 3, categories, notes }` (compatible con exportaciones anteriores en array).
* **PWA para Android:** instalable desde Chrome con icono propio y caché *offline* mediante Service Worker.

## Estructura del proyecto

```text
.
├── index.html          # Aplicación completa (HTML, CSS y JS)
├── manifest.json       # Metadatos e iconos de la PWA
├── service-worker.js   # Caché básica para uso sin conexión
├── icon-192.png        # Icono PWA (192x192)
├── icon-512.png        # Icono PWA (512x512)
└── README.md
```

## Despliegue en GitHub Pages

1. Sube todos los archivos anteriores a la rama `main` (en la raíz del repositorio).
2. Ve a **Settings → Pages**.
3. En **Build and deployment → Branch**, selecciona `main` y `/ (root)`, y guarda.
4. Espera a que termine el despliegue y abre `https://jvilla86.github.io/mis-notas/`.

## Instalar en Android

1. Abre la URL HTTPS en **Chrome**.
2. Pulsa el menú `⋮` → **Instalar aplicación** o **Añadir a pantalla de inicio**.
3. Se creará el acceso directo **misNotas** para abrirla a pantalla completa.

## Notas sobre datos y actualizaciones

* **Almacenamiento independiente por dispositivo/origen:** las notas de `localStorage` no se sincronizan automáticamente entre el PC y el móvil ni entre distintos dominios. Usa **Exportar JSON** e **Importar JSON** para mover copias (incluyendo categorías).
* **Caché del Service Worker:** al modificar `index.html` o `manifest.json`, incrementa `CACHE_NAME` en `service-worker.js` para forzar la actualización en los dispositivos.

## Privacidad y seguridad
* Al estar guardadas en el almacenamiento de tu dispositivo, tus notas son solo tuyas. Puedes descargar un backup de las mismas cuando quieras y las tendrás en formato JSON para no perderlas nunca, aunque desinstales la app. También es útil para crear copias de seguridad o para usar tus notas en distintos dispotivos.
* Puedes usar la app en modo local, descargando el index.html y abriéndolo con cualquier navegador sin necesidad de conexión a la red.

## Créditos

Creado por **José Villa** con apoyo de **Gemini**.
