---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

En este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia de usuario y añadir funcionalidades. Le has pedido que documente el código, cree una función de juegos relacionados y añada funciones de accesibilidad con modos de alto contraste y claro. Ahora revisarás los cambios y, si es necesario, pedirás a Copilot que los mejore.

### Escenario

Los principios del diseño de software y DevOps no cambian con la IA generativa. Siempre hay que revisar el código generado y seguir el proceso habitual. Revisarás las propuestas de Copilot para la documentación, los juegos relacionados y las funciones de accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y agente de Copilot en la nube

Como el agente trabaja de forma asíncrona y sin supervisión, existen medidas de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que utilizará.
- El agente se ejecuta en GitHub Actions, dentro de un entorno independiente y efímero.
- Una persona debe aprobar los flujos de trabajo de GitHub Actions antes de que se ejecuten.
- De forma predeterminada, el [acceso a recursos externos está limitado](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisar la documentación generada

Empieza por la primera solicitud de incorporación de cambios (PR) creada por el agente: la documentación del código. La revisarás desde la interfaz habitual de PR de GitHub.com.

> [!NOTE]
> Puede que la PR muestre un aviso que indica que Copilot está bloqueado por un firewall. Es lo esperado: el acceso a recursos externos, incluidas las llamadas a servidores MCP, está limitado de forma predeterminada. Si quieres, puedes [personalizar o desactivar el firewall del agente][agent-firewall].

1. Vuelve al repositorio en github.com.
2. Selecciona **Pull Requests** y abre la lista.
3. Abre la solicitud cuyo título sea parecido a **Add missing documentation**.

> [!NOTE]
> Si Copilot sigue trabajando, la PR incluirá la etiqueta **[WIP]**. Espera a que termine; puede tardar varios minutos.

4. Cuando la PR esté lista, selecciona **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código actualizado, incluidos los comentarios TSDoc. Busca también las convenciones de TypeScript y los comentarios de cabecera que proceden de las instrucciones personalizadas que revisaste al principio del ejercicio 2.
6. Cuando termines la revisión, vuelve a **Conversation** y desplázate hacia abajo.
7. Si hay flujos de trabajo pendientes de aprobación, selecciona **Approve and run workflows**.

    ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Comprueba que los flujos de trabajo aparecen en la sección de comprobaciones de la PR y que pasan las pruebas del proyecto Astro. El proceso puede tardar unos minutos.

## Pedir cambios a GitHub Copilot

Puedes mencionar a Copilot en un comentario de la PR o en un comentario insertado en el código. Copilot verá el comentario e iniciará otra sesión para resolverlo. Como los resultados no son deterministas, no existe un texto único que debas utilizar. Por ejemplo, puedes pedirle que:

- añada a cada archivo de código una cabecera que describa su función;
- añada comentarios TSDoc a archivos TypeScript y Astro;
- cree un README que describa la estructura de la aplicación Astro.

1. Añade un comentario que solicite un cambio en la documentación generada y menciona a **@copilot**. Puedes utilizar una de las ideas anteriores.
2. Selecciona **View Session** para observar cómo Copilot inicia otra sesión.
3. Selecciona **Back to pull request** para volver a la PR.

    ![Volver a la solicitud de incorporación de cambios](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, revisa la nueva confirmación y los cambios de **Files changed**. Puedes seguir iterando hasta que estés conforme. Después, marca la PR como lista y combínala.

![Marcar la PR como lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisar la funcionalidad de juegos relacionados

1. En GitHub.com, abre **Pull Requests** y selecciona la PR de `Show related games on the game details page`.
2. En **Files changed**, revisa el código generado.
3. Vuelve a **Conversation** y, si hay flujos pendientes, selecciona **Approve and run workflows**.
4. Comprueba que las verificaciones pasan para la aplicación Astro.
5. **Opcional:** cambia a la rama de Copilot desde el terminal del Codespace (sustituye `<branch-name>` por la rama creada):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Puedes seguir iterando mediante comentarios en **Conversation**. Por ejemplo, pide que cambie el número de juegos relacionados o que añada comentarios de cabecera y TSDoc. Recuerda que esta tarea se asignó antes de actualizar las instrucciones personalizadas.

## Revisar las funciones de accesibilidad

La PR del agente personalizado de accesibilidad debe incluir el modo de alto contraste que pediste en el ejercicio 3 y el modo claro que solicitaste desde mission control en el ejercicio 4.

1. Abre **Pull Requests** en tu repositorio y selecciona la PR de **Add high contrast mode to website**.
2. Si Copilot aún trabaja en ella y aparece **[WIP]**, espera a que termine.
3. Selecciona **Files changed** y revisa:
   - los controles para cambiar de modo;
   - el uso del almacenamiento local para conservar las preferencias;
   - los cambios de CSS para los modos de alto contraste y claro;
   - los atributos de accesibilidad, la navegación con teclado y las etiquetas ARIA;
   - el código JavaScript o TypeScript que gestiona los modos.
4. Vuelve a **Conversation** y, si hay flujos pendientes, selecciona **Approve and run workflows**.
5. Comprueba que las verificaciones de la aplicación Astro se superan.
6. **Opcional:** cambia a la rama de Copilot como se indicó antes y prueba ambos modos en el navegador. Comprueba que funcionan y que la preferencia se conserva al volver a cargar la página.

El agente personalizado de accesibilidad ha ayudado a aplicar buenas prácticas. Si detectas problemas o mejoras posibles, puedes mencionar a **@copilot** en un comentario.

## Ejercicio opcional: seguir delegando

El agente en la nube es útil para trabajar en elementos reales del backlog mientras te ocupas de otras tareas. Prueba a crear incidencias y asignárselas. Algunas ideas:

- crear un formulario de interés para quienes apoyan un juego;
- implementar la paginación de la lista de juegos;
- validar las entradas y gestionar errores en los auxiliares de acceso a datos.

## Resumen

Has completado el taller del agente en la nube. Has inspeccionado las instrucciones personalizadas, asignado incidencias al agente y observado su trabajo asíncrono, creado y utilizado un agente personalizado para accesibilidad, supervisado y orientado la sesión desde la página de agentes y revisado e iterado sobre sus PR mediante menciones a `@copilot` y la aprobación de flujos.

## Repaso y pasos siguientes

Has completado el taller del agente en la nube. Para seguir explorando, puedes probar los talleres de [VS Code][vscode] y [CLI][cli], que trabajan con Copilot Chat, MCP, habilidades de agente, Agent Merge y delegación opcional al agente en la nube.

En tu propio repositorio, también puedes asignar una incidencia de refactorización o cobertura de pruebas, crear un agente personalizado para otro ámbito o configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas para configurar el agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

---

| [← Lección anterior: Supervisar y gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
[vscode]: ../../vscode/
[cli]: ../../cli/
