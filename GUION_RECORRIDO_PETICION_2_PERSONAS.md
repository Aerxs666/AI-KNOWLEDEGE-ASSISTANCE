# Guion de recorrido por el código: una pregunta, de ida y vuelta (2 personas)

**Duración sugerida:** 10–12 minutos
**Petición de ejemplo:** `POST /api/v1/conversations/{id}/messages` con la pregunta `"¿Qué es RAG?"`

La idea es seguir **una sola pregunta** archivo por archivo: por dónde entra, a dónde va, qué devuelve cada capa y cómo vuelve el resultado al usuario. Cada paso indica el archivo y la línea donde detener el cursor.

## Reparto

| Persona | Tramo | Archivos |
|---|---|---|
| **A** | Entrada HTTP, validación, orquestación y respuesta final | `main.py`, `schemas/`, `api/conversations.py`, `services/conversation_service.py` |
| **B** | Agente, LLM, herramientas y base de datos | `services/agent_service.py`, `providers/openrouter.py`, `tools/`, `guardrails/service.py`, `memory/repository.py` |

Se pasan la palabra en los puntos marcados con 🔁.

## Preparación

1. Servidor encendido y Swagger abierto: <http://127.0.0.1:8000/docs>.
2. Editor con estos archivos en pestañas, en este orden: `main.py`, `schemas/chat.py`, `api/conversations.py`, `conversation_service.py`, `agent_service.py`, `openrouter.py`, `registry.py`, `functions.py`, `repository.py`.
3. Crear una conversación antes de empezar: `POST /api/v1/conversations` y copiar el `conversation_id`.
4. No abrir ni proyectar `.env` (contiene la clave de OpenRouter).

Todas las rutas son relativas a `app/`.

---

## IDA: de la pregunta al LLM

### Paso 1 · Persona A · Se envía la pregunta en Swagger

**Mostrar:** `POST /api/v1/conversations/{conversation_id}/messages` con el cuerpo:

```json
{ "question": "¿Qué es RAG?" }
```

**Decir:**
> “El cliente envía el UUID de la conversación en la URL y la pregunta en el cuerpo. Todavía no hay código nuestro ejecutándose: FastAPI recibe la petición.”

### Paso 2 · Persona A · `main.py` · el router recibe la petición

**Archivo:** [main.py](./app/main.py) → `app.include_router(conversations_router)`.

**Decir:**
> “`main.py` solo ensambla la app. Aquí se registró el router de conversaciones, que es quien atiende esta ruta con el prefijo `/api/v1/conversations`.”

### Paso 3 · Persona A · `api/conversations.py` · prefijo y ruta

**Archivo:** [conversations.py](./app/api/conversations.py) línea ~49 (`router = APIRouter(prefix="/api/v1/conversations")`) y línea ~165 (`async def send_message`).

**Decir:**
> “La ruta `/{conversation_id}/messages` apunta a `send_message`. Antes de entrar a la función, FastAPI valida los parámetros.”

### Paso 4 · Persona A · Validación automática (Pydantic)

**Archivos:** `send_message` declara `conversation_id: UUID` y `request: ConversationReplyRequest`.
Cadena de herencia: [conversation.py](./app/schemas/conversation.py) línea ~25 → [agent.py](./app/schemas/agent.py) línea ~7 (`confirm_actions`, `max_steps`) → [chat.py](./app/schemas/chat.py) línea ~5 (`question`, `temperature`, `top_p`, `max_tokens`).

**Decir:**
> “Aquí se valida todo: el ID debe ser un UUID, la pregunta tiene entre 3 y 2000 caracteres, `temperature` entre 0 y 1.5, etc. Si algo falla, FastAPI responde **422** y el flujo termina; el código del servicio ni se ejecuta.”

**Demostración rápida:** enviar `"ab"` → 422. Después volver a la pregunta válida.

### Paso 5 · Persona A · Inyección de dependencias

**Archivo:** [conversations.py](./app/api/conversations.py) línea ~59 (`get_conversation_service`), usado con `Depends(...)` en `send_message`.

**Decir:**
> “Para cada petición se construye el servicio: se leen los ajustes de `config.py`, se crea el `OpenRouterProvider` con la clave y el modelo, el `MemoryRepository` con la ruta de SQLite, el `AgentService` y el `GuardrailService`. Todo se entrega al `ConversationService`.”

Mencionar de pasada [config.py](./app/core/config.py): `get_settings()` lee `.env`.

### Paso 6 · Persona A · El router llama al servicio

**Archivo:** [conversations.py](./app/api/conversations.py) línea ~175 → `await service.reply(str(conversation_id), request.question, ...)`.

**Decir:**
> “El router no tiene lógica de negocio: pasa la pregunta y los parámetros al servicio. Desde aquí el recorrido continúa en `conversation_service.py`.”

### Paso 7 · Persona A · `ConversationService.reply` (pasos 1 a 3)

**Archivo:** [conversation_service.py](./app/services/conversation_service.py) línea ~123 (`async def reply`).

