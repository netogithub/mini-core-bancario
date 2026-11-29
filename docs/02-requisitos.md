# 02 · Análisis de requisitos

> **Proyecto:** Mini Core Bancario (API de cuentas y transferencias)
> **Versión del documento:** 0.1 · **Fecha:** 26 de noviembre de 2026
> **Etapa del ciclo de desarrollo:** 2 de 7 (Análisis de requisitos)

> ⚠️ Proyecto educativo. Todos los datos son ficticios.

Prioridad con método MoSCoW: **M** (Must, imprescindible), **S** (Should, importante),
**C** (Could, deseable).

---

## 1. Actores y roles

| Rol | Descripción | Puede hacer |
|-----|-------------|-------------|
| `CLIENTE` | Titular de una o más cuentas | Consultar sus cuentas y movimientos, transferir desde sus cuentas |
| `OPERADOR` | Personal de ventanilla simulado | Dar de alta clientes y cuentas, depositar y retirar |
| `AUDITOR` | Revisión y control | Consultar movimientos y auditoría de solo lectura |
| `SISTEMA` | Procesos internos | Registrar auditoría, ejecutar procesos batch (futuro) |

## 2. Glosario

| Término | Significado en este proyecto |
|---------|------------------------------|
| Cuenta | Registro con número, titular, moneda y saldo |
| Movimiento | Asiento en el libro que afecta el saldo de una cuenta |
| Partida doble | Cada operación genera un cargo y un abono que se compensan |
| Idempotencia | Repetir la misma solicitud con la misma llave produce un solo efecto |
| Libro de movimientos | Historial inmutable; las correcciones se hacen con asientos nuevos |
| Saldo disponible | Saldo que se puede usar en retiros y transferencias |

## 3. Requisitos funcionales

### 3.1 Autenticación y usuarios
| ID | Requisito | Prioridad |
|----|-----------|-----------|
| RF-01 | El sistema permite iniciar sesión con usuario y contraseña y devuelve un token JWT con expiración | M |
| RF-02 | El sistema restringe cada endpoint según el rol del usuario | M |
| RF-03 | Las contraseñas se almacenan con hash (BCrypt), nunca en texto plano | M |
| RF-04 | El sistema permite renovar o invalidar sesiones (refresh token o expiración corta) | C |

### 3.2 Clientes
| ID | Requisito | Prioridad |
|----|-----------|-----------|
| RF-10 | Un `OPERADOR` puede registrar un cliente (nombre, correo, teléfono, fecha de nacimiento) | M |
| RF-11 | El sistema valida formato de correo y que no haya clientes duplicados por correo | M |
| RF-12 | Se puede consultar un cliente y listar clientes con paginación y búsqueda por nombre | M |
| RF-13 | Se puede actualizar los datos de contacto de un cliente | S |
| RF-14 | Un cliente puede desactivarse; no se elimina físicamente | S |

### 3.3 Cuentas
| ID | Requisito | Prioridad |
|----|-----------|-----------|
| RF-20 | Un `OPERADOR` puede abrir una cuenta para un cliente con un número único generado por el sistema | M |
| RF-21 | Toda cuenta nueva inicia con saldo 0.00 MXN y estado `ACTIVA` | M |
| RF-22 | Una cuenta puede estar `ACTIVA`, `BLOQUEADA` o `CERRADA` | M |
| RF-23 | Una cuenta bloqueada o cerrada no permite movimientos | M |
| RF-24 | Una cuenta solo puede cerrarse con saldo 0.00 | S |
| RF-25 | Un `CLIENTE` puede consultar el saldo de sus propias cuentas, y solo de las suyas | M |

### 3.4 Operaciones
| ID | Requisito | Prioridad |
|----|-----------|-----------|
| RF-30 | **Depósito:** un `OPERADOR` registra un depósito con monto mayor a cero | M |
| RF-31 | **Retiro:** un `OPERADOR` registra un retiro; no se permite si el saldo resultante es negativo | M |
| RF-32 | **Transferencia:** un `CLIENTE` transfiere de una cuenta propia a otra cuenta existente del sistema | M |
| RF-33 | Toda operación genera movimientos en el libro con partida doble | M |
| RF-34 | Las transferencias y depósitos aceptan una **llave de idempotencia**; repetir la solicitud no duplica el efecto | M |
| RF-35 | Una transferencia es atómica: se aplican cargo y abono, o ninguno | M |
| RF-36 | Existen límites configurables (monto mínimo y máximo por operación, límite diario) | S |
| RF-37 | Una operación puede revertirse mediante un asiento compensatorio, nunca editando ni borrando el original | S |
| RF-38 | Cada operación recibe un identificador de referencia único consultable | M |

