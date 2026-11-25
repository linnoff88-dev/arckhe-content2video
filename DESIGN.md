---
name: Content2Video ARCKHê
description: Bancada editorial responsiva para transformar links em vêÂ­deos e acompanhar a produêÂ§êÂ£o.
colors:
  navy-ink: "#0b1021"
  navy-surface: "#11182f"
  navy-raised: "#17213d"
  navy-hover: "#1d2948"
  divider: "#2a385a"
  divider-bright: "#3e5279"
  text-primary: "#eef3ff"
  text-muted: "#a9b6d0"
  cyan-signal: "#00d9ff"
  cyan-soft: "#8cecff"
  cyan-hover: "#66e8ff"
  progress-track: "#263451"
  ready: "#27dda1"
  warning: "#ffca6a"
  error: "#ff7f8e"
typography:
  display:
    fontFamily: "Anton, sans-serif"
    fontSize: "clamp(44px, 5.2vw, 82px)"
    fontWeight: 400
    lineHeight: 1.04
    letterSpacing: "0.03em"
  headline:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: "20px"
    fontWeight: 650
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: "19px"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 650
    lineHeight: 1.2
  job-title:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 600
    lineHeight: 1.2
  metadata:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.45
  state:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: "11px"
    fontWeight: 650
    lineHeight: 1.2
    letterSpacing: "0.04em"
rounded:
  line: "3px"
  control: "12px"
  surface: "14px"
  round: "999px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "18px"
  lg: "24px"
  xl: "42px"
components:
  button-primary:
    backgroundColor: "{colors.cyan-signal}"
    textColor: "{colors.navy-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.surface}"
    padding: "0 22px"
    height: "66px"
  button-primary-hover:
    backgroundColor: "{colors.cyan-hover}"
    textColor: "{colors.navy-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.surface}"
    padding: "0 22px"
    height: "66px"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.text-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.control}"
    padding: "0 14px"
    height: "44px"
  button-download:
    backgroundColor: "{colors.text-primary}"
    textColor: "{colors.navy-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.control}"
    padding: "0 14px"
    height: "44px"
  input-url:
    backgroundColor: "transparent"
    textColor: "{colors.text-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.surface}"
    padding: "0 20px"
    height: "66px"
  format-option:
    backgroundColor: "transparent"
    textColor: "{colors.text-muted}"
    typography: "{typography.metadata}"
    rounded: "{rounded.control}"
    padding: "0 11px"
    height: "44px"
  input-command:
    backgroundColor: "{colors.navy-ink}"
    textColor: "{colors.text-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.control}"
    padding: "14px 16px"
  card-panel:
    backgroundColor: "{colors.navy-surface}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.surface}"
    padding: "24px"
  panel-command:
    backgroundColor: "{colors.navy-raised}"
    textColor: "{colors.text-primary}"
    rounded: "{rounded.control}"
    padding: "20px"
---

# Design System: Content2Video ARCKHê

## Overview

**Creative North Star: "A Bancada Editorial"**

Content2Video ARCKHê êÂ© uma bancada de operaêÂ§êÂ£o editorial: escura, precisa e silenciosa, com a energia do ciano reservada para decisêÂµes, foco e progresso. A interface deve parecer uma ferramenta de produêÂ§êÂ£o madura ê¢â¬â superfêÂ­cies azul-marinho foscas, divisêÂ³rias finas, densidade controlada e hierarquia imediatamente legêÂ­vel ê¢â¬â sem ornamentaêÂ§êÂ£o que dispute atenêÂ§êÂ£o com a URL, o estado do trabalho ou o preview do vêÂ­deo.

O fluxo visual êÂ© intake-first. A entrada ampla reêÂºne URL e formato; abaixo dela, o trilho de produêÂ§êÂ£o explica cada fase e a filmoteca oferece os artefatos acionêÂ¡veis no enquadramento real do projeto. Em telas estreitas, essa mesma ordem vira uma pilha contêÂ­nua, preservando prioridade, legibilidade e acesso êÂ s aêÂ§êÂµes.

**Key Characteristics:**