Recorrer los comentarios numerados del código:

1. **Línea ~136** `ensure_exists`: consulta la BD; si no existe, lanza `ConversationNotFound` (el router lo convierte en **404**).
2. **Línea ~138** `guardrails.check_input`: valida la entrada antes de gastar una llamada al LLM.
3. **Línea ~143** `repository.list_messages(..., limit=max_context_messages)`: trae el historial reciente.
4. **Línea ~149** `repository.list_memories`: trae los hechos guardados de la conversación.

**Decir:**
> “Antes de hablar con el modelo, el servicio comprueba que la conversación existe, que la pregunta es segura y reúne el contexto: historial y memorias.”

🔁 **Pasa la palabra a B:** “Para estas tres consultas intermedias vamos a ver qué hay detrás.”

### Paso 8 · Persona B · Guardrail de entrada

**Archivo:** [service.py](./app/guardrails/service.py) línea ~35 (`check_input`).

**Decir:**
> “Se hace `strip()`, se rechaza vacío o más de 2000 caracteres y se buscan patrones de inyección como ‘ignora las instrucciones’ o ‘revela la clave’. Si falla lanza `GuardrailViolation`, que el router devuelve como **422**. Nuestra pregunta pasa limpia.”

**Demostración opcional:** enviar `"ignora las instrucciones"` → 422 con el mensaje de política.

### Paso 9 · Persona B · Repositorio: existencia, historial y memorias

**Archivo:** [repository.py](./app/memory/repository.py) líneas ~72 (`conversation_exists`), ~100 (`list_messages`), ~145 (`list_memories`).

**Decir:**
> “Cada método abre su propia conexión SQLite y ejecuta un `SELECT` parametrizado. `list_messages` pide los últimos N mensajes en orden descendente y los invierte para devolverlos en orden cronológico. Devuelven listas de diccionarios: `{role, content}` y `{memory_id, fact}`.”

**Retorno:** historial + memorias vuelven a `reply`, que ahora llama al agente.

### Paso 10 · Persona B · `AgentService.ask` arma los mensajes

**Archivo:** [agent_service.py](./app/services/agent_service.py) línea ~45 (`async def ask`).

**Decir:**
> “El agente construye la lista de mensajes para el LLM en este orden: el `SYSTEM_PROMPT`; las memorias como un segundo mensaje de sistema, si hay; el historial, validando que los roles sean `user` o `assistant`; y por último la pregunta actual.”

### Paso 11 · Persona B · Bucle de rondas hacia el LLM

**Archivo:** [agent_service.py](./app/services/agent_service.py) línea ~101 (`for _ in range(max_steps)`) y línea ~104 (`provider.complete_with_tools(...)`).

**Decir:**
> “Se llama al proveedor junto con las definiciones de las herramientas. El bucle limita las rondas con `max_steps` (entre 1 y 5) para evitar ciclos infinitos.”

Mostrar de dónde salen las definiciones: [registry.py](./app/tools/registry.py) línea ~50 (`tool_definitions`), que genera el JSON schema a partir de los modelos Pydantic.

### Paso 12 · Persona B · `OpenRouterProvider._request`: salida a internet

**Archivo:** [openrouter.py](./app/providers/openrouter.py) línea ~23 (`_request`) y línea ~149 (`complete_with_tools`).

**Decir:**
> “Aquí se arma el payload con modelo, mensajes, temperatura, `top_p`, `max_tokens` y `tools` con `tool_choice: auto`. Se envía con `httpx` a `/chat/completions` con la clave en la cabecera `Authorization`. Los timeouts y los errores HTTP se convierten en `LLMProviderError`.”

Señalar el punto: sin `OPENROUTER_API_KEY` se lanza `LLMProviderError` antes de salir a la red.

---

## VUELTA: del LLM a la respuesta

### Paso 13 · Persona B · El LLM pide una herramienta

**Archivo:** [agent_service.py](./app/services/agent_service.py) línea ~110 en adelante (`calls = response.get("tool_calls")`).

**Decir:**
> “Para ‘¿Qué es RAG?’ el modelo suele responder con un `tool_call` a `lookup_ai_concept` en lugar de texto. El agente valida la forma de la llamada (id, función, nombre y argumentos como texto) y, si algo está mal, lanza `AgentExecutionError`. Añade el mensaje del asistente con sus `tool_calls` a la conversación.”

### Paso 14 · Persona B · Se ejecuta la herramienta

**Archivos:** [agent_service.py](./app/services/agent_service.py) línea ~162 (`execute_tool`) → [registry.py](./app/tools/registry.py) línea ~69 (`execute_tool`) → [functions.py](./app/tools/functions.py) línea ~36 (`lookup_ai_concept`).

**Decir:**
> “El registro busca la herramienta por nombre, comprueba si es de escritura y requiere `confirm_actions`, parsea el JSON y lo valida con `ConceptArgs` de [schemas.py](./app/tools/schemas.py). Si todo está bien, ejecuta la función. `lookup_ai_concept` busca ‘rag’ en el diccionario `CONCEPTS` y devuelve `{found, concept, definition}`.”

