# Guion del código: el viaje de una petición (ida y vuelta)

**Duración sugerida:** 12–15 minutos · **Una persona** (si son dos: A cubre los saltos 1–9 y B los saltos 10–22)

La idea de este guion es **narrar el viaje**: la petición sale de un lugar, viaja a otro, ese lugar llama a un tercero, el tercero devuelve un resultado, el resultado regresa al anterior, y así hasta que la respuesta vuelve al cliente. Cada salto indica el archivo y la línea donde detener el cursor.

**Petición de ejemplo:** `POST /api/v1/conversations/{id}/messages` con `{"question": "¿Qué es RAG?"}`

Todas las rutas son relativas a `app/`. Las líneas corresponden a la rama `feature/module-4-memory-guardrails`.

**Notación:** `→` significa “viaja a / llama a”; `↩` significa “devuelve a / regresa a”.

## Mapa del viaje (mostrarlo al empezar)

```
IDA
Cliente → main.py → router (api/conversations.py) → validación (schemas/)
→ ConversationService.reply → guardrail entrada → repository (existe, historial, memorias)
→ AgentService.ask → OpenRouterProvider → OpenRouter (LLM)
→ [si pide herramienta] registry.execute_tool → functions → ↩ al agente → otra vez al LLM

VUELTA
LLM ↩ proveedor ↩ agente ↩ ConversationService → guardrail salida → repository (guardar)
↩ router ↩ Cliente
```

**Digo:**
> “Vamos a seguir una sola pregunta, ‘¿Qué es RAG?’, desde que se envía hasta que regresa la respuesta. El viaje tiene una ida, que baja por las capas hasta llegar al modelo de lenguaje, y una vuelta, que sube por las mismas capas en sentido contrario. En cada parada voy a decir qué recibe, a quién llama y qué devuelve.”

---

# IDA: la pregunta viaja hacia el modelo

## Salto 1 · Cliente → servidor FastAPI

**Mostrar:** Swagger con `POST /api/v1/conversations/{conversation_id}/messages` y el cuerpo `{"question": "¿Qué es RAG?"}`.

**Digo:**
> “La petición nace en el cliente, que aquí es Swagger. Viaja por HTTP hasta el servidor, que es una aplicación FastAPI corriendo con uvicorn. Lleva dos datos: el identificador de la conversación en la URL y la pregunta en el cuerpo JSON. Hasta aquí todavía no se ha ejecutado código nuestro.”

## Salto 2 · FastAPI → `main.py` (qué router la atiende)

**Mostrar:** `main.py` líneas 22–25.

```python
app.include_router(chat_router)
app.include_router(agent_router)
app.include_router(conversations_router)
```

**Digo:**
> “FastAPI mira la URL y decide quién la atiende. `main.py` es la lista de routers registrados: chat, agente y conversaciones. Como nuestra URL empieza por `/api/v1/conversations`, la petición se enruta al router de conversaciones, registrado en la línea 25. `main.py` no tiene lógica; solo dirige el tráfico.”

## Salto 3 · `main.py` → `api/conversations.py` (endpoint)

**Mostrar:** `api/conversations.py` líneas 49–50 (prefijo) y 161–165 (`send_message`).

**Digo:**
> “La petición llega al router de conversaciones. El prefijo de la línea 50 más la ruta `/{conversation_id}/messages` de la línea 162 coinciden con nuestra URL, así que la petición va a la función `send_message`. Pero todavía no entra en ella: antes FastAPI revisa que los datos tengan el formato correcto.”

## Salto 4 · Router → esquemas de validación → de vuelta al router

**Mostrar:** `schemas/conversation.py` línea 25 → `schemas/agent.py` línea 7 → `schemas/chat.py` líneas 5–7.

**Digo:**
> “La petición hace una parada rápida en los esquemas de Pydantic. El cuerpo se compara contra `ConversationReplyRequest`, que hereda de `AgentChatRequest`, que a su vez hereda de `ChatRequest`. Ahí se comprueba que el UUID de la URL sea válido, que la pregunta tenga entre 3 y 2000 caracteres, que la temperatura esté entre 0 y 1.5 y que `max_steps` esté entre 1 y 5. Si algo falla, la petición **no continúa**: FastAPI responde 422 desde aquí y el viaje termina. Si todo está bien, los datos regresan al endpoint ya convertidos en un objeto `request` con la pregunta y los parámetros.”

