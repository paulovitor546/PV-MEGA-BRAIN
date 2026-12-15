# PV MEGA BRAIN

Painel de controle profissional para administrar 30 agentes de IA, com
organização, tarefas, memória, aprovações, permissões e histórico de
atividades.

## O que é

Central independente de inteligência artificial da PV Evolutions Supplements.
O painel é um arquivo único, o `index.html` (o mascote PV aprovado vai
embutido nele), funciona no navegador e guarda memórias, tarefas e
configurações no armazenamento local do navegador (localStorage). Não usa
banco de dados externo e não envia dados para nenhum servidor.

## PV BRIAN — redesign (15/12/2026, pronto para publicar direto no `main`)

Nova identidade visual do painel, autorizada pelo proprietário em
15/12/2026 ("Pode implementar... pode colocar o mascote também, quero
tudo funcionando daquele jeito do jeito daquele painel lá") e com a
escolha dele de **publicar direto no link quando ficar pronto** (sem
passar pela `dev`).

### O que mudou
- **Banner "PV BRIAN"** com coroa dourada, título metálico grande,
  subtítulo "Inteligência Artificial a seu favor!", slogan "Sua evolução
  começa aqui!" e selo "PV EVOLUTIONS SUPPLEMENTS". O selo "Academia Gym
  Online" da referência foi removido (é elemento da loja; o painel é
  independente).
- **Imagem oficial do PV BRIAN (15/12/2026, a pedido do proprietário —
  "Quero ela funcionando no meu painel"):** a arte gerada do PV BRIAN
  (cérebro holográfico, coroa, personagem de PV, salas de agentes e
  painéis inferiores) aparece como banner de largura total na Visão
  geral, logo abaixo do banner PV BRIAN. Vai embutida no HTML como data
  URI. Desde 15/12/2026 a imagem **responde ao toque**: 7 zonas
  invisíveis sobre ela, em porcentagem (certas em qualquer largura),
  cada uma executando o comando real do painel — e o toque destaca a
  zona em verde neon na hora. Os nomes desenhados na imagem (ChatGPT
  Room, Claude Room...) são só desenho: o toque abre as salas reais,
  nunca salas falsas. Zonas (x, y, largura, altura, em % da imagem):
  Salas de Agentes 12/16/19/56 → aba Salas dos agentes; Cérebro
  34/15/37/56 → Sala 01 com o campo de pergunta em foco; Total de
  Agentes 71/16/25/56 → aba Salas dos agentes; Desempenho 1/73/24/19 →
  rola até o painel Desempenho e destaca ele; Atividades 26/73/26/19 →
  aba Histórico; Recursos 52/73/23/19 → aba Memória & backup; Controle
  rápido 76/73/23/19 → rola até o painel Controle rápido e destaca ele.
  Legenda: "Toque na imagem — cada parte abre o comando de verdade:
  salas, cérebro, agentes e painéis." Selo "Toque aqui" no canto da
  imagem.
- **Tema escuro neon fixo** (verde neon + preto + detalhes metálicos e
  dourados) — é a identidade da referência e não segue o modo claro do
  sistema.
- **Cérebro holográfico gigante em SVG** no centro (sem imagens externas),
  com órbitas animadas e o núcleo "PV".
- **Painéis laterais:** à esquerda, "Provedores de IA" com os 10 nomes da
  referência e o status real de cada um (Gemini e Groq conectados; ChatGPT
  sem crédito; Claude, Meta, Muse, Perplexity, DeepSeek, Midjourney e
  YouTube "Não conectado" com o motivo — **sem sala fictícia para nenhum
  deles**) e o mascote PV aprovado; à direita, "Total de Agentes: 30" com
  os 10 agentes da referência, cada um abrindo a sala dele.
- **Painel inferior com 4 quadros — só dados reais:** Desempenho (agentes
  trabalhando, tarefas abertas, mensagens, última resposta do gateway com
  modelo e tokens), Atividades recentes (o histórico do painel),
  Recursos (armazenamento local usado, último backup, teto de 50 do
  gateway, modelo da última resposta) e Controle rápido (Executar IA,
  Ver Relatórios, Configurações). **Nada de CPU, rede ou memória
  inventados.**