- Azul-marinho profundo e ciano editorial de alta precisêÂ£o.
- Anton apenas para a manchete; Hanken Grotesk conduz toda a operaêÂ§êÂ£o.
- SuperfêÂ­cies foscas, divisêÂ³rias finas, cantos controlados e profundidade pontual.
- Estados neutro, em curso, cancelado, pronto e erro combinam cor, texto e forma ê¢â¬â nunca apenas cor.
- Entrada por URL e formato primeiro, produêÂ§êÂ£o em trilho compacto e filmoteca acionêÂ¡vel.

## Colors

A paleta usa o azul-marinho como ambiente de trabalho e o ciano como sinal raro e inequêÂ­voco de aêÂ§êÂ£o, foco ou andamento.

### Primary

- **Ciano de Sinal** (`cyan-signal`): aêÂ§êÂ£o principal, palavra decisiva da manchete, foco ativo e progresso em curso.
- **Ciano de Leitura** (`cyan-soft`): rêÂ³tulos, estados informativos e destaques que precisam ser legêÂ­veis sem competir com a aêÂ§êÂ£o principal.
- **Ciano de Passagem** (`cyan-hover`): resposta clara e breve ao hover da aêÂ§êÂ£o principal.

### Secondary

- **Verde Pronto** (`ready`): conclusêÂ£o e disponibilidade confirmada.
- **êâmbar de AtenêÂ§êÂ£o** (`warning`): reserva semêÂ¢ntica para avisos recuperêÂ¡veis; nêÂ£o êÂ© decoraêÂ§êÂ£o.
- **Rosa de Erro** (`error`): falha, indisponibilidade e mensagem de correêÂ§êÂ£o.

### Neutral

- **Tinta Marinho** (`navy-ink`): fundo estrutural da aplicaêÂ§êÂ£o e contraste escuro dentro de aêÂ§êÂµes claras.
- **Mesa Marinho** (`navy-surface`): painêÂ©is, campo de entrada composto e recipientes de trabalho.
- **Plano Elevado** (`navy-raised`): nêÂ­vel reservado para superfêÂ­cies que precisam se separar da mesa.
- **Marinho de Passagem** (`navy-hover`): resposta discreta de linhas e controles ao ponteiro.
- **Divisor TêÂ©cnico** (`divider`): separaêÂ§êÂ£o interna de baixa êÂªnfase.
- **Divisor Ativo** (`divider-bright`): contorno de controles e marcadores neutros.
- **Papel Frio** (`text-primary`): texto principal e aêÂ§êÂ£o clara sobre o fundo escuro.
- **Azul de Apoio** (`text-muted`): descriêÂ§êÂ£o, metadado e estado neutro.
- **Trilho de Progresso** (`progress-track`): base escura das barras de andamento e conclusêÂ£o.

### Named Rules

**The Signal Rarity Rule.** O ciano forte aparece apenas onde uma aêÂ§êÂ£o, foco ou progresso precisa vencer a hierarquia.

**The Semantic State Rule.** Neutro, em curso, cancelamento, pronto e erro mantêÂªm papêÂ©is estêÂ¡veis; cada estado repete seu significado em texto ou forma alêÂ©m da cor.

## Typography

**Display Font:** Anton (with `sans-serif` fallback)

**Body Font:** Hanken Grotesk (with `system-ui, sans-serif` fallback)

**Character:** Anton dêÂ¡ impacto editorial concentrado êÂ  promessa de entrada. Hanken Grotesk sustenta leitura operacional, nêÂºmeros, metadados e aêÂ§êÂµes com uma voz contemporêÂ¢nea e funcional.

### Hierarchy

- **Display** (400, escala fluida, 1.04): somente para a manchete de maior impacto; usa linhas curtas, tracking aberto de 0.03em para compensar o desenho condensado da Anton, quebra por sentido e separaêÂ§êÂ£o êÂ³ptica entre blocos de cor.
- **Headline** (650, 20px, 1.2): têÂ­tulos de painêÂ©is e seêÂ§êÂµes operacionais.
- **Title** (600, 19px, 1.25): nome de projeto dentro da filmoteca, sempre com truncamento seguro quando necessêÂ¡rio.
- **Body** (400, 16px, 1.55): descriêÂ§êÂ£o da proposta e conteêÂºdo de leitura contêÂ­nua.
- **Label** (650, 13px, 1.2): controles, rêÂ³tulos e estados; caixa alta e tracking ampliado ficam restritos a estados compactos de produêÂ§êÂ£o.
- **Job Title** (600, 14px, 1.2): identificaêÂ§êÂ£o truncêÂ¡vel de um trabalho no trilho de produêÂ§êÂ£o.
- **Metadata** (400, 12px, 1.45): etapas, contagens, datas, fatos de configuraêÂ§êÂ£o e detalhes auxiliares.
- **State** (650, 11px, 0.04em): estado compacto em caixa alta, sempre acompanhado pelo contexto da linha.

