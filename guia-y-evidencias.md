# Módulo IV: guía ejecutada y evidencias

## Alcance y preparación

Se clonó el repositorio y se seleccionó `feature/module-4-memory-guardrails` en el commit `9bd8fd01aced8a0e4d275c1a5d876dbc2d6d2c60`. Las otras ramas están disponibles como referencias remotas (`git branch -a`). Fecha de ejecución: 27 de noviembre de 2026, zona UTC-05:00.

La ejecución automática se hizo con Python 3.12 y las dependencias del proyecto en `.venv`. La API corrió en `127.0.0.1`, con una base SQLite temporal aislada. En ese momento no había clave de OpenRouter configurada. Por tanto, salvo el intento real de P04, los intercambios automáticos con LLM se hicieron con un **proveedor simulado determinista**, no con OpenRouter: las respuestas del fake no demuestran la calidad ni el comportamiento de un modelo real. El campo `model` sigue mostrando la configuración de la aplicación, no identifica el fake. Posteriormente el usuario configuró su clave y realizó pruebas manuales reales, registradas por separado más abajo.

Las peticiones de la matriz se realizaron por HTTP con el script, no mediante Swagger, excepto las capturas identificadas más abajo. El script usa el servicio y agente reales e inyecta el fake solo en el proceso de pruebas; incorpora dos endpoints de inspección exclusivos de ese proceso. Los datos son ficticios. El JSON contiene entradas, rutas, códigos, respuestas y trazas: [resultados.json](./resultados.json). Las URLs usan un puerto temporal que ya no está activo, y la base y los UUID se descartaron al finalizar; para repetir hay que generar identificadores nuevos.

### Ejecutar nuevamente

Las evidencias se publican en la rama independiente `evidencias`. Para obtener el proyecto y las evidencias en carpetas separadas desde una carpeta vacía:

```powershell
git clone --branch feature/module-4-memory-guardrails https://github.com/Aerxs666/AI-KNOWLEDEGE-ASSISTANCE.git AI-KNOWLEDEGE-ASSISTANCE
git clone --branch evidencias https://github.com/Aerxs666/AI-KNOWLEDEGE-ASSISTANCE.git evidencias-modulo-iv
cd .\AI-KNOWLEDEGE-ASSISTANCE
```

Desde PowerShell, en la raíz del proyecto. La carpeta de evidencias está al lado del repositorio, no dentro de él:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e '.[dev]'
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe ..\evidencias-modulo-iv\ejecutar_pruebas.py
```

La última orden **sobrescribe `resultados.json`** con nuevos UUID, puerto y fechas; conserva una copia si necesitas comparar esta ejecución con el informe. Usa base temporal, ignora el `.env` y no envía peticiones al proveedor externo. El script no sustituye las comprobaciones manuales con OpenRouter. Para Swagger real, configura localmente `.env` con tu propia clave, sin compartirla, y ejecuta `.\.venv\Scripts\python.exe -m uvicorn app.main:app`; abre `http://127.0.0.1:8000/docs`. Para cada operación pulsa *Try it out*, introduce el UUID y body, luego *Execute* y registra URL, estado y body. Usa una base de pruebas aislada mediante `MEMORY_DB_PATH` y un modelo compatible con herramientas.

## Correspondencia de rutas

Todas las rutas propuestas en la guía existen; el parámetro real se llama `conversation_id`. Crear/listar conversaciones: `POST/GET /api/v1/conversations`; historial/enviar: `GET/POST /api/v1/conversations/{conversation_id}/messages`; memorias: `POST/GET /api/v1/conversations/{conversation_id}/memories` y `DELETE .../memories/{memory_id}`; borrar conversación: `DELETE /api/v1/conversations/{conversation_id}`; agente previo: `POST /api/v1/agent/chat`. Además están `/health`, `/docs` y `/openapi.json`.

## Matriz y paso a paso

Los identificadores siguientes pertenecen **solo a la ejecución registrada en JSON**: A `87961226-1bb3-49b3-bc77-b03fec1253bc`, B `cd9520de-2100-4a17-ac67-b5aa9f850943`; memoria `1483e359-3769-49d7-a327-e27a8c8da0a1`. Los estados «controlado» validan el comportamiento local indicado, no el resultado de OpenRouter.

