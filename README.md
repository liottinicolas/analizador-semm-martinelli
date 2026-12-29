# Analizador de Convenios — SEMM y Martinelli

Aplicación web estática (100% en el navegador) para analizar reportes de **SEMM** y **Martinelli**, clasificar rutas en **Activas** vs. **Pasivas**, visualizar totales y proporciones, exportar resúmenes a Excel (`.csv`) y sincronizar la lista compartida de rutas pasivas directamente en GitHub.

- **Página publicada (GitHub Pages):** https://liottinicolas.github.io/analizador-semm-martinelli/
- **Repositorio:** https://github.com/liottinicolas/analizador-semm-martinelli

---

## 1. Arquitectura y privacidad

Esta aplicación **no utiliza un servidor propio ni una base de datos externa**. Todo corre en el navegador del usuario a partir de un único archivo `index.html` servido por GitHub Pages.

- **Qué NUNCA sale de tu PC:** los archivos de **SEMM** (`.rtf`/`.txt`) y **Martinelli** (`.txt`/`.csv`) se leen en memoria con `FileReader` dentro del navegador. Los reportes que subís y sus importes no se envían a GitHub ni a terceros.
- **Qué SÍ está en GitHub, a la vista de cualquiera:** la lista de rutas pasivas ([`rutas_pasivas.json`](./rutas_pasivas.json)) y el padrón ([`padron.json`](./padron.json)) con **ruta, nombre completo, cédula y si la persona es activa**.
- **Dónde se guarda el token de GitHub:** únicamente en el `localStorage` del navegador donde lo configurás. Nunca se incluye en el código fuente ni se sube al repositorio.

---

## 2. Estructura del repositorio

| Archivo | Función |
| :--- | :--- |
| `index.html` | Aplicación completa: interfaz (Tailwind CSS), parsers de SEMM y Martinelli, cálculos, exportación CSV y lógica de sincronización con GitHub / `localStorage` / JSON. |
| `rutas_pasivas.json` | Archivo fuente de verdad en la nube con las rutas pasivas compartidas (`version`, `updatedAt`, `rutasPasivas`). |
| `padron.json` | Padrón de socios que la página carga sola: ruta, nombres, apellidos y si figura en activos (con el período del archivo de activos) y cédula. |
| `README.md` | Documentación técnica y guía de uso del proyecto. |
| `.gitignore` | Ignora archivos temporales y las planillas/reportes con datos personales (`.xls`, `.xlsx`, `.rtf`). |

---

## 3. Funcionalidades de la aplicación

### Panel Compartido de Rutas Pasivas
- La lista de rutas pasivas es **compartida** entre las pestañas **SEMM** y **Martinelli**.
- **Regla de clasificación:** toda ruta que esté en la lista se considera **Pasiva**; cualquier otra ruta se considera **Activa**.
- **Edición rápida:**
  - Podés agregar una o varias rutas a la vez separadas por espacios, comas o punto y coma (ej. `494, 501 533`).
  - Podés quitar una ruta desde la `×` en su etiqueta.
  - Podés hacer clic directamente sobre la insignia **Activo / Pasivo** de cualquier fila en las tablas de SEMM o Martinelli para alternar su estado y recalcular ambas pestañas al instante.
- **Restaurar iniciales:** restablece la lista a las **65 rutas pasivas iniciales** definidas en `DEFAULT_PASSIVE_ROUTES` dentro de `index.html`.

### Pestaña SEMM — *Detalle Socios por Convenio*
- **Archivos soportados:** `.rtf` y `.txt` (decodificados en `windows-1252`, con parser RTF propio que convierte tildes, `Ñ`, saltos de línea y caracteres especiales).
- **TXT por ruta:** también acepta el `.txt` de 17 dígitos por línea: ruta (8), cantidad de personas (2) e importe en centésimos (7). Ej.: `00000492030284600` = ruta 492, 3 personas, $ 2.846,00. No trae nombres ni conceptos.
- **Datos detectados:** metadatos del encabezado (`Convenio`, `Emisión`) y bloques por socio (`Cuota`, `Odontología`, `As. Viaje`, `Varios`, `Área Protegida`, `Socio`, `Nombre`, `Apellido`, `Total`, `Ruta`, `Inicio`).
- **Indicadores y vistas:**
  - KPIs de **Total Socios**, **Rutas Distintas** y **Total General $** desglosados en Activos vs. Pasivos.
  - Barras de proporción por cantidad de socios y por monto total.
  - Sub-vista **Resumen por Ruta** (ordenable por cualquier columna y con botón **Ver socios** para abrir el modal con el detalle de esa ruta) y sub-vista **Detalle de Socios**.
  - Filtros por estado (`Todos`, `Solo Activos`, `Solo Pasivos`) y buscador por ruta, nombre, apellido o número de socio.
- **Exportación:** descarga `resumen_rutas_semm.csv` (UTF-8 con BOM, separador `;` y decimales con `,`, listo para abrir en Excel en español).

### Aviso de personas en otra ruta (SEMM)
- El padrón y los activos **se cargan solos** desde `padron.json`. Para probar con datos más nuevos, **Usar otro Excel** acepta estos archivos (`.xls`/`.xlsx`) y los usa solo en ese navegador; **Volver a los datos de la web** los descarta. Se cruzan por cédula, y el dígito verificador del padrón se recalcula porque en el Excel hay muchos en 0 de relleno:
  - **Padrón:** `CEDULA`, `PADRON` (es el número de ruta), `NOMBRE`, `SEGUNDO NOMBRE`, `PRIMER APELLIDO`, `SEGUNDO APELLIDO`.
  - **Activos** (concepto 1651): `COD`, `CEDULA` (sin dígito verificador), `NOMBRE`.
- Al subir el reporte SEMM se compara cada socio con el titular de su ruta. Si no es el titular y figura en el padrón con **otra ruta propia**, se informa con ambas rutas y sus estados, y se marca en las tablas de socios. Se puede exportar a CSV.
- La comparación es por nombre y apellido (el reporte SEMM no trae cédula), por eso los casos que coinciden solo en nombre y un apellido dicen **verificar**.
- Es un aviso: **no cambia los totales**. También lista las rutas que se cuentan como activas pero cuyo titular no figura en activos.
- Martinelli y el TXT de SEMM no traen nombres, así que ahí no se puede avisar por persona. Sí se muestra el titular de cada ruta y se puede buscar por su nombre o cédula. Debajo figura cuántos **familiares** hay (personas de la ruta menos el titular). En SEMM sale de la cantidad del archivo; en Martinelli es **estimado**: importe dividido la cuota por persona, que se toma como el importe más repetido si además es el menor.

### Pestaña Martinelli — *2 Columnas (RUTA / IMPORTE)*
- **Archivos soportados:** `.txt` y `.csv` (UTF-8) con líneas de formato `RUTA IMPORTE` (separadas por espacios, tabulación o `;`, aceptando `.` o `,` como separador decimal).
- **Agrupación automática:** si una ruta aparece en más de una línea del archivo, agrupa sus registros y suma los importes.
- **Indicadores y tabla:**
  - KPIs de **Rutas Distintas**, **Total General $** (con porcentajes Activos vs. Pasivos) y **Promedio por Ruta**.
  - Barra de proporción por importe y tabla ordenable por ruta o importe con fila de totales filtrados.
- **Exportación:** descarga `resumen_rutas_martinelli.csv` (UTF-8 con BOM, `;` y `,`).

> **Nota sobre carga de archivos:** actualmente cada pestaña procesa **un archivo por vez**; cargar un archivo nuevo reemplaza el que estaba en memoria (no acumula múltiples meses en simultáneo).

---

## 4. Qué se conecta (servicios externos y almacenamiento)

### Conexiones de red del navegador
1. **Tailwind CSS CDN** (`https://cdn.tailwindcss.com`): carga los estilos visuales de la interfaz.
2. **Google Fonts** (`https://fonts.googleapis.com` / `https://fonts.gstatic.com`): carga la tipografía `Inter`.
3. **SheetJS** (`https://cdn.sheetjs.com`): lector de Excel; se descarga solo al cargar el padrón o los activos, con verificación de integridad.
4. **GitHub REST API — Contents API** (`https://api.github.com/repos/{owner}/{repo}/contents/rutas_pasivas.json`):
   - Se usa para **leer** la última versión de `rutas_pasivas.json` sin retrasos de caché.
   - Se usa para **guardar** cambios en `rutas_pasivas.json` cuando el usuario presiona **Guardar en GitHub** (requiere token).
5. **Archivo estático en GitHub Pages** (`./rutas_pasivas.json`): se usa como respaldo de lectura si la API de GitHub no estuviera disponible (por ejemplo, por límite de tasa sin token).

> **Detección automática de repositorio:** cuando la página se abre desde `https://<usuario>.github.io/<repositorio>/`, detecta automáticamente `owner` y `repo` desde la URL. Si se abre localmente (`file://` o `localhost`), apunta por defecto a `liottinicolas/analizador-semm-martinelli` en la rama `main`.

### Almacenamiento local del navegador (`localStorage`)
La app utiliza 4 claves en `localStorage`:

| Clave | Contenido |
| :--- | :--- |
| `semm_martinelli_rutas_pasivas_v1` | Array JSON con los números de rutas pasivas actuales (ej. `[179, 196, ...]`). |
| `semm_martinelli_rutas_meta_v1` | Metadatos de sincronización: `dirty` (si hay cambios locales sin subir), `lastSyncedRoutes`, `updatedAt` y último `sha` conocido en GitHub. |
| `semm_martinelli_padron_v1` | Solo si usaste otro Excel en ese navegador (**incluye nombres y cédulas**). Nunca se sube a GitHub; se elimina con **Volver a los datos de la web**. |
| `semm_martinelli_gh_token_v1` | Token personal de GitHub (solo existe si lo configuraste en ese navegador). |

---

## 5. Cómo funciona la sincronización y qué se actualiza

### Al abrir o recargar la página
1. La interfaz carga de inmediato la lista desde `localStorage` (o las 65 rutas iniciales si es la primera vez en ese navegador).
2. En segundo plano consulta `GET /repos/.../contents/rutas_pasivas.json?ref=main` con `cache: 'no-store'` (y, si falla, intenta `./rutas_pasivas.json`).
3. Según el estado local:
   - **Si NO tenés cambios locales sin subir:** actualiza automáticamente la lista con lo que haya en GitHub y marca **Sincronizado**.
   - **Si SÍ tenés cambios locales sin subir (`dirty: true`):** **no sobrescribe tus cambios**; mantiene tu lista local y muestra **Cambios locales sin subir** para que elijas entre subirlos (**Guardar en GitHub**) o descartarlos (**Recargar nube**).

### Al modificar una ruta pasiva
- Cada cambio (agregar, quitar, alternar Activo/Pasivo, importar JSON o restaurar iniciales) se guarda **al instante en `localStorage`** y recalcula todas las tablas y KPIs de SEMM y Martinelli.
- Si la lista difiere de la última sincronizada con GitHub, el indicador pasa a **Cambios locales sin subir** y aparece un punto ámbar en el botón **Guardar en GitHub**.

### Al hacer clic en "Guardar en GitHub"
1. Si todavía no configuraste un token en ese navegador, abre el modal **Token GitHub**.
2. Consulta el archivo actual en GitHub para obtener su último `sha` (evitando conflictos si otra persona editó antes).
3. Envía un `PUT` a la GitHub Contents API con el nuevo `rutas_pasivas.json` (con `updatedAt` en ISO UTC) codificado en Base64 UTF-8.
4. GitHub crea automáticamente un commit en la rama `main` con el mensaje `Actualizar rutas pasivas (N rutas)`.
5. **Qué se actualiza después de guardar:**
   - **Al instante (0 segundos):** cualquier otra PC que abra o recargue la página ya recibe la lista nueva, porque la app consulta primero la GitHub Contents API.
   - **En ~20–60 segundos:** GitHub Pages detecta el nuevo commit en `main` y actualiza automáticamente el archivo estático publicado.

### Estados del indicador de sincronización

| Insignia | Significado |
| :--- | :--- |
| **Sincronizando nube...** | Consultando la última versión de `rutas_pasivas.json` en GitHub. |
| **Sincronizado (`fecha`)** | Tu lista local coincide con `rutas_pasivas.json` en GitHub. |
| **Cambios locales sin subir** | Tus cambios están guardados en este navegador (`localStorage`), pero aún no fueron subidos a GitHub. |
| **Guardando en GitHub...** | Enviando el commit con la lista actualizada a GitHub. |
| **Guardado local** | Sin conexión a GitHub (o archivo abierto sin red); todo sigue funcionando con `localStorage` y Exportar/Importar JSON. |

### Respaldo manual sin token (Exportar / Importar JSON)
- **Exportar JSON:** descarga un archivo `rutas_pasivas.json` con la lista actual.
- **Importar JSON:** acepta archivos `.json` (tanto el formato `{ "rutasPasivas": [...] }` como un array simple `[...]`) o `.txt` con números separados por espacios, comas o saltos de línea.

---

## 6. Cómo configurar el Token de GitHub (una sola vez por PC)

Solo es necesario para **guardar cambios en GitHub** desde la página web (para leer la lista actualizada no hace falta token).

1. Abrí https://github.com/settings/personal-access-tokens/new.
2. Completá **Token name** (ej. `rutas-pasivas-semm`) y **Expiration**.
3. En **Repository access**, elegí **Only select repositories** y seleccioná únicamente **`analizador-semm-martinelli`**.
4. En **Permissions → Repository permissions**:
   - Buscá en la lista alfabética la letra **C** y marcá **`Contents`**.
   - En la sección de permisos seleccionados que aparece debajo, cambiá el acceso de **`Contents`** a **`Read and write`** *(GitHub agregará `Metadata: Read-only` automáticamente)*.
   - Dejá todos los demás permisos sin seleccionar / en `No access`.
5. Hacé clic en **Generate token**, copiá el token (`github_pat_...`), abrí la página, presioná **Token GitHub**, pegalo y guardalo.

> Podés generar un token distinto para cada persona que vaya a editar rutas y revocarlo en cualquier momento desde GitHub sin afectar a los demás.

---

## 7. Mantenimiento y despliegue de cambios en el código

- **Publicación automática:** GitHub Pages está configurado en la rama `main` (carpeta raíz `/`). Cada `git push origin main` publica los cambios automáticamente en https://liottinicolas.github.io/analizador-semm-martinelli/ en menos de 1 minuto.
- **Antes de hacer cambios locales en código:** como el botón **Guardar en GitHub** crea commits directos en `origin/main` sobre `rutas_pasivas.json`, ejecutá siempre `git pull` antes de trabajar o hacer `push` desde tu PC para mantener tu copia local sincronizada:

```bash
git pull origin main
# ...editar index.html u otros archivos...
git add .
git commit -m "Descripción del cambio"
git push origin main
```
