---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Durante este taller has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia y añadir funciones: documentar el código, desarrollar una función de juegos relacionados y crear funciones de accesibilidad con modos de alto contraste y claro. Revisa los cambios y, si hace falta, proporciona comentarios para mejorarlos.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian al añadir IA generativa. Siempre hay que revisar el código y seguir el proceso habitual. Revisa las propuestas de Copilot para la documentación, los juegos relacionados y las funciones de accesibilidad antes de habilitar la revisión para el resto del equipo.

## Seguridad y agente en la nube de GitHub Copilot

El agente en la nube trabaja de forma asíncrona y sin supervisión, por lo que se aplican medidas de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que utiliza.
- El agente se ejecuta en GitHub Actions, en un entorno efímero independiente.
- Una persona debe aprobar los flujos de trabajo de GitHub Actions antes de ejecutarlos.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisa la documentación generada

Empieza por la primera solicitud de incorporación de cambios (PR), que añade documentación al código.

> [!NOTE]
> Es posible que la PR muestre un aviso de que un firewall bloquea a Copilot. Es normal: el acceso a recursos externos, incluidas las llamadas a servidores MCP externos, está limitado de forma predeterminada. Si quieres, puedes [personalizar o deshabilitar el firewall del agente en la nube][agent-firewall].

1. Abre tu repositorio en github.com.
2. Selecciona **Pull Requests**.
3. Abre la solicitud titulada, por ejemplo, **Add missing documentation**.

> [!NOTE]
> Si Copilot sigue trabajando, la solicitud tendrá la etiqueta **[WIP]**. Espera a que termine; puede tardar unos minutos.

4. Selecciona **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Examina el código actualizado y los comentarios TSDoc. Busca también las convenciones de TypeScript y los encabezados de comentarios que proceden de las instrucciones personalizadas revisadas en el Ejercicio 2.
6. Cuando hayas terminado, vuelve a **Conversation** y desplázate hacia abajo.
7. Comprueba si hay flujos de trabajo que esperan aprobación.
8. Si los hay, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Comprueba que los flujos aparecen en la sección de comprobaciones y que las verificaciones del proyecto para la aplicación Astro se completan correctamente.

## Pide cambios a GitHub Copilot

Puedes mencionar a Copilot en los comentarios de la PR o en comentarios insertados en el código. Copilot verá el comentario e iniciará otra sesión para resolverlo. Como los resultados no son deterministas, no hay un prompt único. Por ejemplo, puedes pedirle:

- Añadir encabezados de comentario al principio de cada archivo de código.
- Añadir comentarios TSDoc a archivos TypeScript y Astro.
- Crear un README que describa la estructura de la aplicación Astro.

1. Añade un comentario y menciona a **@copilot**. Elige una de las sugerencias anteriores o pide otra mejora de documentación.
2. Selecciona **View Session** para observar el nuevo trabajo y la sesión que inicia Copilot.
3. Selecciona **Back to pull request** para volver a la solicitud.
4. Cuando Copilot termine, busca el nuevo commit en la PR.
5. Selecciona **Files changed** y revisa las modificaciones.

Puedes seguir iterando hasta que estés conforme. Después, marca la PR como lista para revisión y combínala en la rama principal.

![Marcar la PR como lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la funcionalidad de juegos relacionados

Revisa la PR de la incidencia que muestra juegos relacionados en la página de detalles.

1. Abre tu repositorio en GitHub.com.
2. Selecciona **Pull Requests**.
3. Abre la PR titulada, por ejemplo, **Show related games on the game details page**.
4. Selecciona **Files changed** y revisa el código.
5. Cuando hayas terminado, vuelve a **Conversation**.
6. Comprueba si hay flujos de trabajo pendientes de aprobación.
7. Si los hay, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Confirma que las comprobaciones del proyecto se completan correctamente.
9. **Opcional:** cambia a la rama de Copilot en tu Codespace para probar manualmente la función. Sustituye `<branch-name>` por la rama creada por Copilot, por ejemplo, **copilot/fix-8**:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot ha creado la función de juegos relacionados. Puedes iterar con el agente en la nube mediante nuevos comentarios. Por ejemplo, pide que cambie el número de juegos relacionados o que añada encabezados y comentarios TSDoc. Recuerda que esta tarea se asignó antes de actualizar las instrucciones personalizadas. Añade el comentario en **Conversation** para iniciar otra sesión.

## Revisa las funciones de accesibilidad

Por último, revisa la PR del agente personalizado de accesibilidad. Debe incluir el modo de alto contraste solicitado en el Ejercicio 3 y el modo claro solicitado en Mission Control en el Ejercicio 4.

1. Abre tu repositorio en GitHub.com.
2. Selecciona **Pull Requests**.
3. Abre la PR titulada, por ejemplo, **Add high contrast mode to website**.

> [!NOTE]
> Si Copilot aún trabaja en la tarea, la PR tendrá la etiqueta **[WIP]**. Espera a que termine.

4. Selecciona **Files changed** y revisa el código.
5. Comprueba la interfaz de alternancia, el uso de almacenamiento local, los estilos de alto contraste y modo claro, y los atributos de accesibilidad (etiquetas ARIA, navegación por teclado y otros).
6. Cuando hayas terminado, vuelve a **Conversation**.
7. Comprueba si hay flujos de trabajo pendientes de aprobación.
8. Si los hay, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Confirma que las comprobaciones del proyecto se completan correctamente.
10. **Opcional:** cambia a la rama de Copilot en tu Codespace para probar manualmente las funciones de accesibilidad:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Inicia la aplicación y prueba los controles de alto contraste y modo claro en el navegador; confirma que las preferencias persisten al recargar la página.

El agente personalizado de accesibilidad orientó a Copilot para seguir prácticas de accesibilidad. Si detectas problemas o mejoras posibles, menciona a **@copilot** en un comentario, como hiciste con las otras PR.

## Ejercicio opcional: sigue delegando

El agente en la nube resulta útil para asignar elementos reales del backlog y ocuparte de otra tarea. Para practicar, crea más incidencias y asígnalas a Copilot. Por ejemplo:

- Crear un formulario de interés de patrocinadores en la página de detalles del juego.
- Implementar paginación en la página de juegos.
- Añadir validación de entradas y gestión de errores a los métodos de acceso a datos.

## Resumen

Has completado el itinerario del agente en la nube. En estas lecciones:

- **Inspeccionaste los archivos de instrucciones del proyecto** y observaste su efecto en el trabajo del agente.
- **Asignaste incidencias al agente en la nube** y observaste cómo configuraba el entorno, planificaba y trabajaba de forma asíncrona.
- **Creaste y utilizaste un agente personalizado** de accesibilidad para añadir modos de alto contraste y claro.
- **Usaste la página de agentes de Copilot como Mission Control** para supervisar y orientar la sesión.
- **Revisaste e iteraste sobre las PR del agente**, mencionando a `@copilot` para solicitar cambios y aprobando flujos de trabajo.

## Revisión y siguientes pasos

Has completado el itinerario del agente en la nube. Para seguir explorando, puedes probar otros entornos:

- 🖥️ **[Itinerario de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración MCP desde el IDE.
- 💻 **[Itinerario de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con Plan, Autopilot, habilidades, un agente de QA, Playwright MCP, Agent Merge y la delegación opcional mediante `/delegate`.

En tu propio repositorio, también puedes:

- Asignar al agente una incidencia de refactorización o cobertura de pruebas.
- Crear un agente personalizado para otro ámbito.
- Configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Procedimientos recomendados para el flujo de configuración del agente][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
