# python-telegram-bot — Patrones avanzados

Referencia rápida de patrones específicos de python-telegram-bot (PTB) v20+ para bots robustos.

---

## Application setup con inyección de dependencias

```python
# bot/main.py
from telegram.ext import Application, CommandHandler, MessageHandler, CallbackQueryHandler
from telegram.ext import filters, ApplicationBuilder
from telegram import Bot

from repositories.points_repository import PointsRepository
from services.gamification_service import GamificationService
from services.narrative_service import NarrativeService
from services.channel_admin_service import ChannelAdminService
from handlers.gamification import gamification_handlers
from handlers.narrative import narrative_handlers
from handlers.channel_admin import channel_admin_handlers

async def main():
    # Application construye el bot internamente desde el token
    app = (
        ApplicationBuilder()
        .token(TOKEN)
        .concurrent_updates(True)          # Procesar updates en paralelo
        .read_timeout(30)
        .write_timeout(30)
        .build()
    )

    # Dependencias
    points_repo = PointsRepository(db_path=DB_PATH)
    gamification_svc = GamificationService(repo=points_repo)
    narrative_svc = NarrativeService(repo=points_repo)

    # Almacenar servicios en bot_data para acceso desde handlers
    app.bot_data["gamification"] = gamification_svc
    app.bot_data["narrative"] = narrative_svc

    # Registro de handlers
    app.add_handler(CommandHandler("start", gamification_handlers.start))
    app.add_handler(CallbackQueryHandler(
        gamification_handlers.redeem_callback, pattern=r"^redeem_"
    ))
    app.include_router(narrative_handlers.setup(conversation_handler))

    # Error handler global
    app.add_error_handler(error_handler)

    await app.run_polling()
```

### Business connection support (PTB 20.7+)

Para bots como Diana que responden en chats de negocios:

```python
from telegram.ext import BusinessConnectionHandler, BusinessMessageHandler

async def handle_business_message(update, context):
    """Mensaje entrante en un chat de negocio."""
    msg = update.business_message
    user_id = msg.from_user.id
    text = msg.text
    # ... lógica ...

async def handle_business_connection(update, context):
    """Se dispara cuando cambia el estado de la conexión business."""
    conn = update.business_connection
    if conn.is_enabled:
        logger.info("Business connection established", user_id=conn.user_id)
    else:
        logger.info("Business connection disabled", user_id=conn.user_id)

def setup_handlers(app):
    app.add_handler(BusinessMessageHandler(handle_business_message))
    app.add_handler(BusinessConnectionHandler(handle_business_connection))
```

---

## Handler registration patterns

### Comandos
```python
app.add_handler(CommandHandler("start", start_command))
# Con filtros
app.add_handler(CommandHandler("admin", admin_command, filters=filters.User(ADMIN_IDS)))
```

### Mensajes de texto con filtros
```python
app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_text))
# Por tipo de chat
app.add_handler(MessageHandler(
    filters.TEXT & filters.ChatType.PRIVATE, handle_private_message
))
```

### Callbacks con data limitada
El callback_data está limitado a 64 bytes en Telegram. Estrategias:

```python
# 1. Prefijo + ID corto (recomendado)
CALLBACK_PREFIX = "a:"
callback_data = f"{CALLBACK_PREFIX}{item_id}"  # ej: "a:42" = 5 bytes

# 2. Callback data Registry (cuando necesitas más contexto)
class CallbackRegistry:
    """Mapa en memoria: callback_id → payload completo."""
    def __init__(self):
        self._store: dict[str, dict] = {}
        self._ttl = 3600  # 1 hora

    def register(self, payload: dict) -> str:
        cid = str(uuid4())[:8]
        self._store[cid] = {"payload": payload, "expires": time.time() + self._ttl}
        return cid

    def resolve(self, cid: str) -> dict | None:
        entry = self._store.get(cid)
        if entry and time.time() < entry["expires"]:
            return entry["payload"]
        return None

# Uso
callback_data = f"a:{registry.register({'action': 'approve', 'msg_id': 42})}"
# callback_data = "a:e7f1a3c2" — 10 bytes
```

### Callback handlers
```python
from telegram.ext import CallbackQueryHandler

# Con pattern match (regex)
app.add_handler(CallbackQueryHandler(handle_approve, pattern=r"^a:approve:"))
app.add_handler(CallbackQueryHandler(handle_fix, pattern=r"^a:fix:"))

# Handler genérico (fallback)
app.add_handler(CallbackQueryHandler(handle_unknown_callback))
```

---

## ConversationHandler (FSM en PTB)

Equivalente a aiogram FSMContext. Define estados como constantes enteras:

