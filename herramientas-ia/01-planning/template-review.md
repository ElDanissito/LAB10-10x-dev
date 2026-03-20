# Checklist de Revisión

## 1. Alucinaciones de librerías

### Pregunta clave

¿Ese import realmente existe?

La IA puede inventar:

- librerías
- funciones
- APIs
- métodos

**Verificar:**

- documentación oficial
- existencia real del paquete
- compatibilidad con la versión usada

### Checklist

- [ ] Los imports existen
- [ ] Las funciones usadas son reales
- [ ] La API corresponde a la versión actual

## 2. Lógica de negocio sutil

### Pregunta clave

¿La lógica es realmente correcta?

**Errores comunes generados por IA:**

- cálculos incorrectos
- redondeos incorrectos
- manejo incorrecto de fechas
- uso de float para dinero

### Checklist

- [ ] Los cálculos son correctos
- [ ] El manejo de fechas es consistente
- [ ] No se usa float para dinero
- [ ] Edge cases están contemplados

## 3. Error Handling y Logging

### Pregunta clave

¿Todos los errores posibles están identificados y manejados?

**Revisar:**

- excepciones esperadas documentadas
- manejo explícito de errores (try-catch/except)
- logs informativos sin exponer datos sensibles
- mensajes de error claros para debugging

### Checklist

- [ ] Todas las excepciones esperadas están identificadas
- [ ] Los errores se manejan explícitamente (no silenciosos)
- [ ] Hay logs apropiados en puntos críticos
- [ ] Los logs NO exponen credenciales, tokens o datos sensibles
- [ ] Los mensajes de error son claros y útiles

## 4. Edge Cases y Robustez

### Pregunta clave

¿El código maneja correctamente casos límite e inesperados?

**Casos a validar:**

- inputs nulos, vacíos o indefinidos
- valores extremos (mínimo, máximo, cero)
- estados inconsistentes
- condiciones límite y transiciones
- divisiones entre cero, índices fuera de rango

### Checklist

- [ ] Inputs nulos/vacíos se validan
- [ ] Valores extremos se manejan correctamente
- [ ] No hay divisiones entre cero sin validación
- [ ] No hay acceso a índices sin verificación
- [ ] Estados inconsistentes se detectan

## 5. Seguridad

### Pregunta clave

¿El código introduce riesgos de seguridad?

La IA puede generar código funcional pero inseguro.

**Revisar:**

- validación de inputs
- inyección (SQL, comandos, etc.)
- exposición de secretos
- manejo de datos sensibles

### Checklist

- [ ] Inputs están validados
- [ ] No hay riesgo de inyección
- [ ] No se exponen credenciales
- [ ] No se filtran datos sensibles

## 6. Context window

### Pregunta clave

¿La IA olvidó algo del brief?

Cuando el contexto es largo la IA puede ignorar:

- constraints
- decisiones arquitectónicas
- requisitos técnicos
- Definition of Done

### Checklist

- [ ] El código respeta el brief original
- [ ] Se cumplen los constraints definidos
- [ ] No se agregaron dependencias innecesarias
- [ ] Se cumple la Definition of Done

## 7. Punto personalizado del proyecto

Este punto depende de tu stack específico y requisitos arquitectónicos.

**Instrucciones:**

Define según tu proyecto: ¿qué aspectos técnicos son críticos para revisar?

**Ejemplos según stack:**

**Python/FastAPI:**
- [ ] Type hints al 100% en funciones/clases
- [ ] Docstrings con ejemplos de uso
- [ ] Cobertura de tests ≥ 90%
- [ ] Compatibilidad con arquitectura limpia

**Frontend/TypeScript:**
- [ ] Props tipadas correctamente
- [ ] Manejo de estados consistente
- [ ] No hay memory leaks en efectos
- [ ] Performance aceptable (no re-renders innecesarios)

**General:**
- [ ] Código sigue convenciones del equipo
- [ ] Métricas/observabilidad si aplica
- [ ] Performance sin degradación
- [ ] Compatibilidad backward si es necesario

**Personaliza para tu proyecto:** ________________

## Resultado del Review

- [ ] El código pasa los 7 puntos del protocolo
- [ ] Se hicieron correcciones necesarias
- [ ] El código está listo para commit

**Reviewer:** ____________________  
**Fecha:** ____________________

---
