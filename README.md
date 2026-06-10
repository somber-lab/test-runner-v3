# Test Runner V3

Pipeline de CI/CD en GitLab para verificar el funcionamiento del runner con Docker.

## Pipeline

El pipeline se ejecuta **únicamente cuando se hace push a `main`** (incluyendo merges de merge requests).

### Job: `probar_runner`

- **Stage:** `test`
- **Runner:** `docker-somber-v3`
- **Imagen:** `alpine:3.20`

Verifica que el runner responde correctamente imprimiendo información del entorno:
- Tags y descripción del runner
- Información del kernel (`uname -a`)
- Información del sistema operativo (`/etc/os-release`)

## Configuración del trigger

```yaml
rules:
  - if: '$CI_COMMIT_BRANCH == "main" && $CI_PIPELINE_SOURCE == "push"'
```

Solo se activa en pushes a `main`, ignorando pipelines manuales, programados o por API.
