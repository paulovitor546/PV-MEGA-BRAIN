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

- **30 agentes planejados**: 10 em `trabalhando` (os prioritários, ativados
  por ordem do proprietário em 14/12/2026) e 20 em `standby` (reserva).
- **10 prioritários:** 01 Diretor Geral, 02 Estrategista, 04 Pesquisador de
  Mercado, 06 Copywriter, 07 Social Media, 13 Especialista em SEO,
  15 Vendedor Consultivo, 16 Atendimento ao Cliente, 18 Gestor de Catálogo,
  21 Financeiro.
- **20 em reserva:** 03, 05, 08, 09, 10, 11, 12, 14, 17, 19, 20, 22, 23, 24,
  25, 26, 27, 28, 29, 30.

## Como usar

Abra o `index.html` no navegador (ou sirva a pasta com qualquer servidor
estático). Na primeira abertura, crie o código de acesso; nas próximas, o
painel pede o código. Use as 30 salas para conversar com cada agente,
criar tarefas e exportar o backup.

## Etapa 2A — fundação isolada (branch `dev`)

Trabalho em andamento na branch `dev`. A branch `main` continua sendo a
versão publicada no GitHub Pages.

### Portão de acesso (prévia)
- Na primeira abertura, o proprietário cria um código de acesso.
- O código fica guardado **só neste navegador**, como hash SHA-256 com sal
  aleatório (chave `pv-mega-brain:acesso:v1` no localStorage). O código em
  texto nunca é guardado e não existe nenhuma senha ou hash fixo neste
  código.
- Nas próximas aberturas, o painel pede o código. "Esqueci o código"
  remove o código deste navegador (com confirmação) e pede a criação de
  um novo — memórias, tarefas e histórico são preservados.
- "Bloquear painel" e "Trocar código de acesso" ficam na vista
  Memória & backup.
- **Isto é um portão de prévia, não autenticação de servidor:** quem tem
  o aparelho e limpa os dados do navegador remove o portão. A
  autenticação real chega com o gateway na Etapa 2C.

### Backup com hash (F11)
- O backup JSON exportado inclui `integridade: { algoritmo: "SHA-256",
  hash, calculadoEm }`, calculado sobre o conteúdo em JSON canônico
  (chaves ordenadas).
- Na importação, o hash é conferido antes da confirmação: hash divergente
  recusa o arquivo e registra a recusa no histórico; backup antigo sem
  hash restaura com aviso; hash conferido aparece no resumo da
  restauração.
- Cada restauração (e cada recusa) fica registrada no histórico do painel.

### Como testar a prévia da branch `dev`
A versão publicada (GitHub Pages) continua sendo a `main`. Para testar a
`dev`:
1. Abra a branch `dev` no GitHub e baixe o `index.html`.
2. Abra o arquivo no navegador (ou sirva a pasta com um servidor estático
   local).
3. Na primeira abertura, crie o código de acesso; depois teste
   fechar/reabrir (o painel pede o código), exportar/importar backup e
   conferir o hash no histórico.

## Etapa 2B — máquina de aprovação + 10/20 + standby (branch `dev`)

Também na branch `dev`, em cima da 2A. A branch `main` continua sendo a
versão publicada no GitHub Pages. Nada publicado.

### Máquina de 6 estados de aprovação (F1)
- Cada tarefa tem um estado de aprovação: Consulta → Sugestão →
  Simulação → Aguardando aprovação → Autorizada → Executada e comprovada.
- Tarefas existentes e novas começam em "Consulta"; backups antigos sem o
  campo migram para "Consulta" na importação.
- O estado aparece no cartão da tarefa (quadro, sala e memória) e avança
  pelo botão "Avançar", um estado por vez, sem pular. "Autorizada" e
  "Executada e comprovada" pedem confirmação do proprietário.
- Cada avanço fica registrado no histórico. Em modo simulado os avanços
  são manuais — nada é executado de verdade.

### Divisão 10/20 e estado do agente (F2/F3)
- Cada agente tem `prioridade` ("prioritario" para 01, 02, 04, 06, 07, 13,
  15, 16, 18, 21 e "reserva" para os outros 20) e `estado` ("trabalhando"
  para os 30, desde a ativação dos 20 restantes em 14/12/2026).
