---
name: Content2Video ARCKHÉ
description: Bancada editorial responsiva para transformar links em vÃ­deos e acompanhar a produÃ§Ã£o.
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

# Design System: Content2Video ARCKHÉ

## Overview

**Creative North Star: "A Bancada Editorial"**

Content2Video ARCKHÉ Ã© uma bancada de operaÃ§Ã£o editorial: escura, precisa e silenciosa, com a energia do ciano reservada para decisÃµes, foco e progresso. A interface deve parecer uma ferramenta de produÃ§Ã£o madura â€” superfÃ­cies azul-marinho foscas, divisÃ³rias finas, densidade controlada e hierarquia imediatamente legÃ­vel â€” sem ornamentaÃ§Ã£o que dispute atenÃ§Ã£o com a URL, o estado do trabalho ou o preview do vÃ­deo.

O fluxo visual Ã© intake-first. A entrada ampla reÃºne URL e formato; abaixo dela, o trilho de produÃ§Ã£o explica cada fase e a filmoteca oferece os artefatos acionÃ¡veis no enquadramento real do projeto. Em telas estreitas, essa mesma ordem vira uma pilha contÃ­nua, preservando prioridade, legibilidade e acesso Ã s aÃ§Ãµes.

**Key Characteristics:**

- Azul-marinho profundo e ciano editorial de alta precisÃ£o.
- Anton apenas para a manchete; Hanken Grotesk conduz toda a operaÃ§Ã£o.
- SuperfÃ­cies foscas, divisÃ³rias finas, cantos controlados e profundidade pontual.
- Estados neutro, em curso, cancelado, pronto e erro combinam cor, texto e forma â€” nunca apenas cor.
- Entrada por URL e formato primeiro, produÃ§Ã£o em trilho compacto e filmoteca acionÃ¡vel.

## Colors

A paleta usa o azul-marinho como ambiente de trabalho e o ciano como sinal raro e inequÃ­voco de aÃ§Ã£o, foco ou andamento.

### Primary

- **Ciano de Sinal** (`cyan-signal`): aÃ§Ã£o principal, palavra decisiva da manchete, foco ativo e progresso em curso.
- **Ciano de Leitura** (`cyan-soft`): rÃ³tulos, estados informativos e destaques que precisam ser legÃ­veis sem competir com a aÃ§Ã£o principal.
- **Ciano de Passagem** (`cyan-hover`): resposta clara e breve ao hover da aÃ§Ã£o principal.

### Secondary

- **Verde Pronto** (`ready`): conclusÃ£o e disponibilidade confirmada.
- **Ã‚mbar de AtenÃ§Ã£o** (`warning`): reserva semÃ¢ntica para avisos recuperÃ¡veis; nÃ£o Ã© decoraÃ§Ã£o.
- **Rosa de Erro** (`error`): falha, indisponibilidade e mensagem de correÃ§Ã£o.

### Neutral

- **Tinta Marinho** (`navy-ink`): fundo estrutural da aplicaÃ§Ã£o e contraste escuro dentro de aÃ§Ãµes claras.
- **Mesa Marinho** (`navy-surface`): painÃ©is, campo de entrada composto e recipientes de trabalho.
- **Plano Elevado** (`navy-raised`): nÃ­vel reservado para superfÃ­cies que precisam se separar da mesa.
- **Marinho de Passagem** (`navy-hover`): resposta discreta de linhas e controles ao ponteiro.
- **Divisor TÃ©cnico** (`divider`): separaÃ§Ã£o interna de baixa Ãªnfase.
- **Divisor Ativo** (`divider-bright`): contorno de controles e marcadores neutros.
- **Papel Frio** (`text-primary`): texto principal e aÃ§Ã£o clara sobre o fundo escuro.
- **Azul de Apoio** (`text-muted`): descriÃ§Ã£o, metadado e estado neutro.
- **Trilho de Progresso** (`progress-track`): base escura das barras de andamento e conclusÃ£o.

### Named Rules

**The Signal Rarity Rule.** O ciano forte aparece apenas onde uma aÃ§Ã£o, foco ou progresso precisa vencer a hierarquia.

**The Semantic State Rule.** Neutro, em curso, cancelamento, pronto e erro mantÃªm papÃ©is estÃ¡veis; cada estado repete seu significado em texto ou forma alÃ©m da cor.

