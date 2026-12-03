# Guion para explicar el proyecto con el código

**Duración sugerida:** 8–10 minutos  
**Rama:** `feature/module-4-memory-guardrails`

La idea es recorrer el dibujo y luego seguir una petición por el código: entrada HTTP → validación → servicio → OpenRouter/herramientas → memoria → respuesta.

## Antes de exponer

Ten abiertas estas pestañas:

1. El diagrama [`.excalidraw`](./.excalidraw) en el editor de Excalidraw.
2. Swagger: <http://127.0.0.1:8000/docs>.
3. El editor de código, empezando en [`app/main.py`](./app/main.py).

No muestres ni compartas el contenido de `.env`: contiene la clave privada de OpenRouter.

## Guion paso a paso

### 1. Presentar el diagrama

**Qué señalo:** el cliente/Swagger, los endpoints, el proveedor LLM y las tablas `conversations`, `messages` y `memories`.

**Qué digo:**

> “Este proyecto es una API educativa para consultar un modelo, ejecutar herramientas y mantener conversaciones con historial y memorias. El diagrama resume el recorrido desde una petición hasta la respuesta y muestra qué información se guarda en SQLite.”

**Aclaración importante sobre el dibujo:** el bloque de chat menciona `BootstrapAssistantService`, que corresponde a una versión inicial. En el código actual, el chat directo usa `AssistantService` y `OpenRouterProvider`; además, `main.py` registra las rutas del agente y las conversaciones.

### 2. Mostrar el punto de entrada: `app/main.py`

**Qué señalo:** la creación de `FastAPI`, los `include_router` y `/health`.

**Qué digo:**

> “`main.py` ensambla la aplicación. Cada router agrupa una parte de la API: chat directo, agente y conversaciones. El endpoint `/health` permite comprobar que el servidor está activo.”

Ejemplo del código que puedes señalar:

```python
app.include_router(chat_router)
app.include_router(agent_router)
app.include_router(conversations_router)
```

### 3. Explicar la configuración: `app/core/config.py`

**Qué señalo:** `load_dotenv()` y `get_settings()`.

**Qué digo:**

> “La configuración se lee desde variables de entorno. La clave y el modelo de OpenRouter se cargan localmente desde `.env`; la base URL y la ruta de SQLite también pueden configurarse ahí. Así no se escriben credenciales dentro del código.”

No abras `.env` durante la presentación ni proyectes la clave.

### 4. Explicar los contratos y la validación

Abre, en este orden:

- [`app/schemas/chat.py`](./app/schemas/chat.py)
- [`app/schemas/agent.py`](./app/schemas/agent.py)
- [`app/schemas/conversation.py`](./app/schemas/conversation.py)

**Qué digo:**

> “Los esquemas Pydantic definen qué datos acepta cada operación y qué devuelve. Por ejemplo, la pregunta tiene límites de longitud; el agente añade parámetros para confirmar acciones y limitar sus pasos; y las conversaciones usan UUID y modelos separados para mensajes y memorias. Si el body no cumple el esquema, FastAPI responde con 422 antes de llamar al modelo.”

### 5. Seguir el flujo de chat directo

Abre [`app/api/chat.py`](./app/api/chat.py).

**Qué señalo:** `router`, `get_assistant_service()`, la ruta `POST /api/v1/chat` y el manejo de `LLMProviderError`.

**Qué digo:**

> “El router recibe la petición validada y usa una dependencia para construir el servicio y el proveedor. Luego delega la pregunta; si OpenRouter falla, el router convierte el error del proveedor en una respuesta HTTP 502.”

Continúa en [`app/services/assistant_service.py`](./app/services/assistant_service.py).

**Qué digo:**

> “El servicio prepara el prompt del sistema y el mensaje del usuario. Mantiene la lógica de conversación separada del detalle de cómo se llama al proveedor.”

### 6. Mostrar la conexión con OpenRouter

Abre [`app/providers/base.py`](./app/providers/base.py) y después [`app/providers/openrouter.py`](./app/providers/openrouter.py).

**Qué señalo:** los protocolos `LLMProvider` y `ToolCallingProvider`; luego `_request()`, `generate()` y `complete_with_tools()`.

**Qué digo:**

> “Los protocolos describen las operaciones que necesita la aplicación. `OpenRouterProvider` implementa esas operaciones con HTTPX: arma el body con modelo, mensajes y parámetros, envía la petición autenticada y valida que la respuesta tenga el formato esperado. Separa la llamada de texto de la llamada que incluye herramientas.”

> “Si falta la clave, falla la conexión, vence el timeout o el proveedor devuelve un error, el proveedor genera `LLMProviderError`; la capa de API decide qué código HTTP mostrar.”

### 7. Explicar el agente y el ciclo de herramientas

Abre [`app/api/agent.py`](./app/api/agent.py) y [`app/services/agent_service.py`](./app/services/agent_service.py).

**Qué digo:**

