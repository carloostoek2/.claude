---
name: test-quality-flow
description: >
  Flujo estructurado y disciplinado para escribir o revisar tests de calidad.
  Usa esta skill siempre que el usuario mencione escribir tests, revisar tests,
  ampliar cobertura, validar tests existentes, o cualquier trabajo relacionado
  con testing (unitario, integración, e2e). También actívala cuando el usuario
  diga "hay que subir el coverage", "implementar tests", "revisar que los tests
  estén bien", o simplemente "hacer tests para X". El objetivo es que los tests
  validen comportamiento correcto, no que documenten código roto.
  IMPORTANTE: No empieces a escribir código de tests hasta completar las fases
  previas de especificación y análisis.
---

# Test Quality Flow

Flujo disciplinado de 5 fases para escribir tests que realmente validen comportamiento correcto.
El principio central: **los tests se escriben contra especificaciones, no contra código**.

---

## Reglas Globales

- **Nunca escribir código de test antes de completar la Fase 2 (Especificación)**
- Si el comportamiento esperado no está claro → preguntar antes de continuar
- Cada test debe poder FALLAR si el código está mal. Si no puede fallar, no sirve
- La cobertura es una métrica de cantidad, no de calidad. No es el objetivo final

---

## Fase 0 — Contexto y Alcance

Antes de cualquier otra cosa, entender qué se va a testear.

**Preguntas a responder (buscar en el código o preguntar al usuario):**

1. ¿Qué módulo/función/clase se va a testear?
2. ¿Cuál es el propósito de negocio de ese código? (no técnico — qué problema resuelve)
3. ¿Ya existen tests para esto? ¿Qué cubren actualmente?
4. ¿Hay alguna área que se sabe que está incompleta o con bugs conocidos?

**Output de esta fase:**
- Lista de módulos/funciones a testear en esta sesión
- Breve descripción de propósito de negocio de cada uno
- Inventario de tests existentes (si los hay)

---

## Fase 1 — Análisis del Código (con escepticismo)

Leer el código **sin asumir que está correcto**. El objetivo es entender qué hace, no validarlo.

**Proceso:**
1. Leer la implementación completa del módulo
2. Identificar todos los caminos posibles (happy path, errores, edge cases)
3. Marcar cualquier comportamiento que parezca sospechoso o incompleto
4. Identificar dependencias externas (DB, APIs, servicios de Telegram, etc.)

**Señales de alerta a documentar:**
- Condicionales que nunca se ejecutarían
- Errores que se silencian sin manejo
- Valores de retorno inconsistentes
- Lógica que parece asumir condiciones que podrían no cumplirse

**Output de esta fase:**
- Mapa de caminos de ejecución del módulo
- Lista de señales de alerta encontradas (si las hay)
- Lista de dependencias que necesitan mock/stub

---

## Fase 2 — Especificación del Comportamiento Esperado

**Esta es la fase más importante.** Aquí se define qué debería hacer el código, independientemente de lo que hace.

**Para cada función/módulo a testear, definir:**

```
FUNCIÓN: [nombre]
PROPÓSITO: [qué problema resuelve en 1 línea]

HAPPY PATH:
  Dado: [condiciones iniciales]
  Cuando: [acción o input]
  Entonces: [resultado esperado]

CASOS DE ERROR:
  Dado: [condición que genera error]
  Cuando: [acción]
  Entonces: [cómo debería manejarse el error]

EDGE CASES:
  - [caso límite 1] → [resultado esperado]
  - [caso límite 2] → [resultado esperado]
```

**Si el comportamiento esperado no está claro → PARAR y preguntar al usuario.**

Preguntas tipo:
- "¿Qué debería pasar si el usuario envía este comando sin haber hecho onboarding?"
- "¿Este comando debería funcionar en grupos o solo en chats privados?"
- "Si la DB falla aquí, ¿el bot debe notificar al usuario o silenciar el error?"

**NO continuar a Fase 3 hasta tener la especificación completa.**

**Output de esta fase:**
- Especificación escrita en formato Given/When/Then para cada caso
- Lista de preguntas respondidas por el usuario (documentadas)

---

## Fase 3 — Diseño de los Tests

Con la especificación lista, diseñar los tests **antes** de escribir código.

**Para cada caso especificado:**
1. Nombrar el test de forma descriptiva: `should_[resultado]_when_[condición]`
2. Definir qué mocks/stubs son necesarios
3. Definir el assert principal (qué exactamente valida este test)
4. Clasificar por prioridad: **Crítico / Normal / Bajo**
   - Crítico: lógica de negocio central, seguridad, flujos de dinero/datos
   - Normal: flujos secundarios, manejo de errores
   - Bajo: edge cases menores, mensajes de texto

**Checklist de diseño por test:**
- [ ] ¿Este test puede fallar si el código está mal?
- [ ] ¿El assert valida el comportamiento, no la implementación interna?
- [ ] ¿Cada mock es **estrictamente necesario** (borde externo fuera de alcance) o **sustituye lógica que debería ejecutarse en realidad**? (si es lo segundo → prohibido; ver `~/.grok/skills/hardener-agile/references/mock-audit.md`)
- [ ] ¿Los mocks permitidos solo cubren IO externo (Telegram, entrega, notify) o inyectan implementación **real**?
- [ ] ¿El nombre del test explica qué valida sin leer el código?

**Output de esta fase:**
- Lista de tests diseñados con nombre, clasificación y assert principal
- Lista de mocks necesarios

---

## Fase 4 — Implementación

Ahora sí, escribir el código de los tests.

**Orden de implementación:**
1. Primero los tests Críticos
2. Luego Normal
3. Por último Bajo

**Estructura de cada test:**
```
// Arrange — preparar condiciones
// Act — ejecutar la acción
// Assert — verificar resultado esperado
```

**Durante la implementación, verificar:**
- El test falla ANTES de tener el código correcto (o con código intencionalmente roto)
- El mock no está devolviendo exactamente lo que el código espera "magicamente"
- El assert es sobre el OUTPUT o EFECTO, no sobre detalles internos de implementación

---

## Fase 5 — Validación de los Tests

Los tests están escritos. Ahora verificar que realmente funcionan como guardián.

**Técnica de validación manual (mutation testing lite):**

Para cada test crítico:
1. Comentar o modificar la línea clave del código que ese test debería proteger
2. Ejecutar el test — **debe fallar**
3. Restaurar el código
4. Si el test NO falla con el código roto → el test no sirve, revisar el assert

**Checklist final por módulo:**
- [ ] Todos los tests críticos pasan con código correcto
- [ ] Al menos los tests críticos fallan con código intencionalmente roto
- [ ] No hay tests que pasen incondicionalmente (sin importar qué haga el código)
- [ ] Cada test tiene un nombre que explica qué valida
- [ ] Los mocks representan comportamiento real del sistema

**Output de esta fase:**
- Reporte de tests implementados vs diseñados
- Lista de casos donde el test no falló al romper el código (requieren revisión)
- Cobertura resultante (como consecuencia, no como objetivo)

---

## Resumen del Flujo

```
Fase 0: Contexto     → ¿Qué se testea y para qué?
Fase 1: Análisis     → ¿Qué hace el código? (sin confiar en él)
Fase 2: Specs        → ¿Qué DEBERÍA hacer? ← la más importante
Fase 3: Diseño       → ¿Cómo se testea cada caso?
Fase 4: Implementación → Escribir los tests
Fase 5: Validación   → ¿Los tests realmente protegen?
```

**Ninguna fase se salta. Si falta información para completar una fase, se pregunta antes de avanzar.**