```python
from telegram.ext import ConversationHandler

# Estados (int)
ASK_NAME, ASK_AGE, CONFIRM = range(3)

async def start_survey(update, context):
    await update.message.reply_text("¿Cuál es tu nombre?")
    return ASK_NAME

async def receive_name(update, context):
    context.user_data["name"] = update.message.text
    await update.message.reply_text("¿Cuántos años tienes?")
    return ASK_AGE

async def receive_age(update, context):
    context.user_data["age"] = update.message.text
    await update.message.reply_text(f"Confirmar: {context.user_data}")
    return CONFIRM

async def confirm(update, context):
    if update.message.text.lower() == "si":
        await save_user(context.user_data)
        await update.message.reply_text("¡Guardado!")
    else:
        await update.message.reply_text("Cancelado.")
    return ConversationHandler.END

async def cancel(update, context):
    await update.message.reply_text("Operación cancelada.")
    return ConversationHandler.END

survey_handler = ConversationHandler(
    entry_points=[CommandHandler("survey", start_survey)],
    states={
        ASK_NAME: [MessageHandler(filters.TEXT & ~filters.COMMAND, receive_name)],
        ASK_AGE: [MessageHandler(filters.TEXT & ~filters.COMMAND, receive_age)],
        CONFIRM: [MessageHandler(filters.TEXT & ~filters.COMMAND, confirm)],
    },
    fallbacks=[CommandHandler("cancel", cancel)],
    name="survey",          # Para persistencia
    persistent=True,         # Requiere Application.persistence
)
app.add_handler(survey_handler)
```

### Conversación con expires (seguridad)

```python
survey_handler = ConversationHandler(
    ...,
    conversation_timeout=300,  # 5 minutos sin respuesta → END
)
```

### Persistencia de estado entre reinicios

```python
from telegram.ext import PicklePersistence

persistence = PicklePersistence(filepath="bot_state.pkl")

app = (
    ApplicationBuilder()
    .token(TOKEN)
    .persistence(persistence)
    .build()
)
# user_data, chat_data, bot_data se restauran automáticamente
# ConversationHandler con persistent=True restaura estado activo
```

---

## Timers y tareas diferidas con JobQueue

```python
# Timer único (delay en segundos)
app.job_queue.run_once(
    callback=delayed_reply,
    when=60,      # 1 minuto
    data={"chat_id": chat_id, "message_id": msg_id},
    name=f"reply_{chat_id}",
)

# Timer recurrente
app.job_queue.run_repeating(
    callback=daily_cleanup,
    interval=86400,  # cada 24h
    first=10,        # arranca a los 10s
)

# Cancelar timer por nombre
jobs = app.job_queue.get_jobs_by_name(f"reply_{chat_id}")
for job in jobs:
    job.schedule_removal()
```

### Cancelación de timers con generation tracking

Patrón para evitar respuestas a mensajes viejos (equivalente a `reply_gen` en aiogram):

```python
async def handle_message(update, context):
    chat_id = update.effective_chat.id
    # Incrementar contador de generación
    gen = context.user_data.get("msg_gen", 0) + 1
    context.user_data["msg_gen"] = gen

    # Agendar respuesta diferida
    context.job_queue.run_once(
        delayed_response,
        when=60,
        data={"chat_id": chat_id, "gen": gen},
        name=f"reply_{chat_id}",
    )

async def delayed_response(context):
    job = context.job
    chat_id = job.data["chat_id"]
    gen = job.data["gen"]

    # Si llegó otro mensaje, cancelar
    user_data = context.application.user_data.get(chat_id, {})
    if user_data.get("msg_gen", 0) != gen:
        return  # Stale, no responder

    await context.bot.send_message(chat_id=chat_id, text="Respuesta diferida")
```

---

## Error handler global

```python
import logging
import traceback
from telegram import Update
from telegram.ext import ContextTypes

logger = logging.getLogger(__name__)

async def error_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Captura toda excepción no manejada."""
    user_id = update.effective_user.id if update and update.effective_user else None

    logger.error(
        "Unhandled exception | user_id=%s | update_id=%s | error=%s\n%s",
        user_id, update.update_id if update else None,
        context.error, traceback.format_exc(),
    )

    # Responder al usuario sin revelar detalles
    if update and update.effective_message:
        await update.effective_message.reply_text(
            "⚠️ Ocurrió un error. Por favor intenta de nuevo."
        )
    elif update and update.effective_chat:
        await context.bot.send_message(
            chat_id=update.effective_chat.id,
            text="⚠️ Ocurrió un error. Por favor intenta de nuevo.",
        )

# En main.py
app.add_error_handler(error_handler)
```

---

## Rate limiting

PTB no tiene middleware como aiogram; se implementa como decorador o wrapper:

