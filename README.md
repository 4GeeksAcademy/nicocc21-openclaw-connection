# 🤖 Integración de OpenClaw con Telegram y Google Workspace

![OpenClaw](https://img.shields.io/badge/OpenClaw-agente%20IA-blue)
![Telegram](https://img.shields.io/badge/Telegram-bot-26A5E4?logo=telegram&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Composio-black)
![Google Docs](https://img.shields.io/badge/Google%20Docs-4285F4?logo=googledocs&logoColor=white)
![Google Calendar](https://img.shields.io/badge/Google%20Calendar-4285F4?logo=googlecalendar&logoColor=white)

## 📌 Descripción

Este proyecto documenta la configuración de un agente de **OpenClaw** conectado a **Telegram** y a servicios de **Google Workspace** mediante **Composio MCP**.

La integración se validó de extremo a extremo: el usuario envía una solicitud por Telegram, el agente **Yayo** la procesa y puede crear un documento en **Google Docs** y un evento en **Google Calendar**.

## ✅ Integraciones realizadas

- 💬 Conexión de un bot de Telegram con el agente Yayo de OpenClaw.
- 🔌 Configuración de Composio como servidor MCP para la integración con Google Workspace.
- 📄 Conexión activa y verificación de Google Docs y Google Calendar.
- 🧪 Prueba del flujo completo, desde el mensaje de Telegram hasta la confirmación de los recursos creados.

## ⚙️ Flujo técnico

```mermaid
flowchart LR
    A[👤 Usuario] -->|Mensaje| B[💬 Bot de Telegram]
    B --> C[🤖 Agente Yayo<br/>OpenClaw]
    C -->|Acciones| D[🔌 Composio MCP]
    D --> E[📄 Google Docs]
    D --> F[📅 Google Calendar]
    C -->|Confirmación| B
```

1. El usuario envía un mensaje al bot de Telegram.
2. Telegram entrega la solicitud al agente OpenClaw.
3. El agente Yayo interpreta la petición y determina las acciones necesarias.
4. Composio MCP ejecuta las operaciones sobre Google Docs y Google Calendar.
5. OpenClaw responde al usuario por Telegram confirmando el resultado.

## 🔍 Verificación

La configuración de MCP se comprobó con:

```bash
openclaw mcp status
```

La salida confirmó una conexión activa con Google Docs y Google Calendar.

## 📸 Evidencias

Capturas de las pruebas realizadas. Todas fueron difuminadas para evitar la exposición de información personal.

| Paso | Descripción | Captura |
|------|-------------|---------|
| 1 | Conexión del bot de Telegram | ![Telegram conectado](evidencias/01-telegram-conectado.png) |
| 2 | Estado del MCP de Composio | ![Composio MCP](evidencias/02-composio-mcp.png) |
| 3 | Documento creado en Google Docs | ![Google Docs](evidencias/03-google-doc.png) |
| 4 | Evento creado en Google Calendar | ![Google Calendar](evidencias/04-google-calendar.png) |

## 🛠️ Tecnologías

OpenClaw · Telegram Bot API · MCP (Composio) · Google Docs · Google Calendar
