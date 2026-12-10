# Arquitetura Canvas - versão inicial

## Interface

- Dashboard;
- Lista e detalhe de leads;
- Formulário de cadastro;
- Funil comercial;
- Tarefas e histórico de interações.

## Core

- Cadastro e edição de leads;
- Classificação e pontuação;
- Recomendação de próxima ação;
- Workflow de acompanhamento;
- Registro de interações;
- Indicadores e filtros.

## Foundation

- Entidades persistentes;
- Regras de validação;
- Perfis e permissões;
- Integração de IA ou automação;
- Componente OutSystems Forge;
- Auditoria mínima de alterações.

## Entidades preliminares

- `Lead`;
- `Company`;
- `Interaction`;
- `FollowUpTask`;
- `LeadScore`;
- `User`.

## Estados preliminares do lead

`Novo` -> `Qualificado` -> `Contato realizado` -> `Proposta` -> `Ganho` ou `Perdido`.
