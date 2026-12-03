# Evidencias DevOps (2026-12-03)

Rama `devops-evidencias`. Estado: probado = corrido en local en esta sesion; el resultado del CI en GitHub se anota en el PR.

| Habilidad | Archivo o commit que la prueba | Comando para verificarla | Fecha | Estado |
|---|---|---|---|---|
| Imagen Docker multi-etapa (Vite + FastAPI, usuario no root) | `Dockerfile` | `docker build -t normativa .` (OK); contenedor: `GET /api/health` devuelve `{"ok":true}` 200 y `GET /` 200 | 2026-12-03 | probado |
| Escaneo de imagen con Trivy en CI | `.github/workflows/docker-scan.yml` (trivy-action fijada a `v0.36.0`) | `docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 normativa:ev2` | 2026-12-03 | probado en local; CI: ver PR |
| Hallazgos reales corregidos | `backend/requirements.txt`, `Dockerfile` | Antes: 7 HIGH con parche: libzstd1 CVE-2026-124851; python-multipart 0.0.20 (CVE-2026-24486, -42561, -53539); starlette 0.41.3 (CVE-2025-62727, CVE-2026-48818, CVE-2026-54283). Cambios: `fastapi 0.115.6 -> 0.165.1` (arrastra starlette), `python-multipart 0.0.20 -> 0.0.30`, `apt-get upgrade -y`. Despues: Trivy exit 0 | 2026-12-03 | probado |
| Subida SARIF a code scanning | `docker-scan.yml` (`upload-sarif@v3`) | pestana Security > Code scanning | 2026-12-03 | escrito, resultado en CI (ver PR) |
| Validacion de workflows | `.github/workflows/*.yml` | `docker run --rm -v $PWD:/repo -w /repo rhysd/actionlint:latest` (exit 0) | 2026-12-03 | probado |
| Badges de estado | `README.md` | abrir el README en GitHub | 2026-12-03 | escrito |
| Pruebas automaticas del backend | no existen en el repo | n/a | 2026-12-03 | bloqueado: no hay tests que correr; solo se hizo prueba de humo del contenedor |

## Notas
- Politica: falla por HIGH/CRITICAL con parche (`ignore-unfixed: true`); lo sin parche queda en el SARIF. Sin `.trivyignore`.
- El salto de FastAPI es grande (0.115 a 0.165). Se verifico solo con la prueba de humo (health y pagina raiz); no hay suite de pruebas que lo respalde, revisar los endpoints de subida de PDF antes de mergear.
