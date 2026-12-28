---
slug: pt-br/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Crie, verifique e entregue duas alterações no Tailspin Toys enquanto aprende os modos, as personalizações, as ferramentas MCP e a automação de pull requests do Copilot CLI."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O **[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** leva o GitHub Copilot ao terminal como um assistente de programação agêntico. Ele explora bases de código, gera código, executa comandos e se conecta a ferramentas externas — tudo pela linha de comando, para que você mantenha o foco sem alternar para um editor gráfico.

Ao longo destas lições, você instalará e autenticará o Copilot CLI, adicionará uma classificação por estrelas e usará os modos Plan e Autopilot para desenvolver um recurso. Em seguida, orientará o Copilot com instruções personalizadas, personalizará uma skill de verificações de qualidade, usará o Playwright MCP para validar o recurso e criará um agente de QA. Por fim, você revisará e mesclará um pull request, explorará comandos slash úteis e concluirá com uma revisão do que aprendeu. Você também pode seguir a [série opcional do Foundry com o GitHub Copilot CLI][foundry] para criar e implantar um agente Backer Concierge.

## Exercícios

| Exercício | Tópico | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e codespace |
| [1. Instalar o Copilot CLI][ex1] | Instalação | Instale e autentique o Copilot CLI |
| [2. Adicionar classificações por estrelas][ex2] | Primeira alteração | Atualize os cartões de jogos, revise e mescle seu primeiro pull request |
| [3. Modos de agente][ex3] | Planejamento e implementação | Use os modos Plan e Autopilot para desenvolver filtros |
| [4. Instruções personalizadas][ex4] | Contexto | Explore e atualize as instruções do repositório |
| [5. Skills de agente][ex5] | Skills | Personalize e execute a skill `quality-checks` |
| [6. MCP do Playwright][ex6] | Ferramentas externas | Use o Playwright MCP para testar o recurso em um navegador |
| [7. Agente de QA][ex7] | Agentes | Crie e use um agente de QA |
| [8. Pull request][ex8] | Revisão | Revise o recurso e use o Agent Merge |
| [9. Recursos avançados da CLI][ex9] | Recursos da CLI | Explore contexto, modelos, compartilhamento e delegação opcional |
| [10. Revisão e próximas etapas][ex10] | Resumo | Revise o fluxo de trabalho e os próximos passos |
| [Opcional: série do Foundry][foundry] | Agentes hospedados | Prepare um modelo, crie e implante um Backer Concierge e conecte-o ao site |

## Pré-requisitos

Antes de participar deste workshop, verifique se você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] Familiaridade básica com operações de terminal e linha de comando
- [ ] O Git instalado e configurado

> [!TIP]
> Não tem um plano pago? Estudantes com status verificado podem obter o GitHub Copilot gratuitamente pelo [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop — assim, você pode concluir todos os roteiros com esse plano.

> [!NOTE]
> Se você usa o Copilot Business ou o Copilot Enterprise, verifique se o administrador habilitou o Copilot CLI para uso.

## Começar

[**Comece pelo Exercício 0: Pré-requisitos →**][ex0]

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[foundry]: 8-foundry-agent/
[ex10]: 10-review/
[callout-student-plan-education]: https://github.com/education/students