**Qué ocurre con una pregunta de 2 caracteres:** nunca llega a `send_message`. Es el primer punto donde puede cortarse el viaje.

## Salto 5 · Router → `get_conversation_service` (arma las piezas)

**Mostrar:** `api/conversations.py` línea 59 (`get_conversation_service`) y línea 168 (`Depends`). Luego `core/config.py` línea 7 y línea 21.

**Digo:**
> “Antes de ejecutar `send_message`, FastAPI necesita el servicio que la función pide como parámetro. Para eso llama a `get_conversation_service`. Esta función viaja a `core/config.py`, que lee el archivo `.env` y devuelve la configuración: clave, modelo, URL base, ruta de la base de datos y límite de contexto. Con eso arma el proveedor `OpenRouterProvider`, el repositorio `MemoryRepository`, el `AgentService` y el `GuardrailService`, y los entrega dentro de un `ConversationService`. Ese servicio regresa al endpoint, que ahora sí empieza a ejecutarse.”

## Salto 6 · Router → `ConversationService.reply`

**Mostrar:** `api/conversations.py` línea 175.

```python
result, context_count = await service.reply(str(conversation_id), request.question, ...)
```

**Digo:**
> “Dentro de `send_message`, lo único que hace el router es llamar a `service.reply` con el identificador, la pregunta y los parámetros. Desde este punto la petición deja la capa HTTP y entra en la capa de servicio. El router queda esperando con `await`; el resultado volverá a esta misma línea al final del viaje.”

## Salto 7 · `reply` → repositorio → de vuelta a `reply` (¿existe la conversación?)

**Mostrar:** `services/conversation_service.py` línea 136, y `memory/repository.py` línea 72.

**Digo:**
> “Lo primero que hace `reply` es preguntar a la base de datos si la conversación existe. Llama a `ensure_exists`, que viaja al repositorio, y este ejecuta un `SELECT` en SQLite. El repositorio devuelve verdadero o falso. Si es falso, el servicio lanza `ConversationNotFound`; esa excepción sube directamente hasta el router, que responde 404 y el viaje termina. Si es verdadero, `reply` continúa.”

## Salto 8 · `reply` → guardrail de entrada → de vuelta a `reply`

**Mostrar:** `conversation_service.py` línea 139 y `guardrails/service.py` líneas 35–51.

**Digo:**
> “Ahora la pregunta viaja al guardrail de entrada. Ahí se le quitan los espacios, se rechaza si está vacía o supera los 2000 caracteres y se busca con expresiones regulares si intenta algo como ‘ignora las instrucciones’. Si no pasa, lanza `GuardrailViolation`, que sube hasta el router y se convierte en un 422. Si pasa, el guardrail devuelve la pregunta limpia a `reply`, que la guarda como `safe_question`. A partir de aquí, el resto del viaje usa esta versión validada.”

## Salto 9 · `reply` → repositorio → de vuelta a `reply` (historial y memorias)

**Mostrar:** `conversation_service.py` líneas 144 y 150; `memory/repository.py` líneas 100–120 (con `ORDER BY id DESC` en la 111 y `reversed` en la 119) y línea 145.

**Digo:**
> “Con la pregunta validada, `reply` vuelve a viajar al repositorio, esta vez dos veces. La primera pide el historial: los últimos N mensajes de esa conversación, donde N sale de `MAX_CONTEXT_MESSAGES`, por defecto 8. El repositorio los consulta del más reciente al más antiguo y luego los invierte para devolverlos en orden cronológico. La segunda pide las memorias explícitas, los hechos que el usuario pidió recordar. Ambos resultados regresan a `reply` como listas. Ahora el servicio tiene todo lo que necesita: pregunta, historial y memorias.”

## Salto 10 · `reply` → `AgentService.ask`

**Mostrar:** `conversation_service.py` líneas 157–167.

```python
result = await self.agent.ask(safe_question, ..., history=history, memory_facts=facts)
```

**Digo:**
> “Ahora la petición pasa de la capa de servicio de conversaciones al agente. `reply` llama a `agent.ask` entregándole la pregunta validada, el historial, las memorias y los parámetros del modelo. Quedará esperando hasta que el agente devuelva un resultado.”

## Salto 11 · Dentro del agente: se arma el paquete de mensajes

**Mostrar:** `services/agent_service.py` líneas 15, 65, 71–90 y 92.

