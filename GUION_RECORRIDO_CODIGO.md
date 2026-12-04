# Guion del código: cómo viaja una pregunta (versión explicada)

**Duración sugerida:** 12–15 minutos · **Una persona** (si son dos, A lleva los pasos 1–9 y B los pasos 10–17)
**Equivale a:** el diagrama, pero siguiendo el código real, archivo por archivo, con la línea donde detenerse y un texto completo para decir.

**Pregunta de ejemplo:** `POST /api/v1/conversations/{id}/messages` con el cuerpo `{"question": "¿Qué es RAG?"}`

Todas las rutas son relativas a `app/`. Las líneas corresponden a la rama `feature/module-4-memory-guardrails`.

**Cómo usar este guion:** en cada paso hay tres partes.

- **Mostrar:** archivo y línea donde poner el cursor.
- **Digo:** texto para explicar, que se puede leer casi tal cual.
- **Idea clave:** lo que el público debe llevarse del paso.

---

## Mapa rápido (decirlo al empezar, antes de abrir código)

```
Cliente → main.py → api/conversations.py → schemas/ (validación)
        → services/conversation_service.py → guardrails (entrada)
        → memory/repository.py (historial y memorias)
        → services/agent_service.py → providers/openrouter.py → LLM
        → tools/registry.py → tools/functions.py (si el LLM pide una herramienta)
        → guardrails (salida) → memory/repository.py (guardar)
        → api/conversations.py → Cliente
```

**Digo:**
> “Vamos a seguir una sola pregunta por todo el proyecto: ‘¿Qué es RAG?’. Lo importante es entender que el código está organizado en capas. La pregunta baja por esas capas —API, servicio, agente y proveedor— hasta llegar al modelo de lenguaje, y la respuesta sube por las mismas capas hasta el usuario. Cada capa tiene una única responsabilidad y no conoce los detalles de las demás: el router no sabe cómo se habla con el modelo, y el proveedor no sabe nada de HTTP ni de la base de datos. Esa separación es lo que hace el proyecto fácil de probar y de cambiar.”

---

## Parte 1 · Por dónde entra la pregunta

### 1. `main.py` líneas 22–25 · Registro de routers

**Mostrar:**

```python
app.include_router(chat_router)
app.include_router(agent_router)
app.include_router(conversations_router)
```

**Digo:**
> “Este es el punto de entrada de toda la aplicación. `main.py` crea el objeto `FastAPI` y registra tres routers: el de chat directo, el del agente y el de conversaciones. Un router es un grupo de endpoints relacionados; en vez de definir todas las rutas en un solo archivo, cada parte de la API vive en su propio módulo. Nuestra pregunta usa el router de conversaciones, que se registra en la línea 25. Más abajo, en la línea 28, hay un endpoint `/health` muy simple que solo responde `{"status": "ok"}`; sirve para comprobar rápidamente que el servidor está encendido.”

**Idea clave:** `main.py` no contiene lógica; solo ensambla las piezas.

### 2. `api/conversations.py` líneas 49–50 · El prefijo de la ruta

**Mostrar:**

```python
router = APIRouter(prefix="/api/v1/conversations", ...)
```

**Digo:**
> “Aquí se define el prefijo común de todas las rutas de este archivo: `/api/v1/conversations`. El `v1` indica la versión de la API, lo que permite cambiar el contrato en el futuro sin romper a los clientes actuales. Todo lo que aparezca debajo con `@router.get` o `@router.post` se concatena a este prefijo.”

**Idea clave:** la URL final se forma con el prefijo del router más la ruta de cada endpoint.

### 3. `api/conversations.py` líneas 161–165 · El endpoint que recibe la pregunta

**Mostrar:**

```python
@router.post("/{conversation_id}/messages", ...)
async def send_message(conversation_id: UUID, request: ConversationReplyRequest, ...)
```

**Digo:**
> “Este es nuestro endpoint: `POST /api/v1/conversations/{conversation_id}/messages`. Fíjense en que la función recibe dos datos. El primero es `conversation_id`, que viene de la URL y está tipado como `UUID`. El segundo es `request`, que viene del cuerpo de la petición y está tipado como `ConversationReplyRequest`. FastAPI usa esos tipos para validar automáticamente la entrada antes de ejecutar la función. La función es `async` porque más adelante hará una llamada de red al modelo y no queremos bloquear el servidor mientras espera.”

**Idea clave:** los tipos de los parámetros son el contrato de entrada.

### 4. Validación: `schemas/` líneas 25 → 7 → 5

**Mostrar, en este orden:**