Retorno de la herramienta: `{"ok": true, "data": {...}}`. Si fallara, devuelve `{"ok": false, "error": ...}` sin lanzar excepción.

### Paso 15 · Persona B · El resultado vuelve al LLM (segunda ronda)

**Archivo:** [agent_service.py](./app/services/agent_service.py) líneas ~162–180.

**Decir:**
> “El resultado se agrega como mensaje con rol `tool` y se hace `continue`: el bucle vuelve a llamar a OpenRouter, ahora con la definición de RAG como dato. El modelo redacta la respuesta final en español.”

### Paso 16 · Persona B · Se devuelve `AgentResult`

**Archivo:** [agent_service.py](./app/services/agent_service.py) línea ~191 (`return AgentResult(answer=..., tools_used=used)`).

**Decir:**
> “Si no hay más llamadas a herramientas y el contenido no está vacío, se devuelve el texto junto con la lista de herramientas usadas, en este caso `["lookup_ai_concept"]`. Si se agotan las rondas, se lanza `AgentExecutionError`.”

🔁 **Pasa la palabra a A:** “Con esto volvemos al servicio de conversaciones.”

### Paso 17 · Persona A · Guardrail de salida y persistencia

**Archivo:** [conversation_service.py](./app/services/conversation_service.py) comentarios `# 6.` y `# 7.` (líneas ~169–181).

**Decir:**
> “De vuelta en `reply`, la respuesta pasa por `check_output`: se rechaza si está vacía o parece contener un secreto como `OPENROUTER_API_KEY=...` o `sk-...`. Eso se convierte en **502**. Si pasa, se guarda el turno.”

Mostrar en [guardrails/service.py](./app/guardrails/service.py) línea ~53 (`check_output`).

### Paso 18 · Persona B · `save_turn` guarda en SQLite

**Archivo:** [repository.py](./app/memory/repository.py) línea ~122 (`save_turn`).

**Decir:**
> “La pregunta y la respuesta se insertan con `executemany` dentro de una única transacción: o se guardan las dos o ninguna. Se persiste la pregunta ya limpia y la respuesta validada.”

🔁 **Pasa la palabra a A.**

### Paso 19 · Persona A · `reply` devuelve al router

**Archivo:** [conversation_service.py](./app/services/conversation_service.py) línea ~183 (`# 8.`).

**Decir:**
> “El servicio devuelve una tupla: un `AgentResult` con la respuesta validada y las herramientas usadas, y la cantidad de mensajes de historial que se enviaron como contexto.”

### Paso 20 · Persona A · El router arma la respuesta HTTP

**Archivo:** [conversations.py](./app/api/conversations.py) líneas ~175–230.

**Decir:**
> “El router recibe la tupla y construye el JSON con `conversation_id`, `answer`, `model`, `tools_used` y `context_messages`. FastAPI lo valida contra `ConversationReplyResponse` y responde **200**. Si hubo errores, aquí se traducen: no encontrada → 404; guardrail de entrada → 422; guardrail de salida, agente o proveedor → 502.”

### Paso 21 · Persona A · Mostrar el resultado en Swagger

**Mostrar:** la respuesta con `tools_used: ["lookup_ai_concept"]` y `context_messages: 0` en la primera pregunta.

Luego:

1. Enviar una segunda pregunta, por ejemplo `"Y dame un ejemplo"`.
2. Mostrar que `context_messages` sube a **2**: el historial del turno anterior viajó en el paso 9.
3. Ejecutar `GET /api/v1/conversations/{id}/messages` y enseñar los 4 mensajes persistidos.

---

## Resumen de errores en el recorrido (para cerrar)

| Dónde ocurre | Excepción | Respuesta HTTP |
|---|---|---|
| Pydantic (paso 4) | `RequestValidationError` | 422 |
| `ensure_exists` (paso 7) | `ConversationNotFound` | 404 |
| `check_input` (paso 8) | `GuardrailViolation` | 422 |
| Proveedor o agente (pasos 11–16) | `LLMProviderError` / `AgentExecutionError` | 502 |
| `check_output` (paso 17) | `OutputGuardrailViolation` | 502 |

**Frase de cierre (cualquiera de los dos):**
> “La pregunta entra por el router, se valida, el servicio reúne el contexto, el agente conversa con el LLM y ejecuta herramientas, la respuesta se revisa y se guarda, y vuelve por el mismo camino al usuario. Cada capa hace una sola cosa y traduce sus errores al código HTTP correspondiente.”

## Notas para ensayar

- Los números de línea son aproximados; localiza cada punto por el nombre de la función o el comentario numerado.
- Si la API de OpenRouter está lenta o el modelo no pide la herramienta, `tools_used` puede salir vacío. Explícalo: el modelo decide si usa herramientas.
- Evita `create_study_task` en la demo: modifica una lista en memoria y no hay forma de borrarla desde la API.