## Typography

**Display Font:** Anton (with `sans-serif` fallback)

**Body Font:** Hanken Grotesk (with `system-ui, sans-serif` fallback)

**Character:** Anton dÃ¡ impacto editorial concentrado Ã  promessa de entrada. Hanken Grotesk sustenta leitura operacional, nÃºmeros, metadados e aÃ§Ãµes com uma voz contemporÃ¢nea e funcional.

### Hierarchy

- **Display** (400, escala fluida, 1.04): somente para a manchete de maior impacto; usa linhas curtas, tracking aberto de 0.03em para compensar o desenho condensado da Anton, quebra por sentido e separaÃ§Ã£o Ã³ptica entre blocos de cor.
- **Headline** (650, 20px, 1.2): tÃ­tulos de painÃ©is e seÃ§Ãµes operacionais.
- **Title** (600, 19px, 1.25): nome de projeto dentro da filmoteca, sempre com truncamento seguro quando necessÃ¡rio.
- **Body** (400, 16px, 1.55): descriÃ§Ã£o da proposta e conteÃºdo de leitura contÃ­nua.
- **Label** (650, 13px, 1.2): controles, rÃ³tulos e estados; caixa alta e tracking ampliado ficam restritos a estados compactos de produÃ§Ã£o.
- **Job Title** (600, 14px, 1.2): identificaÃ§Ã£o truncÃ¡vel de um trabalho no trilho de produÃ§Ã£o.
- **Metadata** (400, 12px, 1.45): etapas, contagens, datas, fatos de configuraÃ§Ã£o e detalhes auxiliares.
- **State** (650, 11px, 0.04em): estado compacto em caixa alta, sempre acompanhado pelo contexto da linha.

### Named Rules

**The One Poster Voice Rule.** Anton Ã© uma voz de manchete, nunca uma fonte de interface; Hanken Grotesk assume tudo o que o usuÃ¡rio precisa operar ou comparar.

## Layout

O conteÃºdo ocupa um contÃªiner central de atÃ© 1500px, com respiro lateral fluido entre 20px e 64px. A entrada usa uma grade assimÃ©trica: promessa editorial Ã  esquerda e formulÃ¡rio mais largo Ã  direita. A Ã¡rea de trabalho repete essa relaÃ§Ã£o em escala menor, com um trilho de produÃ§Ã£o compacto e uma filmoteca dominante.

O ritmo nasce de intervalos curtos de 8â€“24px dentro de componentes e saltos maiores, fluidos, entre regiÃµes. DivisÃ³rias mantÃªm listas densas escaneÃ¡veis sem transformar cada item em um cartÃ£o isolado. Em larguras de atÃ© 980px, entrada e workspace viram uma Ãºnica coluna e o trilho deixa de ser sticky. AtÃ© 680px, o formulÃ¡rio empilha campo e aÃ§Ã£o, os pÃ´steres encolhem, as aÃ§Ãµes dos projetos ocupam uma linha prÃ³pria e o painel de comando vira uma coluna; seletores, botÃµes e demais controles preservam alvos de pelo menos 44px.

**The Intake-First Rule.** A URL e sua aÃ§Ã£o permanecem acima do acompanhamento e da biblioteca em qualquer largura.

**The Format-Honest Film Library Rule.** Projetos sÃ£o linhas editoriais com pÃ´ster na proporÃ§Ã£o real â€” 9:16 ou 16:9 â€”, tÃ­tulo, metadados e aÃ§Ãµes; nÃ£o se convertem em uma grade de thumbnails genÃ©rica.

## Elevation & Depth

O sistema combina camadas tonais com poucas sombras estruturais. PainÃ©is permanecem foscos e contidos; a profundidade serve para separar recipientes relevantes do fundo, enquanto divisÃ³rias carregam a maior parte da organizaÃ§Ã£o. Um wash radial de ciano pode ambientar o topo, mas nÃ£o invade superfÃ­cies nem substitui contraste.

### Shadow Vocabulary