### Named Rules

**The One Poster Voice Rule.** Anton êÂ© uma voz de manchete, nunca uma fonte de interface; Hanken Grotesk assume tudo o que o usuêÂ¡rio precisa operar ou comparar.

## Layout

O conteêÂºdo ocupa um contêÂªiner central de atêÂ© 1500px, com respiro lateral fluido entre 20px e 64px. A entrada usa uma grade assimêÂ©trica: promessa editorial êÂ  esquerda e formulêÂ¡rio mais largo êÂ  direita. A êÂ¡rea de trabalho repete essa relaêÂ§êÂ£o em escala menor, com um trilho de produêÂ§êÂ£o compacto e uma filmoteca dominante.

O ritmo nasce de intervalos curtos de 8ê¢â¬â24px dentro de componentes e saltos maiores, fluidos, entre regiêÂµes. DivisêÂ³rias mantêÂªm listas densas escaneêÂ¡veis sem transformar cada item em um cartêÂ£o isolado. Em larguras de atêÂ© 980px, entrada e workspace viram uma êÂºnica coluna e o trilho deixa de ser sticky. AtêÂ© 680px, o formulêÂ¡rio empilha campo e aêÂ§êÂ£o, os pêÂ´steres encolhem, as aêÂ§êÂµes dos projetos ocupam uma linha prêÂ³pria e o painel de comando vira uma coluna; seletores, botêÂµes e demais controles preservam alvos de pelo menos 44px.

**The Intake-First Rule.** A URL e sua aêÂ§êÂ£o permanecem acima do acompanhamento e da biblioteca em qualquer largura.

**The Format-Honest Film Library Rule.** Projetos sêÂ£o linhas editoriais com pêÂ´ster na proporêÂ§êÂ£o real ê¢â¬â 9:16 ou 16:9 ê¢â¬â, têÂ­tulo, metadados e aêÂ§êÂµes; nêÂ£o se convertem em uma grade de thumbnails genêÂ©rica.

## Elevation & Depth

O sistema combina camadas tonais com poucas sombras estruturais. PainêÂ©is permanecem foscos e contidos; a profundidade serve para separar recipientes relevantes do fundo, enquanto divisêÂ³rias carregam a maior parte da organizaêÂ§êÂ£o. Um wash radial de ciano pode ambientar o topo, mas nêÂ£o invade superfêÂ­cies nem substitui contraste.

### Shadow Vocabulary

- **Sombra de Bancada** (`0 18px 50px rgba(2, 6, 18, 0.36)`): separa o formulêÂ¡rio composto e os painêÂ©is principais do fundo.
- **Sombra de PêÂ´ster** (`0 10px 26px rgba(2, 6, 18, 0.35)`): dêÂ¡ espessura mêÂ­nima ao preview vertical.
- **Sinal de Estado** (`0 3px 12px` com a cor semêÂ¢ntica translêÂºcida): reservado a pontos de pronto, erro ou linhas de trabalho em movimento.

### Named Rules

**The Controlled Depth Rule.** ElevaêÂ§êÂ£o pertence a recipientes, previews e estados ativos; linhas de lista permanecem planas e separadas por divisores.

## Shapes

PainêÂ©is e o campo composto usam cantos suavemente arredondados de 14px. BotêÂµes auxiliares, pêÂ´steres e toasts usam 12px; barras de progresso usam 3px; pontos de estado sêÂ£o circulares. O conjunto evita tanto geometria agressivamente quadrada quanto cêÂ¡psulas decorativas. Bordas de 1px sêÂ£o têÂ©cnicas e discretas, ganhando ciano apenas durante foco ou interaêÂ§êÂ£o.