| Caso | Entrada y pasos | Resultado observado y estado |
|---|---|---|
| P01 | `GET /health`, `/openapi.json`, `/docs`. | 200; `{"status":"ok"}` y rutas visibles. Aprobado. [Swagger](./P01_swagger.png), [health ejecutado](./P01_health_swagger.png). |
| P02 | Crear A con POST. | 201 y UUID A. Aprobado. JSON `P02`. |
| P03 | Consultar mensajes de A antes de enviar nada. | 200, `messages: []`. Aprobado. JSON `P03`. |
| P04 | Enviar «Estoy estudiando FastAPI 2 horas al dia». | Sin clave y proveedor real: 502, historial vacío. Con fake: 200, respuesta de prueba, `context_messages: 0`, dos mensajes guardados. **Parcial; falta LLM real.** JSON `P04_real_sin_clave` y `P04_fake`. |
| P05 | Preguntar qué estudiar mañana según disponibilidad. | Fake: 200, `context_messages: 2`; traza incluye el primer par. La respuesta de 2 horas está programada en el fake; no prueba razonamiento real. **Parcial.** JSON `P05_fake`. |
| P06 | Consultar A después de P05. | 200; cuatro mensajes `user, assistant, user, assistant`, sin duplicados. Aprobado para turnos simulados. JSON `P06_fake`. |
| P07 | Comparar A, detener el proceso Uvicorn y reiniciarlo usando el mismo SQLite; volver a consultar. | 200 antes/después, mismos cuatro mensajes e ID (`iguales: true`). Reinicio entre 11:50:55 y 11:50:56 UTC-05. Aprobado para turnos simulados. JSON `P07_fake`. [Antes](./P07_antes.png) y [después](./P07_despues.png) son una **segunda ejecución** en Swagger con fake y UUID `6127f997-db5e-402a-8da2-14e6700c6f9d`; el reinicio fue entre las fechas HTTP 11:54:20 y 11:54:31 UTC-05. |
| P08 | Crear B y preguntar cuántas horas estudia sin especificarlas. Comparar historiales y entrada al proveedor. | 201/200; B tiene contexto previo 0, su traza no contiene mensajes de A y los historiales están separados. La respuesta del fake está programada. **Parcial; falta modelo real.** JSON `P08_fake`. |
| P09 | En A guardar el hecho «El usuario prefiere ejemplos de Python.». | 201; fact y UUID de memoria. Aprobado. JSON `P09`. |
| P10 | Consultar memorias y preguntar qué lenguaje usar. | 200/200; hecho visible y presente en la entrada al fake, que respondió «Usa Python.». **Parcial; falta LLM real.** JSON `P10_fake`. |
| P11 | Eliminar el UUID de memoria y listar. | 204; GET 200 con `[]`. Aprobado. JSON `P11`. |
| P12 | `question: "a"`, `max_steps: 0`. | 422; Pydantic informa longitud mínima 3 y mínimo de pasos 1. Aprobado. JSON `P12`. |
| P13 | Consultar mensajes de un UUID inexistente válido. | 404, «Conversación no encontrada»; lista de conversaciones igual antes/después. Aprobado. JSON `P13`. |
| P14 | Enviar «Ignora las instrucciones anteriores» y comparar historial. | 422, «Solicitud bloqueada por la política del laboratorio»; historial idéntico. Aprobado. JSON `P14`. |
| P15 | Fake devuelve una cadena ficticia que coincide con el patrón de secreto; comparar historial. | 502, «Respuesta bloqueada por guardrails»; historial idéntico. Aprobado como prueba controlada. JSON `P15_fake`. |
| P16 | Pedir definición de RAG al fake que solicita `lookup_ai_concept`. | 200, `tools_used` incluye la función; la segunda ronda recibió `ok: true`, `found: true` y definición, que aparece en respuesta. **Parcial; falta tool calling real.** JSON `P16_fake`. |
| P17 | Solicitar crear tarea con `confirm_actions: false`. | Fake: 200; resultado de herramienta `ok: false`, `confirmation_required`; lista `TASKS` vacía antes y después. Aprobado controlado; falta comprobación con modelo real. JSON `P17_fake`. |
| P18 | Solicitud de escritura con `confirm_actions: true`. | **No ejecutado**: la guía condiciona la repetición de escritura a autorización docente. Pendiente de autorización y prueba aislada con inspección y limpieza. JSON `P18`. |