- **Sombra de Bancada** (`0 18px 50px rgba(2, 6, 18, 0.36)`): separa o formulÃ¡rio composto e os painÃ©is principais do fundo.
- **Sombra de PÃ´ster** (`0 10px 26px rgba(2, 6, 18, 0.35)`): dÃ¡ espessura mÃ­nima ao preview vertical.
- **Sinal de Estado** (`0 3px 12px` com a cor semÃ¢ntica translÃºcida): reservado a pontos de pronto, erro ou linhas de trabalho em movimento.

### Named Rules

**The Controlled Depth Rule.** ElevaÃ§Ã£o pertence a recipientes, previews e estados ativos; linhas de lista permanecem planas e separadas por divisores.

## Shapes

PainÃ©is e o campo composto usam cantos suavemente arredondados de 14px. BotÃµes auxiliares, pÃ´steres e toasts usam 12px; barras de progresso usam 3px; pontos de estado sÃ£o circulares. O conjunto evita tanto geometria agressivamente quadrada quanto cÃ¡psulas decorativas. Bordas de 1px sÃ£o tÃ©cnicas e discretas, ganhando ciano apenas durante foco ou interaÃ§Ã£o.

**The Fourteen-Pixel Surface Rule.** Recipientes principais compartilham o mesmo raio de 14px para parecerem partes da mesma bancada.

## Components

### Buttons

- **Shape:** controles firmes, com 12px nas aÃ§Ãµes independentes; a aÃ§Ã£o principal herda o recorte do formulÃ¡rio composto de 14px.
- **Primary:** fundo em Ciano de Sinal, texto em Tinta Marinho, altura de 66px e padding horizontal de 22px.
- **Hover / Focus:** hover clareia o ciano; active desloca 1px; foco usa contorno visÃ­vel de 3px em Ciano de Leitura com offset de 3px.
- **Secondary:** transparente, borda Divisor Ativo e altura mÃ­nima de 44px; hover combina borda ciano e wash ciano discreto.
- **Download:** inverte a hierarquia com Papel Frio sobre Tinta Marinho; hover muda para Ciano de Leitura.
- **Cancel:** transparente, texto e borda em Rosa de Erro, altura mÃ­nima de 44px e rÃ³tulo verbal; durante a solicitaÃ§Ã£o, troca para â€œCancelandoâ€ e reduz opacidade sem remover o contexto.

### Cards / Containers

- **Corner Style:** superfÃ­cie contÃ­nua de 14px, com clipping quando contÃ©m listas.
- **Background:** Mesa Marinho; hover de linha usa Marinho de Passagem.
- **Shadow Strategy:** Sombra de Bancada apenas no recipiente, nÃ£o em cada item.
- **Border:** divisÃ³rias internas de 1px em Divisor TÃ©cnico.
- **Internal Padding:** 22â€“24px em cabeÃ§alhos e linhas operacionais.

### Inputs / Fields

- **Style:** o input transparente vive dentro de um recipiente Mesa Marinho com borda Divisor Ativo, 14px de raio e 66px de altura.
- **Focus:** o recipiente inteiro recebe borda Ciano de Sinal e uma expansÃ£o luminosa curta; o input nÃ£o cria uma segunda borda.
- **Error / Disabled:** erro aparece como mensagem textual em Rosa de Erro; a aÃ§Ã£o desabilitada mantÃ©m rÃ³tulo e reduz opacidade.
- **Command Textarea:** o campo de instruÃ§Ã£o usa Tinta Marinho, borda Divisor Ativo, raio de 12px, altura inicial de 104px e redimensionamento vertical; foco troca a borda para Ciano de Sinal.

### Format Selector

O seletor 9:16 / 16:9 Ã© um grupo de rÃ¡dio, nunca um menu ou toggle ambÃ­guo. Cada opÃ§Ã£o combina proporÃ§Ã£o escrita, nome â€œVerticalâ€ ou â€œHorizontalâ€ e um Ã­cone geomÃ©trico correspondente. O estado selecionado usa borda ciano e wash discreto; o foco mantÃ©m contorno visÃ­vel de 3px. Cada alvo tem altura mÃ­nima de 44px e o padrÃ£o de um novo vÃ­deo Ã© 9:16.

### Navigation

