# TeamFlow — Gestión de Tareas, Incidencias, Subtareas y Equipo (Fase 1)

Aplicación web estática (*zero-build*, HTML5 + CSS Vanilla + ES Modules) con **selector de 4 temas visuales** (`Esmeralda Nórdica`, `Pizarra Suave`, `Arena Editorial` y `Obsidiana`), panel de navegación lateral izquierdo, dashboard analítico con gráfica de líneas por fases, fichas ampliadas por miembro del equipo con **subtareas derivadas** y persistencia asíncrona desacoplada lista para migrar a base de datos en la nube.

## Estructura del proyecto

```text
gestor-tareas/
├── index.html   # Shell con sidebar izquierdo, selector de temas, Resumen, Tablero, ficha 2x y subtareas
├── styles.css   # Sistema de diseño multi-tema por variables CSS (4 paletas claras, media y oscura)
├── storage.js   # Capa de persistencia desacoplada (Repository Pattern asíncrono con subtareas, fases y tema)
├── app.js       # Controlador UI (dashboard analítico, gráfica SVG, selector de temas, Kanban/Lista y fichas)
└── README.md    # Documentación de arquitectura y migración a Fase 2
```

## Funcionalidades principales

- **Selector de 4 temas visuales personalizable por usuario**:
  - Disponible en 1 clic desde el **panel lateral izquierdo** y con tarjetas descriptivas en **Configuración** (guardado automáticamente en `settings.theme` vía `storage.js`).
  - Paletas incluidas: **Esmeralda Nórdica** (claro limpio), **Pizarra Suave** (tono medio descansado), **Arena Editorial** (claro cálido) y **Obsidiana** (oscuro original), con adaptación automática de contraste en avatares, badges y gráfica SVG.
- **Panel inicial `Resumen` (estadísticas agregadas y evolución por fases)**:
  - **4 tarjetas KPI en tiempo real**: Total de registros (desglose tareas/incidencias), Incidencias críticas abiertas y registros vencidos, En progreso / En revisión (WIP activo), y Tasa de resolución % con progreso de subtareas.
  - **Barra de acciones rápidas**: `+ Nueva tarea`, `+ Nueva incidencia`, `Abrir tablero Kanban →`, `Ver fichas del equipo →` y `Colaboradores`, junto a los controles de cabecera (`Importar JSON`, `Exportar JSON` y `+ Nuevo registro`).
  - **Gráfica de líneas interactiva (`Evolución por fases`)**: curva diaria en SVG para `Pendiente`, `En progreso`, `En revisión` y `Resuelto`, con selector por tipo (`Todos` / `Tareas` / `Incidencias`), ventana temporal (`7D` / `14D` / `30D`), leyenda clicable para activar/ocultar fases y tooltip dinámico al pasar el cursor.
  - **Desglose operativo inferior**: distribución por fase, botones de prioridad clicables que abren el tablero prefiltrado, listado de atención prioritaria y carga activa por miembro.
- **Panel lateral izquierdo**: acceso rápido a **Resumen**, **Tablero**, **Tareas**, **Incidencias**, **Equipo**, **Colaboradores**, **Entidades** y **Configuración**.
- **Catálogo de Entidades delegantes (`Entidades`) y vinculación en Tareas**:
  - Precarga las **316 entidades** de `ENTIDADES.xlsx` (`Código`, `Nombre`, clasificación automática en *Ayuntamientos*, *E.L.M.*, *Mancomunidades*, *Comunidades de Regantes* y *Organismos/Administraciones*, estado activa/no usar y notas) con buscador instantáneo sin distinción de tildes, filtros por categoría, CRUD completo y accesos directos `+ Tarea` y `Ver tareas`.
  - En el formulario de **Tareas e Incidencias** (`#itemModal`) incorpora un **selector buscable por código o nombre** para vincular la entidad relacionada (sin vinculación en subtareas), mostrando la etiqueta de entidad en tarjetas Kanban, tabla Lista y ficha individual, además de un filtro dedicado por entidad en la barra superior.
- **Organigrama del Servicio y Clasificación en la Ficha Individual**:
  - Estructura orgánica completa modelada en `storage.js`: **Jefe de Servicio** → **3 Jefes de Sección** (**Gestión Tributaria**, **Inspección** y **Catastro**) → **5 Jefaturas de Negociado** (*Tributos*, *Tasas Medioambientales*, *Inspección*, *Procedimientos* e *Inmuebles*) + **Personal Administrativo** con modalidad *Titular*, *Itinerante* o *Colaboración entre secciones*.
  - **Organigrama interactivo** y filtros por Sección, Puesto y Modalidad en `Equipo`, con tarjetas-resumen limpias de 2 columnas centradas en métricas y tareas asignadas (sin subtareas ni clasificación orgánica repetida).
  - **Clasificación orgánica completa** editable en el **modal de perfil 2× ancho (`940px`)** a dos columnas y visible de forma concisa en el encabezado de la **Ficha individual del trabajador** (`#memberDetailModal`, `1380px × 90vh`) para maximizar el espacio de trabajo sobre las tareas.
