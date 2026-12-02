# ADR 0006: Seguridad de la cadena de suministro (DevSecOps S10)

## Estado

Aceptada como diseño de pipeline. La firma, la attestation y los controles de admisión se consideran efectivos cuando el workflow de GitHub Actions y el cluster los ejecuten correctamente.

## Contexto

AulaViva publica dos imágenes OCI en GHCR: backend Node.js y ai-service Python. El repositorio ya utiliza GitHub Actions, Docker multi-stage, Terraform, Kubernetes y Kustomize. La sesión 10 solicita escaneo de IaC, escaneo de imágenes, DAST, firma keyless, provenance SLSA nivel 2, verificación de firma, política de admisión y tres reglas Falco.

La plataforma protege información de estudiantes y docentes. Por ello, una imagen publicada no debe considerarse confiable solo por existir en el registro.

## Decisión

1. **IaC:** Checkov analiza `terraform/` en pull requests y pushes a `main`. El job es bloqueante (`soft_fail: false`).
2. **Contenedores:** Trivy analiza las imágenes locales de `backend` y `ai-service` después de construirlas. Los hallazgos HIGH y CRITICAL con corrección disponible bloquean el flujo (`ignore-unfixed: true`, `exit-code: 1`).
3. **Publicación y firma:** solo después de completar los escaneos se publican los artefactos de imagen y, en push a `main`, se firman por digest usando Cosign keyless con el token OIDC de GitHub Actions. No se guardan claves privadas de firma en Secrets.
4. **Provenance:** se adjunta una attestation SLSA provenance con `cosign attest --type slsaprovenance`. El build se ejecuta en un servicio hospedado y la identidad del workflow queda ligada al certificado OIDC. El objetivo es SLSA nivel 2; no se afirma nivel 3.
5. **Verificación:** el mismo job verifica la firma y la attestation usando la identidad exacta del workflow y el issuer `https://token.actions.githubusercontent.com`.
6. **DAST:** OWASP ZAP baseline se ejecuta contra `vars.STAGING_URL` si se configura. Si no existe, el workflow levanta backend y ai-service con Docker Compose y escanea el backend local. El objetivo es detectar alertas WARN o superiores, con timeout de cinco minutos.
7. **Admisión:** Kyverno aplica una ClusterPolicy en el namespace `aulaviva` que exige firma keyless y provenance SLSA de las imágenes AulaViva. Los Pods que no cumplan no deben ser admitidos.
8. **Runtime:** Falco incorpora tres reglas enfocadas en el namespace `aulaviva`: shell en contenedor, escritura bajo `/etc` y conexión saliente hacia redes externas.

## Identidad de confianza

- Repositorio: `gerardogonzalez0264gg/Aula_Viva`.
- Workflow permitido: `.github/workflows/devsecops-s10.yml`.
- Rama de publicación: `main`.
- Identidad de certificado: `https://github.com/gerardogonzalez0264gg/Aula_Viva/.github/workflows/devsecops-s10.yml@refs/heads/main`.
- Issuer OIDC: `https://token.actions.githubusercontent.com`.
- Registro: `ghcr.io/gerardogonzalez0264gg`.

La policy de admisión se limita a imágenes `ghcr.io/gerardogonzalez0264gg/aulaviva-*` y al namespace `aulaviva`.

## Excepciones

No se agregan excepciones automáticas para Checkov ni Trivy. Cualquier futura exclusión debe incorporarse mediante pull request y justificarse en un ADR o actualizar este ADR, indicando el control, el motivo, el riesgo residual, el responsable y la fecha de revisión. No se deben introducir `skip_check` sin justificación.

## Consecuencias

### Positivas

- La publicación queda condicionada a escaneos de IaC y contenedores.
- Las imágenes publicadas en la rama principal quedan firmadas por digest.
- La provenance permite relacionar imagen, commit, workflow y ejecución.
- Kyverno verifica firma y attestation antes de admitir workloads AulaViva.
- Falco detecta comportamientos relevantes durante la ejecución.

### Costos y límites

- DAST necesita staging accesible y datos sintéticos para probar la aplicación real. El fallback local cubre el backend mínimo y no sustituye un staging representativo.
- La policy Kyverno requiere Kyverno instalado y permisos para crear ClusterPolicy.
- Las reglas Falco requieren Falco desplegado y cargadas en su configuración.
- Los escaneos pueden requerir mantenimiento por cambios de CVE, reglas y versiones de herramientas.
- El flujo no demuestra SLSA nivel 3 ni reemplaza revisión de código, pruebas funcionales o gestión de secretos.

## Validación operativa

Antes de considerar el control activo en producción, comprobar:
- Workflow verde para `iac-scan`, ambos `container-scan`, `sign-and-attest` y `dast`.
- `cosign verify` y `cosign verify-attestation` exitosos para cada digest publicado.
- Kyverno rechaza una imagen AulaViva sin firma válida y admite la firmada.
- Falco carga las tres reglas y genera eventos de prueba controlados.

## Referencias

- Sesión 10: DevSecOps II, DAST, IaC scanning, supply chain security.
- Sigstore Cosign: keyless signing y attestations.
- SLSA provenance: nivel 2.
- Kyverno: verifyImages y attestors keyless.
- Falco: reglas de detección en runtime.
