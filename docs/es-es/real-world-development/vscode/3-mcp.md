---
title: "Ejercicio 3: Probar la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Acabas de implementar el filtrado con el modo agente. Antes de abrir una solicitud de incorporación de cambios, comprueba que funciona en el navegador. Configurarás el **servidor MCP de Playwright** para que Copilot controle un navegador real y pruebe la funcionalidad. Después publicarás la rama y abrirás la PR.

En este ejercicio aprenderás qué es Model Context Protocol (MCP), cómo los servidores MCP amplían las herramientas de Copilot, cómo añadir Playwright MCP al espacio de trabajo y cómo pedir a Copilot que pruebe la funcionalidad en el navegador.

## ¿Qué es Model Context Protocol (MCP)?

El modo agente resulta más útil cuando puede acceder a herramientas ajenas al editor. Model Context Protocol (MCP) es un estándar que permite a Copilot comunicarse con herramientas y servicios externos.

![Diagrama del modo agente y su interacción con el contexto, el modelo y las herramientas, incluidas las de servidores MCP y extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

MCP permite a los agentes de IA acceder a información actualizada mediante recursos y realizar acciones en nombre de la persona usuaria mediante herramientas. Un servidor MCP actúa de puente entre el agente y los servicios externos, como API existentes o herramientas locales.

Algunos servidores conocidos:

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)** ofrece API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios de GitHub.
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)** permite automatizar el navegador con Playwright.

GitHub aloja un [registro MCP](https://github.com/mcp) para facilitar la búsqueda y las contribuciones.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa su código fuente, verifica quién los publica y considera sus implicaciones de seguridad. Utiliza solo servidores de confianza y ten cuidado al conceder acceso a recursos u operaciones sensibles.

## Revisar la configuración de MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en este espacio de trabajo.

1. Abre `.vscode/mcp.json` en el codespace.
2. Comprueba que ya incluye esta entrada `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

La plantilla ya incluye el servidor remoto de GitHub, que permitió a Copilot leer el backlog. VS Code se conecta mediante HTTP y solicita la autenticación de GitHub la primera vez que Copilot utiliza sus herramientas.

## Añadir el servidor MCP de Playwright

El servidor [Playwright MCP][playwright-mcp-server] proporciona a Copilot un navegador controlable para probar la funcionalidad.

1. En `.vscode/mcp.json`, añade una entrada `playwright` junto a `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Guarda el archivo.

`github` es un servidor remoto; `playwright` es local. VS Code lo inicia ejecutando `npx @playwright/mcp@latest`. La opción `--headless` ejecuta el navegador sin ventana visible, algo necesario en un codespace sin escritorio.

> [!NOTE]
> Tailspin Toys ya utiliza Playwright en las pruebas de extremo a extremo, por lo que normalmente el navegador está instalado. Si Copilot indica que falta, pídele que ejecute `npx playwright install chromium`.

## Iniciar y autorizar el servidor

VS Code inicia los servidores MCP cuando se necesitan por primera vez y solicita confirmar que confías en ellos.

1. En `.vscode/mcp.json`, selecciona **Start** sobre la entrada `playwright` para iniciar el servidor y comprobar la configuración.
2. Si VS Code solicita confirmación, revisa la configuración y selecciona la opción para confiar en el servidor.

Este paso es opcional: si no lo inicias manualmente, VS Code lo iniciará la primera vez que Copilot necesite sus herramientas.

## Probar la funcionalidad de filtrado

Playwright MCP proporciona a Copilot un navegador real. El agente puede abrir una página, aplicar filtros y resumir los resultados. El servidor utiliza el árbol de accesibilidad de la página en lugar de capturas de pantalla; el agente analiza elementos etiquetados como botones, enlaces y listas, igual que hace la tecnología de asistencia.

Con el servidor conectado y la aplicación en marcha, envía esta petición:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot abrirá un navegador mediante Playwright MCP, realizará los pasos y te informará de los resultados. Compáralos con los criterios de aceptación de la incidencia. Si hay problemas, pide aclaraciones o correcciones antes de abrir una PR.

> [!NOTE]
> La aplicación debe estar en ejecución en `http://localhost:4321`. Si detuviste el servidor de desarrollo, vuelve a iniciarlo. La primera vez, Playwright MCP quizá tenga que descargar un navegador; si falta, pide que ejecute `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publicar la rama y crear una solicitud de incorporación de cambios

1. Abre **Source Control** en el codespace y revisa los cambios de Copilot.
2. Prepara los cambios con el icono **+**.
3. Genera un mensaje de confirmación con el botón **Sparkle**.

   ![Panel Source Control con los cambios realizados](../../../_images/ex3-source-control-changes.png)

4. Selecciona **Publish** para enviar la rama al repositorio.

### Crear la solicitud

1. En Copilot Chat, selecciona **New Chat**.
2. Selecciona **Agent** para que Copilot pueda utilizar las herramientas de GitHub.
3. Envía:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Si Copilot lo solicita, selecciona **Continue** para permitirle consultar información y realizar acciones. Puede que tengas que autenticarte la primera vez.
5. Comprueba que Copilot encuentra la incidencia correcta y crea la PR.
6. Abre el enlace y revisa la solicitud, pero **no la combines todavía**.

## Resumen y pasos siguientes

Has aprendido qué es MCP, añadido Playwright MCP al espacio de trabajo, utilizado el servidor para probar la funcionalidad en un navegador y publicado la rama para abrir una solicitud de incorporación de cambios. A continuación, [crearás un agente personalizado][next-lesson] para tareas específicas como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP y por qué todo el mundo habla de ello][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
