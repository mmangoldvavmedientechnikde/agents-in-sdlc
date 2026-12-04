---
title: "Ejercicio 5: Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

En el modo agente, GitHub Copilot trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como el trabajo ocurre en tu equipo en tiempo real, Copilot Chat en VS Code muestra las llamadas a herramientas y las ediciones de archivos. Puedes revisar las diferencias, aceptar o rechazar cambios y orientar la conversación con nuevas peticiones sin salir del editor.

En este ejercicio supervisarás en tiempo real el trabajo del agente de accesibilidad, revisarás y aceptarás las ediciones propuestas y le pedirás que añada un selector de modo claro al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita también un modo claro para quienes prefieren una pantalla menos oscura. En lugar de empezar una conversación nueva, ampliarás la tarea desde la sesión actual.

## Supervisar el progreso de Copilot

La vista Copilot Chat muestra los pasos del agente: archivos que explora, comandos que ejecuta y cambios que propone. Cada edición aparece en el chat con sus diferencias y los controles **Keep** y **Undo**.

1. Vuelve a la vista Copilot Chat del ejercicio anterior.
2. Mientras trabaja el agente, desplázate por el chat para ver las llamadas a herramientas, lecturas, ediciones y comandos de terminal.
3. Cuando aparezca una edición:
   - selecciona **Keep** para aceptar el cambio;
   - selecciona **Undo** para revertirlo y permitir que el agente vuelva a intentarlo.
4. Abre **Files changed**, en la parte superior del chat, para consultar todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada solicita permiso —por ejemplo, para ejecutar un comando de terminal— el agente mostrará **Allow**. Autoriza solo los comandos que hayas revisado y consideres seguros.

5. Espera a que el agente termine el modo de alto contraste. Verás un mensaje final que resume los cambios.

## Pedir al agente que añada el modo claro

Ahora ampliarás la misma conversación con un selector de modo claro. El agente conserva el contexto de la sesión, incluidos los componentes modificados, los estilos y el uso del almacenamiento local.

1. Envía esta petición de seguimiento en Copilot Chat:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. El agente revisará sus cambios anteriores y propondrá los del modo claro.
3. Revisa cada edición y utiliza **Keep** o **Undo**.
4. Si el agente sigue un enfoque que no quieres, puedes detenerlo con **Stop** y enviar una aclaración.

> [!TIP]
> Orientar una sesión activa es más rápido que empezar de nuevo. Puedes pedir ajustes («simplifica el CSS y utiliza variables»), corregir el enfoque («no añadas un tercer control; integra el modo claro en el panel existente») o ampliar el alcance («añade atajos de teclado para ambos controles»).

## Revisar los cambios

Antes de confirmar el trabajo, revisa todos los archivos modificados:

1. Abre **Source Control** en VS Code.
2. Revisa la lista completa de archivos. Deberías ver componentes Astro, estilos y posibles pruebas.
3. Abre algunos archivos y revisa sus diferencias. Confirma el uso de atributos ARIA, navegación con teclado, HTML semántico y almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios desde el panel Source Control. Los publicarás en la [siguiente lección][next-lesson].

## Resumen y pasos siguientes

Has supervisado y orientado una sesión activa de Copilot Chat: has revisado las ediciones, aceptado o rechazado cambios y enviado peticiones de seguimiento sin perder el contexto.

En esta lección has supervisado el trabajo del agente en tiempo real, aceptado o rechazado ediciones individuales y orientado la sesión para ampliar la tarea. En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad en una solicitud de incorporación de cambios y revisarás los cambios realizados durante el taller.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