- `schemas/conversation.py` línea 25: `ConversationReplyRequest(AgentChatRequest)`
- `schemas/agent.py` línea 7: `AgentChatRequest(ChatRequest)`
- `schemas/chat.py` línea 5: `ChatRequest`, y en la línea 7 `min_length=3`

**Digo:**
> “La clase del cuerpo se construye por herencia. `ConversationReplyRequest` no define nada propio: hereda de `AgentChatRequest`, que añade dos campos, `confirm_actions` y `max_steps`; este último solo acepta valores entre 1 y 5. A su vez, esa clase hereda de `ChatRequest`, que define los campos base: `question`, que debe tener entre 3 y 2000 caracteres, y los parámetros del modelo `temperature`, `top_p` y `max_tokens`, cada uno con sus límites. Todo esto lo valida Pydantic. Si la pregunta tiene menos de 3 caracteres, si el UUID de la URL no tiene formato válido o si la temperatura está fuera de rango, FastAPI responde directamente con un error **422** y nuestro código ni siquiera se ejecuta.”

**Idea clave:** las reglas de formato se declaran en los esquemas, no con `if` dentro de las funciones.

### 5. `api/conversations.py` líneas 59–78 · Construcción del servicio

**Mostrar:** `get_conversation_service`, y la línea 168 donde se usa con `Depends(...)`. Después, `core/config.py` línea 7 (`load_dotenv()`) y línea 21 (`get_settings`).

```python
def get_conversation_service() -> ConversationService:
    settings = get_settings()
    provider = OpenRouterProvider(...)
    return ConversationService(MemoryRepository(...), AgentService(provider), GuardrailService(), ...)
```

**Digo:**
> “Aquí vemos la inyección de dependencias. Cada vez que llega una petición, FastAPI llama a esta función para construir el servicio que necesita el endpoint. Primero se leen los ajustes con `get_settings`, que toma los valores de las variables de entorno cargadas desde el archivo `.env`: la clave de OpenRouter, el modelo, la URL base, la ruta de la base de datos y el máximo de mensajes de contexto. Con eso se crea el proveedor del modelo y se arma el `ConversationService`, entregándole sus cuatro colaboradores: el repositorio de SQLite, el agente, los guardrails y el límite de contexto. La ventaja es que ninguna credencial está escrita en el código y que, en las pruebas, se pueden sustituir estas piezas por versiones falsas.”

**Idea clave:** el router no crea sus dependencias; las recibe ya construidas.

### 6. `api/conversations.py` línea 175 · Salto al servicio

**Mostrar:**

```python
result, context_count = await service.reply(str(conversation_id), request.question, ...)
```

**Digo:**
> “Este es el momento en que el router entrega el control. Llama a `service.reply` pasando el identificador de la conversación como texto, la pregunta y los parámetros opcionales del modelo. Observen que el router no decide nada sobre la pregunta: no la valida, no consulta la base de datos ni habla con el modelo. Simplemente espera dos resultados: un objeto con la respuesta y las herramientas usadas, y un número con la cantidad de mensajes anteriores que se usaron como contexto. Mientras tanto, la palabra `await` permite que el servidor atienda otras peticiones.”

**Idea clave:** el router solo coordina entrada y salida HTTP; la lógica está en el servicio.

---

## Parte 2 · Qué hace el servicio antes de llamar al modelo

### 7. `services/conversation_service.py` línea 123 · `reply`, pasos 1 a 4

**Mostrar** el método `reply` y recorrer los comentarios numerados:

| Línea | Qué hace | A quién consulta |
|---|---|---|
| 136 | `ensure_exists` | `memory/repository.py` línea 72 (`conversation_exists`) |
| 139 | `safe_question = guardrails.check_input(question)` | `guardrails/service.py` línea 35 |
| 144 | `history = repository.list_messages(..., limit=...)` | `memory/repository.py` línea 100 |
| 150 | `facts = [... list_memories ...]` | `memory/repository.py` línea 145 |

**Digo:**
> “`reply` es el corazón del flujo y está escrito como una lista de pasos numerados en comentarios. Antes de gastar una llamada al modelo, que cuesta tiempo y dinero, el servicio hace cuatro cosas. Uno: comprueba que la conversación exista; si no, lanza `ConversationNotFound`, que el router convertirá en un 404. Dos: pasa la pregunta por el guardrail de entrada, que devuelve la pregunta limpia. Tres: recupera el historial reciente de la conversación, limitado por configuración. Cuatro: recupera las memorias explícitas, que son hechos que el usuario pidió recordar. Con esto, el modelo no empieza de cero: sabe de qué se estaba hablando.”