**The Fourteen-Pixel Surface Rule.** Recipientes principais compartilham o mesmo raio de 14px para parecerem partes da mesma bancada.

## Components

### Buttons

- **Shape:** controles firmes, com 12px nas aêÂ§êÂµes independentes; a aêÂ§êÂ£o principal herda o recorte do formulêÂ¡rio composto de 14px.
- **Primary:** fundo em Ciano de Sinal, texto em Tinta Marinho, altura de 66px e padding horizontal de 22px.
- **Hover / Focus:** hover clareia o ciano; active desloca 1px; foco usa contorno visêÂ­vel de 3px em Ciano de Leitura com offset de 3px.
- **Secondary:** transparente, borda Divisor Ativo e altura mêÂ­nima de 44px; hover combina borda ciano e wash ciano discreto.
- **Download:** inverte a hierarquia com Papel Frio sobre Tinta Marinho; hover muda para Ciano de Leitura.
- **Cancel:** transparente, texto e borda em Rosa de Erro, altura mêÂ­nima de 44px e rêÂ³tulo verbal; durante a solicitaêÂ§êÂ£o, troca para ê¢â¬ÅCancelandoê¢â¬Â e reduz opacidade sem remover o contexto.

### Cards / Containers

- **Corner Style:** superfêÂ­cie contêÂ­nua de 14px, com clipping quando contêÂ©m listas.
- **Background:** Mesa Marinho; hover de linha usa Marinho de Passagem.
- **Shadow Strategy:** Sombra de Bancada apenas no recipiente, nêÂ£o em cada item.
- **Border:** divisêÂ³rias internas de 1px em Divisor TêÂ©cnico.
- **Internal Padding:** 22ê¢â¬â24px em cabeêÂ§alhos e linhas operacionais.

### Inputs / Fields

- **Style:** o input transparente vive dentro de um recipiente Mesa Marinho com borda Divisor Ativo, 14px de raio e 66px de altura.
- **Focus:** o recipiente inteiro recebe borda Ciano de Sinal e uma expansêÂ£o luminosa curta; o input nêÂ£o cria uma segunda borda.
- **Error / Disabled:** erro aparece como mensagem textual em Rosa de Erro; a aêÂ§êÂ£o desabilitada mantêÂ©m rêÂ³tulo e reduz opacidade.
- **Command Textarea:** o campo de instruêÂ§êÂ£o usa Tinta Marinho, borda Divisor Ativo, raio de 12px, altura inicial de 104px e redimensionamento vertical; foco troca a borda para Ciano de Sinal.

### Format Selector

O seletor 9:16 / 16:9 êÂ© um grupo de rêÂ¡dio, nunca um menu ou toggle ambêÂ­guo. Cada opêÂ§êÂ£o combina proporêÂ§êÂ£o escrita, nome ê¢â¬ÅVerticalê¢â¬Â ou ê¢â¬ÅHorizontalê¢â¬Â e um êÂ­cone geomêÂ©trico correspondente. O estado selecionado usa borda ciano e wash discreto; o foco mantêÂ©m contorno visêÂ­vel de 3px. Cada alvo tem altura mêÂ­nima de 44px e o padrêÂ£o de um novo vêÂ­deo êÂ© 9:16.

### Navigation

A topbar de 66ê¢â¬â76px usa fundo Tinta Marinho translêÂºcido, divisor inferior e marca compacta êÂ  esquerda. A marca êÂ© acompanhada por um link textual Ciano de Leitura para o ARCKHê AI. O estado do sistema fica êÂ  direita com ponto semêÂ¢ntico e rêÂ³tulo explêÂ­cito; em mobile, a descriêÂ§êÂ£o longa vira um rêÂ³tulo curto como ê¢â¬ÅProntoê¢â¬Â ou ê¢â¬ÅAtenêÂ§êÂ£oê¢â¬Â, preservando significado sem estourar a linha.

### Production Rail

