# AulaViva

## Descripción

AulaViva es una plataforma SaaS educativa orientada a colegios, que busca mejorar la experiencia de aprendizaje de los estudiantes y facilitar el trabajo de los docentes.

La plataforma permite centralizar la gestión educativa y contempla cursos, docentes y estudiantes, evaluaciones autocorregidas y un tutor de inteligencia artificial contextualizado con los contenidos de cada curso.

## Objetivo

Mejorar la experiencia de aprendizaje de los estudiantes y reducir el tiempo que los docentes dedican a crear y corregir evaluaciones.

## Funcionalidades principales

- Gestión de cursos, docentes y estudiantes.
- Creación de evaluaciones.
- Corrección automática de evaluaciones.
- Generación de evaluaciones a partir de apuntes.
- Tutor IA contextualizado con los contenidos del curso.
- Feedback automático para los estudiantes.
- Visualización de resultados de evaluaciones.

## Usuarios

### Docente

El docente podrá administrar sus cursos, crear evaluaciones, generar evaluaciones desde apuntes y consultar los resultados de sus estudiantes.

### Estudiante

El estudiante podrá acceder a sus cursos, responder evaluaciones, recibir feedback y realizar preguntas al tutor IA.

## Características del sistema

AulaViva se diseña como una plataforma multi-tenant, donde la información de cada colegio debe mantenerse aislada.

También se consideran la privacidad de los datos de los estudiantes, la escalabilidad durante períodos de evaluaciones y el control del costo asociado al uso de inteligencia artificial.

## Arquitectura y tecnologías

La solución está organizada en los siguientes componentes:

- **Backend:** servicio Node.js.
- **Servicio IA:** servicio Python.
- **API:** contrato OpenAPI y cliente TypeScript.
- **Contenedores:** Docker con imágenes multi-stage y distroless.
- **Orquestación:** Kubernetes y Kustomize.
- **Infraestructura como código:** Terraform.
- **CI/CD y seguridad:** GitHub Actions, Semgrep, Trivy, Gitleaks y CycloneDX.

La arquitectura y sus decisiones se documentan mediante ADR y diagramas técnicos. Las tecnologías y componentes podrán evolucionar a medida que avance el proyecto.

## Estructura del repositorio

| Carpeta o archivo | Qué contiene |
|---|---|
| `api/` | Contrato OpenAPI y ejemplos de solicitudes |
| `packages/api-client/` | Cliente TypeScript generado para consumir la API |
| `backend/` | Backend Node.js, Dockerfile y pruebas |
| `ai-service/` | Servicio IA Python y Dockerfile |
| `k8s/` | Manifiestos de Kubernetes y configuración Kustomize |
| `terraform/` | Infraestructura como código |
| `docs/` | ADR, diagramas C4, modelo de amenazas, datos, backlog y escenarios |
| `.github/workflows/` | Pipelines de GitHub Actions |
| `.semgrep/` | Reglas personalizadas de análisis estático |
| `docker-compose.yml` | Configuración para ejecutar los servicios localmente |

## Documentación

La documentación del proyecto se encuentra organizada de la siguiente manera:

- `CHARTER.md` — Charter del proyecto.
- `docs/adr/` — Decisiones de arquitectura.
- `docs/impact-map.md` — Impact Map.
- `docs/backlog.md` — Backlog de User Stories.
- `docs/scenarios/` — Escenarios Gherkin.
- `docs/threat-model.md` — Modelo de amenazas STRIDE.
- `docs/C4/` — Diagramas de contexto y contenedores.
- `docs/data/` — Modelo de datos y catálogo de eventos.

## Cómo ejecutar en el computador

Requisitos: Docker y Docker Compose.

```bash
docker compose up --build
```

Servicios locales:

- Backend: http://localhost:8080/health
- Servicio IA: http://localhost:8081/health

## Despliegue en Kubernetes

Para un entorno local con kind:

```bash
kind create cluster --name aulaviva
kubectl apply -k k8s/
kubectl get all -n aulaviva
```

Los manifiestos se encuentran en `k8s/` y se aplican mediante Kustomize.

## Decisiones de arquitectura (ADR)

