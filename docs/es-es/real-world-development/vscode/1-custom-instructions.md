---
title: "Ejercicio 1: Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe realizarse de una forma concreta, conviene que Copilot disponga de esa orientación. Los [archivos de instrucciones][instruction-files] indican cómo debe estructurarse el código, además de describir qué se quiere generar.

En este ejercicio:

- explorarás cómo llegan a Copilot las instrucciones personalizadas del repositorio y las instrucciones específicas de rutas;
- generarás la primera parte del acceso a datos para el filtrado mediante un auxiliar de editor, con las instrucciones actuales;
- añadirás un estándar general a `.github/copilot-instructions.md`;
- repetirás la misma petición y observarás el efecto de las instrucciones nuevas;
- confirmarás los cambios en `main` para que Copilot pueda utilizar las instrucciones actualizadas en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede no seguir todos los estándares. Copilot es probabilístico; el objetivo es observar la tendencia tras actualizar las instrucciones, no obtener siempre el mismo resultado.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene estándares para el desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe utilizar un tema oscuro y tener un aspecto moderno.
- El código debe incluir comentarios de documentación TSDoc.
- Al principio de cada archivo debe haber un bloque de comentarios que describa su función.

Los archivos de instrucciones proporcionan a Copilot la información necesaria para seguir estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto, preferencias de estilo, convenciones de código, bibliotecas y pautas de comentarios. Puedes aplicarlas a todo el repositorio o a determinados tipos de archivo y tareas.

Hay dos tipos de archivos:

- `.github/copilot-instructions.md`: un único archivo que se envía a Copilot en **todas** las peticiones del repositorio. Debe contener información general, como la pila tecnológica, una descripción del proyecto y las pautas comunes.
- `.github/instructions/*.instructions.md`: archivos para lenguajes, tipos de archivo o tareas concretos, como TypeScript, Astro, componentes de interfaz o pruebas unitarias.

> [!NOTE]
> En el IDE, las instrucciones solo se utilizan para generar código en Copilot Chat, no para completar código ni para sugerir la siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente de Copilot en la nube utilizan tanto las instrucciones del repositorio como los archivos `*.instructions.md` con metadatos `applyTo`.
>
> Copilot también admite otros formatos, como AGENTS.md y CLAUDE.md. Consulta la [referencia de compatibilidad][custom-instructions-support].

### Prácticas recomendadas

- Mantén `copilot-instructions.md` centrado en la orientación general del proyecto y sus estándares.
- Utiliza archivos `*.instructions.md` para tipos de archivo y tareas específicos.
- Escribe instrucciones claras en lenguaje natural e incluye ejemplos de código correcto e incorrecto.

No hay una única manera correcta de crear instrucciones; la experimentación te ayudará a encontrar la más adecuada para cada proyecto.

> [!TIP]
> Explora los archivos de instrucciones para [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions]. Copilot también puede generarlos; por ejemplo, mediante **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI. Para ver ejemplos, consulta [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar los archivos de instrucciones del proyecto

1. Abre `.github/copilot-instructions.md`.
2. Revisa la descripción del proyecto y las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**, incluida la subsección **GitHub Actions Workflows** de **Code standards**.
3. Explora `.github/instructions`, donde hay pautas para Astro, Drizzle, pruebas y otras tareas.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa `applyTo`, que define el patrón glob de archivos aplicables, como `**/*.test.ts`.
5. Revisa las pautas para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y consulta sus enlaces a otras instrucciones y ejemplos. Las rutas son relativas al archivo de instrucciones.

> [!NOTE]
> La sección **Code formatting requirements** aún no exige documentación dentro del código. Añadirás comentarios TSDoc y comentarios de cabecera en los pasos siguientes.

## Crear una rama para los cambios

1. Vuelve al codespace y abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Crea y selecciona una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abrir Copilot Chat**
>
> Abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo se especificarán en cada paso.

1. Cierra las pestañas abiertas de ejercicios anteriores para que Copilot tenga el contexto necesario.
2. Abre `src/lib/publishers.ts`.
3. En el selector de agentes de Chat, selecciona **Agent**.

   ![Selector de agentes en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía esta petición:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explorará el proyecto y aplicará cambios, posiblemente al auxiliar y sus pruebas.
6. Comprueba que el auxiliar utiliza un tipo explícito, recibe el cliente `db` como primer argumento y devuelve una lista tipada de editores, de acuerdo con `.github/instructions/drizzle.instructions.md`, aplicable a `src/lib/*.ts`.
7. Observa que el código propuesto no incluye comentarios TSDoc ni comentarios de cabecera.

> [!CAUTION]
> Por su naturaleza probabilística, Copilot podría añadir comentarios incluso sin instrucciones. No pasa nada: el objetivo es observar la mejora de coherencia tras actualizar las instrucciones.

## Añadir un estándar para todo el repositorio

1. Abre de nuevo `.github/copilot-instructions.md`.
2. Busca **Code formatting requirements**, que debería estar cerca de la línea 27. Aún no incluye pautas para documentar el código.
3. Añade estas líneas después de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

> [!TIP]
> Las instrucciones generales del repositorio son adecuadas para estándares como los comentarios de documentación. Las instrucciones `*.instructions.md` sirven para ámbitos más concretos.

## Repetir la petición y observar los cambios

1. En Copilot Chat, selecciona **New Chat**.
2. Vuelve a abrir `src/lib/publishers.ts`.
3. Envía la misma petición:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa si el archivo empieza con un comentario similar a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Comprueba si la función incluye un comentario TSDoc parecido a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Has guiado a Copilot para que aplique un estándar nuevo al código que utilizarás en el ejercicio siguiente.

## Confirmar las instrucciones y enviar la rama

1. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Comprueba el estado:

   ```bash
   git status
   ```

3. Prepara y confirma las instrucciones y todos los archivos del auxiliar:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envía la rama al repositorio:

   ```bash
   git push -u origin custom-instructions
   ```

## Crear y combinar una solicitud de incorporación de cambios

Pide a Copilot que encuentre la incidencia de las instrucciones, abra una PR vinculada a ella e incluya el auxiliar de editores.

1. En el codespace, abre Copilot Chat y selecciona **Agent**.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir la vista Chat.
3. Envía:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Cuando Copilot solicite permiso para utilizar herramientas de GitHub, revisa la acción y selecciona **Allow** si procede. La primera vez puede que tengas que autenticarte.
5. Cuando cree la PR, pídele que la combine y vuelva a `main`:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. Revisa y autoriza las acciones de GitHub y los comandos de terminal que Copilot solicite.

## Resumen y pasos siguientes

Has explorado cómo Copilot utiliza los archivos de instrucciones y has usado Copilot Chat en VS Code para generar un auxiliar, añadir un estándar general, repetir la petición y confirmar los cambios en `main`. A continuación, utilizarás esas instrucciones en el [modo agente][next-lesson] para añadir una funcionalidad.

## Recursos

- [Instrucciones personalizadas para GitHub Copilot][instruction-files]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones][copilot-instructions-five-tips]
- [Instrucciones personales para GitHub Copilot][personal-instructions]
- [Awesome Copilot: instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