Cada trabalho êÂ© uma linha compacta com têÂ­tulo truncado, estado textual em caixa alta, descriêÂ§êÂ£o da etapa, lista ordenada de fases, tipo e formato do job, barra de progresso de 3px e cancelamento quando disponêÂ­vel. Fases concluêÂ­das usam marcador verde; a fase atual usa texto claro e marcador ciano. Em andamento usa ciano e movimento; concluêÂ­do usa verde; falha usa rosa; cancelando ou cancelado usa êÂ¢mbar, sempre com rêÂ³tulo textual. O cancelamento preserva a leitura das fases e os arquivos jêÂ¡ produzidos. Movimento respeita `prefers-reduced-motion`.

### Inline Project Command

ê¢â¬ÅEditar com promptê¢â¬Â e ê¢â¬ÅCriar cêÂ³piaê¢â¬Â expandem um painel dentro da prêÂ³pria linha do projeto, em Plano Elevado e com divisor superior. O painel explica com honestidade o efeito da aêÂ§êÂ£o: ediêÂ§êÂ£o altera o projeto atual; cêÂ³pia mantêÂ©m o original intacto. Ele reêÂºne instruêÂ§êÂ£o textual, seletor de formato e aêÂ§êÂµes ê¢â¬ÅFecharê¢â¬Â e ê¢â¬ÅAplicar ediêÂ§êÂ£oê¢â¬Â ou ê¢â¬ÅCriar cêÂ³piaê¢â¬Â. Em mobile, conteêÂºdo, formato e aêÂ§êÂµes empilham em uma coluna, mantendo alvos de 44px.

### Film Row

Cada projeto combina pêÂ´ster proporcional, nome, metadados ê¢â¬â incluindo 9:16 ou 16:9 ê¢â¬â e aêÂ§êÂµes separadas para editor visual, ediêÂ§êÂ£o por prompt, cêÂ³pia preservando o original, renderizaêÂ§êÂ£o e download. O pêÂ´ster nêÂ£o forêÂ§a crop vertical: usa 92px de largura em 9:16 e 132px em 16:9 no desktop, respeitando a proporêÂ§êÂ£o real. O hover tonal cobre a linha inteira. Em mobile, os pêÂ´steres passam para 72px e 100px, respectivamente, e as aêÂ§êÂµes descem para uma faixa prêÂ³pria, preservando alvos de 44px.

## Do's and Don'ts

### Do:

- **Do** preservar a ordem intake, produêÂ§êÂ£o e filmoteca em desktop e mobile.
- **Do** usar Ciano de Sinal para aêÂ§êÂ£o, foco e progresso, mantendo-o raro no restante da tela.
- **Do** combinar toda semêÂ¢ntica de andamento, cancelamento, pronto ou erro com rêÂ³tulo textual, êÂ­cone, barra ou outra forma nêÂ£o cromêÂ¡tica.
- **Do** apresentar pêÂ´steres em 9:16 ou 16:9 sem falsificar a proporêÂ§êÂ£o e manter aêÂ§êÂµes inequêÂ­vocas como ê¢â¬ÅEditarê¢â¬Â, ê¢â¬ÅEditar com promptê¢â¬Â, ê¢â¬ÅCriar cêÂ³piaê¢â¬Â, ê¢â¬ÅAprovar e renderizarê¢â¬Â e ê¢â¬ÅBaixarê¢â¬Â.
- **Do** afirmar no painel de cêÂ³pia que o original permanece intacto e distinguir esse fluxo da ediêÂ§êÂ£o do projeto atual.
- **Do** respeitar foco visêÂ­vel, alvos mêÂ­nimos de 44px e preferêÂªncia por movimento reduzido.

### Don't:

- **Don't** trocar as superfêÂ­cies foscas por vidro brilhante, gradientes decorativos ou cartêÂµes flutuantes em excesso.
- **Don't** usar Anton em botêÂµes, metadados, estados ou conteêÂºdo operacional.
- **Don't** transformar a filmoteca editorial em uma grade genêÂ©rica de capas.
- **Don't** recortar ou apresentar um projeto 16:9 como se fosse um pêÂ´ster vertical.
- **Don't** esconder fases, estado de cancelamento ou se um comando por prompt altera o projeto atual ou preserva o original.
- **Don't** depender apenas de verde, rosa ou ciano para comunicar estado.
- **Don't** deixar ornamento competir com URL, status, preview ou aêÂ§êÂ£o principal.