| ADR | Tema |
|---|---|
| 0001 | Elección de la iniciativa |
| 0002 | Estilo arquitectónico |
| 0003 | Despliegue en la nube |
| 0004 | Datos y eventos |
| 0005 | Contenedores, Kubernetes e IaC |
| 0005 (GitOps) | Estrategia GitOps con Argo CD |
| 0006 | Seguridad de la cadena de suministro: Checkov, Trivy, ZAP, Cosign, SLSA, Kyverno y Falco |

## Seguridad y DevSecOps - Clase 9

AulaViva incorpora controles de seguridad automatizados para detectar vulnerabilidades durante el desarrollo.

### Herramientas utilizadas

- **Semgrep (SAST):** análisis estático del código.
- **Trivy (SCA):** detección de vulnerabilidades en dependencias.
- **Gitleaks:** detección de secretos expuestos.
- **CycloneDX:** generación del inventario SBOM.

### Pipeline de seguridad

El workflow `.github/workflows/security.yml` ejecuta los siguientes controles:

1. Análisis SAST con Semgrep.
2. Análisis SCA con Trivy.
3. Generación del SBOM en formato CycloneDX.
4. Detección de secretos con Gitleaks.

El SBOM se publica como artefacto de GitHub Actions.

### Reglas personalizadas

Las reglas propias de Semgrep se encuentran en:

- `.semgrep/javascript-security.yml`
- `.semgrep/python-security.yml`

### Modelo de amenazas

El análisis STRIDE de AulaViva se encuentra en `docs/threat-model.md`.

Este documento identifica amenazas relacionadas con la suplantación, modificación de datos, repudiación, divulgación de información, denegación de servicio y elevación de privilegios.

### Gestión de hallazgos

Los hallazgos HIGH y CRITICAL deben investigarse y corregirse cuando corresponda.

Cuando una vulnerabilidad no aplique al contexto del proyecto, se debe documentar la justificación y su evaluación antes de solicitar una excepción.

## Estado del proyecto

En desarrollo.

---

## DevSecOps II - Clase 10

El workflow `.github/workflows/ci.yml` amplía los controles de la clase 9. En pull requests ejecuta los análisis y bloquea el flujo cuando se encuentran vulnerabilidades configuradas como críticas.

### Controles del pipeline

1. **IaC - Checkov:** analiza `terraform/` antes de publicar imágenes. No se permiten excepciones silenciosas; cada `skip_check` futuro debe justificarse mediante PR y ADR.
2. **Container scan - Trivy:** construye y analiza backend y ai-service. Los hallazgos HIGH y CRITICAL con corrección disponible bloquean la publicación.
3. **DAST - OWASP ZAP:** escanea `vars.STAGING_URL` si está configurada. Si no, levanta backend y ai-service con Docker Compose y analiza el backend local. Para probar staging real, configura la variable de repositorio `STAGING_URL` con la URL HTTPS accesible desde GitHub Actions y usa datos sintéticos.
4. **Cosign keyless:** en push a `main`, firma cada imagen por digest con OIDC. No requiere guardar una clave privada de firma.
5. **SLSA provenance:** adjunta una attestation provenance y ejecuta `cosign verify` y `cosign verify-attestation`. El objetivo documentado es SLSA nivel 2, no nivel 3.

### Política de admisión Kyverno

Con Kyverno instalado en el cluster, aplicar la política por separado (requiere la CRD de Kyverno):

```bash
kubectl apply -f k8s/policies/require-signature.yaml
kubectl get clusterpolicy aulaviva-require-signed-images
```

La política exige firma keyless y attestation SLSA para imágenes `ghcr.io/gerardogonzalez0264gg/aulaviva-*` en el namespace `aulaviva`. Verifica el digest y la identidad OIDC del workflow oficial.

### Reglas Falco

Las tres reglas personalizadas están en `falco/rules-custom.yaml`:

- Shell interactiva dentro de un contenedor AulaViva.
- Escritura bajo `/etc`.
- Conexión saliente hacia direcciones externas.

Carga el archivo en la configuración de Falco desplegada en el cluster y valida las alertas con pruebas controladas. Las alertas WARNING y ERROR deben enviarse al canal de incidentes definido por el equipo.

### Decisión y verificación

La decisión de confianza, identidad del workflow, límites y pasos de validación están documentados en `docs/adr/0006-supply-chain.md`. La policy de Kyverno y las reglas Falco requieren Kyverno y Falco instalados; publicar sus manifiestos no equivale a tener esos controles activos en un cluster.

## Autor

Gerardo González
