# LeadWise: diário de implementação em Development

10 de dezembro de 2026 · Protótipo acadêmico no OutSystems Developer Cloud.

| Etapa | Entrega |
|---|---|
| Qualificação | Cadastro e edição com validação. Nota no servidor: `8 × Fit + 7 × Interest + 5 × Urgency`, com critérios de 0 a 5. High ≥ 70 e Medium ≥ 40. |
| Dashboard | Total, tabela de leads e gráfico de colunas por estágio com o componente Forge OutSystems Charts ODC. As consultas usam o usuário autenticado. |
| Retorno | Uma tarefa por lead no fluxo testado, com prazo de 1, 3 ou 7 dias conforme prioridade; Proposal usa 1 dia. Won e Lost encerram o retorno existente. Salvar novamente não cria outra tarefa. |
| Histórico | Mudanças efetivas de estágio geram um evento. Salvar sem mudar o estágio não grava outro. |
| Detalhe | A tela mostra título, prazo e situação do retorno, além do histórico de estágio. Os dados consultados são vinculados ao lead e filtrados pelo proprietário. |

A pontuação usa uma regra determinística, não IA generativa. O protótipo não envia mensagens. As revisões da aplicação estão no ODC; este repositório registra decisões e resultados de validação, não o binário da aplicação.

[Relatório dos testes](validacao-development-2026-12-10.md)
