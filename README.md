# AulaViva

## Descripción

AulaViva es el diseño y prototipo de una plataforma SaaS educativa orientada a colegios. Su propósito es apoyar el aprendizaje de los estudiantes y facilitar el trabajo de los docentes mediante herramientas digitales, evaluaciones y un futuro tutor de inteligencia artificial contextualizado con los contenidos de cada curso.

El repositorio reúne el trabajo de ingeniería de software desarrollado durante el taller: diseño de arquitectura, servicios base, contenedores, despliegue, infraestructura como código, documentación y controles DevSecOps.

> **Alcance actual:** el repositorio contiene una base técnica y prototipos mínimos para validar la arquitectura y la operación. El backend y el servicio IA todavía no implementan la plataforma educativa completa ni un tutor RAG funcional. Las funcionalidades educativas descritas en este README corresponden al objetivo del producto y no deben interpretarse como funcionalidades ya terminadas.

## Objetivo del producto

- Centralizar la gestión de cursos, docentes y estudiantes.
- Permitir la creación y corrección automática de evaluaciones.
- Facilitar la generación de evaluaciones a partir de apuntes.
- Incorporar un tutor IA contextualizado con los contenidos del curso.
- Entregar feedback y visualizar resultados de aprendizaje.

## Usuarios considerados

- **Docentes:** administrar cursos, crear evaluaciones y consultar resultados.
- **Estudiantes:** acceder a cursos, responder evaluaciones y recibir feedback.

## Arquitectura y tecnologías

| Componente | Tecnología / implementación |
|---|---|
| Backend | Node.js, servidor HTTP mínimo con endpoints de salud y disponibilidad |
| Servicio IA | Python, servicio HTTP mínimo con endpoints de salud y disponibilidad |
| API | Contrato OpenAPI y cliente TypeScript |
| Base de datos local | PostgreSQL mediante Docker Compose |
| Contenedores | Docker multi-stage e imágenes distroless |
| Orquestación | Kubernetes y Kustomize |
| Infraestructura como código | Terraform |
| CI/CD | GitHub Actions |
| Seguridad de código y dependencias | Semgrep, Trivy y Gitleaks |
| Inventario de componentes | SBOM con CycloneDX |
| Seguridad de IaC y contenedores | Checkov y Trivy |
| DAST | OWASP ZAP Baseline |
| Firma y procedencia | Cosign keyless con OIDC y attestation SLSA provenance |
| Seguridad en runtime y admisión | Reglas Falco y política Kyverno |

La solución se plantea como una plataforma multi-tenant. La separación de información entre colegios, la privacidad de los datos y la escalabilidad son requisitos de diseño que deberán completarse y validarse a medida que evolucione el producto.

## Qué contiene actualmente el repositorio

### Servicios y ejecución local

- Backend Node.js con endpoints `/health` y `/ready`.
- Servicio IA Python con endpoints `/health` y `/ready`.
- Pruebas automatizadas del backend y configuración de lint y cobertura.
- Dockerfiles multi-stage con imágenes finales distroless.
- Docker Compose para levantar PostgreSQL, backend y servicio IA en el entorno local.

Los servicios actuales son implementaciones mínimas de infraestructura; no representan todavía los flujos educativos completos.

### Infraestructura y despliegue

- Manifiestos de Kubernetes para namespace, deployments, services, ingress, configuración y HPA.
- Configuración Kustomize para aplicar los manifiestos.
- Archivos Terraform para definir infraestructura como código.
- Integración con estrategia GitOps documentada mediante Argo CD.

### Arquitectura y documentación

- Charter del proyecto.
- Diagramas C4 de contexto y contenedores.
- Decisiones de arquitectura (ADR) sobre iniciativa, estilo arquitectónico, despliegue, datos y eventos, Kubernetes, GitOps y seguridad de la cadena de suministro.
- Modelo de amenazas STRIDE.
- Impact Map, backlog, escenarios Gherkin y documentación de datos y eventos.
- Checklist de factores 12-factor.

## Estructura del repositorio

| Carpeta o archivo | Contenido |
|---|---|
| `api/` | Contrato OpenAPI y ejemplos |
| `packages/api-client/` | Cliente TypeScript |
| `backend/` | Servicio Node.js, Dockerfile y pruebas |
| `ai-service/` | Servicio Python y Dockerfile |
| `k8s/` | Manifiestos Kubernetes, Kustomize y política Kyverno |
| `terraform/` | Infraestructura como código |
| `falco/` | Reglas personalizadas de detección runtime |
| `docs/` | ADR, diagramas C4, modelo de amenazas, datos, backlog y escenarios |
| `.github/workflows/` | Pipelines CI y seguridad |
| `.semgrep/` | Reglas personalizadas de Semgrep |
| `docker-compose.yml` | Entorno local con PostgreSQL y servicios |

## Cómo ejecutar localmente

Requisitos: Docker y Docker Compose.

```bash
docker compose up --build
```

Endpoints locales:

- Backend: http://localhost:8080/health
- Servicio IA: http://localhost:8081/health

Para detener los servicios:

```bash
docker compose down
```

El entorno Compose utiliza credenciales de prueba definidas para desarrollo local. No deben reutilizarse en producción.

## Despliegue local en Kubernetes

Con `kind` y `kubectl` instalados:

```bash
kind create cluster --name aulaviva
kubectl apply -k k8s/
kubectl get all -n aulaviva
```

Los manifiestos se encuentran en `k8s/` y se aplican mediante Kustomize.

## Documentación de arquitectura

