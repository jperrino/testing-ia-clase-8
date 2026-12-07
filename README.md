# Testing de Software asistido por IA

Proyecto para aplicar Inteligencia Artificial al proceso de Testing de
Software y Quality Assurance. Claude Code, junto con un conjunto de
subagentes especializados, asiste al analista QA en todo el ciclo de
pruebas de una aplicación web: desde la exploración inicial hasta el
informe final de ejecución.

La IA actúa como asistente: cada entregable lo valida y aprueba el
analista QA antes de pasar a la etapa siguiente.

## Ciclo de pruebas

```
Exploración -> Test Charters -> Casos de prueba -> Ejecución (Playwright MCP)
            -> Reportes de defectos -> Reporte de ejecución
```

| Etapa | Subagente | Entrada | Salida |
|---|---|---|---|
| 1. Exploración | `test-runner` (modo exploración) | URL de `.env` | Informe de exploración |
| 2. Charters | `test-charter-generator` | Exploración, historias de usuario, criterios, reglas, mockups | Test charters |
| 3. Casos de prueba | `test-case-generator` | Charters | Casos de prueba y datos de prueba (JSON/CSV) |
| 4. Ejecución | `test-runner` (modo ejecución) | Casos y datos | Resultados, notas de sesión y evidencias |
| 5. Defectos | `bug-writer` | Resultados y notas de sesión | Reportes de defectos y resumen |
| 6. Reporte | `test-execution-reporter` | Resultados, defectos y casos | Informe final y matriz de ejecución |
| 7. Publicación (opcional) | `bug-publisher` | Defectos aprobados | Tarjetas en Trello, con confirmación por tarjeta |

## Requisitos

