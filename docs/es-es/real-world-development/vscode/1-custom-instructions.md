---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es fundamental cuando trabajas con IA generativa. Los [archivos de instrucciones][instruction-files] proporcionan directrices para que Copilot entienda cómo generar el código, además de qué debe hacer.

En este ejercicio:

- Explorarás cómo llegan a Copilot el contexto del proyecto, las pautas de programación y los estándares de documentación.
- Generarás una primera parte de la capa de datos para filtrar por editorial con las instrucciones actuales.
- Añadirás un estándar general a `.github/copilot-instructions.md` y repetirás el prompt para observar cómo cambia el resultado.
- Confirmarás en `main` la actualización de instrucciones y la base de la funcionalidad de filtrado.

> [!CAUTION]
> El código generado puede no seguir todos los estándares: Copilot no es determinista. El objetivo es observar la tendencia después de actualizar las instrucciones, no obtener siempre el mismo resultado.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene directrices de desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar un tema oscuro y tener un aspecto moderno.
- El código debe incluir comentarios TSDoc.
- Al principio de cada archivo debe haber un bloque de comentarios que describa su propósito.

Los archivos de instrucciones permiten proporcionar a Copilot la información necesaria para seguir estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas proporcionan contexto y preferencias para adaptar las sugerencias de Copilot. Puedes especificar convenciones, bibliotecas y comentarios. Se pueden aplicar a todo el repositorio o a tipos concretos de archivo o tareas.

- `.github/copilot-instructions.md` se envía a Copilot en **cada** solicitud del repositorio. Debe contener información general del proyecto, la pila tecnológica, prácticas recomendadas y directrices globales.
- `.github/instructions/*.instructions.md` contiene instrucciones para tareas o tipos de archivo concretos, como TypeScript, Astro, componentes de interfaz o pruebas unitarias.

> [!NOTE]
> En un IDE, los archivos de instrucciones se utilizan para generar código en Copilot Chat, pero no para completar código ni sugerir ediciones posteriores.
>
> Copilot Chat, Copilot CLI y el agente en la nube utilizan tanto las instrucciones del repositorio como los archivos `*.instructions.md` con frontmatter `applyTo`.
>
> Copilot también [admite otros formatos][custom-instructions-support], como AGENTS.md y CLAUDE.md.

### Procedimientos recomendados

- Mantén `copilot-instructions.md` centrado en la información general: propósito y estructura del proyecto y estándares globales.
- Usa `*.instructions.md` para tipos de archivo y tareas concretos, como pruebas unitarias, componentes Astro o la capa de datos.
- Escribe en lenguaje natural, con directrices claras y ejemplos de código correcto e incorrecto.

No existe una única forma de crear instrucciones o usar IA; experimenta para encontrar lo que funciona en el proyecto.