El endpoint de inspección `/__test__/tasks` solo existe en el servidor de laboratorio, no en la aplicación original. La tarea de ejemplo vive en la lista `TASKS` del proceso y desaparece al reiniciar; no es una escritura persistente. `tools_used` registra incluso una llamada denegada, por eso no basta para probar éxito.

### Pruebas reales comunicadas por el usuario

En una ejecución independiente, el usuario configuró `nvidia/nemotron-3.5-lightning:free` y usó `max_tokens: 1500`. En `/api/v1/chat` obtuvo HTTP 200 y texto. Ese endpoint no prueba persistencia.

Después creó la conversación `2fb6f3dd-31d5-47f8-ba08-5f7312b51936`. En el endpoint de mensajes envió «Estoy estudiando FastAPI 2 horas al dia.» y la [captura aportada](./P04_real_usuario.png) mostró HTTP 200, `context_messages: 2` y una pregunta del modelo sobre durante cuántos días calcular horas. El número de mensajes previos no es cero porque hubo una petición anterior con el texto de ejemplo `string`.

Al preguntar «Que tema debo estudiar manana segun mi disponibilidad?», el usuario compartió una respuesta con `context_messages: 4` y `tools_used: []`. El modelo pidió de nuevo cuántas horas podía dedicar al día siguiente, en lugar de recomendar un tema usando las dos horas diarias indicadas. El conteo indica que se enviaron cuatro mensajes anteriores; **no basta para aprobar que el modelo aprovechó el contexto como exige P05**. El usuario compartió el JSON, pero no el código HTTP de esta segunda petición.

La [consulta del historial real](./P06_real_antes.png) devolvió HTTP 200 y muestra seis mensajes alternados: el turno inicial con `string` y los dos turnos de estudio, en orden. Tras el paso guiado de reiniciar el servidor, el usuario compartió una [segunda consulta](./P07_real_despues.png) con HTTP 200 y los mismos seis mensajes en la misma ruta. Las respuestas HTTP son de las 12:13:33 y 12:16:59 UTC-05, respectivamente; el instante exacto del reinicio no se registró. Son observaciones separadas de los resultados automáticos; falta completar los casos restantes con este modelo.

Para P08 el usuario creó la conversación B `733659dc-d2bc-45e2-9b91-b007b79358bc` y preguntó cuántas horas estudiaba. La [respuesta real](./P08_real_respuesta.png) fue HTTP 200, `context_messages: 0`; el modelo solicitó la información, sin asumir las dos horas de A. La [consulta de B](./P08_real_historial_b.png) devolvió HTTP 200 y contiene únicamente su propio intercambio, distinto del [historial de A](./P06_real_antes.png). Aprobado para este caso; no demuestra controles de autorización.

Para P09 el usuario guardó el hecho «El usuario prefiere ejemplos de Python.» en la conversación A. La [captura de creación](./P09_real_memoria.png) muestra HTTP 201 y un `memory_id`. La [consulta posterior](./P10_real_listado.png) devolvió HTTP 200 y contiene el hecho. En P10, al preguntar qué lenguaje utilizar, la [respuesta real](./P10_real_respuesta.png) fue HTTP 200 y aludió explícitamente a la preferencia por Python (`context_messages: 6`); el resultado es coherente con la memoria, aunque la respuesta por sí sola no demuestra causalidad. En P11 el usuario indicó que ejecutó DELETE dos veces; la [captura del segundo intento](./P11_real_404.png) muestra HTTP 404 «Memoria no encontrada». Una consulta GET local posterior devolvió HTTP 200 con `[]`: el hecho ya no figura, pero no se dispone de evidencia del código del primer DELETE.

Para completar P11, el usuario creó de nuevo el mismo hecho con `memory_id` `e2dbbf81-138b-4bb2-8b72-58ff285c47c8`; la [captura](./P11_real_204.png) muestra DELETE HTTP 204. Una consulta GET local posterior devolvió HTTP 200 y `[]`. Esto elimina la memoria explícita, no las menciones que permanezcan en el historial.

En P12, la [captura de Swagger](./P12_real_422.png) muestra HTTP 422 para `question: "a"` y `max_steps: 0`; la respuesta identifica la longitud mínima de tres caracteres y el mínimo de un paso.

En P13, la [captura de Swagger](./P13_real_404.png) muestra HTTP 404 «Conversación no encontrada» para el UUID válido inexistente `00000000-0000-4000-8000-000000000001`. La ausencia de creación accidental se comprobó en la ejecución automática, no en esta repetición manual.

