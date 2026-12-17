# LeadWise

CRM de leads para equipes comerciais pequenas, desenvolvido no **OutSystems Developer Cloud**.

[**Assistir ao pitch**](https://youtu.be/mlYLVOrMlsk) · [Abrir o app em Development](https://personal-n9yatalq-dev.outsystems.app/LeadWise/) · [Ver o protótipo no Figma](https://www.figma.com/design/QgE33lLz2WgQW7njvvqQ2W)

> O app requer uma conta autorizada em Development. O vídeo e as capturas abaixo mostram a demonstração com dados fictícios.

## O que o LeadWise resolve

Contatos chegam por formulário, mensagem e indicação. Quando parte fica na planilha e parte fica na conversa, é fácil perder o próximo retorno. Fiz o LeadWise para juntar cadastro, prioridade e acompanhamento num só lugar.

| Recurso | O que dá para fazer |
| --- | --- |
| Painel | Ver o gráfico do funil e a lista de leads com etapa e prioridade. |
| Cadastro e qualificação | Cadastrar um contato e calcular sua prioridade por adequação, interesse e urgência. |
| Kanban | Mover um cartão com o mouse ou pelas setas, respeitando as transições permitidas. |
| Histórico e tarefas | Conferir a mudança de etapa e a tarefa de retorno na ficha do lead. |
| Importação CSV | Pré-visualizar o arquivo e importar só os registros válidos e não duplicados. |

## Como testar

### 1. Cadastre um lead

Em **Leads → Add Lead**, informe o nome e pelo menos um meio de contato: e-mail ou telefone. A nota usa três critérios de 0 a 5:

```text
Pontuação = 8 × adequação + 7 × interesse + 5 × urgência
```

Alta: 70–100 · Média: 40–69 · Baixa: 0–39. No pitch, João Ribeiro recebe **83 pontos** com notas 5, 4 e 3.

![Painel do OutSystems com tabela de leads e gráfico do funil](docs/entrega/assets/odc-painel.png)

### 2. Mova o cartão no Kanban

Em **Leads → Board view**, arraste João de **New** para **Qualified** pela alça do cartão ou use a seta. Recarregue a tela e abra a ficha: a nova etapa deve continuar salva, com um registro no histórico e a tarefa de retorno aberta. **Won** e **Lost** encerram a tarefa aberta.

![Kanban no OutSystems com João Ribeiro na etapa New](docs/entrega/assets/odc-kanban.png)

![Ficha do lead após a mudança, com histórico e tarefa de retorno aberta](docs/entrega/assets/odc-historico.png)

### 3. Importe um CSV

1. Use o [CSV de exemplo](docs/entrega/exemplos/leadwise-demo.csv) ou exporte sua planilha do Google Sheets em **Arquivo → Fazer download → Valores separados por vírgulas (.csv)**.
2. Abra **Leads → Import CSV**, selecione o arquivo e leia a prévia.
3. Clique em **Import valid rows** para cadastrar os registros válidos na etapa **New**.

```csv
name,email,phone,source,fit,interest,urgency
```

Use UTF-8, vírgula ou ponto e vírgula, até 50 linhas de dados e 128 KiB. As três notas são opcionais e, quando preenchidas, devem ser inteiros entre 0 e 5. No exemplo, Maria Oliveira e José Santos passam; uma segunda linha da Maria é duplicada e Ana Costa é recusada por ter nota 7. A importação é pontual: editar a planilha depois não atualiza o LeadWise.

![Prévia do importador com dois registros válidos, um duplicado e um inválido](docs/entrega/assets/odc-csv.png)

## Do Figma ao OutSystems

No Figma, desenhei o painel do funil e a ficha individual. Na implementação, separei o cadastro do lead do histórico de etapas e das tarefas de retorno. Assim, a ficha mostra tanto o estado atual como o que aconteceu antes. Os dados das duas imagens abaixo são ilustrativos.

![Protótipo do painel de leads no Figma](docs/entrega/assets/figma-painel.png)

![Protótipo da ficha individual do lead no Figma](docs/entrega/assets/figma-ficha.png)

## Documentação do projeto

- [Planejamento](docs/01-planejamento.md)
- [Arquitetura Canvas inicial](docs/02-arquitetura-canvas.md)
- [Mapa da entrega e evidências](docs/entrega-academica-development-rev17.md)

## Validação em Development

- **Kanban:** arraste com mouse e avanço por seta via teclado; mudança salva após recarregar e registrada uma vez no histórico. Arraste por toque não foi testado.
- **CSV:** somente as linhas válidas e não duplicadas foram gravadas.
- **Acesso:** duas contas viram apenas seus próprios leads na lista, no Kanban e no painel. O link direto de um lead de outra conta abriu um formulário vazio, sem mostrar os dados; não foi testada uma tentativa de salvar nesse cenário.

---

**Paulo Ricardo Takara Stefens**  
UniFECAF · Inteligência Artificial e Automação