**Digo:**
> “El agente todavía no llama a nadie: primero arma el paquete que irá al modelo. El orden es: un mensaje de sistema con el `SYSTEM_PROMPT`; si hay memorias, otro mensaje de sistema con esos datos; luego el historial, validando que cada rol sea `user` o `assistant`; y por último la pregunta actual. Este paquete, la lista `messages`, es lo que realmente va a leer el modelo.”

## Salto 12 · Agente → proveedor (`complete_with_tools`)

**Mostrar:** `agent_service.py` líneas 101–104; `tools/registry.py` líneas 20 y 50.

**Digo:**
> “Ahora el agente entra en su bucle y llama al proveedor con `complete_with_tools`. Junto con los mensajes envía la lista de herramientas, que obtiene del registro: `tool_definitions` convierte cada herramienta registrada en un esquema JSON para que el modelo sepa qué puede pedir. El bucle está acotado por `max_steps`; cada vuelta del bucle es una ronda de conversación con el modelo.”

## Salto 13 · Proveedor → internet → OpenRouter

**Mostrar:** `providers/openrouter.py` líneas 23–80.

**Digo:**
> “En el proveedor, la petición sale por primera vez del proyecto. Primero comprueba que exista la clave de API. Luego arma el payload con el modelo, los mensajes, la temperatura, `top_p`, `max_tokens` y las herramientas con `tool_choice: auto`. Con `httpx` hace un `POST` asíncrono a `/chat/completions` de OpenRouter, con la clave en la cabecera `Authorization` y un máximo de 30 segundos. Desde aquí la petición viaja por internet hasta el servicio de OpenRouter, que la reenvía al modelo de lenguaje y espera su respuesta.”

---

# VUELTA: la respuesta viaja hacia el cliente

## Salto 14 · OpenRouter ↩ proveedor

**Mostrar:** `providers/openrouter.py` líneas 78–110.

**Digo:**
> “OpenRouter responde. El proveedor llama a `raise_for_status` para convertir cualquier error HTTP en excepción; los tiempos agotados y los fallos de red se convierten en `LLMProviderError`, de modo que las capas de arriba no dependen de `httpx`. Si todo va bien, del JSON de respuesta se extrae `choices[0].message` y ese mensaje regresa al agente.”

## Salto 15 · Proveedor ↩ agente: ¿texto o herramienta?

**Mostrar:** `agent_service.py` línea 113 (`calls = response.get("tool_calls")`) y línea 181 (`content = response.get("content")`).

**Digo:**
> “De vuelta en el agente, hay una bifurcación. El mensaje del modelo puede traer una solicitud de herramienta o texto final. Para ‘¿Qué es RAG?’, lo más probable es una solicitud para `lookup_ai_concept` con el argumento ‘rag’. Si en cambio trae texto, el viaje se acorta y salta al paso 20.”

## Salto 16 · Agente → registro de herramientas → función → de vuelta al agente

**Mostrar:** `agent_service.py` líneas 128 y 162; `tools/registry.py` líneas 75, 85, 92–94 y 108; `tools/schemas.py` línea 11; `tools/functions.py` línea 36.

**Digo:**
> “Aquí la petición hace un desvío. El agente valida la forma de la solicitud y llama a `execute_tool` en el registro. El registro busca la herramienta por nombre y, si fuera de escritura, exige `confirm_actions`. Después convierte los argumentos a JSON y los valida contra `ConceptArgs`. Solo entonces llama a la función `lookup_ai_concept`, que busca ‘rag’ en un diccionario y devuelve la definición. El registro envuelve ese resultado en `{"ok": true, "data": ...}` y lo regresa al agente. Si algo falla en el camino, devuelve `{"ok": false, "error": ...}`, pero nunca lanza una excepción hacia arriba.”

## Salto 17 · Agente anota el resultado y vuelve al modelo

**Mostrar:** `agent_service.py` líneas 168, 170 y 179.

**Digo:**
> “El agente anota el nombre de la herramienta en `used`, añade el resultado a los mensajes como un mensaje de rol `tool` y ejecuta `continue`. Eso lo lleva de vuelta al inicio del bucle, y se repite el viaje de los saltos 12 a 15: otra llamada al proveedor, otra ida a OpenRouter y otra vuelta, pero ahora el modelo ya tiene la definición de RAG entre los mensajes. Esta vez lo normal es que responda con texto final.”

## Salto 18 · Agente ↩ `reply`

**Mostrar:** `agent_service.py` líneas 181–194.

