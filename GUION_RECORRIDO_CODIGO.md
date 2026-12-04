# Guion del código: cómo viaja una pregunta (versión solo código)

**Duración sugerida:** 8–10 minutos · **Una persona** (si son dos, A lleva los pasos 1–7 y B los pasos 8–16)
**Equivale a:** el diagrama, pero siguiendo el código real, archivo por archivo, con la línea donde detenerse.

**Pregunta de ejemplo:** `POST /api/v1/conversations/{id}/messages` con `{"question": "¿Qué es RAG?"}`

Todas las rutas son relativas a `app/`. Las líneas corresponden a la rama `feature/module-4-memory-guardrails`.

## Mapa rápido (decirlo al empezar)

```
Cliente → main.py → api/conversations.py → schemas/ (validación)
        → services/conversation_service.py → guardrails (entrada)
        → memory/repository.py (historial y memorias)
        → services/agent_service.py → providers/openrouter.py → LLM
        → tools/registry.py → tools/functions.py (si el LLM pide una herramienta)
        → guardrails (salida) → memory/repository.py (guardar)
        → api/conversations.py → Cliente
```

> “La pregunta baja por capas: API, servicio, agente, proveedor. La respuesta sube por las mismas capas. Cada capa hace una sola cosa y no conoce los detalles de las demás.”

---

## Parte 1 · Por dónde entra la pregunta

### 1. `main.py` líneas 22–25 · Registro de routers

```python
app.include_router(chat_router)
app.include_router(agent_router)
app.include_router(conversations_router)
```

**Digo:** “`main.py` solo arma la aplicación. La línea 25 registra el router de conversaciones, que es el que atiende nuestra pregunta. La línea 28 es `/health`, para comprobar que el servidor vive.”

### 2. `api/conversations.py` líneas 49–50 · Prefijo de la ruta

```python
router = APIRouter(prefix="/api/v1/conversations", ...)
```

**Digo:** “Todas las rutas de este archivo cuelgan de `/api/v1/conversations`.”

### 3. `api/conversations.py` líneas 161–165 · El endpoint

```python
@router.post("/{conversation_id}/messages", ...)
async def send_message(conversation_id: UUID, request: ConversationReplyRequest, ...)
```

**Digo:** “Esta función recibe dos cosas: el UUID de la URL y el cuerpo con la pregunta. Antes de ejecutar una sola línea de la función, FastAPI valida ambas.”

### 4. Validación: `schemas/` líneas 25 → 7 → 5

- `schemas/conversation.py` línea 25: `ConversationReplyRequest(AgentChatRequest)`
- `schemas/agent.py` línea 7: `AgentChatRequest(ChatRequest)` añade `confirm_actions` y `max_steps` (1 a 5).
- `schemas/chat.py` línea 5: `ChatRequest` define `question` (línea 7: `min_length=3`, máximo 2000), `temperature`, `top_p` y `max_tokens`.

**Digo:** “La clase hereda en cadena. Si la pregunta tiene menos de 3 caracteres o el UUID no es válido, FastAPI responde **422** y el código del servicio nunca se ejecuta.”

### 5. `api/conversations.py` líneas 59–78 · Construcción del servicio

```python
def get_conversation_service() -> ConversationService:
    settings = get_settings()
    provider = OpenRouterProvider(...)
    return ConversationService(MemoryRepository(...), AgentService(provider), GuardrailService(), ...)
```

Se enlaza con `Depends(...)` en la línea 168. Mostrar también `core/config.py` línea 7 (`load_dotenv()`) y línea 21 (`get_settings`).

**Digo:** “Para cada petición se arma el servicio con sus piezas: proveedor del LLM, repositorio SQLite, agente y guardrails. La clave y el modelo salen de `.env`, nunca del código.”

### 6. `api/conversations.py` línea 175 · Salto al servicio

```python
result, context_count = await service.reply(str(conversation_id), request.question, ...)
```

**Digo:** “El router no tiene lógica de negocio. Entrega la pregunta al servicio y espera una tupla con la respuesta y la cantidad de contexto usado.”

---

## Parte 2 · Qué hace el servicio antes de llamar al modelo

### 7. `services/conversation_service.py` línea 123 · `reply` (pasos 1–4)