> [!TIP]
> Todo proyecto con GitHub Copilot debería tener un conjunto sólido de instrucciones. Este repositorio incluye directrices para [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions]. Copilot también puede generar instrucciones: por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI. Para ver ejemplos, explora [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora las instrucciones del proyecto

Lee `.github/copilot-instructions.md` y los archivos `*.instructions.md` del repositorio.

1. Abre `.github/copilot-instructions.md`.
2. Examina **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**, incluida la sección anidada **GitHub Actions Workflows**.
3. Explora `.github/instructions`, donde hay instrucciones para Astro, Drizzle, pruebas y otros ámbitos.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa `applyTo`, que define el patrón glob relativo a la raíz del repositorio. Por ejemplo, coincide con las pruebas TypeScript `**/*.test.ts`.
5. Lee las instrucciones específicas para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y revisa sus vínculos a instrucciones y archivos de ejemplo. Las rutas son relativas a ese archivo.

> [!NOTE]
> **Code formatting requirements** documenta los estándares existentes, pero todavía no exige documentación en el código. Añadirás esa regla a continuación.

## Crea una rama

1. Vuelve al codespace.
2. Abre un terminal con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea y selecciona una rama:

   ```bash
   git checkout -b custom-instructions
   ```

## Usa Copilot Chat antes de cambiar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al codespace, abre Copilot Chat y selecciona **New Chat** para iniciar una conversación nueva. El modo y el modelo varían según el ejercicio; cada paso lo indica cuando sea necesario.

Primero envía un prompt con las instrucciones actuales. Más adelante actualizarás las instrucciones y repetirás el mismo prompt para comparar.

1. Cierra las pestañas abiertas de ejercicios anteriores para limitar el contexto.
2. Abre `src/lib/publishers.ts` para indicar dónde debe estar el método de ayuda.
3. En el menú de agentes de Chat, selecciona **Agent** para que Copilot pueda editar archivos.

   ![Selector de agente en la vista Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explora el proyecto y aplica cambios, normalmente al archivo del método de ayuda y sus pruebas.
6. Observa que el método es una función tipada con un cliente `db` como primer argumento y devuelve una matriz tipada de editoriales. Esto procede de las convenciones de la capa de datos de `.github/instructions/drizzle.instructions.md`, que se aplica a `src/lib/*.ts`.
7. Observa que el código propuesto **no incluye** comentarios TSDoc ni un encabezado de comentarios a nivel de archivo.

> [!CAUTION]
> Como Copilot es probabilístico, puede que añada comentarios aunque no se los pidas. No pasa nada: el objetivo es observar la mejora de coherencia tras actualizar las instrucciones.

## Añade un estándar al repositorio

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Busca **Code formatting requirements**, cerca de la línea 27. Comprueba que aún no contiene reglas de documentación en el código.
3. Añade estas líneas debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

> [!TIP]
> Las instrucciones generales van en `.github/copilot-instructions.md`; las instrucciones para lenguajes, tipos de archivo y tareas específicas van en `*.instructions.md`.

## Repite el prompt y observa el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat**.
2. Selecciona de nuevo `src/lib/publishers.ts`.
3. Envía exactamente el mismo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo propuesto ahora empieza con un bloque parecido a este:

   ```typescript
   /**
    * Métodos de acceso a datos de editoriales para la plataforma de financiación colectiva Tailspin Toys.
    * Proporciona funciones para recuperar información de editoriales de la base de datos.
    */
   ```

5. La función también debería incluir un comentario TSDoc parecido al siguiente:

   ```typescript
   /**
    * Devuelve una lista de todas las editoriales con su identificador y nombre.
    *
    * @param db - Cliente de base de datos Drizzle.
    * @returns Una promesa que se resuelve en una matriz de objetos de editorial.
    */
   ```

Has orientado a Copilot para que aplique un estándar nuevo al código que utilizarás en el ejercicio siguiente.

## Confirma las instrucciones y publica la rama

1. Abre un terminal nuevo con <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Comprueba que están presentes las instrucciones y los cambios del método de ayuda:

   ```bash
   git status
   ```

3. Prepara y confirma las instrucciones y todos los archivos modificados por Copilot:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra actualizaciones de apoyo adicionales (por ejemplo, pruebas), añade también esos archivos.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Publica la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y combina una solicitud de incorporación de cambios

Vincula la PR con la incidencia sobre los estándares de documentación del backlog. Pide a Copilot que encuentre la incidencia, cree una PR que la cierre e incluya también la base del método de ayuda:

1. Abre Copilot Chat en tu codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux), y selecciona **Agent**.
3. Envía este prompt:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Permite que Copilot busque la incidencia y cree la PR. Si VS Code solicita iniciar sesión para usar una herramienta de GitHub, sigue las instrucciones.
5. Cuando cree la PR, pide que la combine y vuelva a `main`:

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. Revisa las acciones de GitHub y los comandos de terminal y permite solo las acciones que hayas verificado.

¡Has creado y combinado una PR con GitHub Copilot!

## Resumen y siguientes pasos

Exploraste cómo Copilot obtiene contexto de los archivos de instrucciones y utilizaste Copilot Chat en VS Code para:

- Enviar un prompt de generación de código y observar el resultado con las instrucciones existentes.
- Añadir un estándar general a `.github/copilot-instructions.md`.
- Repetir el prompt y observar cómo se aplica el estándar nuevo.
- Confirmar en `main` la actualización y la base de filtrado.

A continuación, aplicarás las instrucciones en [modo agente][next-lesson] para añadir una función en distintas partes del código.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Procedimientos recomendados para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para redactar mejores instrucciones para Copilot][copilot-instructions-five-tips]
- [Instrucciones personales para GitHub Copilot][personal-instructions]
- [Awesome Copilot: archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