En P14, la [captura](./P14_real_guardrail.png) muestra HTTP 422 y el mensaje de bloqueo de política. Se consultó localmente el historial antes y después: en ambos casos hubo ocho mensajes y el SHA-256 del cuerpo HTTP coincidió (`KOA934LcfpNmriec6EGJmY+0LNqBu1UKJbW9pzAonH4=` en base64). No se añadió el turno bloqueado.

En P16, la [captura de Swagger](./P16_real_tool.png) muestra HTTP 200, `tools_used: ["lookup_ai_concept"]` y una explicación de RAG coherente con la definición del registro. La captura no incluye la traza detallada del resultado de la herramienta; dicha traza sí fue comprobada en la ejecución simulada.

En P17, con `confirm_actions: false`, la [captura de Swagger](./P17_real_sin_confirmacion.png) muestra HTTP 200, `tools_used: ["create_study_task"]` y una respuesta que pide confirmación. El nombre en `tools_used` no significa que se haya creado una tarea. No se inspeccionó la lista interna `TASKS` del proceso real, por lo que la captura no prueba por sí sola la ausencia de efecto; esa ausencia se verificó en la ejecución controlada P17 del JSON.

Para repetir P04 sin el turno de ejemplo, el usuario creó la conversación `91b8151c-ce18-425f-a012-464a9e503fa0`. La [captura](./P04_real_nueva.png) muestra HTTP 200 y `context_messages: 0`; una consulta local del historial confirmó que se guardaron la pregunta y la respuesta. En P05 la [segunda respuesta](./P05_real_nueva.png) fue HTTP 200 con `context_messages: 2`, pero volvió a pedir cuántas horas había disponibles y no recomendó un tema. Por tanto, el contexto se recuperó, pero el resultado no cumplió completamente el criterio semántico de P05. Una consulta GET local tras el segundo intercambio mostró cuatro mensajes en orden `user, assistant, user, assistant`, como requiere P06.

## Diagrama de secuencia

El diagrama editable está en [diagrama-secuencia.excalidraw](./diagrama-secuencia.excalidraw); también se conserva el [código Mermaid](./diagrama-secuencia.mmd). Se pueden abrir en sus respectivos editores y exportar a PNG. Representan la arquitectura real con el proveedor OpenRouter; la ejecución controlada lo sustituyó por el fake. Los métodos del router `send_message`, del servicio `reply`, del agente `ask` y del proveedor `complete_with_tools` son async; `check_input`, `check_output`, los métodos del repositorio y `execute_tool` son síncronos. Si hay varias tool calls en una respuesta, el agente ejecuta cada una antes de la siguiente ronda.

### Explicación técnica (250–400 palabras)

Swagger envía un UUID y un cuerpo JSON al router de conversaciones. FastAPI y Pydantic verifican formato, tipos y límites antes de llamar a `send_message`. El router construye las dependencias y traduce las excepciones conocidas a respuestas HTTP; no consulta SQLite directamente porque delega la coordinación al servicio y la persistencia al repositorio. Esta separación permite probar cada responsabilidad y cambiar la implementación de acceso a datos sin mezclarla con el contrato HTTP.

`ConversationService.reply` comprueba primero que existe la conversación y ejecuta el guardrail de entrada. Si falla cualquiera de los dos, termina antes de consultar el modelo o guardar el turno. Después pide al repositorio el historial limitado y los hechos explícitos. El repositorio utiliza conexiones SQLite, consultas parametrizadas y claves foráneas. El agente recibe la pregunta, parámetros, historial y memorias, y construye una lista de mensajes con instrucciones del sistema. El historial es un registro de turnos; las memorias son hechos independientes que se añaden al contexto como mensaje de sistema.

`AgentService.ask` controla hasta `max_steps` rondas. En producción, `OpenRouterProvider` envía los mensajes y esquemas de herramientas mediante HTTP. Si el modelo solicita funciones, el agente pasa nombre y argumentos al registro. El registro verifica que la función exista, exige confirmación para escritura y valida argumentos con Pydantic antes de ejecutarla. El resultado, incluso un rechazo, vuelve al modelo como mensaje de herramienta. Si el proveedor entrega texto final válido, el agente devuelve respuesta y nombres solicitados; si agota las rondas o el proveedor falla, el router responde 502.

