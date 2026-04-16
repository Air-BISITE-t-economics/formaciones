# OpenClaw — Wiki interna de AirInstitute

Este documento recoge todo lo necesario para explorar, instalar e integrar OpenClaw dentro del equipo. Está pensado para consultarse en GitHub y para que cualquier persona de AirInstitute pueda seguirlo sin conocimientos previos sobre la herramienta.

---

## Tabla de contenidos

1. [Qué es OpenClaw](#1-qué-es-openclaw)
2. [Por qué lo exploramos en AirInstitute](#2-por-qué-lo-exploramos-en-airinstitute)
3. [Cómo está montado por dentro](#3-cómo-está-montado-por-dentro)
4. [Requisitos antes de empezar](#4-requisitos-antes-de-empezar)
5. [Instalación](#5-instalación)
6. [Primer arranque](#6-primer-arranque)
7. [Conectar un canal de mensajería](#7-conectar-un-canal-de-mensajería)
8. [Conceptos que hay que entender bien](#8-conceptos-que-hay-que-entender-bien)
9. [Skills: cómo se amplía el agente](#9-skills-cómo-se-amplía-el-agente)
10. [Integración con n8n](#10-integración-con-n8n)
11. [Integración con ClickUp](#11-integración-con-clickup)
12. [Otras integraciones útiles para el equipo](#12-otras-integraciones-útiles-para-el-equipo)
13. [Seguridad](#13-seguridad)
14. [Por dónde empezar en AirInstitute](#14-por-dónde-empezar-en-airinstitute)
15. [Referencias y recursos](#15-referencias-y-recursos)

---

## 1. Qué es OpenClaw

OpenClaw es un agente de IA de código abierto que corre en local y se maneja desde cualquier app de mensajería: Telegram, WhatsApp, Slack, Discord o iMessage, entre otras. Cuando se le escribe, no solo responde, también actúa: ejecuta comandos, mueve archivos, controla el navegador, llama a APIs y gestiona calendarios. Todo ocurre en local, sin que los datos ni las credenciales salgan de la infraestructura propia.

Lo que lo diferencia de herramientas como ChatGPT o Claude es que no es una interfaz de conversación, es un agente con acceso real al sistema. Se le puede pedir que revise los issues de GitHub de la semana y avise si hay alguno crítico sin asignar, y lo hace solo, sin necesidad de abrir el navegador.

El proyecto lo creó Peter Steinberger y tiene una comunidad activa. Está patrocinado por OpenAI, GitHub y NVIDIA, y en su registro público hay más de 13.000 extensiones publicadas por la comunidad.

---

## 2. Por qué lo exploramos en AirInstitute

En AirInstitute el equipo trabaja con varias herramientas (ClickUp, n8n, GitHub, Notion, Slack...) y buena parte de los problemas que pueden ocurrir del día a día viene de tener que moverse entre ellas para hacer cosas que en teoría son sencillas: actualizar una tarea, revisar un estado, notificar a alguien. OpenClaw puede actuar como capa de orquestación por encima de todas esas herramientas, con acceso desde el móvil o desde cualquier canal de mensajería.

El objetivo de este wiki no es sustituir lo que ya se tiene, sino ver si tiene sentido conectarlo al stack actual para reducir ese tipo de fricción operativa sin tener que construir integraciones a medida.

---

## 3. Cómo está montado por dentro

```
[Canal de mensajería]       Telegram, WhatsApp, Slack...
         |
         v
    [Gateway local]         Servidor Node.js (puerto 18789 por defecto)
         |
    [Agente / LLM]          Claude, GPT, Gemini, o modelos locales
         |
      [Skills]              Extensiones instaladas o creadas por el agente
         |
   +-----------+----------+-----------+
   |           |          |           |
[Archivos] [Browser]  [APIs]      [Webhooks]
```

El **Gateway** es el proceso central: recibe los mensajes, se los pasa al modelo de IA, ejecuta lo que haya que ejecutar y devuelve la respuesta al canal. Puede correr como daemon del sistema o en primer plano si se quiere ver lo que hace en tiempo real.

---

## 4. Requisitos antes de empezar

**Node.js v22 o superior**

```bash
node --version
# tiene que devolver v22.x.x o mayor
```

Si no está instalado, el instalador de OpenClaw se encarga de ello automáticamente.

**Una API Key de algún proveedor de IA**

Hay tres opciones principales:

- [Anthropic / Claude](https://console.anthropic.com): la opción más recomendada para razonamiento y tareas complejas. Es la que se usa habitualmente en AirInstitute.
- [OpenAI / GPT](https://platform.openai.com): buena alternativa, especialmente si ya se dispone de crédito.
- Modelos locales via Ollama o LM Studio: sin coste de API, pero requieren hardware suficiente.

**Un canal de mensajería para interactuar**

Telegram es el más sencillo para empezar. WhatsApp también funciona bien pero el proceso de vinculación es algo más manual.

---

## 5. Instalación

### La forma más rápida

```bash
# macOS / Linux
curl -fsSL https://openclaw.ai/install.sh | bash

# Windows (PowerShell)
iwr -useb https://openclaw.ai/install.ps1 | iex
```

El script descarga todo lo necesario, incluido Node.js si no está disponible.

### Via npm (si ya se tiene Node.js)

```bash
npm install -g openclaw
```

### Desde el código fuente

Para quien quiera leer el código o modificarlo:

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install
pnpm run build
pnpm run openclaw onboard
```

### En servidor (opción recomendada para AirInstitute)

Si el equipo quiere un agente disponible 24/7 sin depender de que alguien tenga el portátil abierto, la mejor opción es desplegarlo en un VPS con Docker:

```bash
docker run -d \
  --name openclaw \
  -p 18789:18789 \
  -v ~/.openclaw:/root/.openclaw \
  -e ANTHROPIC_API_KEY=tu_key \
  openclaw/openclaw:latest
```

Para producción: mínimo 4 vCPUs, 8 GB de RAM y 80 GB de disco.

### App de escritorio (macOS, beta)

Existe una companion app con acceso desde la barra de menús. Requiere macOS 15 o superior. Descarga en: [github.com/openclaw/openclaw/releases/latest](https://github.com/openclaw/openclaw/releases/latest)

---

## 6. Primer arranque

Con todo instalado, se arranca el wizard de configuración:

```bash
openclaw onboard --install-daemon
```

El wizard pregunta en orden:

1. La API key del proveedor de IA
2. Configuración del Gateway (puerto y si se quiere que arranque como daemon)
3. Si se desea conectar algún canal de mensajería ya (se puede dejar para después)
4. El nombre que se le quiere dar al agente

Para comprobar que el Gateway está corriendo:

```bash
openclaw gateway status
```

Y para abrirlo en el navegador sin necesidad de configurar ningún canal externo:

```bash
openclaw dashboard
```

Esto abre `http://127.0.0.1:18789/` con un chat en el que se puede empezar a interactuar directamente con el agente. Es la forma más rápida de hacer las primeras pruebas antes de conectar Telegram u otro canal.

---

## 7. Conectar un canal de mensajería

### Telegram

1. Abrir [@BotFather](https://t.me/BotFather) en Telegram y crear un bot nuevo con `/newbot`. Guardar el token que devuelve.
2. En el onboarding (o después desde el dashboard), seleccionar Telegram como canal e introducir el token.
3. El agente quedará disponible en Telegram como un contacto normal.

### WhatsApp

1. Seleccionar WhatsApp como canal.
2. Escanear el QR que aparece en la terminal con la app de WhatsApp.
3. El agente queda vinculado al número con el que se haya escaneado.

### Otros canales

Discord, Slack, Signal, iMessage, Microsoft Teams, Matrix y Nextcloud Talk tienen soporte oficial. El proceso de configuración es similar en todos los casos y está documentado en [docs.openclaw.ai/channels](https://docs.openclaw.ai/channels).

---

## 8. Conceptos que hay que entender bien

**Gateway**
El proceso Node.js que mantiene todo unido. Recibe los mensajes de los canales, los procesa con el modelo y ejecuta las acciones. Sin el Gateway corriendo, el agente no funciona.

**Memoria persistente**
El agente recuerda lo que se le ha contado entre sesiones. Si se le explica cómo funciona un proyecto o cuáles son las preferencias de notificación del equipo, no hace falta repetirlo. Esa memoria persiste y crece con el uso.

**Heartbeats**
Son tareas que el agente ejecuta por su cuenta en intervalos definidos, sin que haya ningún mensaje entrante. Equivalen a cron jobs con inteligencia: puede enviar un resumen diario de tareas de ClickUp, revisar si hay PRs pendientes de revisión en GitHub o comprobar el estado de una integración.

**Skills**
Las extensiones del agente. Cada skill es código que le da la capacidad de interactuar con un servicio externo o ejecutar un tipo de tarea específico. Hay más de 13.000 en el registro público ClawHub, y el propio agente puede construir nuevas si se le pide.

**Webhooks entrantes**
El Gateway expone endpoints HTTP que servicios externos pueden llamar para activar al agente. Así es como GitHub puede avisar al agente cuando se abre un PR, o cómo n8n puede delegarle trabajo cuando termina un workflow. Esto es lo que convierte a OpenClaw en algo más que un chatbot.

---

## 9. Skills: cómo se amplía el agente

### Instalar una skill existente

Desde el chat con el agente:

```
"Instala la skill de Gmail"
"Instala la skill de GitHub"
```

También se puede ir a [clawhub.ai](https://clawhub.ai), encontrar la skill que se necesita y pegar la URL del repositorio en el chat. El agente gestiona el proceso de instalación solo.

### Pedir al agente que construya una skill nueva

Esta es una de las capacidades más explotables de OpenClaw. Se le puede pedir que se programe a sí mismo:

```
"Crea una skill que, cada vez que una tarea en ClickUp pase a estado
'En revisión', avise por Telegram con el nombre de la tarea y quién la asignó"
```

El agente escribe el código, lo instala y empieza a usarlo sin que haya que tocar nada más.

### Skill oficial de n8n

Existe una skill `n8n` en ClawHub que permite al agente gestionar workflows de n8n directamente desde el chat: crear workflows, modificarlos o dispararlos manualmente. Se detalla en la sección siguiente.

---

## 10. Integración con n8n

De todas las integraciones posibles, esta es la que más sentido tiene para la empresa, ya que el equipo ya usa n8n para automatizaciones. La combinación funciona bien porque cada herramienta hace lo que mejor sabe hacer: OpenClaw razona y decide, n8n ejecuta y conecta APIs.

### El problema que resuelve esta combinación

Si OpenClaw gestiona todo directamente, aparecen tres problemas:

Las integraciones quedan enterradas en archivos de skills difíciles de inspeccionar o auditar. Cada API key vive en el entorno del agente, expuesta a cualquier skill que se instale. Y tareas puramente deterministas (crear una tarea, enviar un email) consumen tokens de razonamiento innecesariamente cuando podrían correr como un nodo simple en n8n.

El patrón que recomienda la comunidad es directo: **OpenClaw decide, n8n ejecuta**. El agente llama a webhooks de n8n para todo lo que requiera integración con APIs externas. Las credenciales de esas APIs viven en el credential store cifrado de n8n. El agente solo conoce la URL del webhook y un token de autenticación.

### Patrón A — n8n activa al agente

n8n recibe un evento externo (un webhook de GitHub, un cambio de estado en ClickUp, un cron job) y llama al agente con un mensaje en lenguaje natural:

```bash
POST http://openclaw.airinstitute.com:18789/hooks/agent
Authorization: Bearer TU_TOKEN
Content-Type: application/json

{
  "message": "Nueva tarea crítica en ClickUp sin asignar: 'Error en X'. Lista: Backend. Creada hace 2 horas. Avisa al equipo t.economics."
}
```

El agente procesa el contexto, toma las decisiones que correspondan y actúa.

### Patrón B — El agente activa n8n

El agente decide que necesita hacer algo que implica una API externa y llama al webhook de n8n correspondiente. Las credenciales nunca salen de n8n.

**En n8n:** se crea un workflow con un nodo Webhook como trigger, con autenticación por header (`x-api-key`). El workflow ejecuta lo que haga falta y devuelve el resultado en el cuerpo de la respuesta.

**En OpenClaw:** una skill describe cuándo y cómo llamar a ese webhook:

```javascript
// skill: actualizar-tarea-clickup
// Delega la actualización a n8n para no exponer la API key de ClickUp

const response = await fetch("https://n8n.airinstitute.com/webhook/clickup-update", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "x-api-key": process.env.N8N_WEBHOOK_SECRET
  },
  body: JSON.stringify({ taskId, status, comment })
});

return await response.json();
```

### Stack Docker conjunto

Si se despliegan ambos servicios en el mismo servidor, se pueden poner en la misma red privada:

```yaml
# docker-compose.yml
services:
  openclaw:
    image: openclaw/openclaw:latest
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - N8N_WEBHOOK_BASE=http://n8n:5678/webhook
    ports:
      - "18789:18789"

  n8n:
    image: n8nio/n8n:latest
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=${N8N_USER}
      - N8N_BASIC_AUTH_PASSWORD=${N8N_PASSWORD}
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
```

Con esta configuración, OpenClaw llama a `http://n8n:5678/webhook/...` sin salir a internet. Se reduce la latencia y se elimina una superficie de ataque innecesaria.

### Lo que no hay que hacer

No darle al agente acceso completo a la API de n8n. Parece cómodo porque así podría crear y gestionar workflows de forma autónoma, pero elimina todas las ventajas de aislamiento. Lo correcto es limitar su acceso a los webhooks de workflows concretos y previamente aprobados.

---

## 11. Integración con ClickUp

A fecha de esta wiki no hay una skill oficial de ClickUp en ClawHub, pero hay tres formas de conectarlo.

### Via n8n (lo más recomendable)

n8n tiene un nodo nativo de ClickUp con soporte para las operaciones habituales: crear tareas, cambiar estados, asignar miembros, leer listas y espacios. La API key de ClickUp vive en n8n.

El proceso es el siguiente: se crea en n8n un workflow con un Webhook trigger y un nodo ClickUp configurado con la acción deseada. Después se crea en OpenClaw una skill que llame a ese webhook cuando sea necesario.

El resultado es que el equipo puede darle instrucciones al agente como:

```
"Crea una tarea en ClickUp en la lista 'Contenidos' con título 'Revisar guión del módulo 3',
asignada a Laura, con prioridad alta y fecha límite el jueves"
```

El agente extrae los parámetros, llama al webhook de n8n y n8n crea la tarea en ClickUp.

### Via API directa de ClickUp

Si no se quiere pasar por n8n, ClickUp tiene una API REST completa. Se puede construir una skill que la llame directamente:

```bash
# Ejemplo: crear una tarea
curl -X POST "https://api.clickup.com/api/v2/list/LIST_ID/task" \
  -H "Authorization: TU_API_KEY_CLICKUP" \
  -H "Content-Type: application/json" \
  -d '{"name": "Revisar guión del módulo 3", "priority": 2}'
```

El inconveniente es que la API key de ClickUp queda en el entorno del agente. Para entornos de producción o en un contexto de equipo, la vía n8n es más segura.

### Webhooks de ClickUp hacia OpenClaw

ClickUp también puede avisar al agente cuando algo cambia: una tarea nueva, un cambio de estado, un comentario. Basta con ir a Settings > Integrations > Webhooks en ClickUp y apuntar al endpoint del Gateway de OpenClaw.

Un ejemplo práctico para AirInstitute: cuando una tarea pase a estado "En revisión" en ClickUp, el agente puede notificar automáticamente en el canal de Telegram o Slack del equipo con el nombre de la tarea, quién la creó y un enlace directo.

---

## 12. Otras integraciones útiles para el equipo

**GitHub**
Skill disponible en ClawHub. El agente puede revisar issues, abrir pull requests, dejar comentarios y leer código. Si se configura un webhook de GitHub apuntando al Gateway, el agente puede reaccionar cuando se abra un PR o falle una Action, sin que nadie tenga que hacer nada.

**Gmail y Google Calendar**
Gmail se integra via Pub/Sub, lo que significa que el agente recibe los emails nuevos en tiempo real sin hacer polling. Calendar funciona con una skill estándar. Útil para automatizar respuestas, clasificar correos o recibir recordatorios de reuniones con contexto.

**Notion**
Skill disponible en ClawHub. Lee y escribe en bases de datos de Notion, crea páginas y actualiza propiedades. Si en AirInstitute se usa Notion para documentación o gestión de proyectos, el agente puede consultarla y actualizarla sin abrir la app.

**Slack**
Skill disponible via Bolt. El agente puede leer mensajes, responder en canales y reaccionar a menciones. También puede usarse como canal principal en lugar de Telegram si el equipo prefiere centralizar la comunicación ahí.

**Cualquier servicio con webhook o API REST**
Cualquier herramienta que soporte webhooks salientes puede disparar al agente. Y cualquier servicio con API puede ser llamado desde una skill. Si una integración concreta no existe en ClawHub, se le puede pedir al agente que la construya a partir de la documentación de la API.

---

## 13. Seguridad

Hay algunas cosas que conviene tener claras antes de conectar OpenClaw a herramientas de producción.

**El agente tiene acceso real al sistema.** No es un chatbot que simula acciones: ejecuta comandos, mueve archivos y llama a APIs con las credenciales que tenga disponibles. Hay que pensar bien qué acceso se le concede y aplicar el principio de mínimo privilegio desde el principio.

**Las skills pueden ser un vector de ataque.** En enero de 2026 se detectaron 341 skills maliciosas en ClawHub con prompt injections, payloads de malware y manejo inseguro de datos. Existe integración con VirusTotal para escanear skills antes de instalarlas, pero revisar el código fuente antes de instalar cualquier skill en un entorno con credenciales de producción sigue siendo necesario.

**El patrón n8n aísla las credenciales.** Cuando las integraciones con APIs externas van a través de n8n, las API keys viven en el credential store cifrado de n8n y el agente nunca las ve directamente. Para el contexto de AirInstitute, donde se maneja acceso a datos de clientes y herramientas de producción, este aislamiento no es opcional.

**Variables de entorno, siempre.** Los tokens y API keys van en variables de entorno (`ANTHROPIC_API_KEY`, `N8N_WEBHOOK_SECRET`...), nunca hardcodeados en archivos de skills ni en repositorios.

---

## 14. Por dónde empezar en AirInstitute

Estos son los primeros pasos que tiene sentido dar, en orden de complejidad creciente:

**Primer paso: instalación local y exploración libre**
Instalar OpenClaw en local, conectarlo a Telegram y pasar una o dos horas hablando con él sin un objetivo fijo. La mejor forma de entender qué puede hacer es usarlo libremente: pedirle que organice la bandeja de entrada, que busque algo en el calendario o que resuma un documento.

**Segundo paso: conectar GitHub**
Instalar la skill de GitHub y configurar un webhook del repositorio principal de AirInstitute apuntando al agente. Observar cómo reacciona cuando se abre un PR o se crea un issue. Evaluar si las notificaciones son útiles tal como llegan o si hay que afinar el comportamiento.

**Tercer paso: conectar ClickUp via n8n**
Montar el patrón descrito en las secciones 10 y 11: un workflow en n8n con un Webhook trigger y un nodo de ClickUp, y una skill en OpenClaw que lo llame. Probar a crear y actualizar tareas desde Telegram. Es el caso de uso con más potencial para el equipo a corto plazo.

**Cuarto paso: heartbeat de equipo**
Una vez que las integraciones anteriores funcionan, configurar un heartbeat diario que agregue información de ClickUp, GitHub y Calendar y envíe un resumen al canal de mensajería del equipo. Esto da una idea clara de hasta dónde puede llegar la automatización sin tener que construir nada complejo.

---

## 15. Referencias y recursos

| Recurso | URL |
|---|---|
| Web oficial | https://openclaw.ai |
| Documentación | https://docs.openclaw.ai |
| Repositorio GitHub | https://github.com/openclaw/openclaw |
| Skills (ClawHub) | https://clawhub.ai |
| Comunidad Discord | https://discord.com/invite/clawd |
| Trust & Security | https://trust.openclaw.ai |
| Integraciones | https://openclaw.ai/integrations |
| Showcase comunitario | https://openclaw.ai/showcase |
| Guía OpenClaw + n8n | https://n8nlab.io/blog/openclaw-n8n-integration-guide |
| Stack Docker conjunto | https://github.com/caprihan/openclaw-n8n-stack |
| awesome-openclaw-skills | https://github.com/VoltAgent/awesome-openclaw-skills |

---

*Documento interno de AirInstitute. Última revisión: Abril 2026.*  
*OpenClaw es un proyecto de código abierto independiente, no afiliado a Anthropic.*