> “El endpoint `/api/v1/agent/chat` conecta la petición con `AgentService`. El agente envía al modelo la pregunta y las definiciones de herramientas. Si el modelo solicita una herramienta, el agente valida la llamada, la ejecuta y devuelve el resultado al modelo. El ciclo se limita con `max_steps`; al final devuelve la respuesta y la lista `tools_used`.”

### 8. Mostrar el registro y las funciones disponibles

Abre estos archivos:

- [`app/tools/registry.py`](./app/tools/registry.py)
- [`app/tools/schemas.py`](./app/tools/schemas.py)
- [`app/tools/functions.py`](./app/tools/functions.py)

**Qué digo:**

> “El registro relaciona cada nombre de herramienta con su esquema y su función. Pydantic valida los argumentos antes de ejecutarlos. Aquí hay herramientas de consulta, cálculo y creación de tareas. La creación es una acción de escritura y exige `confirm_actions`; por defecto no se confirma.”

> “`tools_used` indica qué herramienta pidió el modelo, pero no garantiza por sí solo que la acción haya tenido éxito: también hay que revisar el resultado y la confirmación.”

### 9. Presentar las rutas de conversaciones

Abre [`app/api/conversations.py`](./app/api/conversations.py).

**Qué señalo:** las operaciones para crear/listar conversaciones, consultar/enviar mensajes, listar/guardar/eliminar memorias y eliminar una conversación.

**Qué digo:**

> “Estas rutas coordinan las operaciones del Módulo IV. El router valida los UUID, llama al servicio de conversaciones y traduce errores conocidos a HTTP: por ejemplo, 404 si no existe la conversación, 422 si un guardrail bloquea la entrada y 409 si se alcanza el límite de memorias.”

### 10. Recorrer la lógica de una respuesta con memoria

Abre [`app/services/conversation_service.py`](./app/services/conversation_service.py), método `reply()`.

**Qué digo:**

> “Antes de consultar el modelo, el servicio comprueba que la conversación exista y aplica el guardrail de entrada. Después recupera el historial limitado y las memorias explícitas. Con esos datos ejecuta el agente, valida la respuesta y solo entonces guarda el turno. Si la entrada o la salida no pasa la validación, no se guarda el intercambio.”

### 11. Explicar guardrails y persistencia

Abre [`app/guardrails/service.py`](./app/guardrails/service.py).

**Qué digo:**

> “Los guardrails actuales son reglas deterministas: detectan algunos patrones de instrucciones no permitidas y posibles secretos. Son una protección básica para el laboratorio, no sustituyen un sistema completo de moderación.”

Después abre [`app/memory/repository.py`](./app/memory/repository.py).

**Qué digo:**

> “El repositorio implementa la persistencia SQLite. Separa conversaciones, mensajes y memorias; usa claves foráneas para relacionarlos y guarda la pregunta y la respuesta de un turno en una transacción. Al eliminar una conversación, SQLite elimina también sus mensajes y memorias relacionados.”

> “El historial de mensajes y las memorias explícitas son distintos: el primero guarda turnos; las segundas son hechos que se agregan por separado al contexto del agente.”

### 12. Demostrarlo en Swagger

Abre <http://127.0.0.1:8000/docs> y di:

> “Ahora voy a seguir el mismo flujo desde la API: creo una conversación, guardo una memoria, envío una pregunta y consulto el historial. Luego pruebo un texto bloqueado para mostrar que el guardrail responde 422.”

Usa el [guion de pruebas de Swagger](./GUIA_PRUEBAS_SWAGGER.md) para copiar los bodies y seguir el orden. Copia el `conversation_id` y el `memory_id` que devuelva Swagger; son distintos en cada ejecución. Las peticiones al modelo pueden usar cuota de OpenRouter.

### 13. Cerrar con las pruebas

Abre los archivos de `tests/` y ejecuta:

```powershell
py -m pytest -q
```

**Qué digo:**

> “Las pruebas cubren el servicio, el proveedor, las herramientas y endpoints del agente. Las pruebas unitarias aíslan dependencias; las de integración verifican el contrato HTTP. Para la demostración real, además revisé los endpoints en Swagger con la configuración local.”

## Orden rápido de navegación

1. `.excalidraw` — visión general.
2. `app/main.py` — composición y rutas.
3. `app/core/config.py` — configuración.
4. `app/schemas/` — contratos y validación.
5. `app/api/chat.py` → `app/services/assistant_service.py` → `app/providers/openrouter.py` — pregunta directa.
6. `app/api/agent.py` → `app/services/agent_service.py` → `app/tools/` — agente y herramientas.
7. `app/api/conversations.py` → `app/services/conversation_service.py` — flujo conversacional.
8. `app/guardrails/service.py` y `app/memory/repository.py` — controles y persistencia.
9. `tests/` y Swagger — verificación.

## Frase final sugerida

> “La separación entre rutas, servicios, proveedor, herramientas y repositorio permite probar cada responsabilidad. El flujo de conversación une esas piezas: valida, recupera contexto, consulta al agente, filtra la salida y persiste el turno.”
