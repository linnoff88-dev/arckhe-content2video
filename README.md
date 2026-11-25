# Content2Video ARCKHê

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

Um link entra, um vêÂ­deo editêÂ¡vel sai. O projeto lêÂª uma pêÂ¡gina, cria roteiro, storyboard, narraêÂ§êÂ£o, legendas e motion design no HyperFrames, deixa tudo disponêÂ­vel para revisêÂ£o e sêÂ³ entêÂ£o renderiza o MP4.

O padrêÂ£o atual êÂ© vêÂ­deo vertical em portuguêÂªs brasileiro, com cerca de 1 minuto e 30% de tolerêÂ¢ncia (42ê¢â¬â78 s), voz fixa `pt-BR-FranciscaNeural` e nota mêÂ­nima 8. A lêÂ­ngua da pêÂ¡gina de origem nêÂ£o troca a voz: uma fonte em inglêÂªs continua recebendo narraêÂ§êÂ£o pt-BR, salvo pedido explêÂ­cito.

[Abrir o guia visual](https://linnoff88-dev.github.io/ êÂ· [Plano do projeto](docs/plano_content2video_ARCKHê.md)

VersêÂ£o atual: `v1.06.00`. O histêÂ³rico e as evoluêÂ§êÂµes planejadas estêÂ£o no [ROADMAP](ROADMAP.md).

## Arquitetura e provedores da versêÂ£o atual

A `v1.06.00` nêÂ£o usa um serviêÂ§o externo de vêÂ­deo generativo. O resultado atual êÂ© uma composiêÂ§êÂ£o programêÂ¡vel: o agente cria roteiro e cenas, o HyperFrames organiza e anima os elementos, e o FFmpeg entrega o MP4.

| Componente | Responsabilidade atual | Gera clipes por IA? |
|---|---|---|
| Codex via OAuth ou OpenAI API | Pesquisa a fonte, planeja o vêÂ­deo e cria ou edita roteiro, HTML, cenas e metadados | NêÂ£o |
| HyperFrames | Monta a timeline, anima, valida, abre o editor e renderiza a composiêÂ§êÂ£o | NêÂ£o; renderiza a composiêÂ§êÂ£o criada |
| Edge TTS | Gera a narraêÂ§êÂ£o, usando `pt-BR-FranciscaNeural` para saêÂ­das em portuguêÂªs brasileiro | NêÂ£o |
| FFmpeg/FFprobe | Processa êÂ¡udio e vêÂ­deo, verifica o arquivo e anexa o CTA ao MP4 final | NêÂ£o |
| MêÂ­dia local | Fornece imagens, vêÂ­deos, fontes, êÂ­cones e outros arquivos usados pelas cenas | NêÂ£o por si sêÂ³ |

`AI_PROVIDER=codex` e `AI_PROVIDER=openai` escolhem como o agente de produêÂ§êÂ£o êÂ© executado. Essa configuraêÂ§êÂ£o nêÂ£o escolhe um gerador de clipes e nêÂ£o significa que o vêÂ­deo seja gerado pelos modelos de vêÂ­deo da OpenAI.

NêÂ£o estêÂ£o integrados nesta versêÂ£o provedores de clipes generativos ou avatares, como HeyGen, Veo, Runway, Kling ou Sora. Portanto, nêÂ£o existe ainda na interface uma escolha de provedor de vêÂ­deo, modelo, duraêÂ§êÂ£o de clipe ou crêÂ©ditos desse tipo de serviêÂ§o.

O fluxo atual produz principalmente motion graphics, tipografia animada, diagramas, imagens e mêÂ­dia local. Um projeto pode usar um vêÂ­deo jêÂ¡ disponêÂ­vel como mêÂ­dia, mas o Content2Video nêÂ£o solicita esse clipe a um provedor generativo.

### EvoluêÂ§êÂ£o prevista

Uma versêÂ£o futura poderêÂ¡ permitir a escolha por cena entre:

- composiêÂ§êÂ£o e motion graphic do HyperFrames;
- clipe gerado por IA;
- apresentador ou avatar;
- imagem animada;
- mêÂ­dia enviada ou selecionada pelo usuêÂ¡rio.

Essa evoluêÂ§êÂ£o deverêÂ¡ registrar em cada cena o provedor, o modelo, a duraêÂ§êÂ£o, a situaêÂ§êÂ£o da solicitaêÂ§êÂ£o, o custo estimado e os crêÂ©ditos efetivamente consumidos. A integraêÂ§êÂ£o tambêÂ©m deverêÂ¡ manter um caminho de fallback para HyperFrames ou mêÂ­dia local quando um provedor falhar ou nêÂ£o for selecionado.

## PrêÂ©-requisitos

- Node.js 22 ou superior;
- FFmpeg e FFprobe;
- `curl`, usado pela verificaêÂ§êÂ£o de saêÂºde do `start.sh`;
- Codex CLI autenticado com `codex login` (padrêÂ£o), ou uma chave da OpenAI configurada no `.env`;
- acesso êÂ  internet para ler a URL e obter o HyperFrames na primeira execuêÂ§êÂ£o.

Confira a instalaêÂ§êÂ£o:

```bash
node --version
ffmpeg -version
codex --version
codex login status
```

## InstalaêÂ§êÂ£o

```bash
git clone https://github.com/linnoff88-dev/content2video.git
cd content2video
cp .env.example .env
npm install
```

O `.env` real nunca êÂ© versionado. Os padrêÂµes documentados ficam em `.env.example`. Por padrêÂ£o, `APP_HOST=0.0.0.0` e `PREVIEW_HOST=0.0.0.0` disponibilizam a interface e o editor em todas as interfaces de rede da mêÂ¡quina.

## Usar com a interface

Inicie o servidor em segundo plano:

```bash
./start.sh
```

O script cria `.runtime/content2video.pid`, grava a saêÂ­da em `.runtime/content2video.log` e evita iniciar uma segunda instêÂ¢ncia. Para encerrar o servidor e os editores abertos por ele:

```bash
./stop.sh
```

O `stop.sh` valida se o PID pertence a este projeto antes de enviar `SIGTERM`, espera atêÂ© 10 segundos pelo encerramento normal e usa `SIGKILL` somente se o processo nêÂ£o responder. Arquivos de execuêÂ§êÂ£o em `.runtime/` nêÂ£o sêÂ£o versionados.

Na prêÂ³pria mêÂ¡quina, abra `http://127.0.0.1:3080`. Em outro computador, celular ou tablet da rede local, use o IP da mêÂ¡quina que executa o Content2Video, por exemplo:

```text
http://192.168.2.99:3080
http://192.168.1.172:3080
```

Liste os endereêÂ§os disponêÂ­veis com `hostname -I`. O endereêÂ§o `0.0.0.0` êÂ© somente o endereêÂ§o de escuta do servidor e nêÂ£o deve ser digitado no navegador.

### OperaêÂ§êÂ£o e diagnêÂ³stico

```bash
# iniciar
./start.sh

# consultar o processo
cat .runtime/content2video.pid

# acompanhar o log
tail -f .runtime/content2video.log

# encerrar
./stop.sh
```

`APP_PORT` continua vindo do `.env` (padrêÂ£o `3080`). êâ° possêÂ­vel sobrescrever parêÂ¢metros em uma execuêÂ§êÂ£o especêÂ­fica:

```bash
APP_PORT=4080 ./start.sh
```

Para restringir a interface a um endereêÂ§o especêÂ­fico, defina `APP_HOST` e `PREVIEW_HOST` antes do comando ou altere o `.env`. Os scripts priorizam variêÂ¡veis informadas no terminal.

> SeguranêÂ§a: a interface nêÂ£o possui login. Use-a somente em redes confiêÂ¡veis e limite a porta `3080` êÂ  LAN no firewall. NêÂ£o encaminhe essa porta no roteador e nêÂ£o exponha o serviêÂ§o diretamente êÂ  internet.

TambêÂ©m êÂ© possêÂ­vel executar em primeiro plano, êÂºtil durante desenvolvimento:

```bash
npm start
```

Na interface:

1. Cole o link da pêÂ¡gina ou artigo.
2. Se quiser orientar o recorte, preencha **Objetivo do vêÂ­deo**. Essa instruêÂ§êÂ£o complementa o link e define pêÂºblico, foco e mensagem sem substituir os fatos da fonte.
3. Escolha **9:16 Vertical** (`1080 êâ 1920`) ou **16:9 Horizontal** (`1920 êâ 1080`).
4. No dropdown **Jeito de falar**, escolha **Popular e simples**, **Conversa natural** ou **TêÂ©cnico e detalhado**. O padrêÂ£o popular usa frases curtas, palavras comuns e explica termos difêÂ­ceis com exemplos.
5. No dropdown **Ritmo da fala**, escolha **Calma** (`-10%`), **Natural** (`+0%`) ou **RêÂ¡pida** (`+12%`).
6. Mantenha **Adicionar CTA ARCKHê AI ao final** marcado ou desmarque para produzir sem o encerramento.
7. Escolha o **Preset visual**. O padrêÂ£o **AutomêÂ¡tico ê¢â¬â plano decide** analisa fonte, pêÂºblico e formato para formular uma direêÂ§êÂ£o especêÂ­fica; os demais presets aplicam contratos visuais definidos. Use **Editar preset em outra tela** para ajustar paleta, tipografia, composiêÂ§êÂ£o, movimento e mêÂ­dia.
8. Clique em **Criar direêÂ§êÂ£o visual**. O sistema pesquisa a fonte e prepara somente o briefing, storyboard e uma cena-piloto.
9. No gate visual, confira a imagem. Use **Aprovar visual e produzir**, **Editar preset** ou **Atualizar cena-piloto**. Voz e cenas completas sêÂ³ sêÂ£o geradas depois da aprovaêÂ§êÂ£o.
10. Durante a produêÂ§êÂ£o, a situaêÂ§êÂ£o mostra a atividade atual e mantêÂ©m editor, ediêÂ§êÂ£o por prompt, cêÂ³pia e render bloqueados para evitar abrir ou alterar uma composiêÂ§êÂ£o incompleta.
11. Quando a produêÂ§êÂ£o terminar sem MP4, a situaêÂ§êÂ£o mostra **Aguardando revisêÂ£o**: use **Abrir editor** ou **Editar com prompt**.
12. Use **Criar cêÂ³pia** quando quiser adaptar uma versêÂ£o sem tocar no projeto original.
13. Clique em **Aprovar e renderizar** e baixe o MP4 pelo prêÂ³prio card do projeto.
14. Quando a situaêÂ§êÂ£o mudar para **Pronto para assistir**, o play aparece na capa e abre o MP4 final.

As duas escolhas ficam registradas no `BRIEF.md` e no `meta.json` como `conversation_style`, `speech_pace` e `voice_rate` antes da geraêÂ§êÂ£o do êÂ¡udio. EdiêÂ§êÂµes e regeneraêÂ§êÂµes preservam o estilo e o ritmo do projeto.

### Fases, retomada e cancelamento

Cada trabalho mostra seu tipo, formato, tempo total, fase atual e quanto tempo foi gasto em cada etapa. A duraêÂ§êÂ£o da etapa ativa continua contando; as concluêÂ­das preservam o tempo final. GeraêÂ§êÂ£o, cêÂ³pia, ediêÂ§êÂ£o por prompt e renderizaêÂ§êÂ£o possuem trilhas prêÂ³prias. Enquanto o trabalho estiver na fila ou em execuêÂ§êÂ£o, o botêÂ£o **Cancelar** encerra o Codex, HyperFrames, navegador e FFmpeg associados ao processo.

A interface usa a atividade mais recente do gerador para evitar anunciar validaêÂ§êÂ£o enquanto as cenas ainda estêÂ£o sendo construêÂ­das. Um trabalho sêÂ³ êÂ© concluêÂ­do quando o `index.html` contêÂ©m uma composiêÂ§êÂ£o montada; o arquivo inicial vazio nêÂ£o libera o editor.

O cancelamento preserva os arquivos produzidos atêÂ© aquele momento para inspeêÂ§êÂ£o ou retomada. O histêÂ³rico de trabalhos fica em memêÂ³ria durante a sessêÂ£o atual do servidor; ao reiniciar a aplicaêÂ§êÂ£o, a lista de jobs êÂ© limpa, mas os projetos e arquivos permanecem em `output/content2video/`.

Quando um render falha ou êÂ© cancelado, os arquivos vêÂ¡lidos ficam como checkpoints em `.runtime/render-staging/`. Durante a mesma sessêÂ£o do servidor, a aêÂ§êÂ£o **Continuar de onde parou** reutiliza esses arquivos e pula validaêÂ§êÂ£o, renderizaêÂ§êÂ£o ou CTA que jêÂ¡ tenham sido concluêÂ­dos. As fases puladas aparecem como **reutilizada** e nêÂ£o ganham um novo tempo.

Esse êÂ© o comportamento padrêÂ£o: continuar aproveita o que jêÂ¡ estêÂ¡ pronto. Use **Refazer render completo** somente quando quiser descartar o checkpoint daquela tentativa e executar todas as fases novamente. Depois que o MP4 êÂ© salvo corretamente em `output/content2video/<projeto>/renders/`, os checkpoints temporêÂ¡rios sêÂ£o removidos.

### Editar visualmente ou por prompt

- O play aparece na capa somente quando existe um MP4 pronto e reproduz diretamente o vêÂ­deo final.
- **Abrir editor** abre o HyperFrames Studio para revisêÂ£o e ediêÂ§êÂ£o direta.
- **Editar com prompt** altera o projeto atual. Escreva o que deseja mudar e, de preferêÂªncia, o que deve ser preservado.
- Dentro de **Editar com prompt**, o atalho **Continuar de onde parou** conclui o material incompleto, preserva o que jêÂ¡ estêÂ¡ correto, corrige a validaêÂ§êÂ£o e prepara snapshots sem renderizar.
- **Criar cêÂ³pia** duplica o projeto, exclui os renders antigos da cêÂ³pia e aplica a instruêÂ§êÂ£o somente na nova pasta. A cêÂ³pia recebe um nome como `<projeto>-copia` ou `<projeto>-copia-2`.

Exemplo de instruêÂ§êÂ£o:

```text
Retire a cena sobre preêÂ§os, mantenha a voz e as cores atuais,
troque o CTA final e deixe o ritmo mais direto.
```

EdiêÂ§êÂµes e cêÂ³pias aceitam a troca de formato e a opêÂ§êÂ£o de CTA no mesmo painel. O agente atualiza composiêÂ§êÂ£o, briefing e metadados, mantêÂ©m `pt-BR-FranciscaNeural` quando a saêÂ­da êÂ© brasileira e roda a validaêÂ§êÂ£o antes de liberar a revisêÂ£o.

### Biblioteca de prompts para ediêÂ§êÂ£o

Copie um bloco para **Objetivo do vêÂ­deo** ao criar uma direêÂ§êÂ£o ou para **Editar com prompt** em um vêÂ­deo existente. No objetivo, ele orienta a nova produêÂ§êÂ£o; na ediêÂ§êÂ£o, altera o projeto atual.

**Trocar somente a direêÂ§êÂ£o visual**

```text
Mude somente a direêÂ§êÂ£o visual. Use uma estêÂ©tica editorial premium, com fundo escuro,
tipografia forte, uma ideia dominante por quadro e movimento curto. Preserve fatos,
roteiro, duraêÂ§êÂ£o, voz e CTA. Evite neon, glassmorphism e cartêÂµes em excesso.
```

**Melhorar legibilidade sem redesenhar**

```text
Preserve a identidade visual atual. Melhore contraste, hierarquia e respiro.
Quebre têÂ­tulos por sentido, mantenha-os dentro da êÂ¡rea segura e dêÂª tempo real de leitura.
NêÂ£o altere roteiro, narraêÂ§êÂ£o, imagens ou duraêÂ§êÂ£o sem necessidade.
```

**Editorial cientêÂ­fico**

```text
Use direêÂ§êÂ£o editorial cientêÂ­fica: diagramas claros, dados com fonte visêÂ­vel, paleta sêÂ³bria
e tipografia precisa. Explique a relaêÂ§êÂ£o entre causa e efeito visualmente. Evite imagens
decorativas, jargêÂ£o sem explicaêÂ§êÂ£o e aparêÂªncia de apresentaêÂ§êÂ£o corporativa.
```

**Tecnologia sem neon**

```text
Crie uma estêÂ©tica de tecnologia madura, com azul profundo, branco e um êÂºnico acento.
Use interfaces, fluxos e detalhes reais do produto. NêÂ£o use neon, grades futuristas,
cêÂ³digos aleatêÂ³rios, robêÂ´s genêÂ©ricos ou brilho decorativo.
```

**Dados como protagonista**

```text
Transforme os nêÂºmeros principais em uma narrativa visual. Mostre contexto, comparaêÂ§êÂ£o
e consequêÂªncia; uma mêÂ©trica por momento. Preserve a precisêÂ£o e escreva a fonte no quadro.
Evite grêÂ¡ficos 3D, eixos enganosos e contadores sem referêÂªncia.
```

**Simplificar o movimento**

```text
Reduza o movimento ao necessêÂ¡rio para orientar a atenêÂ§êÂ£o. Use entradas curtas, repouso
para leitura e transiêÂ§êÂµes motivadas pelo conteêÂºdo. Preserve layout e identidade.
Retire flutuaêÂ§êÂ£o contêÂ­nua, parallax decorativo e animaêÂ§êÂµes simultêÂ¢neas.
```

**Fortalecer o gancho inicial**

```text
Reescreva apenas os primeiros 5 segundos para abrir com a consequêÂªncia mais concreta
da matêÂ©ria. FaêÂ§a a imagem provar a frase. Preserve fatos, voz, estilo e restante do vêÂ­deo.
NêÂ£o use pergunta genêÂ©rica nem promessa sensacionalista.
```

**Auditar êÂ¡rea segura**

```text
Valide todas as manchetes no inêÂ­cio, pico e fim de cada animaêÂ§êÂ£o depois que as fontes
estiverem carregadas. Em 9:16, mantenha largura mêÂ¡xima de 85% e margens laterais de 7,5%.
Quebre por sentido antes de reduzir a fonte. Corrija qualquer pixel fora da êÂ¡rea segura.
```

**Adaptar o formato corretamente**

```text
Adapte esta versêÂ£o para 9:16. Recomponha cada cena para o novo quadro; nêÂ£o apenas recorte
ou escale o layout horizontal. Preserve roteiro, voz, identidade e tempo de leitura.
Reposicione imagens e dados para aproveitar a leitura vertical.
```

**Reutilizar o estilo de outro projeto**

```text
Use como referêÂªncia visual o projeto <nome-do-projeto>: paleta, tipografia, densidade,
tratamento de imagem e ritmo de movimento. NêÂ£o copie conteêÂºdo nem estrutura de cenas.
Preserve o roteiro e a voz deste vêÂ­deo e registre a referêÂªncia no briefing.
```

### CTA automêÂ¡tico

**Adicionar CTA ARCKHê AI ao final** vem marcado por padrêÂ£o na criaêÂ§êÂ£o, na ediêÂ§êÂ£o por prompt e na criaêÂ§êÂ£o de cêÂ³pias. A escolha fica salva como `include_cta` no `meta.json` do projeto e aparece no card como **CTA no final** ou **Sem CTA**.

Ao clicar em **Aprovar e renderizar**, o sistema renderiza a composiêÂ§êÂ£o editêÂ¡vel e, quando a opêÂ§êÂ£o estêÂ¡ ativa, anexa um encerramento de 5,5 segundos adequado ao formato escolhido. O CTA nêÂ£o êÂ© inserido nas cenas editêÂ¡veis: ele êÂ© unido somente ao MP4 final. Assim, pode ser ligado ou desligado em uma ediêÂ§êÂ£o futura sem alterar o conteêÂºdo do vêÂ­deo.

Os arquivos reutilizados pelo render ficam em:

```text
output/content2video/ARCKHê-club-cta/renders/ARCKHê-club-cta.mp4
output/content2video/ARCKHê-club-cta/renders/ARCKHê-club-cta-16x9.mp4
```

Durante o render, a interface mostra separadamente **Renderizando vêÂ­deo** e **Adicionando CTA**. Se o CTA estiver desmarcado, essa etapa êÂ© ignorada.

O comando `npm run video:render -- <projeto>` tambêÂ©m respeita `include_cta`. JêÂ¡ o comando direto `npx hyperframes render` produz somente a composiêÂ§êÂ£o, sem fazer a uniêÂ£o automêÂ¡tica do CTA.

A interface nêÂ£o exige login prêÂ³prio. Ela foi feita para uso local ou em rede privada; nêÂ£o a exponha diretamente êÂ  internet sem adicionar autenticaêÂ§êÂ£o e HTTPS.

## Usar sem interface, pelo terminal

Veja os comandos disponêÂ­veis:

```bash
npm run video -- --help
```

Crie um projeto a partir de uma URL. O êÂºltimo argumento, opcional, define o nome da pasta:

```bash
npm run video:create -- https://www.ARCKHê AI/ ARCKHê-club-promo
```

O comando cria `output/content2video/ARCKHê-club-promo/`, gera o material editêÂ¡vel e valida a composiêÂ§êÂ£o, mas nêÂ£o renderiza automaticamente. Depois:

```bash
npm run video:list
npm run video:check -- ARCKHê-club-promo
npm run video:preview -- ARCKHê-club-promo
npm run video:render -- ARCKHê-club-promo
```

O MP4 final fica em:

```text
output/content2video/<nome-do-projeto>/renders/<nome-do-projeto>.mp4
```

TambêÂ©m êÂ© possêÂ­vel executar o HyperFrames diretamente dentro de qualquer vêÂ­deo:

```bash
cd output/content2video/ARCKHê-club-promo
npx --yes hyperframes@0.8.20 check
npx --yes hyperframes@0.8.20 preview
npx --yes hyperframes@0.8.20 render --quality high --output renders/ARCKHê-club-promo.mp4
```

## OAuth da assinatura ou API

O padrêÂ£o reutiliza a sessêÂ£o OAuth jêÂ¡ conectada no Codex CLI:

```dotenv
AI_PROVIDER=codex
```

Autentique uma vez no computador:

```bash
codex login
```

Para usar a OpenAI API, altere somente o `.env` local:

```dotenv
# AI_PROVIDER=codex
AI_PROVIDER=openai
OPENAI_API_KEY=sk-...
# OPENAI_MODEL=
```

Nunca envie a chave ao Git. O `.gitignore` jêÂ¡ exclui `.env` e variantes locais.

Essas duas opêÂ§êÂµes controlam o agente que constrêÂ³i o projeto. Nenhuma delas ativa geraêÂ§êÂ£o de clipes de vêÂ­deo na `v1.06.00`.

## PadrêÂµes configurêÂ¡veis

O `.env.example` reêÂºne idioma, voz, duraêÂ§êÂ£o, tolerêÂ¢ncia, nota mêÂ­nima, formato, resoluêÂ§êÂ£o, FPS, qualidade, pastas e endereêÂ§os da interface. As regras editoriais executêÂ¡veis tambêÂ©m estêÂ£o em `config/production-defaults.json` e `AGENTS.md`.

| ConfiguraêÂ§êÂ£o | PadrêÂ£o |
|---|---|
| Idioma | `pt-BR` |
| Voz | `pt-BR-FranciscaNeural` via Edge TTS |
| DuraêÂ§êÂ£o | 60 s, faixa aceita de 42 a 78 s |
| Qualidade mêÂ­nima | 8 |
| Formato | 9:16, 1080 êâ 1920, 30 fps |
| Formato alternativo | 16:9, 1920 êâ 1080, 30 fps |
| Render | MP4 em qualidade alta, apêÂ³s aprovaêÂ§êÂ£o |

## Projetos de exemplo

- `output/content2video/ARCKHê-club-promo`: vêÂ­deo do ARCKHê AI;
- `output/content2video/zuckerberg-anti-dolly-parton`: artigo em inglêÂªs narrado com a mesma voz brasileira;
- `output/content2video/mudancas-compostas`: MVP original de aproximadamente 1 minuto.

Para validar um exemplo completo:

```bash
npm run video:check -- mudancas-compostas
ffprobe output/content2video/mudancas-compostas/renders/mudancas-compostas.mp4
```

## Estrutura

```text
app/                         interface e servidor local
config/                      padrêÂµes de produêÂ§êÂ£o
docs/                        plano e relatêÂ³rio do MVP
scripts/video.mjs            comandos de terminal
start.sh                     inicia o servidor em segundo plano
stop.sh                      encerra com seguranêÂ§a a instêÂ¢ncia iniciada
output/content2video/<projeto>/  fontes editêÂ¡veis, mêÂ­dia, snapshots e renders
.runtime/                    PID e log locais, ignorados pelo Git
.env.example                 configuraêÂ§êÂ£o segura de referêÂªncia
```

## SeguranêÂ§a e publicaêÂ§êÂ£o

- nêÂ£o versionar `.env`, tokens, cookies ou credenciais;
- revisar direitos de uso das mêÂ­dias capturadas da pêÂ¡gina de origem;
- manter a interface restrita êÂ  rede confiêÂ¡vel enquanto estiver sem login;
- conferir manchetes na êÂ¡rea segura e ouvir a narraêÂ§êÂ£o antes do render final.

## Versionamento

A versêÂ£o exibida segue o formato `vMAJOR.RECURSO.CORREêâ¡êÆO`:

- `v1.01.00`: novo recurso entregue; incrementa RECURSO e reinicia CORREêâ¡êÆO em `00`;
- `v1.01.01`: correêÂ§êÂ£o de bug sem novo recurso; incrementa somente CORREêâ¡êÆO;
- `v2.00.00`: mudanêÂ§a maior ou incompatêÂ­vel; incrementa MAJOR e reinicia os demais campos.

Os campos RECURSO e CORREêâ¡êÆO sêÂ£o exibidos com dois dêÂ­gitos, mas ficam numericamente compatêÂ­veis com o `package.json` (`1.1.1`, por exemplo).

## LicenêÂ§a

Uso interno e educacional ARCKHê. Verifique os direitos do conteêÂºdo-fonte e das mêÂ­dias antes de distribuir cada vêÂ­deo.

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe