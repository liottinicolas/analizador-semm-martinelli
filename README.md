# Analizador de Convenios — SEMM y Martinelli

Aplicación web estática para analizar reportes de **SEMM** (`.rtf` / `.txt`) y **Martinelli** (`.txt` / `.csv`), clasificar rutas en **Activas** vs. **Pasivas** y exportar resúmenes a Excel (`.csv`).

> **Privacidad:** Todos los archivos de SEMM y Martinelli se procesan 100% en tu navegador y nunca se envían a ningún servidor. Lo único que puede guardarse en GitHub es la lista de números de **rutas pasivas** en `rutas_pasivas.json`.

## Página publicada (GitHub Pages)

Una vez habilitado GitHub Pages en la rama `main`:

- `https://liottinicolas.github.io/analizador-semm-martinelli/`

## Cómo funciona el guardado de Rutas Pasivas

1. **Automático en el navegador (`localStorage`):** Cada cambio que hacés se guarda al instante en tu navegador.
2. **En la nube (`rutas_pasivas.json` en GitHub):**
   - Al abrir la página, la app carga automáticamente la lista más reciente desde `rutas_pasivas.json`.
   - Para guardar cambios en GitHub y que se sincronicen en todas las PCs/usuarios, hacé clic en **Token GitHub** y pegá un **Fine-grained Personal Access Token** con permiso **Contents: Read and write** únicamente sobre este repositorio.
   - Luego hacé clic en **Guardar en GitHub** cada vez que modifiques la lista.
3. **Respaldo manual (JSON):** Podés usar **Exportar JSON** e **Importar JSON** para compartir o respaldar la lista sin configurar ningún token.
