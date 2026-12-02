# AulaViva

## Descripción

AulaViva es un proyecto de plataforma educativa orientado al apoyo de la enseñanza y el aprendizaje mediante herramientas digitales.

El proyecto busca desarrollar una solución que permita centralizar diferentes actividades relacionadas con la educación, facilitando la interacción entre docentes y estudiantes.

## Propósito

El propósito general de AulaViva es proporcionar una plataforma que apoye los procesos educativos mediante funcionalidades digitales que puedan ser desarrolladas y ampliadas durante las distintas etapas del proyecto.

## Alcance

El proyecto contempla el desarrollo progresivo de una plataforma educativa.

Durante el desarrollo se definirán:

- Requisitos del sistema.
- Usuarios y funcionalidades.
- Arquitectura de software.
- Componentes del sistema.
- Seguridad.
- Gestión de datos.
- Pruebas.
- Despliegue.
- Documentación técnica.

## Usuarios

La plataforma considera principalmente:

- Docentes.
- Estudiantes.

Las funcionalidades específicas de cada usuario serán definidas durante el levantamiento y priorización de requisitos.

## Arquitectura

La arquitectura del sistema será definida durante el desarrollo del proyecto, considerando las necesidades funcionales y técnicas identificadas.

Se documentarán las principales decisiones arquitectónicas y la evolución de la solución.

## Desarrollo

El proyecto será desarrollado de manera incremental, utilizando control de versiones y ramas para organizar los diferentes avances.

Las funcionalidades y cambios específicos serán desarrollados en ramas independientes y posteriormente integrados a la rama principal cuando corresponda.

## Documentación

La documentación detallada del proyecto se incorporará progresivamente durante las diferentes etapas de desarrollo.

## Estado

Proyecto en desarrollo.

## Estructura del repositorio

| Carpeta o archivo | Qué contiene |
|---|---|
| `api/` | Contrato OpenAPI de la API |
| `docs/` | Documentación (ADR, C4, datos, backlog, 12-factor) |
| `backend/` | Backend (Node.js) y su Dockerfile |
| `ai-service/` | Servicio IA (Python) y su Dockerfile |
| `k8s/` | Manifiestos de Kubernetes (se aplican con Kustomize) |
| `terraform/` | Infraestructura como código |
| `.github/workflows/` | Pipelines de GitHub Actions |
| `docker-compose.yml` | Para levantar todo en el computador |

## Cómo ejecutar en el computador

```bash
docker compose up --build
```

- Backend: http://localhost:8080/health
- Servicio IA: http://localhost:8081/health

## Despliegue en Kubernetes (S07)

```bash
kind create cluster --name aulaviva
kubectl apply -k k8s/
kubectl get all -n aulaviva
```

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


---

## Seguridad y DevSecOps - Clase 9

AulaViva incorpora controles de seguridad automatizados
para detectar vulnerabilidades durante el desarrollo.

### Herramientas utilizadas

- **Semgrep (SAST):** análisis estático del código.
- **Trivy (SCA):** detección de vulnerabilidades en dependencias.
- **Gitleaks:** detección de secretos expuestos.
- **CycloneDX:** generación del inventario SBOM.

### Pipeline de seguridad

El workflow `.github/workflows/security.yml`
ejecuta los siguientes controles:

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

El análisis STRIDE de AulaViva se encuentra en:

`docs/threat-model.md`

Este documento identifica amenazas relacionadas con
la suplantación, modificación de datos, repudiación,
divulgación de información, denegación de servicio
y elevación de privilegios.

### Gestión de hallazgos

Los hallazgos HIGH y CRITICAL deben investigarse
y corregirse cuando corresponda.

Cuando una vulnerabilidad no aplique al contexto
del proyecto, se debe documentar la justificación
y su evaluación antes de solicitar una excepción.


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
