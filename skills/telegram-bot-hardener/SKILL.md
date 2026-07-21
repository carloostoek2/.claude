---
name: telegram-bot-hardener
description: >
  Robustece y lleva a nivel empresarial bots de Telegram escritos en Python con aiogram 3
  o python-telegram-bot (PTB) v20+. Usa esta skill siempre que el usuario quiera: analizar
  la arquitectura de su bot, detectar código frágil o acoplado, generar tests
  (pytest + pytest-asyncio), proponer refactorizaciones, revisar patrones de diseño, o blindar
  módulos como gamificación, narrativa, administración de canales o minijuegos. Actívala también
  cuando el usuario diga "el bot se rompe", "algo se descompone", "quiero tests", "quiero
  refactorizar", "cómo mejoro mi bot", o simplemente suba archivos .py de un bot de Telegram.
---

# Telegram Bot Hardener

Skill para analizar, fortalecer y testear bots de Telegram (Python).
Soporta **aiogram 3** y **python-telegram-bot (PTB) v20+**.

El análisis se bifurca según el framework detectado en el código del usuario.

---

## 1. Orientación inicial

### Framework detection

Determina qué framework usa el proyecto ANTES de cualquier acción:

| Import | Framework |
|---|---|
| `from aiogram import ...` | aiogram 3 |
| `from telegram.ext import ...` o `from telegram import ...` | PTB v20+ |
| Ambos o ninguno | Leer archivos para confirmar |

### Situaciones

| Situación | Acción |
|---|---|
| Sube archivos .py | Detectar framework → análisis completo (ver §3) |
| Describe el problema sin código | Pedir que comparta los archivos relevantes |
| Pide tests específicos | Ir directo a §5 |
| Pide mejoras de arquitectura | Ir directo a §6 |
| Quiere solo detectar problemas | Ejecutar `scripts/analyze_codebase.py` (ver §2) |

**El bot tiene tres sistemas principales a tener en cuenta siempre:**
- `channel_admin` — gestión de canales VIP y gratuito
- `gamification` — puntos, recompensas, interacción de usuario
- `narrative` — historia ramificada, arquetipos, minijuegos

---

## 2. Script de análisis rápido

Ejecuta esto primero si tienes acceso a los archivos del proyecto:

```bash
python telegram-bot-hardener/scripts/analyze_codebase.py <ruta_del_proyecto>
```

Detecta automáticamente: imports circulares, funciones >50 líneas, acoplamiento entre módulos,
ausencia de manejo de errores, handlers sin separación de lógica de negocio.

---

## 3. Análisis de arquitectura

Lee `references/architecture-patterns.md` para el catálogo completo de patrones.

### Checklist de diagnóstico rápido

Revisa cada archivo buscando estas señales de fragilidad:

**Acoplamiento duro (alta prioridad)**
- [ ] ¿Los handlers llaman directamente a funciones de otros módulos sin interfaces?
- [ ] ¿Se importan objetos de estado entre módulos distintos? (`FSMContext`/`State` en aiogram, `user_data` keys en PTB)
- [ ] ¿La lógica de negocio está dentro de los handlers?
- [ ] ¿Se comparten variables globales entre sistemas (gamificación ↔ narrativa)?

**Manejo de errores (alta prioridad)**
- [ ] ¿Existen bloques `try/except` genéricos que silencian errores?
- [ ] ¿Las llamadas a DB/API externas tienen manejo de reconexión?
- [ ] **aiogram**: ¿Los callbacks tienen `answer()` garantizado aunque falle la lógica?
- [ ] **PTB**: ¿Existe `add_error_handler()` global? (ver `references/python-telegram-bot-patterns.md`)
- [ ] **PTB**: ¿Los `ConversationHandler` tienen `fallbacks` y `conversation_timeout`?

**Testabilidad (media prioridad)**
- [ ] ¿Las funciones reciben sus dependencias por parámetro (inyección) o las crean internamente?
- [ ] ¿Existe lógica de negocio pura (sin `bot`, `message`, `callback`) que pueda testearse sola?
- [ ] ¿Los accesos a DB están abstraídos en un repositorio o se hacen inline?

**Consistencia de estado (alta prioridad para gamificación + narrativa)**
- [ ] ¿Las transacciones de puntos son atómicas?
- [ ] ¿El FSM/ConversationHandler puede quedar en estado incoherente si un handler falla a mitad?
- [ ] ¿Hay validación de que un usuario no pueda ejecutar dos acciones simultáneas?
- [ ] **PTB**: ¿Los `CallbackQueryHandler` tienen `pattern` o matchean todo? (sin pattern, cualquier callback los activa)

---

## 4. Patrones de refactorización a proponer

Lee `references/architecture-patterns.md` para implementaciones detalladas.

### Patrón Service Layer (más impacto)
Separa handlers de lógica de negocio. El servicio es **idéntico** para aiogram y PTB:

```
handlers/
  gamification.py      ← solo recibe update, valida, llama servicio (framework-specific)
services/
  gamification_service.py  ← lógica pura, testeable, sin Telegram
repositories/
  points_repository.py     ← solo acceso a datos
```

**aiogram**: handler con inyección vía factory `create_gamification_router(service)`.
**PTB**: handler como función con `update, context` e inyección vía closure o `context.bot_data`.

Ver `references/architecture-patterns.md` §1 para implementaciones de ambos.

### Patrón Event Bus interno
Cuando gamificación necesita notificar a narrativa (ej: puntos ganados desbloquean capítulo),
usar eventos internos en vez de imports directos:

```python
# En vez de: from narrative import unlock_chapter
# Usar:       await event_bus.emit("points_earned", user_id=uid, points=pts)
```

