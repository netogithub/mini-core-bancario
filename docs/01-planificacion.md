# 01 · Planificación

> **Proyecto:** Mini Core Bancario (API de cuentas y transferencias)
> **Autor:** Ernesto · **Versión del documento:** 0.1 · **Fecha:** 26 de noviembre de 2026
> **Etapa del ciclo de desarrollo:** 1 de 7 (Planificación)

> ⚠️ **Aviso:** proyecto educativo y de portafolio. No usa datos reales, no está
> afiliado a ninguna institución financiera y no debe usarse para manejar dinero real.

---

## 1. Resumen del proyecto

Una API REST que simula las operaciones centrales de un banco: alta de clientes y
cuentas, depósitos, retiros y transferencias entre cuentas, con historial de
movimientos que no se modifica, control de acceso por roles y auditoría.

El objetivo técnico no es tener muchas funciones, sino **resolver bien los problemas
propios de manejar dinero**: exactitud en los montos, transacciones atómicas,
operaciones idempotentes, concurrencia, trazabilidad y seguridad.

## 2. Objetivos

### 2.1 Objetivo general
Construir y desplegar, en contenedores, una API bancaria sencilla pero consistente,
documentando todo el ciclo de desarrollo, como proyecto de portafolio profesional.

### 2.2 Objetivos específicos
| ID | Objetivo | Medible por |
|----|----------|-------------|
| OBJ-1 | Aplicar las 7 etapas del ciclo de desarrollo con documentación en cada una | Carpeta `docs/` completa y un tag de Git por fase |
| OBJ-2 | Garantizar consistencia en las operaciones con dinero | Pruebas de transferencia atómica y de concurrencia en verde |
| OBJ-3 | Entorno reproducible con contenedores | `docker compose up` levanta app y base de datos con un solo comando |
| OBJ-4 | Seguridad y auditoría básicas | Endpoints protegidos por rol y registro de auditoría |
| OBJ-5 | Calidad verificable | Cobertura de pruebas ≥ 70 % en la capa de servicios |
| OBJ-6 | Despliegue accesible | URL pública o demostración grabada con la versión `v1.0.0` |
| OBJ-7 | Portafolio entendible en 5 minutos | README claro, diagramas y sección "Lo aprendido" por fase |

## 3. Alcance

### 3.1 Dentro del alcance
- Gestión de clientes y cuentas (una moneda: MXN).
- Depósito, retiro y transferencia entre cuentas propias del sistema.
- Libro de movimientos inmutable con partida doble.
- Consulta de saldo y de historial con paginación.
- Autenticación con JWT y roles: `CLIENTE`, `OPERADOR`, `AUDITOR`.
- Registro de auditoría.
- Migraciones de base de datos versionadas.
- Pruebas unitarias, de integración y de concurrencia.
- Contenedores para desarrollo y para despliegue, y CI/CD con GitHub Actions.
- Documentación: requisitos, diseño, API (OpenAPI) y decisiones (ADR).

### 3.2 Fuera del alcance (por ahora)
- Integración con SPEI, CLABE real, tarjetas, pagos de servicios o cualquier red externa.
- Múltiples monedas y tipos de cambio.
- Intereses, comisiones, créditos y cobranza (posibles mejoras futuras).
- Cumplimiento regulatorio real (KYC/AML, PLD, normativa de CNBV).
- Aplicación móvil. El frontend es opcional y mínimo (Angular, solo si sobra tiempo).
- Alta disponibilidad, balanceo de carga y alta escala.

### 3.3 Mejoras opcionales (posteriores a `v1.0.0`)
Estados de cuenta en PDF/CSV, proceso batch de conciliación con exportación por SFTP,
frontend básico en Angular, métricas con Prometheus/Grafana.

## 4. Supuestos y restricciones

**Supuestos**
- Desarrollo individual, con dedicación parcial.
- Se usan únicamente herramientas gratuitas o de bajo costo.
- Los datos son ficticios (generados para pruebas).

**Restricciones**
- Tiempo limitado: hay que priorizar un MVP presentable antes de postular.
- Una sola persona implementa, prueba, documenta y despliega.
- El stack está definido de antemano para alinearse con el perfil de la vacante.

## 5. Stack tecnológico

| Capa | Tecnología | Motivo |
|------|-----------|--------|
| Lenguaje | Java (versión LTS vigente) | Requisito indispensable de la vacante |
| Framework | Spring Boot, Spring Data JPA, Spring Security | Deseable en la vacante; estándar en banca |
| Base de datos | SQL Server (alternativa: PostgreSQL) | T-SQL cercano a Sybase |
| Migraciones | Flyway | Cambios de esquema versionados y auditables |
| Pruebas | JUnit 5, Mockito, Testcontainers, JaCoCo | Pruebas con base de datos real y medición de cobertura |
| Contenedores | Docker y Docker Compose | Entorno reproducible y despliegue |
| CI/CD | GitHub Actions + GitHub Container Registry | Automatización sin costo |
| Documentación | Markdown, Mermaid, OpenAPI | Se renderiza directo en GitHub |

> La elección definitiva de motor de base de datos se registra como ADR en la
> Fase 1 (Diseño).

## 6. Viabilidad

- **Técnica:** viable. Python/Django, C/C++ y SQL ya practicados; Java y Spring Boot
  son la brecha principal y se cubren en la primera etapa de estudio.
- **Económica:** viable (ver presupuesto).
- **Operativa:** viable con un flujo de trabajo por ramas, un PR por fase y tags.
- **Principal incertidumbre:** el tiempo de aprendizaje de Spring Boot y de
  concurrencia en bases de datos.

