# AGENTS.md

CV de Daniel Caudet Ruiz publicado como web estática de una sola página.

## Reglas del proyecto

- Todo el sitio vive en un único `index.html` en la raíz, con HTML, CSS y JS inline. Sin librerías, frameworks, CDN, fuentes externas ni pasos de build.
- Debe funcionar con doble clic (`file://`): nada de ES modules, `fetch` de archivos locales ni rutas absolutas.
- Contenido en castellano, tono sobrio de CV. Reutiliza la paleta del PDF (azul marino `#172F4D`, azul `#286895`, gris `#454F65`, azul de enlaces `#1E5B87`) para que web e impresión sean coherentes con el original.
- Privacidad: **nunca** teléfono, dirección postal ni DNI. Contacto permitido solo lo que ya aparece en el PDF: ciudad, email y LinkedIn.
- No modifiques ni borres el PDF: es la única fuente de los datos.
- No hagas `commit` ni `push` salvo que se pida explícitamente.

## Fuente de datos

`Daniel_Caudet_Ruiz_CV_LinkedIn (2).pdf` (raíz) es la fuente de verdad. No se puede leer como PDF directamente; sus streams están comprimidos con ASCII85 + zlib (decodificar con `base64.a85decode(..., adobe=True)` y luego `zlib.decompress`).

Contenido actual del CV:

- Cabecera: **Daniel Caudet Ruiz** — Data Analyst Junior — Castellón de la Plana — dcaudet44@gmail.com — linkedin.com/in/daniel-caudet-297b25440/ — github.com/danielcaudet
- Perfil profesional: en formación en análisis de datos e IA en Upgrade Hub; Python, Pandas y Matplotlib; busca primera oportunidad como Data Analyst Junior.
- Competencias técnicas: Análisis y programación (Python, Pandas, SQL); Visualización (Matplotlib, Power BI); Entorno de trabajo (Jupyter Notebook); Repositorios de código (GitHub).
- Formación: Analista de Datos con IA — Upgrade Hub (27 sep 2026 → 14 feb 2027; la barra de progreso y el porcentaje se calculan en JS con esas fechas).
- Idiomas: Castellano nativo, Catalán nativo, Inglés avanzado.
- Proyectos: Estudio de incendios forestales en España (repo `danielcaudet/Estudio-Incendios-Forestales`; datos de Civio; Python, Pandas, Matplotlib, Streamlit y Jupyter). Cifras del README: 296.839 incendios, 41 % de la superficie quemada en grandes incendios, 35,6 % de los incendios en Galicia.
- Datos de interés: movilidad geográfica total, carnet de conducir B, vehículo propio, incorporación inmediata.

SQL, Power BI y las fechas del curso los añadió el usuario: no aparecen en el PDF, no los elimines al "sincronizar" con él.

## Verificación

No hay `package.json`, tests, linter ni CI: la comprobación es manual y basta con esto.

- Abrir `index.html` con doble clic y confirmar que se ve bien sin conexión.
- Ancho móvil (~375 px): sin scroll horizontal y texto legible. Evitar anchos fijos en tarjetas y chips.
- Barra de formación: el porcentaje se calcula con las fechas (56 % al 14/12/2026) y debe seguir mostrándose en impresión.
- Sonido 8-bit generado con Web Audio (sin archivos): suena al pasar/pulsar chips, enlaces y botones; se desbloquea con el primer clic y el botón SONIDO ON/OFF lo silencia.
- Vista previa de impresión en A4: debe caber en una sola página, sin contenido cortado y con fondos claros.

## Al terminar

Resume en tres frases y sin palabras técnicas qué has comprobado y cómo. No hagas commit ni push.