```python
import time
from functools import wraps
from telegram import Update
from telegram.ext import ContextTypes

def rate_limit(max_per_second: float = 1.0):
    """Decorador: máximo N llamadas por segundo por usuario."""
    last_calls: dict[int, float] = {}

    def decorator(handler):
        @wraps(handler)
        async def wrapper(update: Update, context: ContextTypes.DEFAULT_TYPE):
            if update.effective_user:
                user_id = update.effective_user.id
                now = time.monotonic()
                last = last_calls.get(user_id, 0)

                if now - last < 1.0 / max_per_second:
                    if update.effective_message:
                        await update.effective_message.reply_text(
                            "⏳ Espera un momento..."
                        )
                    return
                last_calls[user_id] = now
            return await handler(update, context)
        return wrapper
    return decorator

# Uso
@rate_limit(max_per_second=0.5)
async def start_command(update, context):
    await update.message.reply_text("¡Hola!")
```

### Rate limiter como clase con cleanup periódico

```python
import time
from collections import defaultdict

class RateLimiter:
    def __init__(self, default_limit: float = 1.0):
        self._limits: dict[int, float] = defaultdict(lambda: default_limit)
        self._calls: dict[int, float] = {}

    def check(self, user_id: int) -> bool:
        now = time.monotonic()
        last = self._calls.get(user_id, 0)
        limit = self._limits.get(user_id, 1.0)

        if now - last < limit:
            return False

        # Cleanup periódico
        if len(self._calls) > 10000:
            cutoff = now - 3600
            self._calls = {k: v for k, v in self._calls.items() if v > cutoff}

        self._calls[user_id] = now
        return True
```

---

## Idempotencia en updates y callbacks

PTB puede recibir el mismo update múltiples veces. Patrón de dedup:

```python
class UpdateDedup:
    """Cache de update_ids procesados. En producción, usar Redis con TTL."""
    def __init__(self, max_size: int = 1000):
        self._seen: set[int] = set()
        self._max = max_size

    def is_new(self, update_id: int) -> bool:
        if update_id in self._seen:
            return False
        self._seen.add(update_id)
        # Evitar memory leak
        if len(self._seen) > self._max:
            self._seen.clear()
        return True
```

---

## Logging estructurado con contexto

```python
# core/logging.py
import json
import logging

class StructuredLogger:
    def __init__(self, name: str):
        self.logger = logging.getLogger(name)

    def _log(self, level: str, msg: str, **context):
        extra = f" | {json.dumps(context, default=str)}" if context else ""
        getattr(self.logger, level)(f"{msg}{extra}")

    def info(self, msg: str, **ctx): self._log("info", msg, **ctx)
    def warning(self, msg: str, **ctx): self._log("warning", msg, **ctx)
    def error(self, msg: str, **ctx): self._log("error", msg, **ctx)

# Uso
logger = StructuredLogger(__name__)
logger.info("Puntos otorgados", user_id=1001, amount=50)
```

---

## Health check endpoint (para monitoreo)

```python
# health.py
from aiohttp import web

async def health_handler(request):
    app = request.app["bot_app"]
    try:
        bot_info = await app.bot.get_me()
        return web.json_response({
            "status": "ok",
            "bot": bot_info.username,
        })
    except Exception as e:
        return web.json_response({"status": "error", "detail": str(e)}, status=500)

# En main.py
import aiohttp
async def run_health(app):
    runner = aiohttp.web.AppRunner(web_app)
    await runner.setup()
    site = aiohttp.web.TCPSite(runner, "localhost", 8080)
    await site.start()
```

---

## Diferencias clave con aiogram 3

| Aspecto | aiogram 3 | python-telegram-bot v20+ |
|---|---|---|
| Dispatch | Router → Dispatcher | Application → Handler classes |
| Handlers | Decoradores (`@router.message()`) | Clases (`CommandHandler`, `MessageHandler`) |
| FSM | `FSMContext` + `State`/`StatesGroup` | `ConversationHandler` + constantes enteras |
| Middleware | `BaseMiddleware` nativo | `add_error_handler()` + decoradores |
| Callback data | Sin límite práctico | ~64 bytes |
| Business messages | No nativo (usa `update.business_message`) | `BusinessMessageHandler`, `BusinessConnectionHandler` |
| Timers | `asyncio` + cancelación manual | `JobQueue.run_once()`/`run_repeating()` |
| Persistence | `MemoryStorage`, `RedisStorage` (para FSM) | `PicklePersistence`, `DictPersistence` |
| Error handling | Middleware `BaseMiddleware` | `Application.add_error_handler()` |
| Test fixtures | `AsyncMock(spec=Bot)`, `MemoryStorage` | `AsyncMock(spec=Bot)`, fixtures de `telegram.Update` |