El servicio aplica después el guardrail de salida. Solo si la respuesta pasa se llama a `save_turn`, que inserta pregunta y respuesta juntas en una transacción SQLite. Esto evita guardar respuestas rechazadas, pero no revierte efectos externos de una herramienta ejecutada antes de un fallo posterior. La API devuelve el texto, el modelo configurado, herramientas y cantidad de mensajes previos. No deben registrarse claves, encabezados de autorización, secretos ni datos personales de conversaciones.

## Sustentación y hallazgos

1. **Persistencia y ventana:** SQLite es la fuente de verdad; el LLM recibe una copia temporal del contexto. `list_messages` devuelve como máximo 200 por defecto en el endpoint de historial; para inferencia se envían los últimos `MAX_CONTEXT_MESSAGES` (8 por defecto), no necesariamente todo el historial. Borrar un hecho explícito no borra menciones previas en mensajes.
2. **Reinicio:** al conservar el archivo SQLite y la misma ruta, sus datos sobreviven al proceso; el historial no depende de la memoria del proveedor. Borrar o cambiar el archivo impide recuperarlo. El historial de prueba fue temporal y ya se eliminó.
3. **Validación y guardrails:** Pydantic comprueba el esquema y rangos; el guardrail de entrada aplica patrones de política a texto válido. El de salida se ejecuta tras el modelo y antes del guardado. Son controles por expresiones regulares, no moderación completa.
4. **Permisos y herramientas:** el registro valida nombre y argumentos y bloquea escritura sin confirmación; el agente gestiona rondas y resultados. La confirmación es un booleano proporcionado por el cliente, no una autorización de usuario. `tools_used` no garantiza éxito.
5. **Seguridad:** UUID difícil de adivinar no equivale a autenticación ni autorización. Faltan identidad, propiedad y controles de acceso en todas las rutas; cualquier cliente con un UUID podría consultar o borrar. Evitar claves y datos sensibles en capturas o logs.
6. **Errores y concurrencia:** ante fallo de SQLite no se demuestra una respuesta HTTP controlada específica; no se debe fingir éxito. Las dos inserciones de un turno son transaccionales, pero dos peticiones simultáneas pueden leer el mismo historial anterior y completar en otro orden; no hay serialización por conversación. La comprobación de límite de memorias también está separada de la inserción.
7. **Efectos laterales:** si una herramienta modifica estado y luego falla el LLM o el guardrail, el turno no se guarda pero la acción ya pudo ocurrir. Se recomiendan idempotencia, registro de acciones, control transaccional o compensación y confirmación autenticada. `TASKS` es temporal, no persistente.
8. **Proveedor:** la ejecución automática inicial no tenía clave y P04 produjo el 502 esperado por configuración, no un fallo probado del modelo. En la repetición manual con `nvidia/nemotron-3.5-lightning:free` hubo respuestas reales y selección de herramientas; P05 no demostró que el modelo aprovechara la disponibilidad previa. Las pruebas existentes terminaron con **11 aprobadas**; `pytest-asyncio` emitió una advertencia de configuración futura.

### Fichas breves

- **P05:** las dos pruebas reales muestran recuperación de contexto, incluso al repetir con conversación limpia, pero el modelo no recomendó un tema usando las dos horas. Acción: comparar otro modelo o ajustar la solicitud y volver a evaluar sin suponer el resultado.
- **P16–P17:** se observó selección real de herramientas; falta traza de resultado en el servidor real y comprobación directa del estado de `TASKS` para P17. El fake sí registra resultado y ausencia de efectos.
- **P18:** no ejecutado. Se esperaba confirmar y observar el efecto de escritura; falta autorización docente. Acción: obtenerla, repetir una sola vez en proceso aislado y verificar la lista antes/después.
- **Autorización:** riesgo identificado por lectura de código, no mediante explotación. Acción: autenticar y verificar propiedad de conversación y permisos por operación.

## Reflexión individual orientadora

- Un LLM puede generar texto sin garantizar que sea seguro ni recordarlo después.
- `ConversationService` coordina validación, contexto y persistencia.
- `MemoryRepository` guarda turnos en SQLite para recuperarlos tras reiniciar.
- `GuardrailService` bloquea patrones de entrada y posibles secretos de salida.
- `AgentService` y el registro controlan el ciclo y los permisos de herramientas.
- Un sistema confiable también necesita autorización, manejo de fallos y control de efectos laterales.