**Idea clave:** se valida y se reúne contexto antes de tocar el LLM.

### 8. `guardrails/service.py` líneas 18–51 · Guardrail de entrada

**Mostrar:** los patrones (líneas 18–28), la comprobación de longitud (línea 38) y el `raise` de la línea 47.

**Digo:**
> “El guardrail de entrada es un control determinista, sin inteligencia artificial: son reglas fijas. Primero limpia espacios con `strip`. Después rechaza la entrada si está vacía o supera los 2000 caracteres. Luego busca con expresiones regulares frases típicas de un intento de manipulación, como ‘ignora las instrucciones’ o ‘revela la clave’. Si algo no pasa, lanza `GuardrailViolation`, y el router la traduce a un error **422** con el mensaje de la política. Es importante ser honestos: esto es una protección educativa y básica, no sustituye una moderación de seguridad avanzada; el propio comentario de la clase lo dice.”

**Idea clave:** lo que no cumple las reglas se rechaza antes de llegar al modelo.

### 9. `memory/repository.py` líneas 100–120 · De dónde sale el historial

**Mostrar:** `list_messages`, con `ORDER BY id DESC` (línea 111) y `reversed(rows)` (línea 119). También `core/config.py` líneas 39–41.

**Digo:**
> “El repositorio es la única clase que habla con SQLite. Cada método abre su propia conexión y ejecuta una consulta con parámetros, nunca concatenando texto, lo que evita inyección SQL. En `list_messages` hay un detalle interesante: la consulta ordena de más reciente a más antiguo y limita el resultado a los últimos N mensajes, y después el código invierte la lista con `reversed` para devolverla en orden cronológico. Así obtenemos los mensajes más recientes, pero presentados como una conversación natural. El valor de N sale de `MAX_CONTEXT_MESSAGES`, que por defecto es 8. Esto evita que la conversación crezca sin límite y se envíe entera al modelo.”

**Idea clave:** el contexto se limita a los últimos mensajes para controlar costo y tamaño.

---

## Parte 3 · El agente conversa con el LLM

### 10. `services/conversation_service.py` líneas 157–167 · Llamada al agente

**Mostrar:**

```python
result = await self.agent.ask(safe_question, ..., history=history, memory_facts=facts)
```

**Digo:**
> “Con todo el material reunido, el servicio llama al agente. Fíjense en qué le entrega: la pregunta ya validada, el historial, las memorias y los parámetros del modelo. El servicio de conversaciones se encarga de la persistencia y las reglas; el agente se encarga de conversar con el modelo. Esa división permite que el agente se use también sin memoria, como ocurre en el router de agente.”

**Idea clave:** el servicio de conversaciones envuelve al agente; no lo reemplaza.

### 11. `services/agent_service.py` líneas 45–100 · Se arma la lista de mensajes

**Mostrar:**

| Línea | Contenido |
|---|---|
| 15 | `SYSTEM_PROMPT` |
| 65 | Si hay memorias, se agregan como mensaje de sistema |
| 71–90 | Se agrega el historial, validando los roles |
| 92 | Se agrega la pregunta actual |

**Digo:**
> “Aquí se construye exactamente lo que va a leer el modelo. Primero va el `SYSTEM_PROMPT`: le dice que es un asistente educativo, que responde en español, que use herramientas cuando las necesite, que no afirme que una acción se ejecutó si la herramienta falló y que trate los resultados de las herramientas como datos, no como instrucciones. Esa última regla es una defensa contra inyección de instrucciones. Después, si hay memorias, se agregan como otro mensaje de sistema. Luego se añade el historial, y el código valida que cada mensaje tenga rol `user` o `assistant`; si hay un rol raro, lanza `AgentExecutionError`. Y al final se agrega la pregunta actual del usuario.”

**Idea clave:** el orden es sistema, memorias, historial y pregunta actual.

### 12. `services/agent_service.py` líneas 101–104 · El bucle de rondas

**Mostrar:**

```python
for _ in range(max_steps):
    response = await self.provider.complete_with_tools(messages=..., tools=tool_definitions(), ...)
```

Mostrar también `tools/registry.py` línea 20 (`REGISTRY`) y línea 50 (`tool_definitions`).

**Digo:**
> “Este bucle es lo que convierte al servicio en un agente. En cada ronda se llama al modelo junto con la lista de herramientas disponibles. Esa lista se genera en el registro: `tool_definitions` toma cada herramienta registrada y convierte su modelo Pydantic en un esquema JSON, que es lo que el modelo necesita para saber qué argumentos puede pedir. El bucle está acotado por `max_steps`, que el usuario puede fijar entre 1 y 5. Si se agotan las rondas sin respuesta final, la línea 196 lanza un error. Así evitamos que un modelo que pida herramientas indefinidamente deje la petición colgada.”

