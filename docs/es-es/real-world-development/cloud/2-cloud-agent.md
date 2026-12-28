---
title: "Ejercicio 2 - Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Muchas organizaciones tienen deuda técnica: incidencias de seguridad pendientes, código heredado que hay que actualizar o funcionalidades que siguen en el backlog por falta de tiempo. El agente en la nube de GitHub Copilot puede actualizar código y añadir funcionalidad de forma autónoma. Al terminar, crea una PR en borrador para que una persona revise el resultado. Así puedes delegar tareas tediosas y centrarte en trabajos de mayor alcance.

En este ejercicio explorarás cómo personalizar el entorno, realizar operaciones de forma segura, definir incidencias con un alcance claro y asignarlas a Copilot.

## Escenarios

Tailspin Toys tiene deuda técnica: la documentación de la primera versión del sitio es insuficiente. Como primer paso, quieren añadir comentarios TSDoc a todas las funciones exportadas.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere mostrar juegos relacionados —otros títulos de la misma categoría— en la página de detalles. No necesitan una implementación pulida todavía; quieren probar la experiencia. Esta tarea está bloqueada, pero hay otras incidencias de mayor prioridad.

Son tareas que suelen posponerse y que puedes asignar al agente en la nube. Mientras trabaja de forma asíncrona, puedes ocuparte de otras tareas y volver después para revisar el resultado.

## Introducción al agente en la nube de GitHub Copilot

El [agente en la nube de GitHub Copilot][cloud-agent] puede trabajar en segundo plano de forma parecida a un desarrollador. Puedes, por ejemplo, [asignarle una incidencia de GitHub][assign-issue]. Copilot crea una PR en borrador para registrar el progreso, configura un entorno y empieza a trabajar. Puedes consultar la sesión mientras sigue activa o después de terminar. Cuando la solución esté lista para revisar, te mencionará en la PR.

## La importancia de unas instrucciones con buen alcance

GitHub Copilot no elimina la necesidad de pensar. Incluso las tareas aparentemente sencillas pueden ser complejas; por eso, [define cuidadosamente el alcance de las tareas para el agente en la nube][cloud-agent-best-practices]. Trátalo como a un compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian al añadir IA generativa.

## Instrucciones personalizadas de este repositorio

Los ejercicios anteriores presentaron las instrucciones personalizadas. Antes de asignar trabajo, inspecciona en modo de solo lectura los archivos incluidos en el repositorio para observar su efecto en el resultado.

Abre estos archivos en la interfaz web de GitHub o en un codespace:

- `.github/copilot-instructions.md`: revisa **Code standards**, en especial las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a archivos `**/*.test.ts`.

Al asignar la incidencia `Code lacks documentation`, fíjate en los comentarios TSDoc, las convenciones de TypeScript y los encabezados de comentarios de la PR. Proceden de estos archivos de instrucciones.

## Configura el entorno de desarrollo del agente

Crear código suele requerir configurar el entorno y ejecutar scripts de preparación. Lo mismo ocurre al asignar tareas a Copilot.

El agente utiliza [GitHub Actions][github-actions] como entorno. Puedes personalizarlo con un [flujo de configuración][setup-workflow] en `.github/workflows/copilot-setup-steps.yml`. En este taller ya se ha configurado para instalar Node.js y las dependencias, los navegadores de Playwright y la base de datos SQLite migrada y precargada de la aplicación Astro:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña "Actions" del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Define los permisos mínimos necesarios para *tus pasos*. Copilot recibirá su propio token para las operaciones que realice.
    permissions:
      # Para clonar el repositorio en estos pasos (por ejemplo, para instalar dependencias), necesitas el permiso `contents: read`. Si no lo clonas aquí, Copilot lo hará automáticamente cuando terminen los pasos.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración de frontend y aplicación: Node.js (la aplicación ahora utiliza Astro y Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga datos iniciales en SQLite local para que las compilaciones y pruebas dispongan de datos.
      - name: Set up the database
        run: npm run db:setup
