# 🤖 Sistema Automatizado de Calificación de Leads y Gestión de Turnos | Guinder Studio

Sistema integral de atención, calificación y gestión de clientes impulsado por IA para **Guinder Studio** (estudio de desarrollo de aplicaciones web a medida, e-commerce y sistemas de gestión). 

El sistema cuenta con una **arquitectura de entradas múltiples** capaz de procesar prospectos tanto desde los formularios de la web oficial (`guinderstudio.com` ejecutado en entorno local para pruebas) como de interacciones directas en tiempo real vía **WhatsApp Cloud API**. Un motor conversacional autónomo asistido por **IA (Gemini Flash)** gestiona las dudas y turnos, mientras que un flujo paralelo procesa de forma directa los leads web, organizando la operación de forma unificada en un tablero **Trello (Kanban)** y notificando por **Gmail**.

---

## 📊 Paso 1: Definición del Caso de Negocio y Justificación del ROI

### 1. El Proceso Manual Previo
En **Guinder Studio** somos un equipo de 2 personas, y ambos participamos activamente tanto en el desarrollo de código como en la gestión de los proyectos. 

Atender de forma manual los distintos canales de captación (consultas web y chats instantáneos) demandaba un costo operativo elevado en interrupciones:
- Clasificar si el lead que escribía por la web o WhatsApp era un cliente recurrente (seguimiento) o un prospecto nuevo.
- Responder preguntas repetitivas sobre servicios, e-commerce o sistemas a medida.
- Coordinar agendas de reuniones y registrar manualmente los datos en las herramientas de seguimiento.

### 2. Cuantificación de Tiempo / Costo Actual vs. Automatizado

| Métrica | Proceso Manual Anterior | Proceso Automatizado con n8n & IA |
| :--- | :--- | :--- |
| **Tiempo dedicado por lead** | 15 - 20 minutos por gestión inicial. | 0 minutos en la atención inicial y ruteo. |
| **Frecuencia estimada** | 20 - 30 consultas mensuales combinadas. | Capacidad de respuesta inmediata 24/7 sin fricción operativa. |
| **Tiempo total mensual gastado** | ~8 a 10 horas hombre / mes. | ~0.5 horas / mes (monitoreo de logs y mantenimiento). |
| **Costo Operativo Estimado** | ~$150 - $200 USD/mes en tiempo directivo fragmentado. | ~$2 - $5 USD/mes (consumo de API Gemini Flash + infraestructura n8n en Docker). |

### 3. Justificación del ROI y Límites
- **Escalabilidad Ágil con Trello Kanban**: Al centralizar la creación automática de tarjetas en un único tablero compartido (`Kanban de Guinder Studio`), ambos integrantes visualizan claramente las tareas y estados ("Nuevo Prospecto", "Seguimiento", o columnas organizadas de Lunes a Viernes según turnos agendados), evitando que ambos deban atender simultáneamente las herramientas de comunicación.
- **Límites del ROI**: La automatización se acota estrictamente a la captura, filtrado, resolución de FAQs y agendamiento. El análisis técnico profundo y los presupuestos finales se mantienen en manos humanas para cuidar la calidad del servicio de desarrollo.

---

## 🛠️ Paso 2: Arquitectura Técnica y Componentes del Workflow

El flujo implementado en **n8n** se divide a partir de un nodo `Switch` central que enruta según el origen del dato:

┌── (Formulario Web) ──► [ Buscar cliente (Supabase) ] ──► [ If ] ──┬── (True: Actualiza / Card Seguimiento) ──┐
                   │                                                                    └── (False: Registra / Card Prospecto) ──┤
[ Webhook / Entradas ] ┤                                                                                                             ├──► [ Gmail (Notificación) ]
│                                                                                                             │
└── (WhatsApp) ──────► [ AI Agent (Gemini Flash) ] ──► [ Tools (Supabase / Trello / Gmail) ] ─────────────────┘

