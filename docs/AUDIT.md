# Auditoría del repositorio

> Fase 1 (diagnóstico) según `CLAUDE.md`. En esta fase **no se modifica código ni el notebook**.
> Fecha: 2026-12-12 · Rama de trabajo: `claude/wizardly-meitner-o04qsm`.

## Resumen

El repositorio contiene un **experimento de generación de música en notación ABC** con un
modelo de red neuronal LSTM a nivel de carácter. Todo el trabajo vive en un único notebook
pensado para **Google Colab** (`modelo_notacion_abc.ipynb`), que:

1. Monta Google Drive.
2. Descarga el dataset de Kaggle `raj5287/abc-notation-of-tunes` con `kagglehub`.
3. Construye el vocabulario a nivel de carácter y arma secuencias de longitud 100.
4. Define y entrena un LSTM (Keras/TensorFlow): `Embedding → LSTM(256) → Dropout → LSTM(256) → Dropout → Dense(softmax)`.
5. Genera una melodía ABC con muestreo por temperatura y la guarda en `cancion_generada.abc`.

Estado general (según el código, no según el README):

- **Un solo notebook** de Colab, sin paquete `src/`, sin scripts, sin pruebas, sin CI.
- **README vacío** (0 bytes).
- **Sin archivo de dependencias** (`requirements.txt` / `pyproject.toml`), sin versión de Python declarada.
- **Sin licencia.**
- **Credenciales reales expuestas** en el código y en la salida del notebook, además de en el historial de git.
- Artefactos del sistema versionados (`.DS_Store`).
- El `.abc` generado (`cancion_generada.abc`) está versionado como ejemplo de salida; es razonable conservarlo.

El proyecto es **funcional como demostración** pero depende por completo del entorno Colab
(Drive montado, rutas absolutas `/content/drive/...`) y no es reproducible fuera de él.

## Hallazgos

| # | Área | Severidad | Hallazgo | Archivo(s) | Propuesta |
|---|------|-----------|----------|------------|-----------|
| 1 | Seguridad | **Crítica** | **Kaggle API key real expuesta** en la salida de una celda: `{"username":"sebastianisaacrv","key":"4abd9...413e5"}`. | `modelo_notacion_abc.ipynb` celda 4 (output); commit `a95d40a` | **Rotar la credencial ya.** Reportado; no se toca el output del notebook (regla de CLAUDE.md). Documentar uso vía `~/.kaggle/kaggle.json` o variables de entorno. |
| 2 | Seguridad | **Crítica** | **Token de Kaggle real hardcodeado** en el código: `TOKEN_API_KEY = "KGAT_9124...ba1f"` y `USER_NAME = "SebastianIsaacRV"`. | `modelo_notacion_abc.ipynb` celda 6 (source); commit `a95d40a` | **Rotar el token ya.** Mover a variables de entorno / `.env` (solo en copia a `src/`, sin editar el notebook salvo que lo autorices). |
| 3 | Seguridad | **Crítica** | Ambas credenciales están **en el historial de git** (commit `a95d40a`), no solo en el árbol actual. | historial git | **No reescribir el historial sin tu permiso.** Recomendación: rotar credenciales y limpiar con `git filter-repo` **antes** de hacer público el repo. |
| 4 | Seguridad | Media | Ruta personal / interna de Google Drive expuesta: `/content/drive/MyDrive/REDES_NEURONALES_2026-1/proyecto_ABC_music/...`. | `modelo_notacion_abc.ipynb` celdas 7–8 | Parametrizar la ruta (config / variable de entorno) en la copia a `src/`; no editar el notebook. |
| 5 | Seguridad | Baja | Correos de terceros presentes en **outputs** del notebook (`norbertp@bdu.uva.nl`, `cfalt@trytel.com`). Provienen del dataset público (transcriptores), no del autor. | `modelo_notacion_abc.ipynb` celdas 8, 15 (outputs) | Informativo. No se tocan los outputs; decisión tuya. |
| 6 | Reproducibilidad | Alta | **Sin archivo de dependencias** ni versión de Python declarada. Imposible reinstalar el entorno de forma determinista. | — (raíz) | Crear `pyproject.toml` (PEP 621) con `tensorflow`, `numpy`, `kagglehub`; `requires-python`; extras `dev`. |
| 7 | Reproducibilidad | Alta | **Dependencia total de Google Colab**: `google.colab`, Drive montado, rutas absolutas `/content/...`. No corre en local. | `modelo_notacion_abc.ipynb` celdas 0, 4, 7, 8, 16 | Extraer la lógica reutilizable a `src/` con rutas configurables y un modo que lea desde `data/sample/`, sin cambiar la lógica del notebook. |
| 8 | Estructura | Alta | Todo en un notebook; sin `src/`, `scripts/`, `tests/`, `data/`. Lógica no reutilizable ni testeable. | raíz | Reorganizar a layout estándar (ver `CLAUDE.md` §4). **Copiar** la lógica a `src/` sin modificar el notebook. |
| 9 | Estructura | Media | `.DS_Store` **versionado** (artefacto de macOS). | `.DS_Store` | Quitar del índice (`git rm --cached`) y agregar al `.gitignore`. Te aviso antes de ejecutarlo. |
| 10 | Documentación | Alta | **README vacío** (0 bytes). No explica qué hace, cómo instalar ni cómo usar. | `README.md` | Reescribir con la plantilla de `CLAUDE.md` §8 (solo contenido verificado). |
| 11 | Documentación | Media | Sin `LICENSE`, `CHANGELOG.md`, `data/README.md`, `notebooks/README.md`. | — | Crear según tu elección de licencia e idioma. |
| 12 | Pruebas | Alta | **Sin pruebas** de ningún tipo. | — | Añadir `pytest` para la lógica central extraída a `src/` (vocabulario, codificación char↔idx, muestreo por temperatura), con datos sintéticos. |
| 13 | CI / Calidad | Media | Sin CI, sin linter, sin formateo, sin `pre-commit`. | — | Añadir `ruff`, `pre-commit` y workflow de GitHub Actions. |
| 14 | Calidad de código | Media | **Bug (no se corrige en esta fase, solo se reporta):** en la celda 6, las asignaciones de entorno están invertidas — `os.environ["KAGGLE_USERNAME"] = TOKEN_API_KEY` y `os.environ["KAGGLE_KEY"] = USER_NAME` (usuario y clave cruzados). | `modelo_notacion_abc.ipynb` celda 6 | Solo reportado. Lo arreglo únicamente si me lo pides (regla: no cambiar comportamiento). |
| 15 | Calidad de código | Baja | `kagglehub.dataset_download(...)` se llama 3 veces (celdas 6 y 7), código duplicado/muerto dentro de strings. | `modelo_notacion_abc.ipynb` celdas 6, 7 | Al copiar a `src/`, consolidar en una sola función. Notebook sin tocar. |
| 16 | Calidad de código | Baja | `print` usado para todo; sin `logging`. (Aceptable en notebook; relevante solo en el código extraído a `src/`.) | notebook | Usar `logging` en `src/`. |

