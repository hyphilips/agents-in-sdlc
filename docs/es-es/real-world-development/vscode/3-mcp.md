---
title: "Ejercicio 3 - Probar la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Ya has desarrollado el filtrado con el modo agente. Antes de abrir una solicitud de incorporación de cambios, comprueba que funciona en el navegador. Configura el **servidor MCP de Playwright** para que Copilot controle un navegador real y pruebe la función; después, publica la rama y abre la PR.

En este ejercicio aprenderás qué es Model Context Protocol (MCP), cómo amplía Copilot con herramientas, cómo añadir Playwright MCP y cómo utilizarlo para probar el filtrado y abrir una PR.

## ¿Qué es Model Context Protocol (MCP)?

El modo agente es más potente cuando puede acceder a servicios externos. Model Context Protocol (MCP) es un estándar que permite al agente comunicarse con herramientas y servicios externos.

![Diagrama del modo agente y su interacción con el contexto, el modelo y las herramientas, incluidas las que proporcionan los servidores MCP y las extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite que los agentes de IA se comuniquen con herramientas y servicios externos en tiempo real. Así pueden consultar información actualizada y realizar acciones en tu nombre.

El servidor MCP actúa como puente entre el agente y las herramientas, como API existentes o utilidades locales. Algunos ejemplos:

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: proporciona API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: permite automatizar el navegador con Playwright.

GitHub aloja un [registro MCP](https://github.com/mcp) para descubrir servidores y contribuir al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Antes de utilizarlos, revisa su código, verifica quién los publica y considera las implicaciones de seguridad. Usa únicamente servidores de confianza y ten cuidado con el acceso a recursos o acciones confidenciales.

## Revisa la configuración MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en este espacio de trabajo.

1. Abre `.vscode/mcp.json` en tu codespace.
2. Ya debería estar configurado el servidor `github`:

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

La plantilla incluye esta entrada y Copilot la utilizó para leer el backlog. Se conecta por HTTP al [servidor MCP remoto de GitHub][remote-github-mcp-server]; no tienes que instalarlo localmente. La primera vez que Copilot utilice sus herramientas, tendrás que autenticarte con GitHub.

## Añade el servidor MCP de Playwright

El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador controlable.

1. Añade la entrada `playwright` junto a `github` en `.vscode/mcp.json`:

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

`github` es un servidor remoto; `playwright` es local y VS Code lo inicia mediante `npx @playwright/mcp@latest`. La opción `--headless` ejecuta el navegador sin ventana, algo necesario en un codespace sin escritorio.

> [!NOTE]
> Tailspin Toys ya utiliza Playwright para las pruebas de extremo a extremo, por lo que normalmente el navegador ya está instalado. Si Copilot indica que falta, pídele que ejecute `npx playwright install chromium` y vuelve a intentarlo.

## Inicia y autoriza el servidor

VS Code inicia los servidores MCP a petición, cuando Copilot necesita sus herramientas, y te pide confirmar que confías en ellos.

1. En `.vscode/mcp.json`, selecciona **Start** sobre la entrada `playwright` para iniciar el servidor y comprobar la configuración.
2. Si VS Code solicita confirmación, revisa la configuración y autoriza el servidor.

Este paso es opcional; si lo omites, VS Code iniciará el servidor y pedirá autorización cuando Copilot necesite las herramientas.

## Prueba la función de filtrado

Con el servidor conectado y la aplicación en marcha, pide a Copilot que pruebe el filtrado:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot abrirá el navegador, comprobará cada paso e informará de los resultados. Compara el informe con los criterios de aceptación de la incidencia. Si algo no funciona, pide aclaraciones o correcciones antes de abrir la PR.

El servidor MCP utiliza el [árbol de accesibilidad][playwright-mcp-server] de la página en lugar de capturas de pantalla. El agente interpreta elementos etiquetados (botones, vínculos y elementos de lista) como lo haría una tecnología de asistencia; así, una comprobación funcional también ofrece una validación básica de accesibilidad.

> [!NOTE]
> La aplicación debe estar en ejecución en `http://localhost:4321`. Si detuviste el servidor de desarrollo, vuelve a iniciarlo. La primera vez, Playwright MCP quizá tenga que descargar un navegador; si falta, ejecuta `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publica la rama y crea una solicitud de incorporación de cambios

1. En el panel **Source Control** del codespace, revisa los cambios de Copilot.
2. Prepara los cambios con el icono **+**.
3. Genera un mensaje de commit con el botón **Sparkle**.

   ![Cambios del panel Source Control](../../../_images/ex3-source-control-changes.png)

4. Selecciona **Publish** para enviar la rama al repositorio.

Después, pide a Copilot que cree una PR vinculada a la incidencia:

1. Abre Copilot Chat y selecciona **New Chat**.
2. En el menú de agentes, selecciona **Agent** para que Copilot pueda utilizar las herramientas de GitHub.
3. Envía este prompt:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecciona **Continue** cuando sea necesario para permitir que Copilot recopile información y realice acciones. Si se te solicita, autentícate en GitHub.
5. Copilot buscará la incidencia y creará la PR.
6. Selecciona el vínculo para revisar la PR, pero **no la combines todavía**.

## Resumen y siguientes pasos

En este ejercicio aprendiste qué es MCP, añadiste Playwright MCP, probaste el filtrado en un navegador y publicaste la rama para abrir una PR.

Has utilizado MCP para probar una función, pero es solo una forma de ampliar Copilot. A continuación, [crearás un agente personalizado][next-lesson] para tareas específicas, como las revisiones de accesibilidad.

## Recursos

- [¿Qué es MCP y por qué habla todo el mundo de ello?][mcp-blog-post]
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