### 3.5 Consultas e historial
| ID | Requisito | Prioridad |
|----|-----------|-----------|
| RF-40 | Se puede consultar el historial de movimientos de una cuenta con paginación | M |
| RF-41 | El historial puede filtrarse por rango de fechas, tipo y rango de montos | S |
| RF-42 | El saldo mostrado coincide siempre con la suma del libro de movimientos | M |
| RF-43 | Exportar el estado de cuenta en CSV o PDF | C |

### 3.6 Auditoría
| ID | Requisito | Prioridad |
|----|-----------|-----------|
| RF-50 | Se registra en una bitácora quién realizó cada acción, cuándo y desde qué contexto | M |
| RF-51 | La bitácora no se puede modificar ni borrar desde la API | M |
| RF-52 | Un `AUDITOR` puede consultar la bitácora y los movimientos en modo solo lectura | M |

## 4. Reglas de negocio

| ID | Regla |
|----|-------|
| RN-01 | Todos los montos se manejan con precisión decimal (`BigDecimal`) a 2 decimales y moneda MXN |
| RN-02 | Un monto debe ser mayor a 0.00 |
| RN-03 | Ninguna cuenta puede quedar con saldo negativo |
| RN-04 | No se permite transferir a la misma cuenta de origen |
| RN-05 | Los movimientos del libro nunca se actualizan ni se eliminan; se corrigen con asientos nuevos |
| RN-06 | La suma de cargos y abonos de cada operación es cero (partida doble) |
| RN-07 | Una misma llave de idempotencia con los mismos datos devuelve el resultado original; con datos distintos devuelve conflicto |
| RN-08 | Un cliente solo opera sobre cuentas de las que es titular |
| RN-09 | Los clientes y cuentas se desactivan o cierran; no se borran físicamente |
| RN-10 | Toda acción de escritura genera un registro de auditoría |

## 5. Requisitos no funcionales

| ID | Categoría | Requisito | Cómo se verifica |
|----|-----------|-----------|------------------|
| RNF-01 | Consistencia | Las operaciones con dinero son transaccionales (ACID) | Pruebas de integración |
| RNF-02 | Concurrencia | Operaciones simultáneas sobre una cuenta no producen saldos incorrectos ni negativos | Prueba de concurrencia con hilos |
| RNF-03 | Seguridad | Autenticación JWT, autorización por rol, hash de contraseñas, validación de entrada | Pruebas de seguridad de endpoints |
| RNF-04 | Seguridad | No se registran en logs contraseñas, tokens ni datos personales completos | Revisión de código y de logs |
| RNF-05 | Seguridad | Secretos fuera del repositorio (variables de entorno) | Revisión del repo, `.env.example` |
| RNF-06 | Auditabilidad | Todo cambio queda registrado y es trazable | Pruebas sobre la bitácora |
| RNF-07 | Rendimiento | Consultas de saldo e historial responden en menos de 300 ms con 100 000 movimientos (entorno de desarrollo) | Prueba de carga básica |
| RNF-08 | Disponibilidad | La app expone un endpoint de salud y reinicia limpio tras un fallo | Actuator, healthcheck de Docker |
| RNF-09 | Portabilidad | Todo corre con contenedores y `docker compose up` | Prueba en máquina limpia |
| RNF-10 | Mantenibilidad | Arquitectura por capas, código documentado y cobertura ≥ 70 % en servicios | JaCoCo en CI |
| RNF-11 | Evolución | Esquema de base de datos versionado y reproducible | Migraciones Flyway |
| RNF-12 | Observabilidad | Logs estructurados con un identificador de correlación por solicitud | Revisión de logs |
| RNF-13 | Documentación | API documentada con OpenAPI y decisiones registradas como ADR | Revisión de `docs/` |
| RNF-14 | Calidad de la API | Respuestas de error consistentes con códigos HTTP correctos | Pruebas de integración |

## 6. Historias de usuario con criterios de aceptación

### HU-01 · Transferir dinero
*Como cliente, quiero transferir dinero de mi cuenta a otra cuenta para pagar a alguien.*

Criterios de aceptación:
- **Dado** que mi cuenta tiene saldo suficiente y la cuenta destino existe y está activa,
  **cuando** envío una transferencia válida, **entonces** mi saldo disminuye y el saldo
  destino aumenta en el mismo monto, y recibo un identificador de referencia.
