# LeadWise — validação funcional do Kanban, revisão 15

15 de dezembro de 2026. Publicação apenas no stage Development, confirmada no portal às 11:40 JST. Nenhuma ação em Production ou no AVA. TrueChange sem avisos antes da publicação. Caso usado: lead fictício já existente na base de demonstração.

| Caso | Evidência observada no app |
|---|---|
| Navegação | Leads exibe Board view e preserva a lista e o controle Import CSV. |
| Teclado e persistência | Acionamento por Enter moveu New → Qualified. Após recarregar, o card permanecia em Qualified e a ficha exibia uma entrada correspondente no histórico. |
| Follow-up | A tarefa permanecia Open após Qualified. Ao mover Proposal → Won e Proposal → Lost, o histórico refletiu o desfecho e o follow-up ficou Completed. |
| Escolhas de desfecho | O card em Proposal ofereceu botão Next: Won e opção Lost separada. |
| Conflito entre abas | Duas abas da mesma conta abriram o card em Lost. A primeira moveu para Proposal; a segunda tentou a mesma transição com a tela desatualizada. O app rejeitou a segunda solicitação, informou que o lead havia mudado, atualizou o quadro e mostrou somente um evento Lost → Proposal. |
| Contagem do painel | O total permaneceu 8 antes e depois dos movimentos. |

Os testes não cobrem acesso entre duas contas, colisão exatamente simultânea, arrastar e soltar, auditoria ampla de acessibilidade nem novo teste de importação CSV ponta a ponta. Nenhuma dessas verificações é declarada concluída. Botões/setas são a modalidade validada.