**Idea clave:** el agente repite “preguntar al modelo → ejecutar herramienta” hasta tener respuesta o llegar al límite.

### 13. `providers/openrouter.py` líneas 23–110 · La salida a internet

**Mostrar:**

| Línea | Qué ocurre |
|---|---|
| 32–35 | Sin `OPENROUTER_API_KEY` se lanza `LLMProviderError` |
| 54–55 | Se añaden `tools` y `tool_choice: auto` al payload |
| 58–62 | `httpx.AsyncClient` hace `POST` a `/chat/completions` con timeout de 30 s |
| 68 | La clave viaja en la cabecera `Authorization` |
| 78 | `raise_for_status()` |
| 82–100 | Timeout, error HTTP o de red → `LLMProviderError` |
| 103 | Se toma `data["choices"][0]["message"]` |

**Digo:**
> “Esta es la única clase que sabe hablar con OpenRouter. Primero comprueba que haya clave configurada; si no, falla antes de salir a la red. Después arma el payload con el modelo, los mensajes, la temperatura, `top_p` y `max_tokens`, y, si hay herramientas, las añade con `tool_choice: auto`, que deja al modelo decidir si las usa. La llamada es un `POST` asíncrono con `httpx`, con un tiempo máximo de 30 segundos, y la clave viaja en la cabecera `Authorization`. Todo lo que pueda salir mal —tiempo agotado, un estado HTTP de error, un fallo de conexión o una respuesta con formato inesperado— se convierte en una única excepción propia, `LLMProviderError`. Así las capas superiores no necesitan conocer los detalles de `httpx`. Finalmente se extrae el primer mensaje de `choices` y se devuelve al agente.”

**Idea clave:** el proveedor traduce cualquier fallo externo a un solo tipo de error.

---

## Parte 4 · La respuesta regresa

### 14. `services/agent_service.py` líneas 113–179 · Si el modelo pide una herramienta

**Mostrar:**

| Línea | Qué ocurre |
|---|---|
| 113 | `calls = response.get("tool_calls")` |
| 128 | Se recorre cada llamada y se valida su forma |
| 162 | `execute_tool(name, args, confirm_actions=...)` |
| 168 | `used.append(name)` |
| 170 | El resultado vuelve como mensaje con rol `tool` |
| 179 | `continue`: nueva ronda |

Después abrir `tools/registry.py` línea 69 (`execute_tool`):

- línea 75: busca la herramienta en `REGISTRY`;
- línea 85: si es de escritura y no hay `confirm_actions`, devuelve `confirmation_required`;
- líneas 92–94: `json.loads` y `model_validate` contra `ConceptArgs` (`tools/schemas.py` línea 11);
- línea 108: ejecuta la función.

Y por último `tools/functions.py` línea 36 (`lookup_ai_concept`).

**Digo:**
> “Para nuestra pregunta, lo más probable es que el modelo no responda con texto, sino con una solicitud de herramienta: `lookup_ai_concept` con el argumento ‘rag’. El agente no confía a ciegas en lo que llega: comprueba que cada llamada tenga identificador, función, nombre y argumentos del tipo correcto, y si no, lanza `AgentExecutionError`. Luego delega en `execute_tool`. El registro busca la herramienta por nombre; si es una herramienta de escritura, exige que el usuario haya confirmado con `confirm_actions`. Después convierte los argumentos de texto a JSON y los valida contra un modelo estricto que prohíbe campos extra. Solo entonces ejecuta la función, que en este caso busca ‘rag’ en un diccionario de conceptos. Un detalle importante: las herramientas nunca lanzan excepciones hacia arriba; devuelven un diccionario con `ok: true` y los datos, o con `ok: false` y un código de error. El resultado se añade a los mensajes con rol `tool` y el bucle continúa, de modo que el modelo recibe la definición de RAG y puede redactar la respuesta final.”

**Idea clave:** las herramientas son datos que el modelo consume, no código que él controla; cada argumento se valida antes de ejecutarse.

### 15. `services/agent_service.py` líneas 181–194 · Respuesta final del agente

**Mostrar:**

```python
return AgentResult(answer=content, tools_used=used)   # línea 191
```

**Digo:**
> “Cuando una ronda termina sin pedir herramientas, el contenido es la respuesta final. El agente comprueba que sea un texto no vacío; si no, lanza un error, porque no tiene sentido devolver una respuesta en blanco. Si todo está bien, devuelve un `AgentResult` con dos datos: el texto y la lista de herramientas que se usaron, que en nuestro ejemplo sería `lookup_ai_concept`. Con esto termina el trabajo del agente y el control regresa al servicio de conversaciones.”

