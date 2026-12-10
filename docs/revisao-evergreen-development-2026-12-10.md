# Revisão Evergreen | Development

## O que mudou
- Identidade vetorial, paleta Evergreen, hierarquia tipográfica Inter, tabela e gráfico atualizados na aplicação. A publicação em Development foi validada. O SVG embutido gera aviso do Studio para modo offline; uso offline não foi validado.
- A documentação acadêmica explicita os princípios Interface/Core/Foundation, relações entre entidades e limites dos testes. A entrega local inclui capturas reais antes e depois do tema.
- Cadastro manual; sem conector de planilha, captura automatizada ou integração com IA generativa. O requisito de automação é coberto por score, prioridade, prazo e fechamento de retorno e registro de mudanças no servidor.

## Evidências de regressão
- Novo cenário fictício: notas 5/4/3 produziram 83/High e retorno em aberto para o dia seguinte. New → Qualified permaneceu após reabrir e gerou uma linha de histórico. O painel apresentou quatro estágios, cada qual com um lead fictício.
- Enter acionou navegação para Leads, cadastro, seleção de registro e salvamento. Tab avançou até Back e Save. O indicador de foco do botão Save ficou visível. Enter não acionou o atalho da marca nesta revisão; clique funcionou. Não é auditoria integral de acessibilidade.
- Painel e gráfico ocuparam a largura disponível a 390 CSS px; a tabela tem rolagem interna. O formulário e o detalhe foram testados antes na mesma largura.

## Modelo resumido
- Lead é o registro operacional e contém a pontuação atual; Company é referência opcional.
- Interaction é evento de estágio ligado ao Lead; FollowUpTask é o retorno, sincronizado pelo servidor.
- Identidade ODC e filtros por proprietário protegem as consultas; isolamento entre duas contas autorizadas não foi ensaiado.

Nenhuma publicação em Production. O link de Development é restrito; a demonstração acadêmica deve ter acesso por link próprio. O binário e as evidências não foram publicados neste repositório.
