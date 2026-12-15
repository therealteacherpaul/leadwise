# LeadWise — regressão CSV e acesso sem sessão

Apenas Development, 15 de dezembro de 2026.

- Revisão 15: o CSV fictício com 3 linhas apresentou 1 válida, 1 inválida por falta de contato e 1 duplicada por e-mail com mudança de caixa. A confirmação gravou 1 lead, sem duplicação. A ficha mostrou etapa New e follow-up Open. Uma segunda amostra já utilizada também sinalizou corretamente 2 duplicadas e 1 inválida.
- Revisão 16: em navegador sem sessão, abrir a lista ou o endereço direto da ficha de teste levou ao login sem exibir dados do lead. Isso não substitui testar duas contas autenticadas e com o mesmo papel. Há só uma sessão de usuário final autorizada disponível para o teste.
- A implementação HTML5 de arrastar da revisão 16 foi detectada no DOM, mas os gestos tentados no Chrome não mudaram a etapa; não foi aprovada. A modalidade por botões da revisão 15 permanece a referência já validada.

Nenhuma ação em Production ou no AVA. OMLs preservados localmente; nenhum dado de acesso adicionado ao repositório.
