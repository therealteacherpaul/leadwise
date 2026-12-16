# LeadWise

![Marca LeadWise](docs/entrega/assets/marca.png)

**Um CRM de leads para equipes comerciais pequenas, feito no OutSystems Developer Cloud.**

Quando os contatos chegam por canais diferentes, é fácil perder a noção de quem já recebeu resposta e de quem precisa de retorno. No LeadWise, a equipe pode cadastrar ou importar contatos, priorizar o atendimento e acompanhar cada lead até a próxima ação.

[Abrir o app em Development](https://personal-n9yatalq-dev.outsystems.app/LeadWise/) · [Protótipo no Figma](https://www.figma.com/design/QgE33lLz2WgQW7njvvqQ2W) · [Mapa da entrega](https://drive.google.com/file/d/1QdX2CXlt0OI9n02DJVQTJAzPQxdwqwiy/view) · [Canvas e modelagem](https://drive.google.com/file/d/1_CpvKKeVSfvca3kZbwf6yptDE-jJchpt/view) · [Histórico no GitHub](https://github.com/therealteacherpaul/leadwise/commits/docs/leadwise-development-2026-12-10/)

O app requer uma conta autorizada em Development. As imagens abaixo mostram o planejamento e o aplicativo rodando com dados fictícios.

## Do Figma ao OutSystems

Desenhei no Figma as duas telas que ajudavam a explicar o projeto: o painel para enxergar o funil e a ficha para acompanhar um contato. Os indicadores, números e nomes nas imagens do Figma são ilustrativos. Os prints identificados como OutSystems mostram o que foi implementado.

![Protótipo original do painel no Figma](docs/entrega/assets/figma-painel.png)

![Protótipo original da ficha do lead no Figma](docs/entrega/assets/figma-ficha.png)

O Canvas separa a interface (painel, lista, ficha e quadro), as regras (qualificação, etapas e tarefas) e a base de dados e autenticação. No OutSystems, essas partes funcionam dentro do mesmo app. O cadastro do lead fica separado do histórico e da tarefa de retorno.

## Como demonstrar

### 1. Painel e cadastro

O painel mostra o total de leads, a prioridade de cada um e o gráfico por etapa. Em **Leads → Add Lead**, cadastre um contato. Nome e pelo menos um meio de contato (e-mail ou telefone) são obrigatórios.

A nota soma **8 × adequação + 7 × interesse + 5 × urgência**. Cada critério vai de 0 a 5. A pontuação de 83 do João Ribeiro veio de 5, 4 e 3. A prioridade é alta a partir de 70, média entre 40 e 69, baixa abaixo de 40.

![Painel real do OutSystems com a tabela e o gráfico](docs/entrega/assets/odc-painel.png)

### 2. Kanban, histórico e retorno

Em **Leads → Board view**, arraste o cartão pela alça ou use as setas do cartão. As colunas do quadro são **New**, **Qualified**, **Contacted**, **Proposal**, **Won** e **Lost**; a interface bloqueia movimentos fora das transições permitidas.

![João Ribeiro na coluna New do Kanban nativo, antes do arraste](docs/entrega/assets/odc-kanban.png)

Na demonstração, o João passa de **New** para **Qualified**. Ao abrir a ficha, é possível conferir a nova etapa, o evento no histórico e a tarefa aberta. **Won** ou **Lost** encerram a tarefa de retorno existente.

![Ficha real do João com a transição registrada e o retorno aberto](docs/entrega/assets/odc-historico.png)

### 3. Importação CSV

1. Baixe o [CSV de exemplo](docs/entrega/exemplos/leadwise-demo.csv). No Google Sheets, use **Arquivo → Fazer download → Valores separados por vírgulas (.csv)**.
2. Use UTF-8, vírgula ou ponto e vírgula, até 50 linhas de dados e 128 KiB. A primeira linha deve ser: `name,email,phone,source,fit,interest,urgency`. As três notas são opcionais e, quando preenchidas, devem ser inteiros de 0 a 5.
3. Em **Leads → Import CSV**, escolha o arquivo. Na prévia, confira os válidos, inválidos e duplicados. **Import valid rows** grava só os válidos na etapa **New**.

No exemplo, Maria Oliveira e José Santos entram; o segundo registro da Maria repete o e-mail, e Ana Costa tem nota 7. Para repetir na mesma conta, troque os e-mails fictícios mantendo o e-mail da linha duplicada igual ao da primeira Maria. Editar a planilha depois não atualiza o app.

![Prévia real do CSV: duas linhas prontas, uma duplicada e uma inválida](docs/entrega/assets/odc-csv.png)

## O que foi validado

- **Quadro:** arraste com mouse no desktop; avanço por seta via teclado; mudança persistida e registrada no histórico. Arraste por toque não foi validado.
- **CSV:** importação de linhas válidas com rejeição de inválidas e duplicadas em Development. Não há sincronização automática com o Google Sheets.
- **Acompanhamento:** a mudança de etapa gera histórico; a tarefa se mantém aberta enquanto o retorno ainda é devido.
- **Acesso:** lista, quadro e painel foram conferidos com duas contas de teste. O link direto de um lead de outra conta não mostrou os dados, mas exibiu um formulário vazio; a gravação nesse cenário não foi validada.

A entrega também inclui o relatório ilustrado e o pitch com captura do app em funcionamento. O vídeo-guia tem a narração escrita na faixa inferior, sincronizada com a versão limpa.

**Paulo Ricardo Takara Stefens**
UniFECAF · Desenvolvimento de Aplicações Web Low Code
