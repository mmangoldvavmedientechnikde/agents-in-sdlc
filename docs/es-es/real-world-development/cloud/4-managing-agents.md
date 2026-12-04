---
title: "Ejercicio 4: Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

En los últimos ejercicios has asignado al agente de Copilot en la nube varias tareas para mejorar la experiencia de usuario y añadir funcionalidades. Aunque el agente trabaja de forma autónoma y asíncrona, es importante supervisar su actividad.

Puedes gestionar las tareas desde distintas herramientas, como la [página de agentes][agents-page] de GitHub.com. Allí se muestran las tareas con PR abiertas, las operaciones realizadas y las sesiones activas que puedes orientar.

En esta lección explorarás la página de agentes y orientarás una sesión activa para solicitar otra funcionalidad.

## Escenario

Después de pedir al agente que implemente el modo de alto contraste, el equipo decidió añadir también un modo claro. Como ya se están actualizando los estilos y se está añadiendo un selector de tema, pedirás al agente que incluya el modo claro.

## Revisar las tareas del agente de Copilot en la nube

1. Ve a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Revisa las tareas del panel principal y del panel izquierdo. Deberías encontrar las incidencias que has asignado, entre ellas:
   - Actualizar la documentación del código.
   - Generar API para modificar juegos.
   - Añadir un modo de alto contraste al sitio.
3. Selecciona una tarea en curso y revisa las operaciones realizadas por Copilot. Pueden incluir la obtención del código, la configuración del entorno, la preparación de servidores MCP y otros pasos de la tarea.

> [!NOTE]
> Los pasos exactos dependen del estado de la tarea y del enfoque que haya seguido Copilot.

4. Revisa también el panel de PR de la derecha para consultar la solicitud y los archivos modificados.

## Orientar al agente en la nube

Ahora que has visto las tareas activas, pide a Copilot que añada el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título puede variar según el nombre que Copilot haya asignado y el estado de la tarea.

    ![Sesión de accesibilidad en mission control](../../../_images/ex6-accessibility-session.png)

2. Espera a que termine la configuración y empiece a trabajar. Verás mensajes que indican que el agente ha comenzado la tarea.
3. En el cuadro **Steer active session while Copilot is working**, escribe:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Tarea del agente en la nube con el cuadro para orientar la sesión resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la petición.
5. Observa cómo Copilot la confirma y la incorpora al flujo de trabajo.

## Dejar que Copilot trabaje

Copilot incorporará la nueva petición cuando termine el paso que estaba ejecutando. La tarea puede tardar varios minutos; puedes aprovechar ese tiempo para repasar lo aprendido.

## Resumen y pasos siguientes

Has explorado la página de agentes de Copilot, el centro desde el que puedes supervisar y orientar las tareas del agente en la nube. Permite consultar tareas activas y completadas, revisar el trabajo y redirigir una sesión en curso para ajustar su alcance. Has utilizado mission control y has pedido al agente que añadiera una funcionalidad.

Cuando Copilot termine las funciones de accesibilidad, podrás [iterar sobre las solicitudes de incorporación de cambios][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