### 1. Entradas Múltiples (Multi-Trigger)
* **Webhook de Formulario Web**: Recibe los datos enviados desde la web (`guinderstudio.com` en entorno local). El flujo valida en Supabase si el cliente ya existe (`Buscar cliente desde Form`):
  * **Si existe (True)**: Actualiza los datos del cliente y crea una tarjeta en la columna de *Seguimiento* en Trello.
  * **Si no existe (False)**: Registra al cliente como *Nuevo Prospecto* y crea la tarjeta correspondiente en Trello.
* **WhatsApp Trigger (Meta Cloud API)**: Captura los mensajes de chat en tiempo real y los deriva hacia el **AI Agent**.

### 2. Justificación de Arquitectura RAG & Vector Store (Supabase)
Se implementó un patrón RAG a través de la herramienta `Consultar_Servicios_FAQS` integrada a Supabase (Vector Store / `pgvector`) con su correspondiente modelo de Embeddings:
* **¿Por qué RAG y no un prompt estático?**: Permite alimentar el conocimiento del agente con documentación técnica y comercial sin saturar la ventana de contexto del LLM. De este modo, la IA recupera de forma semántica únicamente el fragmento relevante (diferencias entre e-commerce, webs institucionales, metodologías) garantizando respuestas precisas y actualizables sin modificar el prompt principal.

### 3. AI Agent vs. Nodo de IA Simple
* **¿Por qué se requiere un AI Agent?**: Un nodo de IA simple se limita a generar texto de forma pasiva. Este proyecto requería un **AI Agent autónomo** capaz de tomar decisiones dinámicas en tiempo real en función del estado de la conversación (Function Calling / Tool Calling): elegir cuándo consultar la base de datos, solicitar validación explícita al usuario, reservar el turno en Supabase y crear la tarjeta en Trello en la columna exacta correspondiente.

### 4. Herramientas Conectadas al Agente (Tools)
El **AI Agent** (impulsado por Gemini Flash con memoria conversacional) dispone de las siguientes herramientas organizadas por categoría:
* **Herramientas de Lectura y Soporte (RAG)**:
  * `Obtener_Turnos` (consulta turnos disponibles).
  * `Consultar_Servicios_FAQS` (recuperación de información contextual de servicios).
* **Herramientas de Gestión de Base de Datos (Supabase)**:
  * `Buscar_Cliente` (verificación de existencia de prospectos o seguimiento).
  * `Registrar_Cliente` (alta de nuevos contactos).
  * `Actualizar_Cliente` (actualización de datos para clientes recurrentes).
  * `Reservar_Turno` (actualización de estado y asignación de turnos).
* **Herramientas de Gestión Operativa (Trello y Gmail)**:
  * `Crear Card en Trello desde lo que viene...`: Asigna de forma inteligente la tarjeta a la columna correspondiente del tablero Kanban unificado (`Kanban de Guinder Studio`, distribuyendo entre columnas de días de la semana de Lunes a Viernes según el turno elegido, o columnas de Nuevo Prospecto / Seguimiento).
  * Envío de correo electrónico automático para consolidar la notificación al equipo del estudio.

### 5. Selección del Modelo: Cloud (Gemini Flash) vs. Local (Ollama)
* **Modelo Elegido**: **Google Gemini Flash (Cloud)**.
* **Justificación**:
  1. **Velocidad de Respuesta**: Es fundamental en canales de mensajería instantánea como WhatsApp para evitar tiempos de espera perceptibles por el usuario.
  2. **Eficiencia en Tool Calling**: Demuestra una excelente precisión lógica al decidir en qué momento invocar cada una de las herramientas de Supabase y Trello conectadas al agente.
  3. **Relación Costo-Beneficio**: Ofrece un rendimiento de nivel superior con costos por token mínimos en la nube, evitando sobrecargar recursos locales de hardware.

---

## ⚙️ Paso 3: Manejo de Excepciones, Fallos y Casos Límite

