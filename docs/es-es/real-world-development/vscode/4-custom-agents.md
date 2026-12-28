---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes especializados para tareas o ámbitos concretos del desarrollo. Se definen en archivos Markdown de `.github/agents` y proporcionan instrucciones, prácticas recomendadas, patrones de programación y conocimientos específicos. Los equipos pueden convertir su experiencia en agentes reutilizables: uno de accesibilidad que aplique [WCAG][wcag], uno de seguridad que siga prácticas seguras o uno de pruebas que mantenga patrones coherentes.

Los archivos de agentes personalizados se guardan en `.github/agents` o globalmente en `~/.copilot/agents`. Cada uno incluye frontmatter YAML con `name` y `description`, seguido de un prompt Markdown que especifica su comportamiento, conocimientos e instrucciones.

### Agentes personalizados y habilidades de agente

Los agentes personalizados y las [habilidades de agente][agent-skills-concept] se solapan: ambos se describen con archivos Markdown e indican a una IA cómo realizar tareas. Una forma sencilla de diferenciarlos es que el **agente personalizado** es quien realiza el trabajo, mientras que las **habilidades** son herramientas.

Los agentes tienen su propia ventana de contexto y pueden coordinar habilidades y otros agentes. En este taller, el agente de accesibilidad revisará el sitio según las pautas de accesibilidad y podría utilizar habilidades de flujo de PR o de ejecución de pruebas.

> [!NOTE]
> No existe una única forma correcta de crear un agente. Prueba e itera para encontrar lo que funciona en tu entorno y tus escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys quiere que su plataforma de financiación colectiva sea accesible para todas las personas. Los comentarios indican que el tema oscuro resulta difícil de leer por el contraste insuficiente. El equipo de diseño pide un modo de alto contraste que las personas puedan activar y desactivar. Utilizarás un agente personalizado para desarrollar la función.

En este ejercicio revisarás el agente personalizado existente y lo usarás en Copilot Chat para implementar el modo de alto contraste.

## Revisa el agente personalizado de accesibilidad

Vuelve al codespace y crea una rama nueva a partir de `main` para mantener separada la tarea de accesibilidad de la PR de filtrado:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abre `.github/agents/accessibility.md`.
2. Observa los campos `name` y `description` del frontmatter YAML.

> [!CAUTION]
> El frontmatter con `name` y `description` es obligatorio para los agentes personalizados.

3. Revisa las responsabilidades principales, las prácticas recomendadas, los ejemplos de HTML, CSS y JavaScript, y los errores habituales.

## Usa el agente personalizado en Copilot Chat

VS Code muestra los agentes definidos en `.github/agents` en el menú desplegable de agentes de Copilot Chat. Puedes seleccionar uno para usar sus instrucciones y herramientas.

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio.

1. En el menú de agentes de Chat, selecciona **Agent**, si aún no está seleccionado.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

2. Abre el menú de agentes de la parte inferior del chat (de forma predeterminada muestra **default**).
3. Selecciona **Accessibility agent**.
4. Envía este prompt:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot explorará el código, propondrá cambios y editará archivos. Cada edición aparecerá en el chat con la ruta del archivo y un diff.
6. El indicador **Files changed** se actualizará conforme el agente modifique archivos.

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot modificará archivos Astro, CSS y pruebas relacionados.

Revisarás y orientarás este trabajo en curso en el ejercicio siguiente.

## Resumen y siguientes pasos

Has explorado los [agentes personalizados][custom-agents], asistentes especializados que permiten convertir la experiencia y los estándares del equipo en agentes reutilizables. En este ejercicio revisaste sus definiciones y utilizaste uno en el modo agente de Copilot Chat.

A continuación, [supervisarás y orientarás el trabajo del agente][next-lesson], revisarás los cambios y pedirás que añada un modo claro a la misma sesión.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados en awesome-copilot][awesome-copilot-agents]

---

| [← Lección anterior: Probar la función con el servidor MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