- [Claude Code](https://claude.com/claude-code) (CLI o extensión de VS Code).
- Node.js (para ejecutar `npx @playwright/mcp` y `npx atlassian-trello-mcp`).
- Para publicar defectos: una cuenta de Trello con un tablero y una API key y token propios.
- Una aplicación web bajo prueba en un ambiente autorizado.

## Configuración

1. **URL bajo prueba:** copiar `.env.example` como `.env` y completarlo.

   ```
   BASE_URL=https://mi-aplicacion-de-pruebas/
   APP_NAME=Nombre de la aplicación
   ENVIRONMENT=LAB
   ```

   `.env` solo contiene configuración no sensible: no guardar contraseñas
   ni tokens.

2. **Playwright MCP:** ya está definido en dos archivos equivalentes.

   | Archivo | Lo usa |
   |---|---|
   | `.mcp.json` | Claude Code |
   | `.vscode/mcp.json` | VS Code / GitHub Copilot |

   Ambos lanzan `npx @playwright/mcp@latest` con `--output-dir` apuntando
   a `salidas/playwright-mcp/`. Mantenerlos sincronizados si se modifica
   alguno.

3. **Trello MCP (opcional, para publicar defectos):** usa el paquete de la
   comunidad `atlassian-trello-mcp`, definido en los mismos dos archivos.

   - **Destino** (no sensible), en `.env`:

     ```
     TRELLO_BOARD_ID=<id del tablero>
     TRELLO_LIST_NAME=Bugs
     ```

   - **Credenciales** (sensibles), en `.env.trello`, a partir de la
     plantilla `.env.trello.example`:

     ```
     TRELLO_API_KEY=<api key>
     TRELLO_TOKEN=<token>
     ```

     Obtenerlas según el procedimiento vigente de Trello para
     desarrolladores. `.env.trello` no se comparte ni se entrega.

   - **Cómo llegan al servidor:**

     | Cliente | Mecanismo |
     |---|---|
     | VS Code / Copilot (`.vscode/mcp.json`) | Lee `.env.trello` con `envFile`. |
     | Claude Code (`.mcp.json`) | Expande `${TRELLO_API_KEY}` y `${TRELLO_TOKEN}` desde las variables de entorno. Cargarlas una vez como variables de usuario de Windows (ver abajo) y reiniciar VS Code. |

     Para cargarlas desde `.env.trello` en PowerShell, desde la carpeta del
     proyecto:

     ```powershell
     Get-Content .env.trello | Where-Object { $_ -match '^(TRELLO_API_KEY|TRELLO_TOKEN)=(.+)$' } |
       ForEach-Object { [Environment]::SetEnvironmentVariable($Matches[1], $Matches[2].Trim(), 'User') }
     ```

4. **Aprobar los servidores MCP:** la primera vez, abrir Claude Code en la
   carpeta del proyecto y aprobar los servidores `playwright` y `trello`
   (comando `/mcp`). Reconectarlos después de cualquier cambio en su
   configuración.

## Uso

Pedir a Claude Code que inicie el ciclo sobre una funcionalidad, por
ejemplo:

> Realiza la exploración de la funcionalidad `registro_cuenta`.

Claude invoca el subagente de cada etapa, presenta el resultado y espera
la aprobación antes de continuar. También se puede invocar un subagente
directamente por su nombre.

Para publicar los defectos aprobados en Trello, pedir la vista previa
(«Genera la vista previa de las tarjetas de los bugs de `registro_cuenta`»),
revisar cada tarjeta y confirmar cuáles publicar. `bug-publisher` solo crea
las tarjetas confirmadas y registra su enlace en
`salidas/<func>/bugs/trello-publicaciones.md`.

Para obtener mejores resultados, entregar la documentación disponible
(historias de usuario, criterios de aceptación, reglas de negocio,
mockups) en `entradas/<funcionalidad>/`. Sin documentación, la aplicación
observada es la fuente, y los resultados esperados que no se puedan
deducir quedan como «Por definir».

## Uso con GitHub Copilot en VS Code

El proyecto está pensado para Claude Code. Para ejecutarlo con GitHub
Copilot Chat en VS Code, seguir las instrucciones de
[GITHUB-COPILOT.md](GITHUB-COPILOT.md).

## Estructura del proyecto

```
.env                          URL de pruebas y destino de Trello (no se versiona)
.env.example                  Plantilla de .env
.env.trello                   Credenciales de Trello (sensible, no se entrega)
.env.trello.example           Plantilla de credenciales de Trello
.mcp.json, .vscode/mcp.json   Configuración de Playwright MCP y Trello MCP
.claude/agents/               Subagentes
CLAUDE.md                     Instrucciones del proyecto para Claude
entradas/<func>/              Documentación provista y decisiones del analista
salidas/<func>/
    exploracion_v<N>.md
    charters_v<N>.md
    casos-de-prueba_v<N>.md
    ejecucion/                Resultados (JSON/CSV) y notas de sesión
    evidencias/               Capturas, logs y snapshots
    bugs/                     Reportes BUG-NNN y resúmenes
    reportes/                 Informe de ejecución y matriz
salidas/playwright-mcp/       Salida técnica de Playwright MCP
test-data/<func>/             Datos de prueba en JSON y CSV
```

`<func>` es el nombre de la funcionalidad en minúsculas, sin tildes ni
espacios. Los entregables se versionan con el sufijo `_v<N>` y nunca se
sobrescriben.

## Subagentes

| Subagente | Responsabilidad |
|---|---|
| `test-runner` | Explora la aplicación y ejecuta casos con Playwright MCP. Registra estados, evidencias y diferencias. |
| `test-charter-generator` | Analiza las fuentes, identifica riesgos y genera test charters para testing exploratorio (SBTM). |
| `test-case-generator` | Deriva casos de prueba y datos sintéticos aplicando técnicas ISTQB; evalúa la cobertura de diseño. |
| `bug-writer` | Redacta reportes de defectos reproducibles y separa riesgos, dudas y observaciones descartadas. |
| `test-execution-reporter` | Consolida métricas, cobertura de ejecución, defectos, riesgos y limitaciones en el informe final. |
| `bug-publisher` | Publica en Trello los defectos aprobados: vista previa y luego solo las tarjetas confirmadas, sin duplicados. |

Las definiciones están en `.claude/agents/`. Las reglas comunes a todos
están en `CLAUDE.md`.

## Trazabilidad

```
Fuente (HU/CA/RN/EX) -> Charter -> Escenario -> Caso -> Dato -> Resultado -> Defecto
```

| Prefijo | Significado |
|---|---|
| HU / CA / RN | Historia de usuario / Criterio de aceptación / Regla de negocio |
| MK / CAP | Mockup / Captura de pantalla |
| EX | Hallazgo del informe de exploración |
| F / R / PA / SUP | Funcionalidad / Riesgo / Pregunta abierta / Supuesto |
| `ch_modulo_01` | Test charter |
| `ch_modulo_01_E01` | Escenario de un charter |
| CP-001 | Caso de prueba |
| TD-001 | Dato de prueba |
| BUG-001 | Defecto |

## Estados de ejecución

| Estado | Significado |
|---|---|
| PASSED | El resultado actual coincide con el esperado. |
| FAILED | El resultado actual no coincide con el esperado. |
| BLOCKED | No se pudo ejecutar o completar por un impedimento. |
| NOT RUN | No se ejecutó. |
| INCONCLUSIVE | La evidencia no permite determinar el resultado, por ejemplo cuando el resultado esperado está «Por definir». |

El porcentaje de aprobación se calcula sobre PASSED + FAILED.

## Reglas principales

- Las pruebas se ejecutan solo sobre `BASE_URL` y solo con autorización
  del analista sobre un plan de ejecución.
- Solo datos sintéticos: sin datos personales reales, contraseñas reales
  ni tokens.
- No se inventan requerimientos, resultados esperados ni evidencias.
- Un comportamiento observado es un hecho, no necesariamente el esperado:
  sin fuente u oráculo, una diferencia es una duda, no un defecto.
- La ejecución usa herramientas estándar de interacción de Playwright MCP;
  no se simulan acciones.
- Ante login, CAPTCHA o controles de acceso, la ejecución se detiene y
  se solicita intervención del analista.
- Los defectos no se registran en sistemas externos sin confirmación: en
  Trello se publican solo las tarjetas que el analista confirma una por una.
- Las credenciales de Trello viven solo en `.env.trello`; ningún agente las lee.

El detalle completo está en `CLAUDE.md` y en cada subagente.

## Nota sobre la entrega

Para la entrega se renombraron los archivos y directorios ocultos (los que
comienzan con punto), para que no queden ocultos al descomprimir o explorar
el proyecto:

| Nombre original | Nombre en la entrega |
|---|---|
| `.claude/` | `claude/` |
| `.vscode/` | `vscode/` |
| `.env` | `env` |
| `.mcp.json` | `mcp.json` |
| `.env.trello.example` | `env.trello.example` |

**`.env.trello` no se incluye en la entrega**, porque contiene
credenciales reales. Para ejecutar el proyecto, crearlo a partir de
`.env.trello.example`.

Las rutas referenciadas en la documentación y en los agentes se
mantienen con los nombres originales.

**Para ejecutar el proyecto hay que revertir este cambio**, renombrándolos
otra vez con el punto inicial. Claude Code, VS Code y Playwright MCP solo
reconocen los nombres originales.

## Control de versiones

El proyecto es un repositorio git. `.gitignore` excluye:

| Excluido | Motivo |
|---|---|
| `.env`, `.env.trello` | Configuración del ambiente y credenciales (usar las plantillas `.example`). |
| `.claude/settings.local.json` | Configuración local de permisos de Claude Code. |
| `entradas/*`, `salidas/*`, `test-data/*` | Resultados de cada ciclo de pruebas; solo se versiona la estructura (`.gitkeep`). |
| `.playwright-mcp/` | Salida técnica de Playwright MCP. |
