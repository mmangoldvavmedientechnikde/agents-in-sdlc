---
title: "Ejercicio 2: Añadir funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso los cambios sencillos suelen afectar a varios archivos y requieren ejecutar pruebas. Como desarrollador, normalmente tienes que localizar los archivos, editarlos, probarlos, depurar los fallos y volver a modificar lo que falte. El modo agente de Copilot puede explorar el proyecto, actualizar varios archivos, ejecutar tareas como las pruebas y corregir problemas detectados. En este ejercicio utilizarás el modo agente para añadir funcionalidad al sitio.

> [!NOTE]
> El modo agente y el agente en la nube son experiencias distintas. El modo agente trabaja en el IDE, con ciclos rápidos de interacción. El agente en la nube trabaja de forma asíncrona con incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo el modo agente explora el proyecto, identifica los archivos relevantes, implementa cambios coordinados en la interfaz y la capa de datos, y genera cambios y pruebas que debes revisar antes de integrarlos.

## Escenario

A medida que crece la lista de juegos, quieres permitir el filtrado por categoría y editor. En el ejercicio anterior ya creaste un auxiliar para obtener editores; ahora completarás con Copilot el resto del trabajo de datos, interfaz y pruebas.

## Ejecutar el sitio web de Tailspin Toys

Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Permite mostrar juegos y sus detalles. La aplicación es un único sitio Astro que genera páginas HTML estáticas durante la compilación. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM; no hay una API de backend independiente ni un framework de interfaz en el cliente. Los auxiliares reutilizables de acceso a datos están en `src/lib/`; la interactividad se implementa con scripts Astro pequeños que utilizan las API estándar del DOM.

### Iniciar el sitio

1. Vuelve al codespace. Después del ejercicio anterior deberías estar en `main`.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Actualiza `main`, crea la rama del filtrado e inicia el servidor:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   npm run dev
   ```

Cuando el servidor Astro esté listo, mostrará una URL parecida a `http://localhost:4321`. Si el codespace ofrece abrirla en otra ventana, cierra ese cuadro seleccionando **x**.

4. Mantén pulsada la tecla <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y selecciona la dirección del servidor en el terminal. Codespaces reenviará `localhost` a una URL privada del codespace.

### Explorar el sitio

La página de inicio muestra juegos de mesa, sus títulos, imágenes y descripciones. Al seleccionar un juego, se abre su página de detalles con información adicional, incluido el editor y la categoría.

## Explorar el backlog con Copilot

> [!TIP]
> **Abrir Copilot Chat**
>
> Abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo se especifican en cada paso.

El proyecto creado a partir de la plantilla ya tiene un backlog de incidencias. Pide a Copilot que lo muestre y te ayude a priorizarlo.

1. En el selector de agentes de Chat, selecciona **Agent**.

   ![Selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos.

> [!CAUTION]
> La inclusión de este modelo no expresa una preferencia de los autores. Se utilizó al crear el taller para ofrecer resultados relativamente coherentes; debido a la naturaleza probabilística de los modelos, tus sugerencias pueden variar. Es normal.

> [!NOTE]
> Copilot puede utilizar un comando MCP distinto, pero debería completar la tarea.

3. Envía esta petición:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que enumere las incidencias.
5. Revisa la lista y la priorización.

## Revisar los archivos de instrucciones

Antes de pedirle a Copilot que genere código, revisa `.github/instructions/ui.instructions.md`, que explica cómo añadir funcionalidad al sitio.

1. Abre el archivo en el codespace.
2. Revisa la arquitectura, los principios de diseño de componentes, las pruebas y la accesibilidad, además de los enlaces a las instrucciones de Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden enlazar otros archivos de instrucciones y ejemplos del proyecto. Las rutas son relativas al archivo que contiene el enlace, lo que permite reutilizar pautas y dividirlas en partes más manejables.

## Implementar el filtrado

La funcionalidad necesita al menos tres cambios: completar la lógica de filtrado de `src/lib/`, añadir o actualizar las pruebas y actualizar la página de lista de juegos con la interfaz de filtrado. Copilot Agent Mode puede realizar este trabajo.

1. Continúa la conversación actual o inicia otra con **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui**.

   ![Selección del archivo de instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

3. Confirma que el modo **Agent** sigue seleccionado.
4. Selecciona **Claude Sonnet 4.5** como modelo.
5. Envía:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto, localiza los auxiliares, la interfaz y las pruebas, modifica los archivos y ejecuta pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot explora, modifica archivos y ejecuta pruebas; durante el trabajo pueden aparecer botones **Keep** y **Undo**. No hace falta seleccionarlos hasta que el agente termine.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.
8. Puede haber pausas y fallos temporales mientras Copilot itera. Espera a que termine y revise los errores.
9. Inspecciona el código generado.

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador y prueba la funcionalidad nueva.
11. Cuando hayas revisado el código y confirmado que funciona, selecciona **Keep** en Copilot Chat.

## Resumen y pasos siguientes

Has utilizado el modo agente para implementar una funcionalidad en la interfaz y la capa de datos, explorar el proyecto, identificar archivos y coordinar cambios. También has revisado los cambios y las pruebas antes de integrarlos.

A continuación, [probarás la funcionalidad con Playwright MCP][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Ejercicio adicional: implementar paginación

Como la lista de juegos crecerá, quizá necesite paginación. Utiliza las instrucciones existentes y decide si la persona usuaria puede elegir el tamaño de página o si este será fijo. Escribe una petición clara e itera con Copilot para ajustar el resultado.

## Recursos

- [Modos Ask, Edit y Agent de Copilot: usos y diferencias][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