## 7. Presupuesto

| Concepto | Costo estimado |
|----------|---------------|
| Herramientas de desarrollo (IDE, Docker Desktop o Docker Engine, Git) | $0 |
| GitHub (repo, Actions, Container Registry) | $0 |
| Base de datos en contenedor | $0 |
| Despliegue (VPS económico o servicio gratuito/de bajo costo) | $0 – [definir] MXN/mes |
| Dominio (opcional) | [definir] |

## 8. Plan de fases y plazos

> Las duraciones son estimaciones iniciales y se ajustan al terminar cada fase.
> El MVP presentable incluye las fases 0 a 4, pruebas básicas y el despliegue (fase 7).

| Fase | Etapa del ciclo | Entregable principal | Tag | Estimado | Inicio | Fin |
|------|-----------------|----------------------|-----|----------|--------|-----|
| 0 | 1 Planificación y 2 Requisitos | `docs/01` y `docs/02` | `v0.1-docs` | 1–2 días | [fecha] | [fecha] |
| 1 | 3 Diseño | `docs/03-diseno.md`, ER, OpenAPI, ADR | `v0.2-diseno` | 2–3 días | | |
| 2 | Entorno | Dockerfile, Compose, Flyway, Actuator | `v0.3-entorno` | 1–2 días | | |
| 3 | 4 Desarrollo (núcleo) | CRUD de clientes y cuentas | `v0.4-nucleo` | 3–4 días | | |
| 4 | 4 Desarrollo (operaciones) | Depósito, retiro, transferencia, libro | `v0.5-transacciones` | 4–5 días | | |
| 5 | 4 Desarrollo (seguridad) | JWT, roles, auditoría | `v0.6-seguridad` | 3 días | | |
| 6 | 5 Pruebas | Integración, concurrencia, cobertura | `v0.7-pruebas` | 3 días | | |
| 7 | 6 Implementación | CI/CD, imagen publicada, despliegue | `v1.0.0` | 2–3 días | | |
| 8 | 7 Mantenimiento | Changelog, logs, métricas, mejoras | `v1.x` | continuo | | |

## 9. Flujo de trabajo en Git

- Rama principal: `main` (siempre estable).
- Una rama por fase o tarea: `fase/0-docs`, `fase/3-nucleo`, `feat/transferencias`.
- Un Pull Request por fase hacia `main`, con descripción de lo hecho y de lo aprendido.
- Commits pequeños con prefijos: `feat:`, `fix:`, `docs:`, `test:`, `chore:`, `refactor:`.
- Un tag al cerrar cada fase (ver tabla de plazos).
- Issues de GitHub para pendientes y mejoras futuras.

## 10. Estructura inicial del repositorio

```text
mini-core-bancario/
├── README.md
├── CHANGELOG.md
├── LICENSE
├── .gitignore
├── .env.example
└── docs/
    ├── 01-planificacion.md
    ├── 02-requisitos.md
    ├── 03-diseno.md          (Fase 1)
    └── adr/                  (Fase 1)
```

## 11. Riesgos

Probabilidad (P) e impacto (I): Alta / Media / Baja.

| ID | Riesgo | P | I | Mitigación |
|----|--------|---|---|-----------|
| R-1 | Curva de aprendizaje de Java y Spring Boot más larga de lo previsto | M | A | Estudiar primero lo indispensable; construir en vertical, funcionalidad por funcionalidad |
| R-2 | Alcance excesivo (agregar funciones sin terminar lo esencial) | A | A | Respetar el alcance y el MVP; lo nuevo va a issues como mejora futura |
| R-3 | Errores de concurrencia o de redondeo en los saldos | M | A | `BigDecimal`, bloqueo de filas, pruebas de concurrencia desde la Fase 4 |
| R-4 | Pérdida de motivación o pausas largas | M | M | Fases cortas con entregable claro; tag y commit al cerrar cada una |
| R-5 | Problemas con contenedores (primera vez) | M | M | Fase 2 dedicada solo al entorno; documentar el paso a paso en el README |
| R-6 | Exposición accidental de secretos en el repositorio | B | A | `.env` en `.gitignore`, `.env.example` sin valores reales, revisión antes de cada push |
| R-7 | Costos de despliegue | B | M | Empezar con opciones gratuitas; el despliegue en VPS es opcional |
| R-8 | Confusión con una institución real (nombres, logos) | B | M | Nombre genérico, aviso educativo en el README, sin marcas |

## 12. Definición de terminado (DoD)

Una fase se cierra solo si:
1. El entregable está en `main` mediante Pull Request.
2. La documentación de la fase está actualizada.
3. Las pruebas existentes pasan y las nuevas cubren lo agregado.
4. El README refleja el estado actual.
5. Se creó el tag de la fase y se añadió "Lo aprendido" al README o al PR.

## 13. Criterios de éxito del proyecto

- [ ] `docker compose up` deja la API funcionando desde cero.
- [ ] Una transferencia es atómica, idempotente y soporta operaciones simultáneas.
- [ ] El historial de movimientos no se puede editar ni borrar.
- [ ] Los endpoints están protegidos por rol.
- [ ] El pipeline de CI compila, prueba y construye la imagen en cada push.
- [ ] Un reclutador entiende qué hace el proyecto en cinco minutos desde el README.

## 14. Registro de cambios del documento

| Versión | Fecha | Cambio |
|---------|-------|--------|
| 0.1 | 2026-11-26 | Versión inicial |