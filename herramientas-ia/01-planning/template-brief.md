# Technical Brief

## 1. Título de la tarea

Nombre claro y específico de la funcionalidad o servicio a implementar.

Ejemplos:
- Servicio Desacoplado de Cálculo de Impuestos
- Sistema de Validación de Datos con Estrategias Reutilizables

---

## 2. Contexto

Describe el problema actual y por qué se necesita esta solución.

Incluye:

- Cómo funciona el sistema actualmente
- Qué problema existe (acoplamiento, deuda técnica, escalabilidad, etc.)
- Qué se busca lograr con esta implementación

Ejemplo de estructura:

El sistema actual \***\*\_\_\_\_\*\***.
Esto genera problemas como \***\*\_\_\_\_\*\***.

El objetivo de esta tarea es \***\*\_\_\_\_\*\*** para mejorar \***\*\_\_\_\_\*\***.

---

## 3. Requerimientos técnicos

### Lenguaje / Stack

- Lenguaje:
- Versión mínima:
- Framework (si aplica):

Ejemplo:

- Python 3.9+
- FastAPI
- PostgreSQL

---

### Arquitectura

Describe patrones o principios a usar y condiciones de implementación.

Ejemplo:

**Patrones:**
- Clean Architecture
- Strategy Pattern
- Dependency Injection
- Stateless service

**Condiciones:**
- Separación clara entre capas (domain, service, infrastructure)
- Inyección de dependencias desde la capa superior
- Estrategias intercambiables sin modificar código cliente
- Sin efectos secundarios durante ejecución

---

### Input esperado

Define los datos de entrada.

Ejemplo:

```python
InputObject
- field_1: type
- field_2: type
```

### Output esperado

Define la estructura y formato de los datos de salida.

Ejemplo:

```python
OutputObject
- result: type
- status: bool
- metadata: Optional[dict]
```

### 4. Constraints (Restricciones)

- No usar librerías externas salvo las aprobadas por el equipo.
- Implementar type hints en todo el código.
- Seguir principios SOLID y buenas prácticas del lenguaje.
- Separar claramente el dominio, estrategias y servicios principales.

### 5. Definition of Done (DoD)

El trabajo se considera terminado cuando:

- El código pasa linters y convenciones de estilo adoptadas por el equipo (ej: flake8, black).
- La cobertura de tests unitarios es al menos 90%.
- El código ha sido revisado y aprobado por al menos un reviewer (Code Review).
- Todos los errores y excepciones están identificados y manejados explícitamente con logs apropiados (Error Handling).