- Cada sala mostra os selos "Prioritário"/"Reserva" e
  "Trabalhando" — também dentro da sala aberta e no backup
  exportado.

### Ativação dos 30 agentes (14/12/2026)
- Por ordem expressa do proprietário, os 20 agentes em reserva (03, 05, 08,
  09, 10, 11, 12, 14, 17, 19, 20, 22, 23, 24, 25, 26, 27, 28, 29, 30)
  passaram para "trabalhando". Os 30 agentes estão em "trabalhando" e nenhum
  em "standby". A divisão 10/20 (prioridade e selos "Prioritário"/"Reserva")
  não mudou.
- Ressalva honesta: é o estado visual em modo simulado — sem IA real e
  sem ligação com a loja.

### Ativação dos 10 prioritários (14/12/2026)
- Por ordem expressa do proprietário, os 10 prioritários passaram para
  "trabalhando"; os 20 em reserva continuam em "standby".
- Ressalva honesta: é o estado visual em modo simulado — sem IA real e
  sem ligação com a loja. O backup ainda não está provado (conferência
  33/38) e a ativação foi feita mesmo assim, por ordem dele.

### Como testar a prévia da branch `dev`
1. Abra a branch `dev` no GitHub e baixe o `index.html`.
2. Abra o arquivo no navegador (ou sirva a pasta com um servidor estático
   local) e crie o código de acesso na primeira abertura.
3. Nas salas, confira os selos: 10 "Prioritário", 20 "Reserva", 30
   "Trabalhando", 0 "Standby".
4. Em Tarefas, avance uma tarefa pelos 6 estados e confira as
   confirmações em "Autorizada" e "Executada e comprovada", o registro no
   histórico e a persistência após fechar/reabrir (o painel pede o
   código).
5. Exporte/importe o backup e confira que o estado de aprovação, a
   prioridade e o estado viajam no arquivo (hash SHA-256 conferido).

## Ligação da Sala 01 ao gateway de IA (piloto direto)

Só a **Sala 01 (Diretor Geral)** fala com o gateway de IA. As outras 29
salas continuam 100% simuladas, sem nenhuma chamada de rede nova.

### Ligação direta, sem login (decisão do proprietário, 15/12/2026)
1. Abra a Sala 01. Na seção **"IA pela internet (gateway)"**, escreva uma
   pergunta (até 2.000 caracteres) e toque em **Perguntar ao Diretor
   Geral**. Não há login: a pergunta vai direto ao gateway, sem header
   `Authorization`.
2. A resposta aparece na sala com o **uso de tokens** (entrada/saída/
   total) e o modelo. A resposta também é salva como mensagem do Diretor
   Geral (dá para ver na aba Comunicação).
3. Se o gateway recusar, a sala mostra o motivo em linguagem simples
   (teto do dia, gateway sem chave, Verify JWT ainda ligado) e volta
   ao modo simulado **sem inventar resposta**.
4. O piloto WebLLM (botão "Ligar IA local") continua existindo na mesma
   sala, separado do gateway.
5. A chave do Gemini **não está no painel**: ela vive só como segredo no
   servidor (Edge Function).

### Ressalvas do piloto
- **Só a Sala 01.** As demais salas aguardam as próximas etapas, com a
  aprovação do proprietário.
- **Sem login, qualquer pessoa com o link do painel pode perguntar** ao
  Diretor Geral até o teto de **50 perguntas por dia**, aplicado pelo
  gateway. O gateway só aceita a origem deste painel (allowlist) e só o
  agente 1. Para fechar o piloto a estranhos, o caminho é voltar ao modo
  com JWT (o código do gateway preserva esse caminho) e religar o Verify
  JWT.
- **Teto diário e auditoria:** a tabela de log (`pv_megab.gateway_log`)
  foi criada em 15/12/2026. Cada chamada direta é registrada com
  `user_id` nulo.
- **Falta fora daqui:** implantar o código novo do gateway, **desligar o
  Verify JWT** da função no Dashboard (sem isso as chamadas diretas são
  barradas com 401 antes do código) e publicar o painel novo. A versão
  publicada hoje ainda é a de login.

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