### Patrón Middleware para contexto compartido

**aiogram**: `BaseMiddleware` con datos inyectados en `data` dict.
**PTB**: `context.user_data` / `context.bot_data` con persistencia opcional (`PicklePersistence`).

Datos que múltiples handlers necesitan deben ir en estos canales, no en imports cruzados.

---

## 5. Generación de tests

Lee `references/testing-strategy.md` para templates completos.

### Estructura de tests recomendada

```
tests/
  conftest.py              ← fixtures del framework que use el proyecto (ver referencia)
  unit/
    test_gamification.py   ← lógica pura sin Telegram (idéntico para ambos frameworks)
    test_narrative.py
    test_channel_admin.py
  integration/
    test_points_flow.py    ← flujo completo
    test_narrative_flow.py
  handlers/
    test_handlers_gamification.py  ← handlers con bot mockeado
```

### Fixtures

Usar la referencia que corresponda al framework detectado:

| Framework | Referencia |
|---|---|
| aiogram 3 | `references/testing-strategy.md` → conftest — aiogram 3 |
| PTB v20+ | `references/testing-strategy.md` → conftest — python-telegram-bot v20+ |

Las fixtures de servicios y repositorios (DB en memoria, repos mockeados) son **idénticas**
para ambos frameworks. Solo cambian las fixtures de `bot`, `update`, `message`, `callback`.

### Tipos de tests por sistema

**Gamificación**
- Sumar puntos no excede el máximo permitido
- Canjear recompensa descuenta puntos y registra transacción
- Usuario sin puntos suficientes recibe mensaje correcto, sin error silencioso
- Dos requests simultáneos no duplican puntos (race condition)

**Narrativa**
- Avanzar en historia persiste el nuevo nodo correctamente
- Arquetipo se asigna una sola vez y no cambia con nuevas interacciones
- Estado FSM se restaura correctamente si el bot se reinicia
- Rama inválida no rompe el flujo, retorna al nodo anterior

**Channel Admin**
- Usuario que paga accede a canal VIP y es removido del gratuito
- Usuario expirado es removido de VIP sin error aunque ya no esté
- Acción de ban propaga correctamente a ambos canales

---

## 6. Mejoras de robustez específicas por framework

Lee la referencia que corresponda:

| Framework | Referencia |
|---|---|
| aiogram 3 | `references/aiogram3-patterns.md` |
| PTB v20+ | `references/python-telegram-bot-patterns.md` |

### Prioridad 1 — Siempre proponer

1. **Error handler global**: captura toda excepción no manejada.
   - **aiogram**: `BaseMiddleware` → `dp.update.middleware(ErrorHandlerMiddleware())`
   - **PTB**: `Application.add_error_handler(error_handler)`

2. **Idempotencia en updates**: evitar doble procesamiento si Telegram reintenta.
   - **aiogram**: cache por `callback.id`
   - **PTB**: dedup por `update.update_id` + `CallbackRegistry` para callbacks (límite 64 bytes)

3. **Timeouts en operaciones externas**: toda llamada a DB o API externa
   debe tener timeout explícito, no confiar en el default del sistema.

### Prioridad 2 — Proponer según el código

4. **FSM/ConversationHandler con transiciones explícitas**: documentar el grafo de estados
   y validar que cada transición es intencional. En PTB, agregar `conversation_timeout` y `fallbacks`.

5. **Rate limiting por usuario**:
   - **aiogram**: `BaseMiddleware` con cache en memoria
   - **PTB**: decorador `@rate_limit()` o clase `RateLimiter`

6. **Health check endpoint**: ruta `/health` que verifique DB, bot token, y
   estado de canales, para monitoreo externo.

7. **Business Connection handling** (PTB, bots como Diana): siempre agregar `BusinessConnectionHandler`
   junto con `BusinessMessageHandler` para detectar cambios de conexión.

8. **Callback data size** (PTB): el límite de 64 bytes exige usar IDs cortos o `CallbackRegistry`
   cuando se necesita pasar contexto.

---

## 7. Formato de entrega

Al terminar el análisis, entrega siempre en este orden:

### A) Reporte de hallazgos
```
## Hallazgos críticos (rompen el sistema)
1. [archivo:línea] Descripción del problema + impacto

## Hallazgos de fragilidad (pueden romper bajo carga/cambios)
1. ...

## Deuda técnica (no rompe hoy, pero acumula riesgo)
1. ...
```

### B) Plan de acción priorizado
```
Semana 1 (críticos):
  - [ ] Agregar ErrorHandler global
  - [ ] Separar lógica de negocio de handlers en [módulo X]

Semana 2 (tests):
  - [ ] conftest.py con fixtures base
  - [ ] Tests unitarios de gamification_service
  ...
```

### C) Código
- Primero los archivos nuevos (servicios, repositorios, tests)
- Luego los refactorizados (handlers limpios)
- Siempre con comentarios que expliquen el *por qué* del cambio

---

## Referencias

- `references/architecture-patterns.md` — Service Layer, Repository, Event Bus,
  Error Handler, Rate Limiting, FSM, Idempotencia para **aiogram 3 y PTB v20+**
- `references/testing-strategy.md` — Templates de tests async, fixtures para **aiogram 3**
  (Bot, Dispatcher, FSMContext) y **PTB v20+** (Bot, Update, Message, CallbackQuery, ContextTypes)
- `references/aiogram3-patterns.md` — Middlewares de error/rate-limit/idempotencia,
  FSM avanzado, patrones de router — solo aiogram 3
- `references/python-telegram-bot-patterns.md` — Application setup, ConversationHandler,
  BusinessConnection, JobQueue, CallbackRegistry, error handler — solo PTB v20+
