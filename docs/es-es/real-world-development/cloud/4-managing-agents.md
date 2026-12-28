---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los dos ejercicios anteriores pediste al agente en la nube de Copilot que se ocupara de tres tareas para mejorar la experiencia y añadir funcionalidad. Aunque trabaja de forma asíncrona y autónoma, es importante supervisar las tareas.

Hay varias herramientas para gestionar las tareas asignadas al agente, incluida la [página de agentes][agents-page] de GitHub.com. Desde Mission Control puedes ver las tareas con solicitudes de incorporación de cambios abiertas, explorar las operaciones realizadas e incluso orientar una sesión en curso.

En esta lección:

- Explorarás la página de agentes para supervisar las tareas del agente en la nube.
- Darás indicaciones a una sesión en curso para añadir funcionalidad.

## Escenario

Después de asignar al agente la tarea de crear un modo de alto contraste, el equipo decide añadir también un modo claro. Como ya se están actualizando los estilos del sitio y añadiendo controles de alternancia, resulta lógico incluirlo. Orientarás al agente para que añada ambos modos.

## Revisa las tareas del agente en la nube

Consulta el estado de las tareas asignadas al agente en la nube de Copilot.

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Examina las tareas del panel principal y del panel izquierdo. Deberías ver las tareas asignadas, entre ellas:
   - Actualizar la documentación del código.
   - Generar API para modificar juegos.
   - Añadir un modo de alto contraste al sitio.
3. Selecciona una tarea en curso y revisa las acciones que ha realizado Copilot, como obtener el código del repositorio, configurar su entorno, preparar servidores MCP y completar la tarea.

> [!NOTE]
> Los pasos exactos variarán según el estado del trabajo de Copilot y el enfoque utilizado.

4. Examina el panel de PR de la derecha para consultar la solicitud y los archivos modificados.

## Orienta al agente en la nube

Pide a Copilot que añada un modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión del modo de alto contraste. El título exacto dependerá del nombre que le haya dado Copilot y del estado del trabajo.

   ![Sesión de accesibilidad en Mission Control](../../../_images/ex6-accessibility-session.png)

2. Espera unos minutos, hasta que la sesión indique que terminó la configuración y comenzó a trabajar.
3. En el diálogo **Steer active session while Copilot is working**, escribe este prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Tarea del agente en la nube con el diálogo para orientar la sesión resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot lo reconoce y lo incorpora a su trabajo.

## Deja que Copilot trabaje

Copilot incorporará la nueva solicitud al flujo cuando termine el paso en curso. El proceso tardará varios minutos; puedes aprovechar para repasar lo aprendido hasta ahora.

## Resumen y siguientes pasos

Has explorado la página de agentes de Copilot, el centro para supervisar y orientar las tareas del agente en la nube. Permite seguir las tareas activas y completadas, revisar el trabajo y cambiar el alcance de una tarea en curso.

En esta lección:

- Exploraste Mission Control y la página de agentes.
- Redirigiste una sesión en curso para pedir otra funcionalidad.

A continuación, [iterarás sobre las solicitudes de incorporación de cambios generadas por Copilot][next-lesson].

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
