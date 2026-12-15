# LeadWise — QA com dois usuários em Development

**15 de dezembro de 2026 · revisão 17 · dois navegadores com sessões independentes.**
A segunda conta foi provisionada como usuário final do aplicativo, sem administração. Foram usados exclusivamente registros fictícios.

| Verificação | Resultado observado |
| --- | --- |
| Lista e busca | Cada conta encontrou seus próprios dados; busca pelo nome exato do registro da outra conta retornou zero, nos dois sentidos. |
| Kanban | A conta nova começou sem cartões; viu seu próprio lead após o cadastro. A conta original não mostrou o cartão da conta nova. |
| Painel | Os totais ficaram separados (9 registros na conta original e 1 na nova), e cada painel exibiu só o respectivo registro de controle. |
| Fluxo na conta nova | A seta acionada por Enter moveu New → Qualified. O detalhe mostrou a etapa salva, um único evento New → Qualified e follow-up Open com vencimento no dia seguinte. |
| Consulta aos dois links de detalhe já conhecidos dos registros fictícios | Ao abrir o link da outra conta, em ambos os sentidos o app mostrou Edit Lead com campos vazios, sem histórico nem follow-up visíveis. O botão Save continuava visível. Nenhuma gravação foi tentada. |
| Primeiro carregamento | Um aviso genérico apareceu na primeira abertura do painel da conta nova; não se repetiu no retorno ao painel durante este teste. |

**Conclusão:** isolamento de leitura confirmado nos cenários de interface acima. Não é uma auditoria de segurança nem certifica autorização de escrita por link. Melhoria recomendada: substituir o formulário vazio por uma mensagem de registro indisponível e não exibir Save nesse estado.

O arrastar-e-soltar com mouse em Chrome foi validado separadamente na mesma revisão. Arrasto por toque não foi validado. Nenhuma alteração em Production ou no AVA.
