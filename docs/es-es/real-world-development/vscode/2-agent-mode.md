---
title: "Ejercicio 2 - Añadir funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso un cambio sencillo suele afectar a varios archivos y requerir tareas como ejecutar pruebas. El modo agente de Copilot puede explorar el proyecto, identificar los archivos pertinentes, coordinar cambios y ejecutar tareas como pruebas; después, puede corregir los errores que encuentre. En este ejercicio lo usarás para añadir una función al sitio.

> [!NOTE]
> Aunque sus nombres se parecen, el modo agente y el agente en la nube ofrecen experiencias distintas. El modo agente trabaja en tu IDE y permite ciclos de respuesta rápidos. El agente en la nube trabaja de forma asíncrona con incidencias y PR.

En este ejercicio aprenderás cómo Copilot explora el proyecto, implementa funciones en la interfaz y la capa de datos, y permite revisar los cambios y las pruebas antes de combinarlos.

## Escenario

A medida que crece la lista de juegos, quieres permitir el filtrado por categoría y editorial. Ya añadiste un método de ayuda para obtener editoriales en el ejercicio anterior. Ahora completarás la capa de datos, la interfaz y las pruebas con el modo agente.

## Ejecuta el sitio web de Tailspin Toys

Antes de cambiar código, explora el sitio para entender su comportamiento. Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Es una única aplicación Astro que genera páginas HTML estáticas al compilar. Las páginas consultan directamente una base de datos SQLite local mediante Drizzle ORM; no hay una API de backend independiente ni un framework de interfaz en el cliente. Los métodos reutilizables de acceso a datos se encuentran en `src/lib/`, y la interactividad usa un `<script>` de Astro acotado y las API estándar del DOM.

### Inicia el sitio

La tarea `npm run dev` inicia el único servidor de desarrollo de Astro.

1. Vuelve al codespace; después del ejercicio anterior deberías estar en `main`.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicia el sitio:

   ```bash
   npm run dev
   ```

   Cuando el servidor Astro esté listo, verás un mensaje parecido a este:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si aparece un cuadro de diálogo para abrir `http://localhost:4321` en el navegador, ciérralo seleccionando **x**.

5. Abre la URL del servidor en el navegador manteniendo pulsada <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionándola en el terminal.

> [!NOTE]
> En Codespaces, el vínculo de localhost redirige a una URL privada como `https://<your-codespace-name>-4321.app.github.dev/`.

### Explora el sitio

- **Home Page** muestra juegos de mesa con título, imágenes y descripciones.
- **Game Details Page** muestra información detallada del juego, incluido el título, la descripción, la editorial y la categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio.

La plantilla creó automáticamente incidencias para el proyecto. Pide a Copilot que las muestre:

1. En el menú de agentes de Chat, selecciona **Agent**, que puede planificar y modificar archivos, ejecutar comandos e invocar herramientas.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)
2. Selecciona **Claude Sonnet 4.5**.

> [!CAUTION]
> El taller no recomienda un modelo concreto. Se utilizó Claude Sonnet 4.5 para que las sugerencias fueran relativamente coherentes, pero las respuestas pueden variar porque los modelos son probabilísticos.

> [!NOTE]
> Copilot podría usar un comando MCP diferente, pero debería poder completar la tarea.

3. Envía este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para permitir que Copilot enumere las incidencias.
5. Revisa la lista. Copilot también habrá priorizado los elementos según su utilidad para las personas usuarias.

## Revisa los archivos de instrucciones

Antes de pedir al agente que genere código, revisa `.github/instructions/ui.instructions.md`, que proporciona contexto sobre cómo añadir funciones al sitio.

1. Abre el archivo en el codespace.
2. Revisa la arquitectura, los principios de diseño, las pruebas y la accesibilidad. Observa los vínculos a instrucciones para Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Los archivos de instrucciones pueden vincular otros archivos de instrucciones y archivos del proyecto. Las rutas son relativas al archivo de instrucciones; esto permite reutilizar contenido, dividir directrices complejas y ofrecer ejemplos.

## Implementa el filtrado

Para completar el filtrado, hay que modificar la lógica restante de `src/lib/`, actualizar o añadir pruebas y cambiar la página de lista de juegos para incluir controles. Copilot puede encargarse de estas tareas.

1. Continúa la conversación actual o selecciona **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui**.

   ![Selección del archivo de instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

3. Confirma que **Agent** sigue seleccionado.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)
4. Confirma que **Claude Sonnet 4.5** sigue seleccionado.
5. Envía este prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot explora el proyecto y localiza los archivos de la función: los métodos de acceso a datos, la interfaz y las pruebas. Después, modifica los archivos y ejecuta pruebas.

   ![Copilot explora los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)
7. Durante el trabajo pueden aparecer los controles **Keep** y **Undo**. Espera a que Copilot termine antes de aceptar o deshacer los cambios.
8. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Copilot Chat solicita permiso para ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

9. Puede haber pausas y fallos temporales mientras Copilot itera entre la generación de código y las pruebas. Cuando termine, revisa el código generado.

   ![Sesión completada de Copilot Chat en modo agente](../../../_images/ex3-agent-mode-proposed-changes.png)

> [!CAUTION]
> Revisa siempre el código generado por Copilot o cualquier otra herramienta de IA.

10. Vuelve al navegador con el sitio y prueba la nueva función.
11. Cuando hayas revisado el código y confirmado que funciona, selecciona **Keep** en Copilot Chat.

## Resumen y siguientes pasos

Has utilizado el modo agente de GitHub Copilot para añadir funciones al sitio de Tailspin Toys. Aprendiste cómo explora el proyecto, modifica la interfaz y la capa de datos, y permite revisar los cambios y las pruebas antes de combinarlos.

A continuación, [probarás la función con el servidor MCP de Playwright][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Exploración adicional: implementar paginación

La lista de juegos puede crecer y necesitar paginación. Pide a Copilot que la implemente teniendo en cuenta las instrucciones existentes, la posibilidad de elegir el tamaño de página o fijarlo y el contexto necesario. Es normal iterar con Copilot para ajustar el resultado.

## Recursos

- [Modos ask, edit y agent de Copilot: qué hacen y cuándo se utilizan][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