- **Textos desatualizados corrigidos:** o painel não diz mais "Nenhuma IA
  conectada", "APIs desligadas", "Piloto IA local só na Sala 01", "modo
  simulado — sem IA real" ou "Aguardando conexão". O status de cada sala
  agora mostra o real ("Respondeu pela internet", "Sem pergunta pela
  internet nesta sessão", etc.), e o card de provedores mostra os 3
  provedores reais do gateway (Gemini, Groq e ChatGPT) com o status de
  cada um.
- **Nada de comportamento mudou:** portão de acesso, memórias, tarefas,
  máquina de 6 estados, divisão 10/20, estados dos agentes, validação de
  backup por hash, histórico, permissões, gateway nas 30 salas (mesma
  URL, sem login, tokens visíveis) e piloto WebLLM só na Sala 01 estão
  intactos. Nenhuma chamada de rede nova, nenhuma chave no código.

### Arquivos que vão para o `main`
- `index.html` — 2.124.674 bytes, SHA-256
  `89ae74f126aaaa8c23c1142d7047b36b2a1cc370147b586ffbd58ddc4740b316`
  (arquivo único: o mascote PV aprovado e a imagem oficial do PV BRIAN
  vão embutidos como data URI).
  O `mascote-pv.png` desta pasta é só a cópia local de origem do mascote
  (cópia exata do aprovado, `pv-evolution/mascote-referencia-limpo.png`:
  verde, redondo e 3D, faixa preta na cabeça, PV preto no peito) e
  **não** vai para o `main` — o push do GitHub só aceita texto, por isso o
  mascote e a imagem foram embutidos no HTML em vez de irem como arquivos
  separados. A imagem oficial tem origem em
  `workspace/imagine_media/media-generation-pv-brian-imagem-0-0004745a-f92c-4f1b-9402-9d1139918ba4.webp`
  (837.130 bytes).
- Os testes em `tests/` são só para rodar localmente e **não** vão para o
  `main`.

### Como testar (local, antes de publicar)
1. Abra o `index.html` desta pasta no navegador (é um arquivo único, não
   precisa de mais nada ao lado).
2. Na primeira abertura, crie o código de acesso; depois teste
   fechar/reabrir (o painel pede o código).
3. Confira o banner PV BRIAN, a imagem oficial do PV BRIAN logo abaixo
   dele, o cérebro, os 10 provedores, o mascote, os
   10 agentes do painel lateral e os 4 quadros inferiores.
4. Pergunte numa sala qualquer pelo gateway e confira que o Desempenho
   passa a mostrar a última resposta com o modelo e os tokens, e que o
   cartão da sala passa a dizer "Respondeu pela internet".
5. Em 390 px (celular), confira que não há rolagem horizontal e que os
   painéis empilham em 1 coluna.
6. Testes automatizados (Chromium headless, gateway mockado, nunca o
   real): `node tests/panel-direto-unit.js` — **22/22**;
   `node tests/panel-direto-e2e.js` — **102/102, zero erros de JS no
   console** (42 do piloto direto + 37 do redesign PV BRIAN + 23 da
   execução real de tarefas, incluindo o foco do botão Executar IA).
7. Teste a execução real: crie uma tarefa em Tarefas (com detalhes, se
   quiser), avance até "Autorizada" e toque em "▶ Executar" — o resultado
   da IA aparece salvo no cartão, com modelo e tokens.

## Execução real de tarefas (15/12/2026, autorizado pelo proprietário — "Sim, constrói a execução real")

Antes, os agentes só respondiam perguntas nas salas: avançar uma tarefa
para "Executada e comprovada" era um registro manual, sem execução de
verdade. Agora a tarefa executa de verdade pelo gateway.

### Como funciona
1. Crie a tarefa em **Tarefas** (título + detalhes opcionais + agente
   responsável). Ela começa em "Consulta", sem botão de executar.
2. Avance pelos 6 estados com o botão "Avançar" (Consulta → Sugestão →
   Simulação → Aguardando aprovação → Autorizada). A passagem para
   "Autorizada" pede a confirmação dele, como antes.
3. Em **"Autorizada"** aparece o botão **"▶ Executar"** no cartão da
   tarefa — no quadro e dentro da sala do agente. Só o dono toca; nunca
   é automático, nunca ao abrir a sala ou o painel, e só existe nessa
   tarefa e nesse estado.
4. Ao tocar, o painel chama o **mesmo gateway das salas** (mesma URL,
   sem login, `gwDoAsk`): agente N da tarefa, mensagem = título +
   detalhes + nome/função do agente, histórico = os últimos 10 turnos da
   memória daquele agente. Enquanto executa, o botão mostra
   "Executando…" e fica travado.
5. A resposta **real** da IA é salva **dentro da tarefa**
   (`t.execucao`: resposta, modelo, tokens de entrada/saída/total, aviso
   e data) e a tarefa avança para **"Executada e comprovada"** exibindo
   o resultado no cartão — nunca um avanço vazio. O resultado também
   entra na memória do agente (mensagem) e no histórico ("Tarefa
   executada pelo gateway"). Tudo é salvo no armazenamento local e viaja
   no backup (resultado inválido no backup volta sem prova e a tarefa
   precisa executar de novo).
6. **Se o gateway falhar** (teto do dia, provedor fora, timeout), a
   tarefa **não avança**: fica em "Autorizada", o erro aparece no cartão
   em linguagem simples ("A execução falhou e a tarefa não avançou…") e
   o botão continua lá para tentar de novo. Nada é inventado.

### O que a execução faz — e o que ela NÃO faz
- **Faz:** só entregáveis de conteúdo — texto, plano, análise, legenda,
  ideia, roteiro — o que a IA produzir e ficar salvo no painel como
  prova, com modelo e tokens visíveis.
- **Não faz:** nenhuma ação externa. Não posta, não muda a loja, não
  manda mensagem, não mexe em banco, não conecta nada novo. Nenhum
  provedor novo, nenhuma chave nova, nenhuma mudança no Supabase ou no
  gateway, R$ 0.
- **A máquina de 6 estados e o fluxo de aprovação continuam intactos:**
  nada executa sem passar por "Autorizada" e sem o dono tocar em
  "Executar". O avanço manual para "Executada e comprovada" continua
  existindo só como registro de algo que ele executou fora do painel.
- **Limites honestos:** a execução consome o teto diário do gateway
  (50 chamadas/dia, compartilhado com as perguntas nas salas); se o
  Gemini estiver lento, o Groq responde como reserva (mesma ordem das
  salas); a resposta é só texto — a IA não abre, não edita e não publica
  nada fora do painel; e o resultado depende da IA responder naquele
  momento (se o gateway falhar, é só tentar de novo).

### Controle rápido — conferido (15/12/2026)
- **Executar IA** abre a Sala 01 com o campo de pergunta em foco.
- **Ver Relatórios** abre o Histórico.
- **Configurações** abre Memória & backup.
Os três foram verificados nos testes E2E (o foco do campo de pergunta
também é checado).

### Testes da execução (locais, 15/12/2026)
- `node tests/panel-direto-unit.js` — **22/22** (16 do piloto + 6 novos:
  só "Autorizada" executa; prompt com título/descrição/agente dentro de
  2.000 caracteres mesmo com descrição gigante; prova com modelo/tokens;
  validação do resultado salvo).
- `node tests/panel-direto-e2e.js` — **102/102, zero erros de JS**
  (79 anteriores + 23 novos: tarefa sem botão antes de autorizar;
  avanço pela interface até "Autorizada"; execução com 1 chamada ao
  gateway com o agente e a mensagem certos; resultado salvo com modelo
  e tokens; falha 429 sem avançar, sem inventar resposta e com o botão
  para tentar de novo; resultado e erro visíveis dentro da sala; quadro
  em 390 px sem rolagem horizontal).
- `node --check` no bloco `<script>` extraído do `index.html` — SYNTAX OK.

## Agentes

- **30 agentes em `trabalhando`**: os 30 foram ativados por ordem do
  proprietário em 14/12/2026 (os 10 prioritários primeiro, depois os 20
  em reserva). Nenhum em `standby`.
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

## Ligação das 30 salas ao gateway de IA (piloto direto)

**Publicado no `main` em 15/12/2026:** as 30 salas falam com
o gateway de IA, cada uma com o seu agente. A Sala 01 foi a primeira
(piloto direto publicado em 15/12/2026); as salas 02–30 seguem exatamente
o mesmo padrão.

### Ligação direta, sem login (decisão do proprietário, 15/12/2026)
1. Abra qualquer sala. Na seção **"IA pela internet (gateway)"**, escreva
   uma pergunta (até 2.000 caracteres) e toque em **Perguntar**. Não há
   login: a pergunta vai direto ao gateway, sem header `Authorization`,
   com o número do agente da sala (`{ agente: N, mensagem, historico }`).
2. O histórico enviado é o dos **últimos 10 turnos da memória daquele
   agente** — cada sala usa a memória do próprio agente. A resposta
   aparece na sala com o **uso de tokens** (entrada/saída/total) e o
   modelo, e é salva como mensagem daquele agente (dá para ver na aba
   Comunicação).
3. Se o gateway recusar, a sala mostra o motivo em linguagem simples
   (teto do dia, gateway sem chave, Verify JWT ainda ligado) e volta
   ao modo simulado **sem inventar resposta**.
4. Abrir uma sala sem perguntar **não faz nenhuma chamada** ao gateway.
5. O piloto WebLLM (botão "Ligar IA local") continua existindo **só na
   Sala 01**, separado do gateway.
6. Nenhuma chave está no painel: as chaves vivem só como segredos no
   servidor (Edge Function).

### Provedores (ordem do proprietário, 15/12/2026)
- **Gemini 3.8 Flash é o principal** (plano grátis); **Groq (gpt-oss-120b)
  é a segunda reserva** (plano grátis, rápido); **ChatGPT GPT-6 Luna é a
  última reserva** — só entra quando tiver chave E crédito (a conta
  está sem crédito até o proprietário colocar US$ 5 no Billing).
- **A Muse não tem API pública** para o gateway chamar — não há endpoint,
  chave ou cliente. O papel da Muse é o trabalho feito aqui no chat
  (construir, testar, publicar, verificar). A IA planejada de alguns
  agentes no painel é a Muse, mas o provedor real dentro do painel é o
  Gemini, com o Groq e o ChatGPT de reserva.

### Ressalvas do piloto
- **Sem login, qualquer pessoa com o link do painel pode perguntar** a
  qualquer agente até o teto de **50 perguntas por dia, compartilhado
  entre as 30 salas**, aplicado pelo gateway. O gateway só aceita a
  origem deste painel (allowlist) e só os agentes 1–30. Para fechar o
  piloto a estranhos, o caminho é voltar ao modo com JWT (o código do
  gateway preserva esse caminho) e religar o Verify JWT.
- **Teto diário e auditoria:** a tabela de log (`pv_megab.gateway_log`)
  foi criada em 15/12/2026. Cada chamada direta é registrada com
  `user_id` nulo, o agente real e o modelo real que respondeu.
- **Falta fora daqui:** implantar o código novo do gateway (agentes
  1–30), **confirmar o Verify JWT desligado** da função no Dashboard e
  publicar o painel novo — só com ordem expressa do proprietário.

### Testes (locais, 15/12/2026)
- `node tests/panel-direto-unit.js` — **22/22 passaram** (16 do piloto +
  6 da execução real de tarefas).
- `node tests/panel-direto-e2e.js` (Chromium headless, gateway mockado,
  nunca o real) — **102/102 passaram, zero erros de JS no console**.
  Cobertura: Sala 01 idêntica; salas 2, 15 e 30 com o agente certo no
  payload e o histórico da memória daquele agente; abrir sala sem
  perguntar = zero chamadas; erros 429/500 sem inventar resposta; mais
  37 checagens do redesign PV BRIAN (banner, provedores, mascote,
  cérebro, painéis inferiores, textos corrigidos, botões de controle,
  status real da sala e responsivo em 390 px); mais 23 da execução real
  (criar → avançar até Autorizada → Executar → resultado salvo com
  modelo e tokens; falha sem avançar; 390 px no quadro de tarefas).
- `node --check` no bloco `<script>` extraído do `index.html` — SYNTAX OK.

## Regras do projeto

- Orçamento **R$ 0**, exceto o crédito de **US$ 5** da OpenAI que o
  proprietário vai colocar (decisão dele, 15/12/2026): nenhuma outra API
  paga, crédito ou assinatura.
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