**Digo:**
> “Cuando el modelo contesta con texto, el agente comprueba que no esté vacío y devuelve un `AgentResult` con la respuesta y la lista de herramientas usadas, aquí `["lookup_ai_concept"]`. El control regresa a la línea 158 de `reply`, que llevaba esperando desde el salto 10.”

## Salto 19 · `reply` → guardrail de salida → de vuelta a `reply`

**Mostrar:** `conversation_service.py` línea 171 y `guardrails/service.py` líneas 53–64.

**Digo:**
> “La respuesta todavía no puede salir. Viaja al guardrail de salida, que comprueba que no esté vacía y que no contenga algo parecido a un secreto, como `sk-...` o `OPENROUTER_API_KEY=...`. Si falla, lanza `OutputGuardrailViolation`, que sube hasta el router y se convierte en un 502. Si pasa, regresa a `reply` como `safe_answer`.”

## Salto 20 · `reply` → repositorio (guardar el turno)

**Mostrar:** `conversation_service.py` línea 177; `memory/repository.py` líneas 122–140.

**Digo:**
> “Con la respuesta validada, `reply` viaja otra vez al repositorio para guardar la conversación. `save_turn` inserta la pregunta y la respuesta con un único `executemany` dentro de una transacción: se guardan las dos o ninguna. Gracias a esto, en la siguiente pregunta, la salida de hoy será el historial de mañana. El repositorio no devuelve nada y `reply` continúa.”

## Salto 21 · `reply` ↩ router

**Mostrar:** `conversation_service.py` líneas 185–190.

**Digo:**
> “Ahora `reply` termina y devuelve una tupla al router: un `AgentResult` con la respuesta validada y las herramientas usadas, y el número de mensajes de historial que se enviaron como contexto. El viaje regresa a la línea 175 del router, justo donde empezó el salto 6.”

## Salto 22 · Router ↩ cliente

**Mostrar:** `api/conversations.py` líneas 185–226.

| Línea | Excepción que llegó hasta el router | Respuesta |
|---|---|---|
| 185 | `ConversationNotFound` | 404 |
| 188 | `OutputGuardrailViolation` | 502 |
| 194 | `GuardrailViolation` | 422 |
| 200 | `AgentExecutionError` / `LLMProviderError` | 502 |
| 215 | Sin errores | 200 |

**Digo:**
> “El router recibe la tupla y arma el JSON con `conversation_id`, `answer`, `model`, `tools_used` y `context_messages`. FastAPI lo valida contra `ConversationReplyResponse` y lo envía por HTTP de vuelta al cliente, que lo ve en Swagger. Si en cualquier punto del viaje se lanzó una excepción, esta es la parada donde se atrapa y se traduce a código HTTP. El orden importa: `OutputGuardrailViolation` se captura antes que `GuardrailViolation` porque hereda de ella.”

---

## Resumen del viaje (para cerrar)

**Digo:**
> “Recapitulando: la pregunta entró por FastAPI, el router la validó con los esquemas y llamó al servicio de conversaciones. El servicio fue a SQLite para comprobar la conversación y traer historial y memorias, pasó la pregunta por el guardrail de entrada y se la entregó al agente. El agente armó los mensajes, llamó al proveedor y este salió a OpenRouter. El modelo pidió una herramienta; el agente la ejecutó a través del registro y volvió a preguntar al modelo con el resultado. La respuesta final regresó del proveedor al agente, del agente al servicio, pasó el guardrail de salida, se guardó en SQLite y volvió al router, que la devolvió al cliente. Si en cualquier parada algo falla, el viaje se corta y el router lo traduce a 404, 422 o 502.”

## Dónde puede cortarse el viaje

| Parada | Qué puede fallar | Resultado |
|---|---|---|
| Salto 4 (esquemas) | Formato inválido | 422 |
| Salto 7 (existencia) | Conversación inexistente | 404 |
| Salto 8 (guardrail entrada) | Entrada vacía o bloqueada | 422 |
| Saltos 12–15 (proveedor) | Sin clave, timeout, error HTTP | 502 |
| Salto 15–18 (agente) | Respuesta inválida o límite de rondas | 502 |
| Salto 19 (guardrail salida) | Respuesta vacía o con posible secreto | 502 |

## Notas

- Si el modelo no pide herramientas, el viaje salta de 15 directamente a 18 y `tools_used` queda vacío.
- `.env` contiene la clave privada; no abrirlo ni proyectarlo durante la presentación.