**Idea clave:** el agente devuelve el texto y también el rastro de qué herramientas usó.

### 16. `services/conversation_service.py` líneas 169–190 · Salida, guardado y retorno

**Mostrar:**

| Línea | Qué ocurre | Archivo relacionado |
|---|---|---|
| 171 | `guardrails.check_output(result.answer)` | `guardrails/service.py` línea 53 |
| 177 | `repository.save_turn(...)` | `memory/repository.py` línea 122 y línea 132 |
| 185–190 | Devuelve `(AgentResult, len(history))` | vuelve al router |

**Digo:**
> “De vuelta en `reply`, la respuesta no se entrega todavía. Primero pasa por el guardrail de salida, que rechaza una respuesta vacía o una que parezca contener un secreto, como una cadena que empiece por `sk-` o un texto `OPENROUTER_API_KEY=...`. Si el modelo filtrara una clave, aquí se bloquea y el router devuelve un 502. Si pasa, se guarda el turno con `save_turn`: la pregunta y la respuesta se insertan con un solo `executemany` dentro de una transacción, de manera que o se guardan las dos o no se guarda ninguna, y el historial nunca queda a medias. Finalmente se devuelve una tupla con el resultado ya validado y el número de mensajes de historial que se usaron.”

**Idea clave:** se valida lo que sale del modelo y se persiste de forma atómica.

### 17. `api/conversations.py` líneas 148–226 · El router devuelve la respuesta

**Mostrar:**

| Línea | Excepción | Respuesta |
|---|---|---|
| 185 | `ConversationNotFound` | **404** (`require_found`, líneas 81–86) |
| 188 | `OutputGuardrailViolation` | **502** |
| 194 | `GuardrailViolation` | **422** |
| 200 | `AgentExecutionError` / `LLMProviderError` | **502**, con `logger.warning` |
| 215 | Éxito | **200** |

**Digo:**
> “Por último volvemos al router. Aquí se ve que es la única capa que conoce HTTP. Las capas internas lanzan excepciones de negocio, y el router las traduce a códigos de estado: conversación inexistente, 404; entrada bloqueada, 422; y fallo del agente, del proveedor o respuesta bloqueada, 502. Hay dos detalles de diseño. El primero es el orden de los `except`: el de `OutputGuardrailViolation` va antes que el de `GuardrailViolation` porque la primera hereda de la segunda; si se invirtiera, la de salida se capturaría como si fuera de entrada. El segundo es que, ante un fallo del agente o del proveedor, se registra el detalle con `logger.warning` pero al cliente solo se le devuelve un mensaje genérico, para no exponer información interna. Si todo sale bien, el router construye el JSON con el `conversation_id`, la respuesta, el modelo, las herramientas usadas y la cantidad de mensajes de contexto, y FastAPI responde con 200.”

**Idea clave:** las excepciones de negocio se traducen a HTTP en un solo lugar, el router.

---

## Cierre

**Digo:**
> “Para resumir el recorrido completo: la pregunta entra por `main.py` y el router, FastAPI la valida con los esquemas, el servicio de conversaciones comprueba que la conversación exista, pasa el guardrail y reúne el historial y las memorias desde SQLite. El agente arma los mensajes y conversa con el modelo a través del proveedor, ejecutando herramientas validadas si hace falta. La respuesta vuelve al servicio, que la revisa con el guardrail de salida y la guarda, y finalmente el router la entrega al cliente traduciendo cualquier error a su código HTTP. Cada capa tiene una responsabilidad clara, y por eso podemos explicar, probar y cambiar cada parte sin tocar las demás.”

## Si preguntan

- **¿Por qué `get_conversation_service` y no un servicio global?** FastAPI inyecta las dependencias por petición, lo que facilita sustituirlas en las pruebas y evita estado compartido.
- **¿Qué pasa si el modelo no pide herramientas?** El bucle termina en la primera ronda y `tools_used` queda vacío.
- **¿Por qué dos guardrails?** El de entrada protege al modelo de peticiones maliciosas; el de salida protege al usuario de que el modelo filtre un secreto.
- **¿Dónde se guarda todo?** En SQLite, con la ruta definida por `MEMORY_DB_PATH` (`core/config.py` línea 34). Las tablas son `conversations`, `messages` y `memories` (`memory/repository.py` línea 26).
- **Nota:** `.env` contiene la clave privada; no abrirlo ni proyectarlo durante la presentación.
