---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

En el modo agente, GitHub Copilot explora el código, propone cambios, edita archivos y ejecuta comandos de forma autónoma. Como el trabajo sucede en tu máquina, Copilot Chat en VS Code muestra las llamadas a herramientas y las ediciones en tiempo real. Puedes revisar cada diff, aceptar o rechazar cambios y orientar la conversación con prompts de seguimiento.

En este ejercicio:

- Supervisarás en tiempo real el trabajo del agente de accesibilidad.
- Revisarás y aceptarás las ediciones propuestas.
- Pedirás al agente que añada un modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad del [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras trabaja, el equipo de diseño solicita también un control para el modo claro. En lugar de empezar una conversación nueva, ampliarás la tarea en la sesión actual.

## Supervisa el progreso de Copilot

La vista Copilot Chat muestra los pasos del agente: archivos que explora, comandos que ejecuta y ediciones que propone. Cada edición aparece en línea con un diff y los controles **Keep** y **Undo**.

1. Vuelve a Copilot Chat desde el Ejercicio 4.
2. Mientras trabaja, revisa las llamadas a herramientas, lecturas y ediciones de archivos y los comandos del terminal.
3. Para cada edición, selecciona **Keep** para aceptarla o **Undo** para revertirla.
4. Abre **Files changed** en la parte superior del chat para revisar el conjunto completo de archivos modificados.

> [!NOTE]
> Si una llamada solicita permiso para ejecutar un comando del terminal, el agente se detendrá y mostrará **Allow**. Aprueba solo los comandos que hayas revisado.

5. Espera a que termine el modo de alto contraste y lee el resumen de Copilot.

## Pide al agente que añada el modo claro

La conversación actual conserva el contexto de la tarea, incluidos los componentes, los estilos y el patrón de almacenamiento local utilizados. Envía este prompt de seguimiento:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

1. El agente examinará los cambios existentes y propondrá los cambios para el modo claro.
2. Revisa cada edición y selecciona **Keep** o **Undo**.
3. Si el agente sigue un enfoque que no quieres —por ejemplo, refactoriza los controles de forma inadecuada—, deténlo con **Stop** y envía una aclaración.

> [!TIP]
> Orientar una sesión en curso es más rápido que empezar de nuevo. Pide ajustes concretos, como simplificar el CSS con variables, integrar el modo claro en el panel de preferencias existente o añadir atajos de teclado.

## Revisa los cambios

Antes de confirmar el trabajo, inspecciona todo lo que modificó el agente.

1. Abre **Source Control** en VS Code.
2. Revisa los archivos modificados; debería haber componentes Astro, estilos y posiblemente pruebas.
3. Revisa algunos diffs y confirma que se aplican las prácticas del agente personalizado: atributos ARIA, navegación por teclado, HTML semántico y almacenamiento local.
4. Cuando estés conforme, prepara y confirma los cambios en el panel Source Control. Los publicarás en [la siguiente lección][next-lesson].

## Resumen y siguientes pasos

Has supervisado y orientado una sesión del modo agente: revisaste las ediciones, aceptaste o rechazaste cambios y enviaste prompts de seguimiento sin perder el contexto.

En esta lección supervisaste el trabajo en tiempo real, aceptaste y rechazaste ediciones individuales y orientaste la sesión para ampliar la tarea. En la [siguiente lección][next-lesson], publicarás los cambios de accesibilidad como solicitud de incorporación de cambios y revisarás el trabajo del agente personalizado local.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Usar el modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
