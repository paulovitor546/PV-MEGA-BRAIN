# PV MEGA BRAIN

Painel de controle profissional para administrar 30 agentes de IA, com
organização, tarefas, memória, aprovações, permissões e histórico de
atividades.

## O que é

Central independente de inteligência artificial da PV Evolutions Supplements.
O painel é um arquivo único (`index.html`), funciona no navegador e guarda
memórias, tarefas e configurações no armazenamento local do navegador
(localStorage). Não usa banco de dados externo e não envia dados para
nenhum servidor.

## Agentes

- **30 agentes planejados**, todos começando em `standby`.
- **10 prioritários:** 01 Diretor Geral, 02 Estrategista, 04 Pesquisador de
  Mercado, 06 Copywriter, 07 Social Media, 13 Especialista em SEO,
  15 Vendedor Consultivo, 16 Atendimento ao Cliente, 18 Gestor de Catálogo,
  21 Financeiro.
- **20 em reserva:** 03, 05, 08, 09, 10, 11, 12, 14, 17, 19, 20, 22, 23, 24,
  25, 26, 27, 28, 29, 30.

## Como usar

Abra o `index.html` no navegador (ou sirva a pasta com qualquer servidor
estático). Faça login no painel e use as 30 salas para conversar com cada
agente, criar tarefas e exportar o backup.

## Regras do projeto

- Orçamento **R$ 0**: nenhuma API paga, crédito ou assinatura.
- Nenhum agente é ativado automaticamente.
- Nenhuma chave secreta no navegador.
- Toda ação importante exige aprovação do proprietário, seguindo o fluxo:
  Consulta → Sugestão → Simulação → Ação aguardando aprovação →
  Ação autorizada → Ação executada e comprovada.
- Nada é publicado em produção sem autorização expressa.

## Separação da loja

Este repositório é **independente** do site da PV Evolution Supplements.
Não altera o repositório `paulovitor546/Pv`, o site em produção, a Cloudflare,
o domínio ou o Supabase da loja.
