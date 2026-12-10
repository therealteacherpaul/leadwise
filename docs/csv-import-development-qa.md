# Importação CSV em Development

O fluxo nativo em Leads permite pré-visualizar um arquivo local UTF-8 antes de gravar somente as linhas válidas. Cabeçalho: `name,email,phone,source,fit,interest,urgency`. Limite: 50 linhas de dados e 128 KiB. Nome e e-mail ou telefone são obrigatórios; os três critérios, quando preenchidos, devem ser inteiros de 0 a 5.

A consulta de normalização foi corrigida para usar collation determinística nas expressões regulares do PostgreSQL, preservando o filtro por proprietário. O CSV não cria uma conexão com Google Sheets nem envia mensagens.

## Teste observado

Com cinco linhas fictícias: prévia de 2 prontas, 1 inválida (nota fora de 0–5) e 2 duplicadas (uma no arquivo e uma já cadastrada). Após confirmação: 2 leads gravados, nenhum dos outros três criado. Um dos leads importados foi aberto e mostrou tarefa de acompanhamento aberta com vencimento no dia seguinte. A amostra também exercitou acentos, vírgula no nome, aspas escapadas e contato repetido com capitalização distinta. Não houve publicação em Production.
