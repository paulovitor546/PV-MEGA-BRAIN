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
- **A imagem oficial do PV BRIAN VOLTOU como painel principal
  (15/12/2026, só local — ver seção própria abaixo):** no Nível 2 a
  imagem tinha saído do HTML exibido e virado uma réplica em HTML, e o
  dono não gostou — a imagem sumiu. Agora a imagem oficial está de
  volta em largura total logo abaixo do banner, com as 7 zonas de
  toque por cima dela (cada parte abre o comando de verdade) e o gesto
  do cérebro para o Olho de Deus — e o "Painel vivo" do Nível 2
  continua logo abaixo da imagem, com os dados reais. Nada sumiu: a
  imagem voltou POR CIMA de tudo o que já funcionava, não no lugar.
- **Tema escuro neon fixo** (verde neon + preto + detalhes metálicos e
  dourados) — é a identidade da referência e não segue o modo claro do
  sistema.
- **Cérebro holográfico gigante em SVG** no centro (sem imagens externas),
  com órbitas animadas e o núcleo "PV" — e agora o cérebro **GIRA**
  (360° em 24 s, sem parar; ver seção própria abaixo).
- **Painéis laterais:** à esquerda, "Provedores de IA" com os 11
  provedores e o status real de cada um (Gemini e Groq conectados;
  ChatGPT sem crédito; Claude, Meta, Muse, Grok, Perplexity, DeepSeek,
  Midjourney e YouTube "Não conectado" com o motivo — **sem sala
  fictícia para nenhum deles**). Tocar numa linha mostra o detalhe real;
  se o provedor está conectado, o detalhe oferece abrir a Sala 01 para
  perguntar (é por ela que o gateway responde). O mascote PV aprovado
  continua à esquerda; à direita, "Total de Agentes: 30" com os 10
  agentes por função, cada um abrindo DIRETO a sala dele: Vendas → 15
  Vendedor Consultivo; Marketing → 12 Gestor de Tráfego; Conteúdo → 8
  Roteirista de Vídeo; Design → 10 Designer; Suporte → 16 Atendimento
  ao Cliente; Estratégia → 2 Estrategista; Análises → 23 Analista de
  Dados; SEO → 13 Especialista em SEO; Redes Sociais → 7 Social Media;
  Compras → 18 Gestor de Catálogo. "... e muito mais!" abre a aba
  Salas dos agentes.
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
- `index.html` — 2.146.489 bytes, SHA-256
  `acac19db1663cc57e362f57201cf49b522ba90feba2de64c17b1cd6244485745`
  (arquivo único: a imagem oficial do PV BRIAN vai embutida como data
  URI webp, e o mascote PV aprovado como data URI PNG — os dois
  embutidos no HTML em vez de irem como arquivos separados, porque o
  push do GitHub só aceita texto).
  O `mascote-pv.png` desta pasta é só a cópia local de origem do mascote
  (cópia exata do aprovado, `pv-evolution/mascote-referencia-limpo.png`:
  verde, redondo e 3D, faixa preta na cabeça, PV preto no peito) e
  **não** vai para o `main`. A imagem oficial tem origem em
  `workspace/imagine_media/media-generation-pv-brian-imagem-0-0004745a-f92c-4f1b-9402-9d1139918ba4.webp`
  (837.130 bytes) e continua guardada lá, nada apagado.
- Os testes em `tests/` são só para rodar localmente e **não** vão para o
  `main`.

### Como testar (local, antes de publicar)
1. Abra o `index.html` desta pasta no navegador (é um arquivo único, não
   precisa de mais nada ao lado).
2. Na primeira abertura, crie o código de acesso; depois teste
   fechar/reabrir (o painel pede o código).
3. Confira o banner PV BRIAN e, logo abaixo dele, a imagem oficial
   do PV BRIAN em largura total (salas à esquerda, cérebro no centro,
   agentes à direita, 4 painéis embaixo), com o selo "Toque aqui" e a
   legenda "Toque na imagem — cada parte abre o comando de verdade ·
   Arraste o cérebro para o lado → para o Olho de Deus". Logo abaixo
   da imagem vem o "Painel vivo" (o cérebro pulsando no centro, os 11
   provedores, o mascote, os 10 agentes do painel lateral e os 4
   quadros inferiores com os dados reais).