| Documento | Descripción |
|---|---|
| `CHARTER.md` | Propósito y alcance del proyecto |
| `docs/adr/` | Decisiones de arquitectura |
| `docs/C4/` | Diagramas C4 de contexto y contenedores |
| `docs/impact-map.md` | Impact Map |
| `docs/backlog.md` | Backlog de historias de usuario |
| `docs/scenarios/` | Escenarios Gherkin |
| `docs/threat-model.md` | Modelo de amenazas STRIDE |
| `docs/data/` | Modelo de datos y catálogo de eventos |
| `docs/12-factor-checklist.md` | Checklist de los principios 12-factor |

### Decisiones de arquitectura (ADR)

- `0001-eleccion-iniciativa.md`: elección de la iniciativa.
- `0002-estilo-arquitectonico.md`: estilo arquitectónico.
- `0003-cloud-style.md`: despliegue en la nube.
- `0004-datos-y-eventos.md`: datos y eventos.
- `0005-plataforma-k8s.md`: contenedores, Kubernetes e IaC.
- `0005-gitops-strategy.md`: estrategia GitOps con Argo CD.
- `0006-supply-chain.md`: seguridad de la cadena de suministro.

## Seguridad y DevSecOps — Clase 9

El workflow `.github/workflows/security.yml` incorpora controles automatizados:

1. **Semgrep (SAST):** análisis estático del código.
2. **Trivy (SCA):** detección de vulnerabilidades en dependencias.
3. **CycloneDX:** generación del SBOM.
4. **Gitleaks:** detección de secretos expuestos.

El repositorio también contiene reglas personalizadas de Semgrep en `.semgrep/` y el modelo de amenazas STRIDE en `docs/threat-model.md`.

Los hallazgos HIGH y CRITICAL deben investigarse y corregirse cuando corresponda. Cualquier excepción debe quedar justificada y documentada.

## DevSecOps II — Clase 10

El workflow `.github/workflows/ci.yml` amplía los controles de seguridad del proyecto.

### Controles definidos en el pipeline

1. **Checkov (IaC):** analiza los archivos de `terraform/` y está configurado como control bloqueante.
2. **Trivy (contenedores):** construye y analiza las imágenes de backend y servicio IA. Los hallazgos HIGH y CRITICAL con corrección disponible bloquean el flujo.
3. **OWASP ZAP Baseline (DAST):** analiza `vars.STAGING_URL` cuando está configurada. Como alternativa, levanta el entorno local con Docker Compose y analiza el backend.
4. **Cosign keyless:** en ejecuciones de publicación desde `main`, firma las imágenes por digest usando OIDC de GitHub Actions.
5. **SLSA provenance:** genera y adjunta una attestation de procedencia y ejecuta la verificación de firma y attestation. El objetivo documentado es SLSA nivel 2; no se declara nivel 3.

### Política de admisión Kyverno

El archivo `k8s/policies/require-signature.yaml` define una política para exigir firma keyless y attestation de las imágenes AulaViva en el namespace `aulaviva`.

Para aplicarla, Kyverno debe estar instalado previamente en el cluster:

```bash
kubectl apply -f k8s/policies/require-signature.yaml
kubectl get clusterpolicy aulaviva-require-signed-images
```

### Reglas Falco

El archivo `falco/rules-custom.yaml` contiene tres reglas personalizadas:

- Detección de una shell interactiva dentro de un contenedor AulaViva.
- Detección de escrituras bajo `/etc`.
- Detección de conexiones salientes hacia direcciones externas.

Las reglas deben cargarse en una instalación de Falco para generar alertas en runtime.

### Estado de validación de los controles

Los workflows y archivos de configuración están incorporados al repositorio. Sin embargo, la presencia de un workflow, una policy o unas reglas no demuestra por sí sola que los controles hayan sido ejecutados correctamente o estén activos en un cluster.

La ejecución de los jobs, la firma y verificación de imágenes, la instalación de Kyverno y Falco y sus pruebas operativas deben comprobarse en los entornos correspondientes. Para DAST contra un staging real se debe configurar `STAGING_URL`.

## Mejoras futuras

Las siguientes actividades quedan como evolución del proyecto. No forman parte de las funcionalidades implementadas y verificadas en el alcance actual.

### Arquitectura y documentación
- Completar el tercer nivel de diagramas C4 (componentes).
- Ampliar el conjunto de ADR y documentar alternativas descartadas, criterios y consecuencias.

### Producto e inteligencia artificial
- Desarrollar los flujos educativos completos para docentes y estudiantes.
- Implementar el tutor IA contextualizado mediante RAG.
- Incorporar un conjunto de evaluación (*golden set*) y métricas como RAGAS.
- Fortalecer los guardrails, las pruebas frente a prompt injection y la documentación del modelo mediante una model card.
- Revisar y documentar los requisitos legales y de privacidad aplicables.

### Calidad, operación y resiliencia
- Ampliar las pruebas unitarias, de integración, de contrato y de seguridad, incluyendo cobertura del servicio IA.
- Definir SLOs y tableros de observabilidad con métricas y alertas.
- Completar un plan de recuperación ante desastres (DR), probarlo mediante ejercicios (*game days*) y mantener runbooks y post-mortems.

### Costos y optimización
- Medir y documentar los costos mensuales de infraestructura y operación.
- Incorporar etiquetado de recursos y presupuestos.
- Evaluar y medir al menos dos optimizaciones de costos antes y después de aplicarlas.

## Estado del proyecto

El alcance de ingeniería y documentación desarrollado para el taller se deja consolidado en la rama `main`. AulaViva queda como una base técnica documentada y extensible; la implementación integral del producto educativo y las mejoras futuras anteriores quedan fuera del alcance actual.

## Autor

Gerardo González