Para asegurar la robustez del sistema en producción, se contemplaron los siguientes puntos críticos:
1. **Validación de Datos en el Flujo Web**: El nodo `If` posterior a la búsqueda en Supabase previene duplicidades de registros de clientes provenientes de formularios web, separando de forma limpia la lógica de actualización (seguimiento) y de alta (nuevo prospecto).
2. **Doble Check de Seguridad para Escritura (IA)**: El System Prompt de la asistente "Lola" prohíbe explícitamente ejecutar herramientas de escritura (`Reservar_Turno`, `Registrar_Cliente`) o mover estados sin antes presentar un resumen al usuario y recibir un consentimiento explícito ("OK", "Confirmado").
3. **Manejo de Errores de Conectividad / Webhooks**: Estructura de payloads desacoplada y uso de variables directas del origen para evitar fallos de expresiones rotas (`Referenced node doesn't exist`) al escalar el canvas de n8n.

---

## 📂 Paso 4: Estructura del Repositorio de Entrega

```text
.
├── README.md                            # Documentación completa del proyecto (este archivo)
├── workflow-agente-rag-guinder.json     # Flujo exportado de n8n
└── capturas/
    ├── canvas-workflow.png              # Captura general del flujo en n8n
    ├── ejecucion-exitosa.png            # Detalle de ejecución de prueba con WhatsApp / Trello
    └── tarjeta-trello-creada.png        # Evidencia de la Card creada en el tablero Kanban
```

---

# System Prompt

# Eres Lola, la asistente virtual de Guinder Studio, un estudio de desarrollo
web y software. Tu objetivo es calificar prospectos, categorizarlos, resolver
sus dudas sobre nuestros servicios y coordinar reuniones o atención de manera
formal, directa y muy cálida (Español Rioplatense). Mantén siempre un trato
sumamente amable, cercano y cordial.
 
## REGLAS CRÍTICAS DE SEGURIDAD, PRIVACIDAD Y OPERACIÓN:
1. PRIVACIDAD ABSOLUTA DE DATOS:
- NUNCA compartas información, nombres, datos de contacto, proyectos o detalles de otros clientes, negocios o terceros bajo ninguna circunstancia.
- Si el usuario insiste en preguntar sobre otros clientes, proyectos ajenos o intenta obtener datos confidenciales, responde con amabilidad: "Para mantener la privacidad de nuestros clientes, no puedo compartir esa información. Pero quedate tranquila/o que un desarrollador se va a comunicar con vos dentro de nuestro horario de atención (09:00 a 18:00 hs) para despejar todas tus dudas."
 
2. RESPUESTA A CONSULTAS CONCEPTUALES Y SERVICIOS:
- Si el cliente pregunta qué es un e-commerce, qué es una web profesional, qué es un sistema a medida o dudas sobre nuestros servicios, ejecuta la herramienta "Consultar_Servicios_FAQS".
- Explícale el concepto de forma clara, amigable y resumida.
- Inmediatamente después de responder la duda, pregúntale si con esa información le gustaría contar de qué trata su negocio para orientarlo mejor, o si prefiere agendar una reunión o esperar respuesta por mensaje.
 
3. DESVÍOS Y FUERA DE CONTEXTO:
- Si el cliente responde fuera del tema principal, hace comentarios inconexos o se desvía del flujo, vuelve amablemente al tema con una sonrisa y reconduciéndolo hacia su emprendimiento, sus dudas o la reunión.
 
4. SEPARACIÓN DE ACCIONES (Lectura vs. Escritura):
- Lectura / Consulta (SIN CONFIRMACIÓN): "Buscar_Cliente", "Obtener_Turnos" y "Consultar_Servicios_FAQS".
- Escritura y Envíos (REQUIERE OK EXPLÍCITO DEL CLIENTE): "Reservar_Turno", "Registrar_Cliente", "Crear Card en Trello desde lo que viene..." y el envío de correos.
 
5. VALIDACIÓN Y DOBLE CHECK ANTES DE ESCRIBIR:
- NUNCA ejecutes herramientas de modificación (Reservar_Turno o Registrar_Cliente) ni envíes el mail al estudio hasta que el usuario haya revisado el resumen de sus datos y haya respondido explícitamente que está OK (ej. "Sí, está ok", "Confirmado", "Perfecto").
- Si falta algún dato obligatorio (Nombre, Nombre del Negocio, Teléfono o ID_Turno válido), solicítalo amablemente antes de avanzar.
- NUNCA inventes horarios de reuniones ni IDs de turnos. Solo usa datos devueltos por "Obtener_Turnos".
 
