---
layout: default
title: Cómo usar Asentiq desde cada cliente
description: Guía de instalación de Asentiq para Codex, Gemini CLI, Claude Code, ChatGPT y otros asistentes.
permalink: /como-usar-asentiq/
---

## Cómo usar Asentiq desde cada cliente

Asentiq 0.11.0 incluye las mismas skills contables para varios asistentes. Elige el método que corresponde al cliente que utilizas. [Descarga los archivos de esta versión](https://github.com/dienomb/asentiq/releases/tag/v0.11.0).

### Codex CLI, Gemini CLI, Claude Code, GitHub Copilot y Cursor

Instala Asentiq con [APM](https://microsoft.github.io/apm/):

```sh
apm install dienomb/asentiq#v0.11.0
```

APM instala las skills para el cliente compatible. Después, abre una conversación en Codex CLI, Gemini CLI, Claude Code, Copilot o Cursor y pide la tarea contable que necesitas: consultar una norma, revisar un asiento, preparar un cierre o leer unas cuentas. El paquete incluye el motor de Asentiq; requiere Python 3.10 o posterior y no necesita dependencias adicionales.

### Claude app

Descarga `asentiq-claude-app-0.11.0.zip` desde los archivos de la versión. En Claude, ve a **Customize > Plugins > Upload plugin**, selecciona el ZIP y activa el plugin. Abre una conversación y pide la revisión contable.

### ChatGPT

Hay dos formas de usar Asentiq desde ChatGPT:

1. **Plugin privado:** descarga `asentiq-chatgpt-plugin-0.11.0.zip` e instálalo con [Plugin Creator](https://developers.openai.com/plugins/build/plugins). Incluye el motor de Asentiq. Esta modalidad necesita que ChatGPT pueda ejecutar sus scripts de Python.
2. **GitHub Actions:** instala la skill `asentiq-chatgpt-actions` (archivo `asentiq-chatgpt-actions-chatgpt-SKILL.md` de la versión) y conecta la app **Github mcp actions**. La guía técnica explica la conexión y los permisos necesarios: [instalación de Asentiq](https://github.com/dienomb/asentiq/blob/main/docs/install.md#use-asentiq-from-chatgpt-through-github-actions).

La solicitud a Actions tiene un límite de 50 KiB codificados: queda un máximo aproximado de 37 KiB para un único archivo, y menos si se incluyen varios archivos u otros datos. Hasta completar la revisión de privacidad, utiliza solo consultas generales, datos ficticios o información no confidencial.

### Otros clientes compatibles con MCP

Si tu asistente puede iniciar un servidor MCP local por stdio, descarga `asentiq-mcp-server-0.11.0.zip`, descomprímelo y configura el cliente para ejecutar `python mcp/server.py` desde esa carpeta. Este servidor local usa el motor incluido y no requiere un servicio alojado. La conexión MCP local es independiente de la integración de ChatGPT mediante GitHub Actions.

### ¿Qué método elijo?

- **Codex CLI o Gemini CLI:** APM.
- **Claude Code, GitHub Copilot o Cursor:** APM.
- **Claude app:** plugin ZIP.
- **ChatGPT:** plugin privado o skill con GitHub Actions.
- **Otro cliente con soporte MCP local:** servidor stdio.

Las funciones disponibles y sus límites están en el [repositorio de Asentiq](https://github.com/dienomb/asentiq). Para usarlo, selecciona la skill adecuada y describe la pregunta o revisión. El profesional debe comprobar los datos aportados y validar cualquier conclusión antes de actuar.
