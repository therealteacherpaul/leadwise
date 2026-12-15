# Kanban nativo do LeadWise: checkpoint de rascunho

15 de dezembro de 2026 · Development · revisão publicada de referência: 14.

## Confirmado no ODC Studio

- O rascunho no app existente contém `ShowBoard`, `ToggleBoard`, `GetBoardLeads` e `MoveBoardLead` na tela Leads. A listagem (`GetLeads`) e as ações de importação continuam presentes na árvore do Studio.
- Uma cópia `.oml` separada foi salva localmente e conferida. O arquivo não foi colocado no repositório público.
- O TrueChange indicava seis avisos. Este checkpoint não confirma a natureza deles nem a correção funcional do quadro. Nada foi publicado nesta etapa.

## Antes de considerar a etapa funcional validada

1. Revisar os avisos e conferir o filtro por proprietário, a rotina de mudança e a ação de servidor usada.
2. Em Development, mover um lead fictício pelo quadro, recarregar e confirmar a etapa, um único registro no histórico e o follow-up correspondente. Confirmar atualização do gráfico sem alterar o total.
3. Repetir para Won/Lost, verificar regressão na listagem e importação e verificar isolamento com contas de teste autorizadas. Testar o teclado e registrar separadamente se há suporte a arrastar e soltar.