**Nota sobre notebooks:** siguiendo `CLAUDE.md`, el notebook `.ipynb` **no se ejecuta, no se edita
y no se tocan sus outputs**. Las credenciales en sus outputs/source se reportan aquí y la decisión
de limpiarlas queda en tus manos.

## Plan propuesto

Commits en orden (esfuerzo S/M/L). Respeto `CLAUDE.md` §10, adaptado a este repo:

1. `chore: add .gitignore, .env.example and remove tracked artifacts` — aplicar el `.gitignore` provisto, quitar `.DS_Store` del índice, crear `.env.example`. **(S)**
2. `docs: add AUDIT.md` — este reporte. **(S)**
3. `chore: add synthetic sample data + generator script` — `data/sample/` con tunes ABC sintéticos y `scripts/generate_sample_data.py`. **(M)**
4. `refactor: extract notebook logic into src/ package` — **copiar** (no mover) la lógica a `src/abc_music/` (config, carga de datos, vocabulario, modelo, generación) con rutas configurables y `logging`. El notebook queda intacto. **(L)**
5. `build: add pyproject.toml with dependencies and tooling` — dependencias, `requires-python`, extras `dev`, config de `ruff`. **(M)**
6. `style: apply ruff formatting and lint fixes` — solo sobre el código nuevo de `src/`, `scripts/`, `tests/`. **(S)**
7. `refactor: add type hints, docstrings and logging in src/` — **(M)**
8. `test: add pytest suite for core logic` — vocabulario, codificación, muestreo por temperatura con datos sintéticos; sin red/servicios externos. **(M)**
9. `ci: add GitHub Actions workflow and pre-commit hooks` — lint + test en CI. **(M)**
10. `docs: rewrite README and add LICENSE, CHANGELOG, data docs, notebooks docs` — **(M)**

Tras cada commit: `ruff check . && pytest -q`.

## Preguntas para el autor

(Ver chat — se piden todas juntas antes de la Fase 2.)

1. **Audiencia principal:** reclutadores / comité académico / comunidad open source / equipo interno.
2. **Idioma de la documentación:** español o inglés.
3. **Licencia:** MIT / Apache-2.0 / GPL-3.0 / sin licencia / privado.
4. **¿El repo es o será público?**

Además, dos decisiones propias de este repo:

- **Rama:** `CLAUDE.md` pide `chore/professionalize`, pero este entorno obliga a trabajar y
  empujar en `claude/wizardly-meitner-o04qsm`. Me quedo en esa rama salvo que indiques lo contrario.
- **Credenciales (crítico):** ¿quieres que, además de reportarlas, prepare el código nuevo en
  `src/` para leer las claves desde entorno/`.env`? El notebook no se toca. La **rotación** de las
  claves y la eventual limpieza del historial con `git filter-repo` las decides y ejecutas tú.
