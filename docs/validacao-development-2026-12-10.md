# LeadWise: validação em Development

10 de dezembro de 2026. Foi usada somente uma base fictícia de demonstração.

| Caso | Resultado observado |
|---|---|
| Pontuação | 1/1/1 → 20/Low; 2/2/2 → 40/Medium; 5/2/4 → 74/High. |
| Cadastro e edição | Alterações persistiram após recarregar. A edição não duplicou o lead. Campos obrigatórios e Fit fora do intervalo foram rejeitados. |
| Gráfico | A troca de estágio alterou a distribuição sem aumentar o total. O cenário final exibiu um New, um Won e um Lost. |
| Retorno em aberto | Um lead sem tarefa passou a mostrar status Open e prazo depois de salvar. |
| Encerramento | Won e Lost encerraram o retorno existente. Um salvamento repetido não criou uma segunda tarefa. |
| Histórico | Qualified → Lost apareceu uma vez com data e hora. Um lead sem mudança não apresentou eventos. |
| Acesso por papel | Acesso anônimo e acesso sem o papel foram bloqueados. Conta autorizada com o papel acessou. |

Houve um timeout de comunicação ao reabrir a tela depois de salvar. O registro foi gravado e as verificações de retorno aberto e concluído passaram na repetição sem alerta.

**Fora desta validação:** isolamento entre duas contas autorizadas com o mesmo papel, carga, concorrência e acessibilidade completa. Não houve publicação em Production ou envio ao AVA.
