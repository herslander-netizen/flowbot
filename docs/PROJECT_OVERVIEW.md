# FlowBot — aplicação de atendimento (interface)
**Nome técnico atual:** flowbot. **Nome sugerido:** flowbot-app (não aplicado). **Categoria:** produto comercial de atendimento. **Estado:** main contém documentação inicial; implementação substancial existe em branches não integradas.
## O que é
Interface mobile-first de atendimento, Bot Studio, prospecção e gestão de fluxos. Independente do Flow de agendamentos. O motor de execução é outro projeto: flow-bot.
## Evidência de desenvolvimento (08/12/2026)
Comparações contra main: feat/flowbot-homologacao: 107 commits à frente, 161 arquivos retornados; feat/flowbot-fase-f-premium: 43 commits, 131 arquivos; feat/flowbot-conexao-whatsapp: 33 commits, 70 arquivos. São contagens de comparação, não funcionalidades aprovadas nem indicação de produção. Scripts do Bot Studio e testes aparecem na branch premium; a homologação documenta prospecção com CSV, funil, mapa e pesquisa por CEP.
## Prioridade
Comparar homologação, premium, WhatsApp e correções de prospecção; escolher base por ancestralidade, revisar diffs, executar testes unitários e E2E em ambiente isolado, verificar contratos do motor, autenticação, persistência e isolamento. Abrir PR de integração apenas depois de comprovar ausência de regressões.
## Limites para agentes
Não fundir com o Flow de agenda, não usar dados reais em demonstração, não enviar mensagens automaticamente durante teste. Não declarar SaaS em produção sem URL, deploy e testes verificados. Não apagar branches por nome ou idade.

---
Inventário documental de 08/12/2026. Nome sugerido e prioridades não são decisões executadas; evidências de código não substituem testes de produção.

## Candidata de integração
PR #17 (https://github.com/herslander-netizen/flowbot/pull/17) declara consolidar PRs #1–#16 e está em rascunho. Comparação de ancestralidade confirma que feat/flowbot-homologacao contém feat/flowbot-fase-f-premium (64 commits adicionais, 0 atrás) e feat/flowbot-conexao-whatsapp (74 adicionais, 0 atrás). Há 17 PRs anteriores abertos em rascunho. Revisar a candidata antes de integrar; confirmar cobertura dos demais PRs, especialmente segurança, não contatar, CSV e API; testes E2E e revisão de interface obrigatórios. Não fechar PRs nem apagar branches sem confirmar equivalência.