4. Pergunte numa sala qualquer pelo gateway e confira que o Desempenho
   passa a mostrar a última resposta com o modelo e os tokens, e que o
   cartão da sala passa a dizer "Respondeu pela internet".
5. Em 390 px (celular), confira que não há rolagem horizontal e que os
   painéis empilham em 1 coluna.
6. Testes automatizados (Chromium headless, gateway mockado, nunca o
   real): `node tests/panel-direto-unit.js` — **47/47**;
   `node tests/panel-direto-e2e.js` — **222/222, zero erros de JS no
   console** (42 do piloto direto + 37 do redesign PV BRIAN + 23 da
   execução real de tarefas + 39 da réplica viva / Nível 2 + 22 da
   imagem com toques: 7 zonas com os comandos reais, cérebro da imagem
   para o Olho de Deus e volta, 390 px + 16 do cérebro girando e do fim
   do "volta ao começo": giro do cérebro, vida na imagem, aba lateral e
   envio sem zerar a rolagem, fechar a sala voltando para o mesmo lugar,
   390 px + 10 do painel maior e do globo dentro do painel: main 1440px,
   palco maior, globo contido no quadro, imagem borda a borda em 390 px
   + 33 dos dois globos no lugar e do Olho de Deus AO VIVO: globo
   dentro da imagem sem sumir com ela, globo dentro do Painel vivo sem
   pular a página, volta nos dois casos, terremotos/ISS/EONET ao vivo
   com fetch simulado, falha de fonte sem inventar nada, 390 px).
7. Teste a execução real: crie uma tarefa em Tarefas (com detalhes, se
   quiser), avance até "Autorizada" e toque em "▶ Executar" — o resultado
   da IA aparece salvo no cartão, com modelo e tokens.

## A imagem voltou como painel principal (15/12/2026, só local, NÃO publicado)

A imagem oficial do PV BRIAN voltou a ser o painel principal da Visão
geral, em largura total logo abaixo do banner — a pedido do dono, que
corrigiu o rumo: no Nível 2 a imagem tinha saído e virado uma réplica
em HTML, e ele não gostou ("a imagem sumiu"). A imagem voltou POR CIMA
de tudo o que já funcionava, não no lugar: as 7 zonas de toque, o
gesto do cérebro para o Olho de Deus, o "Painel vivo" do Nível 2 logo
abaixo da imagem, o portão de acesso, as 30 salas com gateway, o botão
Executar das tarefas, o backup com hash, memórias, histórico e
permissões — tudo continua. Nada foi publicado: o trabalho é só nesta
cópia (`~/workspace/pv-mega-brain-redesign/index.html`); o
`pv-mega-brain-repo/`, o site da loja, o gateway e o Supabase não foram
tocados.

### As 7 zonas de toque sobre a imagem
A imagem é o comando visual; o Painel vivo abaixo é os dados reais.
Cada toque pisca verde na hora e executa o comando real, sem
recarregar, sem zerar a rolagem e sem abrir o teclado:
- **Lista da esquerda (Salas de Agentes) e lista da direita (Total de
  Agentes)** → abrem a aba Salas dos agentes (as 30 salas reais — os
  nomes desenhados na imagem abrem as salas reais, nunca salas falsas).
- **Cérebro (toque simples)** → abre a Sala 01. No desktop o campo de
  pergunta fica em foco; no celular, não (para não abrir o teclado
  sozinho).
- **Desempenho** → rola até o painel real de Desempenho no Painel vivo.
- **Atividades** → abre o Histórico.
- **Recursos** → abre Memória & backup.
- **Controle Rápido** → rola até o painel real de Controle rápido no
  Painel vivo.
