# WORKFLOW — Jaime393/miu-colmena

Qué hace `.github/workflows/miu-auto-deploy.yml` (506 bytes, 21 líneas), como texto leído. Los pasos del workflow se describen; no se ejecutaron en esta minería.

Fuente: `~/workspace/mineria/miu-colmena/MINERIA.md` §1.4 (lectura de texto con `get_file_contents`).

- Se llama "MIU Auto-Deploy Sin PAT".
- Se dispara por `workflow_dispatch` y por `push` a `main`.
- Declara `permissions: contents: write` dos veces.
- Su único job (`deploy`, `ubuntu-latest`) hace checkout y luego un paso que:
  1. Escribe "# MIU 16/16" en `AUTO.md`.
  2. Configura git con usuario `miu-tejedor` y correo `miu@local`.
  3. Añade `AUTO.md`.
  4. Hace commit con mensaje "MIU Auto" solo si hay cambios.
  5. Hace push a `main`.
- No contiene ningún paso de build, de pruebas ni de despliegue a Pages.

Coincidencia exacta (SÉ): el contenido de `AUTO.md` ("# MIU 16/16"), el autor del último commit (`miu-tejedor`, `miu@local`) y su mensaje ("MIU Auto") coinciden exactamente con lo que el workflow escribe y configura.
