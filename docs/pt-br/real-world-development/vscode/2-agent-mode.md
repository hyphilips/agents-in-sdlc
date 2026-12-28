---
title: "Exercício 2 - Adicionar funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até mesmo uma atualização simples de um aplicativo costuma exigir alterações em vários arquivos e operações como executar testes. O fluxo de trabalho normalmente inclui localizar os arquivos, fazer as alterações, executar os testes, depurar, descobrir qual arquivo ficou de fora e alterar novamente. O modo de agente do Copilot pode ajudar com esse trabalho.

No IDE, o modo de agente trabalha com mais autonomia. Ele explora a estrutura do projeto, faz as alterações necessárias, executa tarefas como testes e corrige automaticamente problemas encontrados. Vamos usá-lo para adicionar funcionalidades ao site.

> [!NOTE]
> Embora os nomes sejam parecidos, o modo de agente e o agente de nuvem oferecem experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de feedback e interação. O agente de nuvem trabalha de forma assíncrona, como uma pessoa da equipe, usando issues e pull requests para interagir.

Neste exercício, você vai:

- explorar o projeto e identificar arquivos relevantes com o modo de agente;
- implementar funcionalidades na interface e na camada de dados;
- revisar as alterações e os testes antes do merge.

## Cenário

À medida que a lista de jogos cresce, você quer permitir que as pessoas filtrem por categoria e editora. Você já adicionou um helper de editoras no exercício anterior; agora, concluirá o trabalho restante na camada de dados, na interface e nos testes usando o modo de agente do Copilot.

## Execute o site Tailspin Toys

Antes de fazer alterações, explore a funcionalidade atual do site. A Tailspin Toys é uma plataforma de financiamento coletivo para jogos de tabuleiro com tema de desenvolvimento. O aplicativo é um único projeto Astro que gera HTML estático durante o build. As páginas consultam um banco de dados SQLite local diretamente no frontmatter, por meio do Drizzle ORM. Não há API de back-end separada nem framework de interface no cliente. Os helpers reutilizáveis de acesso a dados ficam em `src/lib/`, e a interatividade usa pequenos elementos `<script>` do Astro com APIs padrão do DOM.

1. Volte ao codespace. Você deverá estar em `main` depois do exercício anterior.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, verá um endereço como `http://localhost:4321`.
5. Abra o site mantendo pressionada a tecla <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecionando o endereço do servidor no terminal.

> [!NOTE]
> Em um codespace, o link localhost do terminal redireciona para `https://<your-codespace-name>-4321.app.github.dev/`, um túnel privado para o servidor do codespace.

A página inicial lista jogos de tabuleiro com títulos, imagens e descrições. Ao selecionar um jogo, você abre a página de detalhes com informações como título, descrição, editora e categoria.

## Explore o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> No codespace, abra o painel Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício; cada etapa informa o que selecionar quando necessário.

O template cria automaticamente um backlog de issues. Peça ao GitHub Copilot para exibi-lo.

1. No seletor de agentes da visualização Chat, escolha **Agent**.

   ![Captura de tela do seletor de agente na visualização Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos disponíveis.

> [!CAUTION]
> Os autores deste workshop não estão recomendando um modelo em particular. Usamos Claude Sonnet 4.5 ao criar o workshop para que as sugestões fossem relativamente consistentes. Como os LLMs são probabilísticos, é normal que suas sugestões sejam diferentes.

> [!NOTE]
> Devido à natureza probabilística dos LLMs, o Copilot pode usar outro comando MCP e ainda assim concluir a tarefa.

3. Envie este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando que lista as issues.
5. Revise a lista criada. Observe que o Copilot também prioriza as issues com base na utilidade para quem usa o produto.

## Revise os arquivos de instruções

Antes de pedir ao agente que gere código, revise o arquivo de instruções que fornecerá contexto. O arquivo [de interface do usuário (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) explica como adicionar funcionalidades ao site.

1. No codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe as orientações sobre arquitetura, design de componentes, testabilidade e acessibilidade, além dos links para instruções de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Os arquivos de instruções podem referenciar outros arquivos de instruções e arquivos do projeto. Os caminhos são relativos ao arquivo de instruções. Assim, é possível reutilizar e dividir instruções complexas em partes menores, com exemplos e modelos.

## Implemente a filtragem

Para concluir a filtragem, serão necessárias pelo menos três alterações:

- adicionar ou refinar a lógica de filtragem restante em `src/lib/`;
- adicionar ou atualizar testes do comportamento de filtragem;
- atualizar a página que lista os jogos para incluir a interface de filtragem.

Os testes também precisam ser executados e aprovados antes do merge. O modo de agente pode executar essas tarefas.

1. Continue na conversa atual ou selecione **New Chat** para iniciar outra.
2. Selecione **Add Context**, **Instructions** e **ui** como arquivo de instruções.

   ![Exemplo de seleção do arquivo de instruções de interface](../../../_images/ex3-select-instructions-file.png)

3. Confirme se **Agent** está selecionado no seletor de agentes.
4. Confirme se **Claude Sonnet 4.5** continua selecionado.
5. Peça que o Copilot implemente a funcionalidade descrita na issue relacionada:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot explorar o projeto e localizar os helpers da camada de dados, a interface e os testes. Em seguida, ele alterará os arquivos e executará testes.

   ![Captura de tela do Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot executará várias tarefas, como explorar o projeto, modificar arquivos e executar testes. Isso pode levar alguns minutos. Durante o trabalho, os botões **Keep** e **Undo** talvez apareçam no editor. Quando terminar, você poderá aceitar ou desfazer cada alteração; não precisa selecioná-los enquanto o trabalho está em andamento.

7. Quando solicitado pelo Copilot, selecione **Continue** para executar os testes.

   ![Caixa de diálogo do Copilot Chat pedindo confirmação para executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Pode haver pausas e falhas temporárias nos testes enquanto o Copilot alterna entre a geração de código e os testes.
9. Examine o código gerado para encontrar possíveis problemas.

   ![Sessão concluída do modo de agente do Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

> [!CAUTION]
> Sempre revise o código gerado pelo Copilot ou por outras ferramentas de IA.

10. Volte ao navegador em que o site está em execução e explore a nova funcionalidade.
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximas etapas

Você usou o modo de agente do GitHub Copilot para adicionar funcionalidades ao site Tailspin Toys. Você aprendeu a:

- implementar recursos na interface e na camada de dados com o modo de agente;
- explorar o projeto, identificar arquivos relevantes e coordenar alterações;
- revisar alterações e testes antes do merge.

Agora, vamos [testar o recurso com o servidor MCP do Playwright][next-lesson].

### Exercício bônus de exploração — implementar paginação

À medida que a lista de jogos cresce, será necessário adicionar paginação. Use as habilidades deste exercício e peça ao Copilot que a implemente. Considere as práticas recomendadas e as instruções existentes, decida se as pessoas poderão escolher o tamanho da página e forneça contexto suficiente. Talvez seja necessário iterar e pedir alterações — esse é um fluxo normal de trabalho com o Copilot.

## Recursos

- [Copilot ask, edit e agent modes: para que servem e quando usar cada um][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