| Línea | Qué hace | Se consulta a |
|---|---|---|
| 136 | `ensure_exists` | `repository.conversation_exists` (`memory/repository.py` línea 72). Si no existe lanza `ConversationNotFound` → **404** |
| 139 | `safe_question = guardrails.check_input(question)` | `guardrails/service.py` línea 35 |
| 144 | `history = repository.list_messages(..., limit=...)` | `memory/repository.py` línea 100 |
| 150 | `facts = [... list_memories ...]` | `memory/repository.py` línea 145 |

**Digo:** “Antes de gastar una llamada al modelo, el servicio comprueba que la conversación existe, que la pregunta es segura y reúne el contexto: los últimos mensajes y las memorias guardadas.”

### 8. `guardrails/service.py` líneas 18–51 · Guardrail de entrada

**Digo:** “Se hace `strip`, se rechaza vacío o de más de 2000 caracteres (línea 38) y se buscan patrones como ‘ignora las instrucciones’ o ‘revela la clave’ (líneas 18–28). Si falla lanza `GuardrailViolation`, y el router la devuelve como **422** (`api/conversations.py` línea 194).”

### 9. `memory/repository.py` líneas 100–120 · De dónde sale el historial

**Digo:** “Cada método abre su conexión SQLite y hace un `SELECT` parametrizado. `list_messages` pide los últimos mensajes con `ORDER BY id DESC` (línea 111) y los invierte con `reversed` (línea 119) para devolverlos en orden cronológico. El límite viene de `MAX_CONTEXT_MESSAGES` (`core/config.py` línea 39–41, por defecto 8).”

---

## Parte 3 · El agente conversa con el LLM

### 10. `services/conversation_service.py` líneas 157–167 · Llamada al agente

```python
result = await self.agent.ask(safe_question, ..., history=history, memory_facts=facts)
```

**Digo:** “Con la pregunta limpia, el historial y las memorias, el servicio le pasa el control al agente.”

### 11. `services/agent_service.py` líneas 45–100 · Se arma la lista de mensajes

| Línea | Contenido |
|---|---|
| 15 | `SYSTEM_PROMPT` |
| 65 | Si hay memorias, se agregan como segundo mensaje de sistema |
| 71–90 | Se agrega el historial, validando que cada rol sea `user` o `assistant` |
| 92 | Se agrega la pregunta actual |

**Digo:** “El orden es: instrucciones del sistema, memorias, historial y la pregunta actual. Eso es exactamente lo que verá el modelo.”

### 12. `services/agent_service.py` líneas 101–104 · El bucle de rondas

```python
for _ in range(max_steps):
    response = await self.provider.complete_with_tools(messages=..., tools=tool_definitions(), ...)
```

**Digo:** “Cada ronda llama al modelo con la lista de herramientas disponibles. `max_steps` limita las rondas para evitar un ciclo infinito. Si se agotan, la línea 196 lanza `AgentExecutionError`.”

Mostrar de dónde salen las herramientas: `tools/registry.py` línea 20 (`REGISTRY`) y línea 50 (`tool_definitions`), que convierte cada modelo Pydantic en un JSON schema.

### 13. `providers/openrouter.py` líneas 23–110 · La salida a internet

| Línea | Qué ocurre |
|---|---|
| 32–35 | Sin `OPENROUTER_API_KEY` se lanza `LLMProviderError` antes de salir a la red |
| 54–55 | Se añaden `tools` y `tool_choice: auto` al payload |
| 58–62 | `httpx.AsyncClient` hace `POST` a `/chat/completions` con timeout de 30 s |
| 68 | La clave viaja en la cabecera `Authorization` |
| 78 | `raise_for_status()` convierte errores HTTP en excepción |
| 82–100 | Timeout, errores HTTP o de red → `LLMProviderError` |
| 103 | Se toma `data["choices"][0]["message"]` y se devuelve (línea 110) |

**Digo:** “Esta es la única clase que sabe hablar con OpenRouter. Si cambiáramos de proveedor, solo se tocaría este archivo. El agente la recibe por la interfaz de `providers/base.py`.”

---

## Parte 4 · La respuesta regresa

### 14. `services/agent_service.py` líneas 113–179 · Si el modelo pide una herramienta