- **Ficha individual optimizada para trabajar con tareas (`Lista` y `Kanban`)**:
  - Ficha individual (`hasta 1380px × 90vh`) con puesto y chips de contacto (**correo electrónico**, **teléfono** y **extensión**) en el encabezado, 5 métricas en tiempo real y selector de vista **Lista / Kanban** (4 columnas con *Drag & Drop* y selector rápido de estado).
  - Muestra **únicamente tareas** (sin árbol de subtareas desplegado); al pulsar en el título o en `Abrir tarea y subtareas →` se accede al modal ampliado de la tarea (`1140px`) y a su editor dedicado de subtareas (`920px`).
- **Subtareas derivadas y documentación adjunta en tareas e incidencias**:
  - Editor completo de subtareas (título, comentario, estado propio y fecha límite ISO) en la columna derecha del modal **Crear / Editar registro** (`1380px`) y ventana dedicada de edición de subtarea (`920px`).
  - **Documentación adjunta (`PDF`, `XLSX/XLS`, `DOCX/DOC`, `TXT`, `CSV`, imágenes, `ZIP`… hasta 20 MB/archivo)**: zona de carga por clic o arrastrar y soltar en `#itemModal`, lista de archivos con badges de extensión, descarga individual, indicador `📎 N` en tarjetas Kanban, Lista y Ficha individual, y **visor integrado (`#docPreviewModal`)** para `PDF`, texto (`TXT/CSV/JSON`) e imágenes (con tarjeta de descarga directa para formatos Office).
  - **Arquitectura preparada para Fase 2 (Base de Datos + SharePoint/Cloud Storage)**: en `item.attachments` solo se guardan metadatos ligeros (`id`, `name`, `mimeType`, `size`, `extension`, `uploadedAt`, `storageProvider`, `storageKey`), mientras que los archivos binarios se gestionan de forma asíncrona en `IndexedDB` (`teamflow_blobs_v1`) a través de `storage.js`, permitiendo sustituir el adaptador por SharePoint/Azure Blob/S3 sin modificar `app.js`.
- **Descarga / copia de aplicación HTML autocontenida y reinicio limpio (`Configuración`)**:
  - Botón **↓ Descargar / copiar aplicación HTML** en **Configuración** que abre un modal dedicado con **Guardar archivo HTML…** (`window.showSaveFilePicker` con selector de carpeta + fallback de descarga directa), **Copiar código HTML** al portapapeles y visor del código fuente completo con snapshot embebido.
  - Botón **Borrar datos (empezar de cero)** (`storage.clearAllData()`) para vaciar tareas, incidencias, subtareas, adjuntos binarios y fichas de ejemplo manteniendo el catálogo de **Entidades**, el tema y el nombre del espacio, listo incluso para exportar una aplicación HTML completamente limpia.
- **Persistencia desacoplada (`storage.js`)**:
  - Registros (con historial automático `statusHistory`, `entityCode`/`entityName` y metadatos `attachments`): `getAll()`, `create(data)`, `update(id, patch)`, `delete(id)`
  - Subtareas: `addSubtask(itemId, data)`, `updateSubtask(itemId, subtaskId, patch)`, `toggleSubtask(itemId, subtaskId)`, `deleteSubtask(itemId, subtaskId)`
  - Binarios de documentación adjunta (IndexedDB en Fase 1 → SharePoint / Cloud Storage en Fase 2): `saveAttachmentBlob(storageKey, file)`, `getAttachmentBlob(storageKey)`, `deleteAttachmentBlob(storageKey)`
  - Equipo, puestos y colaboradores (con `employeeCode` de 7 caracteres): `getTeamProfiles()`, `saveTeamProfile(profile)`, `deleteTeamProfile(id)`, `getTeamMembers()`, `addTeamMember(name)`, `removeTeamMember(name)`
  - Entidades delegantes: `getEntities()`, `saveEntity(entity)`, `deleteEntity(idOrCode)`, `resetEntitiesCatalog()`
  - Configuración y portabilidad (esquema v9): `getSettings()`, `saveSettings(patch)`, `exportSnapshot()`, `importSnapshot(json)`, `clearAllData()`, `resetDemoData()`
