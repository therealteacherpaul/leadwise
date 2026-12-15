# LeadWise — teste de arrastar e soltar, revisão 17

15 de dezembro de 2026, Development. Publicação confirmada no portal às 12:03 JST. A revisão anterior foi preservada como referência e a cópia da revisão 15 anterior ao arrastar está guardada localmente.

- No Chrome desktop, um gesto de mouse pela alça visível moveu o lead fictício de New para Qualified. Após recarregar, o card permanecia em Qualified e a ficha mostrava exatamente uma entrada New → Qualified e follow-up ainda Open.
- Tentar soltar o card na coluna Won diretamente de Qualified não mudou a etapa e não criou evento no histórico.
- Acionar a alternativa por Enter em seguida moveu Qualified → Contacted. Portanto, a alternativa por teclado continua funcionando junto com o gesto.
- A revisão 17 usa uma alça e eventos de ponteiro da tela, mantendo a ação de mudança usada pelos botões. Nenhum teste de arrastar em dispositivo de toque foi realizado.
- Criar duas abas da mesma conta testa conflito de atualização, não isolamento entre usuários. O teste entre duas contas com papel de usuário final permanece pendente.

Sem alterações em Production ou AVA; nenhuma credencial ou arquivo OML no GitHub.