```

El archivo se parece a cualquier flujo de GitHub Actions, pero tiene dos detalles importantes:

- Contiene un único trabajo llamado `copilot-setup-steps`, que se ejecuta en GitHub Actions antes de que Copilot trabaje en la PR.
- El activador `workflow_dispatch` permite ejecutar manualmente el flujo desde la pestaña **Actions** para comprobarlo sin esperar a que Copilot lo ejecute.

## Añade documentación al código

La falta de documentación puede ralentizar el desarrollo y dificultar el mantenimiento o la incorporación de personas al equipo. Copilot puede ayudar con esta deuda técnica. Crea una incidencia y asígnasela al agente:

1. Abre tu repositorio en github.com.
2. Selecciona **Issues** y, después, **New issue**.
3. Selecciona **Blank issue**.
4. Escribe `Code lacks documentation` en **Title**.
5. Escribe lo siguiente en **Description**:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Selecciona **Create** y, en el lado derecho, **Assign to Copilot**.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

7. Selecciona **Assign**.
8. Revisa los detalles de la asignación.

   ![Detalles de asignación de una incidencia a Copilot](../../../_images/ex4-assign-copilot-details.png)

9. Abre **Pull Requests** y la PR nueva, que tendrá un título parecido a `[WIP]: Code lacks documentation`. Si aún no aparece, espera un momento o dos y actualiza la página.
10. Espera a que Copilot cree la lista de tareas. Puede tardar varios minutos mientras configura el entorno (ejecuta el flujo de trabajo descrito antes), analiza el proyecto y determina cómo resolver la tarea.
11. Revisa la lista y las tareas que va a completar.
12. Desplázate por la cronología de la PR; debería aparecer una actualización que indica que Copilot ha empezado a trabajar en la incidencia.
13. Selecciona **View session** para observar el trabajo.

   ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Es posible que tengas que actualizar la página para ver el indicador actualizado.

14. Desplázate por la sesión en directo para ver cómo Copilot explora el código y comprende el estado del proyecto, se detiene a planificar el enfoque y crea código.

El proceso puede tardar varios minutos. El agente en la nube está diseñado para trabajar de forma asíncrona, lo que te permite ocuparte de otras tareas. Aprovecha esa función: asígnale otra tarea y dedica el tiempo a añadir funciones al proyecto.

## Añade una sección de juegos relacionados

Asigna también la solicitud del equipo de diseño:

1. Abre tu repositorio en github.com, selecciona **Issues** y **New issue**.
2. Selecciona **Blank issue**.
3. Escribe `Show related games on the game details page` en **Title**.
4. Escribe lo siguiente en **Description**:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. Selecciona **Create**.
6. En el lado derecho, selecciona **Assign to Copilot** para abrir el diálogo de asignación.
7. Selecciona **Assign**.

   ![Detalles de asignación de una incidencia a Copilot](../../../_images/ex4-assign-copilot-details.png)

Poco después, verás el emoji 👀 en el primer comentario de la incidencia, que indica que Copilot está trabajando en ella.

![El emoji de ojos indica que Copilot está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

El agente trabaja de forma parecida a un ingeniero de software; no hace falta supervisarlo continuamente, solo revisar el resultado cuando termine. Mientras tanto, explora los agentes personalizados.

## Resumen y siguientes pasos

Has explorado el [agente en la nube de GitHub Copilot][cloud-agent]. Puedes asignarle incidencias para que trabaje de forma asíncrona, ya sea para resolver deuda técnica, crear funcionalidades o migrar código entre frameworks.

En este ejercicio:

- Personalizaste el entorno de generación de código.
- Exploraste las medidas para realizar operaciones de forma segura.
- Aprendiste por qué las incidencias necesitan un alcance claro.
- Asignaste incidencias a Copilot.

Mientras el agente trabaja, continúa con [la creación y el uso de agentes personalizados][next-lesson]. El agente en la nube también puede usar [servidores MCP][cloud-agent-mcp] y las instrucciones personalizadas que viste en los módulos anteriores.

## Recursos

- [Acerca del agente en la nube de Copilot][cloud-agent]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Procedimientos recomendados para el flujo de configuración del agente][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