Legenda sob a imagem: "Toque na imagem — cada parte abre o comando de
verdade · Arraste o cérebro para o lado → para o Olho de Deus". No
celular a dica do gesto vai só na legenda (sem nada por cima da
imagem); no desktop ela aparece também sobre a imagem ("Arraste o
cérebro para o lado →").

### Por que parecia que a página recarregava (bug diagnosticado)
Não existia nenhum `location.reload()` no arquivo — nada recarregava de
verdade. O que o dono sentia no iPhone era a soma disto, tudo eliminado
nesta versão:
1. `goto()` trocava a seção inteira visível e zerava a rolagem
   (`scrollTo({top:0})`) — a tela mudava de uma vez, igual a um reload.
   Agora NENHUM toque zera a rolagem: as abas da lateral, os botões
   `[data-goto]` e o envio de mensagem dentro de uma sala chamam
   `goto(..., true)`; só resta um `scrollTo({top:0})` no arquivo, no
   ramo do `goto` sem `noScroll` (primeira abertura), que nenhum toque
   chama.
2. A Visão geral tinha DUAS imagens gigantes embutidas (~2 MB): trocar
   de seção forçava o Safari a redecodificar/repintar tudo ao voltar
   (flash branco). A imagem oficial voltou, mas agora é UMA só (webp,
   837 KB) embutida no HTML, e trocar de aba não re-renderiza o painel
   inteiro — só a vista alvo muda.
3. O toque esperava 220 ms antes de agir e piscava 600 ms: parecia
   morto, depois tudo mudava de uma vez. Agora a ação é imediata, sem
   atraso.
4. O toque no cérebro dava `.focus()` no campo de pergunta e o iOS
   abria o teclado e rolava a viewport. Agora o foco só acontece no
   desktop; no toque a sala abre e quem toca no campo é o dono.
5. `scrollIntoView` na página longa deslizava a página para longe da
   imagem. Agora existe UM só `scrollIntoView` no arquivo, só dentro
   de `brianScrollToEl`, usado só para rolar até o painel real
   (Desempenho / Controle rápido) ou até o globo — nunca no caminho de
   trocar de aba.
6. O drawer não travava a rolagem do corpo: a página de baixo continuava
   rolando. Agora `openRoom()` trava (`body.overflow = hidden`) e
   `closeRoom()` destrava; em 390 px o drawer cobre toda a viewport.
7. Abrir uma sala zerava a rolagem no iOS: ao travar o corpo, a página
   pulava para o topo e ficava lá ao fechar — o "volta ao começo" do
   dono. Agora `openRoom()` guarda a rolagem de antes de abrir
   (`roomReturnY`) e `closeRoom()` volta para o mesmo lugar; abrir uma
   sala que já está aberta não apaga a posição guardada.

### O cérebro gira e a imagem tem vida (15/12/2026, pedido do dono: "o cérebro tem que girar")
- **Cérebro do Painel vivo GIRA:** o contorno do cérebro e o anel giram
  360° em 24 s, sem parar, além do pulsar do núcleo e das órbitas que
  já giravam. O núcleo "PV" continua no centro, pulsando, sem virar de
  cabeça para baixo.
- **Vida sobre o cérebro desenhado na imagem:** a foto é parada, então
  dois anéis giram (24 s e 36 s, sentidos opostos) e um brilho verde
  pulsa sobre a área do cérebro da imagem (33–67% em x, 18–62% em y),
  sem cobrir o desenho e sem bloquear os toques (o efeito fica abaixo
  das zonas, com `pointer-events:none`).
- **Sem "volta ao começo":** tocar numa aba, numa zona, num botão ou
  numa sala não zera mais a rolagem; fechar uma sala volta para onde o
  dono estava.

### Painel maior e Olho de Deus dentro do painel (15/12/2026, pedido do dono: "o painel tem que ficar maior" e o globo "dentro do painel, só gira pro lado")
- **Painel maior:** no computador o `main` passou de 1240 px para
  **1440 px** de largura máxima — o herói ocupa mais da largura. No
  celular a Visão geral sai das margens do `main` e a **imagem vai de
  borda a borda** (sem margem lateral, sem borda nas laterais, sem
  rolagem horizontal em 390 px); o **Painel vivo fica mais largo**
  (margem de só 10 px de cada lado) e o **palco central ficou maior**
  (coluna central 1.5fr, cérebro com 520 px, globo com 560 px).
- **Olho de Deus DENTRO do painel, no lugar (correção 15/12/2026,
  pedido do dono: "não tá lá dentro não"):** o globo aparece **no
  lugar onde o arraste aconteceu**, sem sumir com nada e sem pular a
  página — são **dois globos, um por origem**, e nenhum arraste abre
  mais o globo no quadro do topo substituindo a imagem:
  - **Arrastar o cérebro da imagem** → o globo aparece **DENTRO da
    imagem**, por cima do cérebro desenhado (camada sobreposta no
    centro da imagem, ~28–72% em x, ~10–70% em y): a imagem continua
    visível ao redor, o selo "Toque aqui" e a legenda continuam, e a
    legenda vira o resumo ao vivo enquanto o globo está aberto.
  - **Arrastar o cérebro do Painel vivo** → o globo aparece **DENTRO
    do cartão do Painel vivo**, no lugar do cérebro (coluna central):
    a lista de provedores, a lista de agentes e os 4 painéis de baixo
    continuam visíveis ao redor, e **a rolagem não muda nada**.
  - **Voltar** (passe rápido para o lado ou botão "← Voltar") esconde
    o globo e traz o cérebro de volta no mesmo lugar, dentro do
    mesmo cartão.
- O gesto não mudou: só girar para o lado (qualquer lado, ≥ 60 px
  horizontal). O globo continua igual (Terra verde neon com anel
  dourado, Canvas, gira sozinho, arrastar gira) — e agora é **AO VIVO**
  (ver a seção abaixo).

### O gesto cérebro → Olho de Deus (confirmado pelo dono, agora no cérebro da imagem)
- **Toque simples no cérebro da imagem** (sem arrastar): abre a Sala
  01, como antes. No desktop o campo de pergunta fica em foco; no
  celular, não (para não abrir o teclado sozinho).
- **Arrastar o cérebro da imagem para o lado** (qualquer lado, ≥ 60 px
  horizontal, movimento predominantemente horizontal): transição
  animada e o **Olho de Deus aparece DENTRO da imagem**, sobre o
  cérebro desenhado: a imagem continua visível ao redor, o selo
  "Toque aqui" continua, e a legenda vira o resumo ao vivo. Dica
  discreta: "Arraste o cérebro para o lado →" (no desktop, sobre a
  imagem; no celular, na legenda).
- **Arrastar o cérebro do Painel vivo para o lado** (mesmo gesto):
  o Olho de Deus aparece **DENTRO do Painel vivo**, no lugar do
  cérebro — provedores, agentes e os 4 painéis de baixo continuam
  visíveis ao redor e **a página não pula para o topo**.
- **No globo:** arrastar gira ele (o "passeio"); gira devagar sozinho
  quando parado. Um **passe rápido para o lado** (≥ 60 px em menos de
  meio segundo) ou os botões **"← Voltar ao cérebro"** e **"← Voltar"**
  voltam para o cérebro, no mesmo lugar.
- O globo é desenhado em Canvas, autocontido, sem bibliotecas externas.
  **Nada inventado:** sem cidades, sem pontos de venda, sem métricas
  falsas — só os dados ao vivo da seção abaixo, e quando uma fonte
  falha a camada diz "sem dados ao vivo no momento" e some, sem
  inventar marcador.
- Em 390 px a imagem ocupa a largura total, sem rolagem horizontal, e o
  Painel vivo abaixo empilha em 1 coluna; o globo fica dentro do
  cartão em que foi aberto, nos dois casos.

### Olho de Deus AO VIVO (dados reais, 15/12/2026 — pedido do dono, igual ao vídeo do JARVIS do Lucas Victor)
O globo mostra o mundo ao vivo, com dados de verdade buscados pelo
próprio painel direto no navegador — só fontes gratuitas, sem chave,
R$ 0, e funciona no iPhone Safari:
- **Terremotos das últimas 24h:** USGS
  (`earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson`)
  — marcador no lugar certo (latitude/longitude), tamanho e cor pela
  magnitude (< 3 amarelo, 3–4,9 laranja, ≥ 5 vermelho).
- **Estação Espacial (ISS):** `api.wheretheiss.at/v1/satellites/25544`
  — marcador dourado que se move de verdade, atualizado a cada 10 s.
  (O `api.open-notify.org` do pedido original NÃO foi usado: o endereço
  http é bloqueado como conteúdo misto numa página https e o https dele
  não responde — verificado em 15/12/2026. O wheretheiss.at é a mesma
  posição real da ISS, sem chave.)
- **Queimadas, tempestades e vulcões:** NASA EONET
  (`eonet.gsfc.nasa.gov/api/v3/events?status=open&limit=100`) —
  marcador no lugar certo (última posição registrada): queimada laranja,
  tempestade ciano, vulcão vermelho.
- **Voos ao vivo:** o painel tenta PRIMEIRO o desvio no gateway do
  Supabase (`POST .../megabrain-gateway/voos` com `{voos:true}` — no
  servidor não há CORS; o gateway busca o OpenSky com cache de 10 min
  e o adsb.lol de reserva, **sem gastar o teto de 50 perguntas/dia**).
  Se o gateway falhar, cai na cadeia antiga do navegador, atualizada a
  cada 60 s — (1) OpenSky direto (`opensky-network.org/api/states/all`);
  (2) OpenSky via o proxy CORS público gratuito
  `api.allorigins.win/raw?url=...`; (3) `api.adsb.lol/v2/point/{lat}/{lon}/{raio}`
  (6 pontos: Nova York, Londres, São Paulo, Dubai, Tóquio, Sydney, raio
  de 300 milhas) também via allorigins — os resultados se juntam sem
  repetir avião. Testado ao vivo em 15/12/2026: o OpenSky direto funciona
  no servidor mas o navegador bloqueia (CORS só aceita o próprio domínio);
  `airplanes.live` agora exige chave; o allorigins já devolveu 522 e
  "Too many requests" em alguns testes — e ficou fora do ar em
  15/12 ~12:42, por isso o desvio no gateway passou a ser a primeira
  tentativa. Cada voo mostra no globo a posição real, o indicativo
  (callsign), a altitude e a velocidade, e a legenda conta
  "Voos ao vivo: N no mapa (fonte) · total" — com o gateway, a fonte
  aparece como "gateway — OpenSky" ou "gateway — adsb.lol". **Se TODAS
  as fontes falharem, fica o aviso honesto "sem dados ao vivo no
  momento"** — nunca se inventa voo. O painel sonda primeiro com um
  quadradinho barato (1°×1°) e só busca a lista cheia se a sonda passar.
- **Dia e noite de verdade:** a sombra da noite é calculada na hora
  pela posição real do Sol (só matemática — data juliana, longitude
  média, anomalia, obliquidade, ascensão reta, GMST e ângulo horário —
  sem API), atualizada junto com os dados.
- **Atualização automática:** ISS a cada 10 s; terremotos, EONET e
  voos a cada 60 s. Os timers só rodam com o globo aberto e param ao
  voltar ao cérebro. **Selo "AO VIVO"** (ponto vermelho piscando)
  visível com o globo aberto, e **"atualizado às HH:MM:SS"** na legenda.
- **Legenda pequena** explicando cada marcador, com os números reais:
  quantos terremotos nas últimas 24h, a posição da ISS (latitude e
  longitude), quantos eventos EONET abertos, e voos ou o aviso honesto.
- **Se alguma fonte falhar:** aquela camada mostra "sem dados ao vivo
  no momento", os marcadores dela somem, o globo continua girando e
  **nada é inventado**. Quando a fonte volta, os dados voltam sozinhos
  na próxima atualização.

### Como testar no celular
1. Abra esta cópia do `index.html` no Safari do iPhone (é um arquivo
   único; o portão de acesso pede o código criado neste navegador).
2. Toque na imagem: a lista da esquerda ou da direita abre as Salas;
   o cérebro abre a Sala 01 sem abrir o teclado; Desempenho e Controle
   Rápido rolam até o painel real; Atividades abre o Histórico;
   Recursos abre Memória & backup. Cada toque pisca verde na hora.
3. Toque num provedor do Painel vivo (ex.: Gemini) e veja o detalhe
   real; toque em "Perguntar na Sala 01".
4. Toque numa linha da direita do Painel vivo (ex.: Gestor de Tráfego)
   e confira que abre DIRETO a Sala 12.
5. Arraste o cérebro da imagem para o lado: vira o globo — DENTRO da
   imagem, sobre o cérebro desenhado, com a imagem visível ao redor e
   o selo "AO VIVO" em cima. Arraste o globo: ele gira. Passe rápido
   para o lado ou toque em "← Voltar": volta a imagem, no mesmo lugar.
   Depois role até o Painel vivo e arraste o cérebro dele para o lado:
   o globo abre DENTRO do Painel vivo, no lugar do cérebro, com
   provedores e agentes visíveis ao redor — e a página NÃO pula para o
   topo. Volte com o passe rápido ou "← Voltar ao cérebro".
6. Com uma sala aberta, confira que a página de baixo não rola e que só
   a sala aparece em tela cheia; feche e confira que a rolagem volta.
7. Role a página e toque numa aba lateral, em "... e muito mais!",
   "Ver Relatórios" ou "Configurações": a aba muda mas a rolagem NÃO
   volta para o topo. Envie uma mensagem dentro de uma sala: ao fechar,
   a rolagem continua onde estava.
8. Em 390 px, confira que a imagem ocupa a largura total de borda a
   borda, o Painel vivo está mais largo, sem rolagem horizontal.
9. Olhe o cérebro do Painel vivo: ele gira sem parar (além de pulsar).
   Olhe o cérebro da imagem: dois anéis giram e um brilho verde pulsa
   sobre ele. Com o globo aberto, confira o selo "AO VIVO", a legenda
   com os números reais (terremotos das últimas 24h, posição da ISS,
   eventos da NASA) e a hora da última atualização — e espere 10 s para
   ver o marcador da ISS se mover.

### Globo AZUL estilo JARVIS + voz dos agentes (15/12/2026, pedido do dono: "100% da tecnologia da IA" e o globo azul igual ao do JARVIS)
- **O globo virou azul:** oceanos em azul (`#1d5fd6` → `#0a2a63` →
  `#020617`), brilho holográfico azul, continentes em azul mais claro
  (`rgba(191,219,254,.95)`). Os continentes são a costa real da Terra
  (Natural Earth 110m, simplificada para 126 linhas e 870 pontos,
  embutida no arquivo como `BRIAN_LAND` — sem depender de internet
  para desenhar a terra). **O painel continua verde** (a cor da PV e
  do mascote, travada); só o globo e a interface do Olho de Deus são
  azuis. O anel dourado e o selo "PV · OLHO DE DEUS" continuam (a
  identidade PV não muda), e os marcadores ao vivo mantêm as cores de
  dados (terremoto laranja/vermelho, ISS dourada, queimadas vermelhas)
  para não confundir.
- **Voz — os agentes falam:** cada resposta da IA nas salas ganha o
  botão **"🔊 Ouvir"**, que lê a resposta em voz alta em português
  (Web Speech API, `speechSynthesis`, grátis, voz pt-BR do próprio
  aparelho — funciona no Safari do iPhone). Enquanto fala, o botão vira
  **"⏹ Parar"**; tocar de novo para a leitura. O resultado do botão
  **"Executar"** também ganha o botão "Ouvir". **Nada é gravado e
  nenhum áudio sai do aparelho:** a voz é só leitura local do texto que
  já está na tela. Se o navegador não tiver voz, o botão some e aparece
  o aviso honesto "Voz não disponível neste navegador — a resposta só
  aparece escrita." — nunca finge que falou.
- **Interruptor "Voz":** na sala, ao lado do botão de perguntar, o
  interruptor **"🔊 Voz: ler as respostas em voz alta (português)"**
  liga a leitura automática das novas respostas. A escolha fica salva
  neste navegador (`pv-mega-brain:voz:v1`, "on"/"off") e vale para as
  próximas aberturas. Começa desligado.
- **Como testar no celular:** abra uma sala e pergunte; quando a
  resposta chegar, toque em **"🔊 Ouvir"** logo abaixo dela — o iPhone
  lê em português; toque em **"⏹ Parar"** para calar. Ligue o
  interruptor **"Voz"** e pergunte de novo: a resposta é lida sozinha.
  Execute uma tarefa autorizada e toque em "Ouvir" no resultado dela.

### Nível 3 — voos funcionando + tela cheia na horizontal (15/12/2026, pedido do dono: os voos TEM que funcionar; celular deitado mostra o painel inteiro)
- **Voos:** o desvio no gateway (autorizado pelo dono 15/12 ~12:44)
  virou a primeira tentativa — o gateway busca o OpenSky no servidor
  (cache de 10 min, backoff de 60 min após 429) e o adsb.lol de reserva,
  sem gastar o teto de 50 perguntas/dia; se o gateway falhar, o painel
  cai na cadeia antiga do navegador (OpenSky direto → OpenSky via
  allorigins → adsb.lol via allorigins), descrita acima, em "Olho de
  Deus AO VIVO". Testes: gateway 78/78 (10 novos de voos), painel
  unitário 54/54, E2E 264/264, zero erros de JS. **Falta só o deploy do
  gateway novo no Dashboard (colar o código e Deploy, Verify JWT
  DESLIGADO) — sem ele, o painel continua caindo na cadeia antiga.**
- **Tela cheia na horizontal:** quando o celular vira para o lado, o
  painel inteiro aparece na horizontal — menu lateral com as abas em
  coluna + conteúdo lado a lado, imagem e globo grandes, comandos
  maiores, nada cortado (media query de orientação + `100vw`/`100vh`).
  O globo, o cérebro, as zonas de toque e as salas funcionam na
  horizontal também. Virar de volta para o retrato volta ao layout
  normal.
- **Botão "⛶ Tela cheia":** no menu lateral, tenta abrir a tela cheia
  (`requestFullscreen`) onde o navegador deixa (computador/Android).
  **No Safari do iPhone essa API não abre tela cheia para páginas** —
  por isso o layout de paisagem em si já ocupa a tela toda, sem
  depender do botão. Se o botão não conseguir, aparece o aviso honesto:
  "Este navegador não abre tela cheia para páginas — vire o celular
  para o lado que o painel ocupa a tela toda."
- **Como testar no celular:** vire o celular para o lado e confira o
  menu na esquerda, a imagem grande e o Painel vivo em 3 colunas, sem
  rolagem para o lado; arraste o cérebro e confira que o globo azul
  abre na horizontal; toque em "⛶ Tela cheia" e veja o aviso honesto
  no iPhone. Vire de volta e confira que o retrato volta ao normal.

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
- `node tests/panel-direto-unit.js` — **33/33** (16 do piloto + 6 novos
  da execução + 11 do redesign / Nível 2 / imagem: só "Autorizada"
  executa; prompt com título/descrição/agente dentro de
  2.000 caracteres mesmo com descrição gigante; prova com modelo/tokens;
  validação do resultado salvo).
- `node tests/panel-direto-e2e.js` — **163/163, zero erros de JS**
  (23 da execução: tarefa sem botão antes de autorizar;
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
- `node tests/panel-direto-unit.js` — **47/47 passaram** (16 do piloto +
  6 da execução real de tarefas + 11 do redesign / Nível 2 / imagem +
  5 dos dois globos no lugar e do Olho de Deus AO VIVO + 9 de ajustes
  anteriores).
- `node tests/panel-direto-e2e.js` (Chromium headless, gateway mockado,
  nunca o real) — **222/222 passaram, zero erros de JS no console**
  (ver a contagem completa na seção PV BRIAN acima: 42 do piloto +
  37 do redesign + 23 da execução real + 39 da réplica viva / Nível 2
  + 22 da imagem com toques + 16 do cérebro girando e do fim do "volta
  ao começo" + 10 do painel maior e do globo dentro do painel + 33 dos
  dois globos no lugar e do Olho de Deus AO VIVO).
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