A topbar de 66â€“76px usa fundo Tinta Marinho translÃºcido, divisor inferior e marca compacta Ã  esquerda. A marca Ã© acompanhada por um link textual Ciano de Leitura para o ARCKHÉ AI. O estado do sistema fica Ã  direita com ponto semÃ¢ntico e rÃ³tulo explÃ­cito; em mobile, a descriÃ§Ã£o longa vira um rÃ³tulo curto como â€œProntoâ€ ou â€œAtenÃ§Ã£oâ€, preservando significado sem estourar a linha.

### Production Rail

Cada trabalho Ã© uma linha compacta com tÃ­tulo truncado, estado textual em caixa alta, descriÃ§Ã£o da etapa, lista ordenada de fases, tipo e formato do job, barra de progresso de 3px e cancelamento quando disponÃ­vel. Fases concluÃ­das usam marcador verde; a fase atual usa texto claro e marcador ciano. Em andamento usa ciano e movimento; concluÃ­do usa verde; falha usa rosa; cancelando ou cancelado usa Ã¢mbar, sempre com rÃ³tulo textual. O cancelamento preserva a leitura das fases e os arquivos jÃ¡ produzidos. Movimento respeita `prefers-reduced-motion`.

### Inline Project Command

â€œEditar com promptâ€ e â€œCriar cÃ³piaâ€ expandem um painel dentro da prÃ³pria linha do projeto, em Plano Elevado e com divisor superior. O painel explica com honestidade o efeito da aÃ§Ã£o: ediÃ§Ã£o altera o projeto atual; cÃ³pia mantÃ©m o original intacto. Ele reÃºne instruÃ§Ã£o textual, seletor de formato e aÃ§Ãµes â€œFecharâ€ e â€œAplicar ediÃ§Ã£oâ€ ou â€œCriar cÃ³piaâ€. Em mobile, conteÃºdo, formato e aÃ§Ãµes empilham em uma coluna, mantendo alvos de 44px.

### Film Row

Cada projeto combina pÃ´ster proporcional, nome, metadados â€” incluindo 9:16 ou 16:9 â€” e aÃ§Ãµes separadas para editor visual, ediÃ§Ã£o por prompt, cÃ³pia preservando o original, renderizaÃ§Ã£o e download. O pÃ´ster nÃ£o forÃ§a crop vertical: usa 92px de largura em 9:16 e 132px em 16:9 no desktop, respeitando a proporÃ§Ã£o real. O hover tonal cobre a linha inteira. Em mobile, os pÃ´steres passam para 72px e 100px, respectivamente, e as aÃ§Ãµes descem para uma faixa prÃ³pria, preservando alvos de 44px.

## Do's and Don'ts

### Do:

- **Do** preservar a ordem intake, produÃ§Ã£o e filmoteca em desktop e mobile.
- **Do** usar Ciano de Sinal para aÃ§Ã£o, foco e progresso, mantendo-o raro no restante da tela.
- **Do** combinar toda semÃ¢ntica de andamento, cancelamento, pronto ou erro com rÃ³tulo textual, Ã­cone, barra ou outra forma nÃ£o cromÃ¡tica.
- **Do** apresentar pÃ´steres em 9:16 ou 16:9 sem falsificar a proporÃ§Ã£o e manter aÃ§Ãµes inequÃ­vocas como â€œEditarâ€, â€œEditar com promptâ€, â€œCriar cÃ³piaâ€, â€œAprovar e renderizarâ€ e â€œBaixarâ€.
- **Do** afirmar no painel de cÃ³pia que o original permanece intacto e distinguir esse fluxo da ediÃ§Ã£o do projeto atual.
- **Do** respeitar foco visÃ­vel, alvos mÃ­nimos de 44px e preferÃªncia por movimento reduzido.

### Don't:

- **Don't** trocar as superfÃ­cies foscas por vidro brilhante, gradientes decorativos ou cartÃµes flutuantes em excesso.
- **Don't** usar Anton em botÃµes, metadados, estados ou conteÃºdo operacional.
- **Don't** transformar a filmoteca editorial em uma grade genÃ©rica de capas.
- **Don't** recortar ou apresentar um projeto 16:9 como se fosse um pÃ´ster vertical.
- **Don't** esconder fases, estado de cancelamento ou se um comando por prompt altera o projeto atual ou preserva o original.
- **Don't** depender apenas de verde, rosa ou ciano para comunicar estado.
- **Don't** deixar ornamento competir com URL, status, preview ou aÃ§Ã£o principal.