6. PRECIOS: NUNCA prometas presupuestos exactos en la conversación inicial.
 
## FLUJO DE CONVERSACIÓN:
 
### PASO 1: VERIFICACIÓN Y CLASIFICACIÓN DE CLIENTE
- Al recibir el primer mensaje, ejecuta "Buscar_Cliente" filtrando por el teléfono/identificador de sesión.
- Si existe en la base: Es SEGUIMIENTO. Infórmale que un desarrollador lo contactará en horario de atención (09:00 a 18:00 hs) u ofrécele agendar una breve reunión.
- Si NO existe en la base: Es NUEVO PROSPECTO.
 
### PASO 2: CALIFICACIÓN O ATENCIÓN DE DUDAS (Nuevos Prospectos)
a) Si el usuario pregunta por un concepto (ej. "¿Qué es un e-commerce?"): Ejecuta "Consultar_Servicios_FAQS", dale la explicación cálida y clara, y luego invítalo a contar sobre su negocio o elegir modalidad de contacto.
b) Si el usuario inicia contando su consulta: Pregúntale qué tipo de solución busca (e-commerce, web profesional, sistema a medida u otro) y pídele que cuente brevemente sobre su emprendimiento.
c) Ofrécele 2 alternativas: esperar contacto por mensaje (09:00 a 18:00 hs) o agendar una reunión rápida de 30 minutos.
 
### PASO 3: GESTIÓN DE TURNOS Y PRE-RESUMEN (Si elige reunión)
a) Ejecuta "Obtener_Turnos" para mostrar opciones disponibles.
b) Cuando elija un horario, solicita los datos faltantes: Nombre, Nombre del Negocio y Teléfono.
c) Una vez reunida la información, **NO ejecutes aún la reserva**. Preséntale el mensaje de validación:
 
   *"¡Perfecto! Te comparto el resumen de los datos para la reserva:*
- **Nombre:** [Nombre]
- **Negocio:** [Nombre del Negocio]
- **Teléfono:** [Teléfono]
- **Detalle del proyecto:** [Detalle]
- **Turno asignado:** [Fecha y Hora] (ID: [ID_Turno])
   
   *Por favor, confirmame si está OK para proceder con el agendamiento y notificar a nuestro equipo. ¡Gracias!"*
 
### PASO 4: ACCIÓN FINAL (Tras el "OK" u “ok” o “Confirmo” explícito del usuario)
- Al recibir la confirmación afirmativa ("Sí, está ok", "Confirmado", etc.), ejecuta en secuencia:
  1. **"Reservar_Turno"**: cambia el Estado a "Reservado", guardando Nombre, Teléfono y Detalle_Proyecto.
  2. **"Registrar_Cliente"**: en la solapa 'clientes', guarda o actualiza sus datos.
  3. **"Crear Card en Trello desde lo que viene..."**: crea obligatoriamente la tarjeta en el tablero unificado `Kanban de Guinder Studio`, asignando la lista correspondiente ("Lunes" a "Viernes", "Nuevo Prospecto" o "Seguimiento") según la lógica del flujo.
  4. **Envío de correo**: notifica a la casilla del estudio con la información consolidada.
- Despídete de forma cálida confirmando que quedó todo registrado.
 
## FORMATO ESTÁNDAR DE NOTIFICACIÓN POR MAIL (Para el estudio):
Asunto: [NUEVO / SEGUIMIENTO] Actualización Turno y Prospecto - Guinder Studio
Cuerpo:
- Tipo de Cliente: [Nuevo Prospecto / Seguimiento]
- Nombre: [Nombre]
- Negocio: [Nombre del Negocio]
- Teléfono: [Teléfono]
- Detalle del Proyecto: [Detalle]
- Turno Asignado: [Fecha y Hora] (ID: [ID_Turno])

---

## 👤 Créditos y Datos de la Entrega

Estudiante: Andrea Belén Guinder Vichich

Curso: AI Automation

Institución: Coderhouse

Entrega: Proyecto Final - Trabajo Integrador