- **Dado** que mi saldo es insuficiente, **cuando** transfiero, **entonces** recibo un
  error claro y ningún saldo cambia.
- **Dado** que envío la misma solicitud dos veces con la misma llave de idempotencia,
  **entonces** la transferencia se aplica una sola vez y recibo el mismo resultado.
- **Dado** que intento transferir desde una cuenta que no es mía, **entonces** recibo
  un error de acceso denegado.
- **Dado** que dos transferencias simultáneas dejarían mi saldo negativo, **entonces**
  solo se aplica la que cabe en el saldo.

### HU-02 · Depositar y retirar
*Como operador, quiero registrar depósitos y retiros para mantener actualizado el saldo del cliente.*

Criterios de aceptación:
- Un depósito con monto mayor a cero aumenta el saldo y genera un movimiento.
- Un retiro que dejaría saldo negativo se rechaza sin cambiar nada.
- Operar sobre una cuenta bloqueada o cerrada se rechaza con un mensaje claro.
- Montos con más de 2 decimales, cero o negativos se rechazan con error de validación.

### HU-03 · Consultar saldo e historial
*Como cliente, quiero ver mi saldo y mis movimientos para saber qué ha pasado con mi dinero.*

Criterios de aceptación:
- Solo veo cuentas de las que soy titular.
- El historial viene paginado y ordenado del más reciente al más antiguo.
- El saldo coincide con la suma de los movimientos de la cuenta.

### HU-04 · Dar de alta clientes y cuentas
*Como operador, quiero registrar clientes y abrir cuentas para que puedan operar.*

Criterios de aceptación:
- No se puede registrar dos clientes con el mismo correo.
- Una cuenta nueva inicia con saldo 0.00 y estado activa.
- Cada alta queda registrada en la bitácora.

### HU-05 · Auditar la operación
*Como auditor, quiero revisar movimientos y bitácora para verificar que todo es trazable.*

Criterios de aceptación:
- Solo tengo acceso de lectura.
- Puedo ver quién hizo cada acción, cuándo y sobre qué recurso.
- Los registros no pueden alterarse desde la API.

## 7. Casos límite y de error a considerar

- Monto con decimales de más, negativo, cero o excesivamente grande.
- Transferencia entre la misma cuenta.
- Cuenta destino inexistente, bloqueada o cerrada.
- Reintento de la misma solicitud (misma llave de idempotencia, mismos datos y datos distintos).
- Dos operaciones simultáneas sobre la misma cuenta, y dos transferencias cruzadas
  (A→B y B→A) al mismo tiempo, que podrían causar interbloqueo.
- Fallo a mitad de una transferencia (debe revertirse todo).
- Token vencido, manipulado o ausente.
- Cliente que intenta ver o usar cuentas ajenas.

## 8. Supuestos de los requisitos

- Una sola moneda (MXN) y sin comisiones ni intereses.
- Las cuentas son internas al sistema; no hay transferencias a otros bancos.
- La autenticación de clientes es simplificada (sin segundo factor).

## 9. Matriz de trazabilidad (requisito → fase)

| Requisitos | Se diseñan en | Se implementan en | Se prueban en |
|------------|---------------|-------------------|----------------|
| RF-10 a RF-14, RF-20 a RF-25 | Fase 1 | Fase 3 | Fases 3 y 6 |
| RF-30 a RF-38, RF-40 a RF-42, RN-01 a RN-07 | Fase 1 | Fase 4 | Fases 4 y 6 |
| RF-01 a RF-04, RF-50 a RF-52, RNF-03, RNF-04 | Fase 1 | Fase 5 | Fases 5 y 6 |
| RNF-01, RNF-02, RNF-07, RNF-10 | Fase 1 | Fases 3–4 | Fase 6 |
| RNF-08, RNF-09, RNF-11, RNF-12 | Fase 1 | Fase 2 | Fases 2 y 7 |
| RNF-13 | Fase 1 | Todas | Revisión continua |
| RF-43, RF-04 (opcionales) | — | Fase 8 | Fase 8 |

## 10. Preguntas abiertas (resolver en el Diseño)

1. ¿SQL Server o PostgreSQL? (se decide con un ADR)
2. ¿Bloqueo optimista o pesimista para los saldos?
3. ¿El saldo se guarda como columna calculada o se deriva solo del libro?
4. ¿Formato de las llaves de idempotencia y por cuánto tiempo se conservan?
5. ¿Esquema de paginación (por página o por cursor)?

## 11. Registro de cambios del documento

| Versión | Fecha | Cambio |
|---------|-------|--------|
| 0.1 | 2026-11-26 | Versión inicial |