| Línea | Qué ocurre |
|---|---|
| 113 | `calls = response.get("tool_calls")` |
| 128 | Se recorre cada llamada y se valida su forma |
| 162 | `execute_tool(name, args, confirm_actions=...)` |
| 168 | `used.append(name)` guarda el nombre de la herramienta usada |
| 170 | El resultado vuelve como mensaje con rol `tool` |
| 179 | `continue`: nueva ronda con el resultado ya incluido |

Entonces se sigue a `tools/registry.py` línea 69 (`execute_tool`):

- línea 75: busca la herramienta en `REGISTRY`;
- línea 85: si es de escritura y no hay `confirm_actions`, devuelve `confirmation_required`;
- líneas 92–94: `json.loads` y `model_validate` contra `ConceptArgs` (`tools/schemas.py` línea 11);
- línea 108: ejecuta la función y devuelve `{"ok": True, "data": ...}`.

Y finalmente `tools/functions.py` línea 36 (`lookup_ai_concept`), que busca “rag” en `CONCEPTS`.

**Digo:** “Las herramientas nunca lanzan excepciones hacia arriba: devuelven `ok: false` con un error, y el modelo decide qué responder. Los resultados se tratan como datos, no como instrucciones; eso lo dice el `SYSTEM_PROMPT`.”

### 15. `services/agent_service.py` líneas 181–194 · Respuesta final del agente

```python
return AgentResult(answer=content, tools_used=used)   # línea 191
```

**Digo:** “Cuando el modelo responde con texto y ya no pide herramientas, el agente devuelve la respuesta y la lista de herramientas usadas. Si el texto llega vacío, lanza `AgentExecutionError`.”

### 16. `services/conversation_service.py` líneas 169–190 · Salida, guardado y retorno

| Línea | Qué ocurre | Archivo relacionado |
|---|---|---|
| 171 | `guardrails.check_output(result.answer)` | `guardrails/service.py` línea 53: rechaza vacío o posible secreto → **502** |
| 177 | `repository.save_turn(...)` | `memory/repository.py` línea 122, con `executemany` en una sola transacción (línea 132) |
| 185–190 | Devuelve `(AgentResult, len(history))` | vuelve al router |

**Digo:** “La respuesta se revisa antes de entregarla, para que no se filtre una clave. Si pasa, se guarda la pregunta y la respuesta juntas en una transacción: o se guardan las dos o ninguna.”

### 17. `api/conversations.py` líneas 148–226 · El router devuelve la respuesta

| Línea | Excepción | Respuesta |
|---|---|---|
| 185 | `ConversationNotFound` | **404** (`require_found`, líneas 81–86) |
| 188 | `OutputGuardrailViolation` | **502** |
| 194 | `GuardrailViolation` | **422** |
| 200 | `AgentExecutionError` / `LLMProviderError` | **502**, con `logger.warning` |
| 215 | Éxito | **200** con `conversation_id`, `answer`, `model`, `tools_used`, `context_messages` |

**Digo:** “El router es el único que sabe de HTTP: traduce cada excepción de negocio a un código de estado. Y el error del proveedor no se muestra tal cual: se devuelve un mensaje genérico para no filtrar detalles internos.”

---

## Cierre

**Digo:**
> “En resumen: la pregunta entra por `main.py` y el router, FastAPI la valida con los esquemas, el servicio comprueba la conversación, pasa los guardrails y reúne el contexto, el agente conversa con el LLM a través del proveedor y ejecuta herramientas si hace falta, la respuesta se revisa y se guarda en SQLite, y vuelve por el mismo camino al cliente.”

## Si preguntan

- **¿Por qué hay un `get_conversation_service` y no un servicio global?** Porque FastAPI inyecta las dependencias por petición, lo que facilita las pruebas y la sustitución de piezas.
- **¿Qué pasa si el modelo no pide herramientas?** El bucle sale en la primera ronda y `tools_used` queda vacío.
- **¿Dónde se guarda todo?** En SQLite, ruta definida por `MEMORY_DB_PATH` (`core/config.py` línea 34); tablas `conversations`, `messages` y `memories` (`memory/repository.py` línea 26).
- **Nota:** `.env` contiene la clave privada; no abrirlo durante la presentación.
