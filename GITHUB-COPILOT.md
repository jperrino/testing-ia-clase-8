# Uso del proyecto con GitHub Copilot en VS Code

El proyecto está pensado para Claude Code, pero puede usarse con GitHub
Copilot Chat en VS Code. Copilot no lee `CLAUDE.md` ni `.claude/agents/`,
por lo que hay que adaptar las instrucciones y los agentes a sus
ubicaciones.

> Los nombres de archivos y opciones de Copilot cambian entre versiones de
> VS Code. Verificar contra la documentación vigente de
> [VS Code Copilot](https://code.visualstudio.com/docs/copilot/overview).

## 1. Requisitos

- VS Code con la extensión **GitHub Copilot Chat** y una cuenta de Copilot.
- Node.js (para Playwright MCP).
- Usar el chat en **modo Agent**: es el único modo que invoca herramientas
  MCP y edita archivos.

## 2. Servidor Playwright MCP

`.vscode/mcp.json` ya define el servidor `playwright`. Para iniciarlo:

1. Abrir la carpeta del proyecto en VS Code.
2. Ejecutar **MCP: List Servers** desde la paleta de comandos
   (`Ctrl+Shift+P`), seleccionar `playwright` y elegir **Start Server**.
   También se puede iniciar desde el enlace «Start» que VS Code muestra
   sobre el archivo `.vscode/mcp.json`.
3. Confirmar la confianza en el servidor cuando VS Code lo solicite.
4. En el chat (modo Agent), verificar en el selector de herramientas que
   aparezcan las herramientas `browser_*` de Playwright.

## 2b. Servidor Trello MCP (opcional)

`.vscode/mcp.json` también define el servidor `trello` (paquete
`atlassian-trello-mcp`). Lee las credenciales de `.env.trello` mediante
`envFile`, así que alcanza con crear ese archivo a partir de
`.env.trello.example`. Iniciarlo igual que `playwright`, con
**MCP: List Servers**.

## 3. Instrucciones del proyecto

Copilot aplica automáticamente el archivo
`.github/copilot-instructions.md` a cada conversación del workspace.

1. Crear `.github/copilot-instructions.md` con el contenido de `CLAUDE.md`.
2. Ajustar las referencias específicas de Claude:
   - «Claude invoca cada subagente con la herramienta Agent» → el analista
     selecciona el agente de cada etapa en el chat.
   - `.mcp.json` y `.claude/agents/` → `.vscode/mcp.json` y
     `.github/agents/`.
3. Mantener ambos archivos sincronizados cuando se modifique alguno.

## 4. Agentes

Cada subagente de `.claude/agents/` se convierte en un agente
personalizado de Copilot en `.github/agents/<nombre>.agent.md`
(en versiones anteriores de VS Code: *chat modes*, en
`.github/chatmodes/<nombre>.chatmode.md`).

| Subagente Claude | Agente Copilot |
|---|---|
| `.claude/agents/test-runner.md` | `.github/agents/test-runner.agent.md` |
| `.claude/agents/test-charter-generator.md` | `.github/agents/test-charter-generator.agent.md` |
| `.claude/agents/test-case-generator.md` | `.github/agents/test-case-generator.agent.md` |
| `.claude/agents/bug-writer.md` | `.github/agents/bug-writer.agent.md` |
| `.claude/agents/test-execution-reporter.md` | `.github/agents/test-execution-reporter.agent.md` |
| `.claude/agents/bug-publisher.md` | `.github/agents/bug-publisher.agent.md` |

Para cada uno:

1. Copiar el cuerpo del archivo (las instrucciones) sin cambios.
2. Adaptar el encabezado YAML: conservar `description` y reemplazar la
   lista `tools` de Claude (`Read, Write, Glob, Grep`) por las
   herramientas equivalentes de Copilot. Ejemplo para `test-runner`:

   ```yaml
   ---
   description: Explora la aplicación y ejecuta casos de prueba con Playwright MCP sobre la URL de .env.
   tools: ['search', 'edit', 'playwright/*']
   ---
   ```

   Para `bug-publisher`, usar las herramientas de Trello en lugar de las de
   Playwright, por ejemplo `tools: ['search', 'edit', 'trello/*']`.

   Los agentes que no ejecutan pruebas (`test-charter-generator`,
   `test-case-generator`, `bug-writer`, `test-execution-reporter`) no
   necesitan las herramientas de Playwright.

3. Usar como nombres exactos de herramientas los que muestra el selector
   de herramientas del chat de la versión instalada.

## 5. Flujo de trabajo en Copilot

En Copilot no hay un orquestador que encadene los agentes: el analista
selecciona el agente de cada etapa en el selector de agentes del chat,
en el orden del ciclo:

1. `test-runner`: «Realiza la exploración de `registro_cuenta`».
2. `test-charter-generator`: «Genera los charters a partir de la exploración v1».
3. `test-case-generator`: «Genera los casos a partir de los charters v1».
4. `test-runner`: «Ejecuta la tanda 1 de los casos v1».
5. `bug-writer`: «Redacta los defectos a partir de las notas de sesión».
6. `test-execution-reporter`: «Genera el informe final».
7. `bug-publisher` (opcional): «Genera la vista previa de las tarjetas» y,
   tras revisarla, «Publica BUG-002 y BUG-003».

Indicar en cada pedido la funcionalidad, las rutas de entrada y la
versión a usar, y revisar el entregable antes de pasar a la etapa siguiente.

Volver al [README](README.md).
