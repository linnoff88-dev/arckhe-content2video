# Content2Video ARCKHÉ

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

Um link entra, um vÃ­deo editÃ¡vel sai. O projeto lÃª uma pÃ¡gina, cria roteiro, storyboard, narraÃ§Ã£o, legendas e motion design no HyperFrames, deixa tudo disponÃ­vel para revisÃ£o e sÃ³ entÃ£o renderiza o MP4.

O padrÃ£o atual Ã© vÃ­deo vertical em portuguÃªs brasileiro, com cerca de 1 minuto e 30% de tolerÃ¢ncia (42â€“78 s), voz fixa `pt-BR-FranciscaNeural` e nota mÃ­nima 8. A lÃ­ngua da pÃ¡gina de origem nÃ£o troca a voz: uma fonte em inglÃªs continua recebendo narraÃ§Ã£o pt-BR, salvo pedido explÃ­cito.

[Abrir o guia visual](https://linnoff88-dev.github.io/ Â· [Plano do projeto](docs/plano_content2video_ARCKHÉ.md)

VersÃ£o atual: `v1.06.00`. O histÃ³rico e as evoluÃ§Ãµes planejadas estÃ£o no [ROADMAP](ROADMAP.md).

## Arquitetura e provedores da versÃ£o atual

A `v1.06.00` nÃ£o usa um serviÃ§o externo de vÃ­deo generativo. O resultado atual Ã© uma composiÃ§Ã£o programÃ¡vel: o agente cria roteiro e cenas, o HyperFrames organiza e anima os elementos, e o FFmpeg entrega o MP4.

| Componente | Responsabilidade atual | Gera clipes por IA? |
|---|---|---|
| Codex via OAuth ou OpenAI API | Pesquisa a fonte, planeja o vÃ­deo e cria ou edita roteiro, HTML, cenas e metadados | NÃ£o |
| HyperFrames | Monta a timeline, anima, valida, abre o editor e renderiza a composiÃ§Ã£o | NÃ£o; renderiza a composiÃ§Ã£o criada |
| Edge TTS | Gera a narraÃ§Ã£o, usando `pt-BR-FranciscaNeural` para saÃ­das em portuguÃªs brasileiro | NÃ£o |
| FFmpeg/FFprobe | Processa Ã¡udio e vÃ­deo, verifica o arquivo e anexa o CTA ao MP4 final | NÃ£o |
| MÃ­dia local | Fornece imagens, vÃ­deos, fontes, Ã­cones e outros arquivos usados pelas cenas | NÃ£o por si sÃ³ |

`AI_PROVIDER=codex` e `AI_PROVIDER=openai` escolhem como o agente de produÃ§Ã£o Ã© executado. Essa configuraÃ§Ã£o nÃ£o escolhe um gerador de clipes e nÃ£o significa que o vÃ­deo seja gerado pelos modelos de vÃ­deo da OpenAI.

NÃ£o estÃ£o integrados nesta versÃ£o provedores de clipes generativos ou avatares, como HeyGen, Veo, Runway, Kling ou Sora. Portanto, nÃ£o existe ainda na interface uma escolha de provedor de vÃ­deo, modelo, duraÃ§Ã£o de clipe ou crÃ©ditos desse tipo de serviÃ§o.

O fluxo atual produz principalmente motion graphics, tipografia animada, diagramas, imagens e mÃ­dia local. Um projeto pode usar um vÃ­deo jÃ¡ disponÃ­vel como mÃ­dia, mas o Content2Video nÃ£o solicita esse clipe a um provedor generativo.

### EvoluÃ§Ã£o prevista

Uma versÃ£o futura poderÃ¡ permitir a escolha por cena entre:

- composiÃ§Ã£o e motion graphic do HyperFrames;
- clipe gerado por IA;
- apresentador ou avatar;
- imagem animada;
- mÃ­dia enviada ou selecionada pelo usuÃ¡rio.

Essa evoluÃ§Ã£o deverÃ¡ registrar em cada cena o provedor, o modelo, a duraÃ§Ã£o, a situaÃ§Ã£o da solicitaÃ§Ã£o, o custo estimado e os crÃ©ditos efetivamente consumidos. A integraÃ§Ã£o tambÃ©m deverÃ¡ manter um caminho de fallback para HyperFrames ou mÃ­dia local quando um provedor falhar ou nÃ£o for selecionado.

## PrÃ©-requisitos

- Node.js 22 ou superior;
- FFmpeg e FFprobe;
- `curl`, usado pela verificaÃ§Ã£o de saÃºde do `start.sh`;
- Codex CLI autenticado com `codex login` (padrÃ£o), ou uma chave da OpenAI configurada no `.env`;
- acesso Ã  internet para ler a URL e obter o HyperFrames na primeira execuÃ§Ã£o.

Confira a instalaÃ§Ã£o:

```bash
node --version
ffmpeg -version
codex --version
codex login status
```

## InstalaÃ§Ã£o

```bash
git clone https://github.com/linnoff88-dev/content2video.git
cd content2video
cp .env.example .env
npm install
```

O `.env` real nunca Ã© versionado. Os padrÃµes documentados ficam em `.env.example`. Por padrÃ£o, `APP_HOST=0.0.0.0` e `PREVIEW_HOST=0.0.0.0` disponibilizam a interface e o editor em todas as interfaces de rede da mÃ¡quina.

## Usar com a interface

Inicie o servidor em segundo plano:

```bash
./start.sh
```

O script cria `.runtime/content2video.pid`, grava a saÃ­da em `.runtime/content2video.log` e evita iniciar uma segunda instÃ¢ncia. Para encerrar o servidor e os editores abertos por ele:

```bash
./stop.sh
```

O `stop.sh` valida se o PID pertence a este projeto antes de enviar `SIGTERM`, espera atÃ© 10 segundos pelo encerramento normal e usa `SIGKILL` somente se o processo nÃ£o responder. Arquivos de execuÃ§Ã£o em `.runtime/` nÃ£o sÃ£o versionados.

Na prÃ³pria mÃ¡quina, abra `http://127.0.0.1:3080`. Em outro computador, celular ou tablet da rede local, use o IP da mÃ¡quina que executa o Content2Video, por exemplo:

```text
http://192.168.2.99:3080
http://192.168.1.172:3080
```

Liste os endereÃ§os disponÃ­veis com `hostname -I`. O endereÃ§o `0.0.0.0` Ã© somente o endereÃ§o de escuta do servidor e nÃ£o deve ser digitado no navegador.

### OperaÃ§Ã£o e diagnÃ³stico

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

`APP_PORT` continua vindo do `.env` (padrÃ£o `3080`). Ã‰ possÃ­vel sobrescrever parÃ¢metros em uma execuÃ§Ã£o especÃ­fica:

```bash
APP_PORT=4080 ./start.sh
```

Para restringir a interface a um endereÃ§o especÃ­fico, defina `APP_HOST` e `PREVIEW_HOST` antes do comando ou altere o `.env`. Os scripts priorizam variÃ¡veis informadas no terminal.

> SeguranÃ§a: a interface nÃ£o possui login. Use-a somente em redes confiÃ¡veis e limite a porta `3080` Ã  LAN no firewall. NÃ£o encaminhe essa porta no roteador e nÃ£o exponha o serviÃ§o diretamente Ã  internet.

TambÃ©m Ã© possÃ­vel executar em primeiro plano, Ãºtil durante desenvolvimento:

```bash
npm start
```

Na interface:

1. Cole o link da pÃ¡gina ou artigo.
2. Se quiser orientar o recorte, preencha **Objetivo do vÃ­deo**. Essa instruÃ§Ã£o complementa o link e define pÃºblico, foco e mensagem sem substituir os fatos da fonte.
3. Escolha **9:16 Vertical** (`1080 Ã— 1920`) ou **16:9 Horizontal** (`1920 Ã— 1080`).
4. No dropdown **Jeito de falar**, escolha **Popular e simples**, **Conversa natural** ou **TÃ©cnico e detalhado**. O padrÃ£o popular usa frases curtas, palavras comuns e explica termos difÃ­ceis com exemplos.
5. No dropdown **Ritmo da fala**, escolha **Calma** (`-10%`), **Natural** (`+0%`) ou **RÃ¡pida** (`+12%`).
6. Mantenha **Adicionar CTA ARCKHÉ AI ao final** marcado ou desmarque para produzir sem o encerramento.
7. Escolha o **Preset visual**. O padrÃ£o **AutomÃ¡tico â€” plano decide** analisa fonte, pÃºblico e formato para formular uma direÃ§Ã£o especÃ­fica; os demais presets aplicam contratos visuais definidos. Use **Editar preset em outra tela** para ajustar paleta, tipografia, composiÃ§Ã£o, movimento e mÃ­dia.
8. Clique em **Criar direÃ§Ã£o visual**. O sistema pesquisa a fonte e prepara somente o briefing, storyboard e uma cena-piloto.
9. No gate visual, confira a imagem. Use **Aprovar visual e produzir**, **Editar preset** ou **Atualizar cena-piloto**. Voz e cenas completas sÃ³ sÃ£o geradas depois da aprovaÃ§Ã£o.
10. Durante a produÃ§Ã£o, a situaÃ§Ã£o mostra a atividade atual e mantÃ©m editor, ediÃ§Ã£o por prompt, cÃ³pia e render bloqueados para evitar abrir ou alterar uma composiÃ§Ã£o incompleta.
11. Quando a produÃ§Ã£o terminar sem MP4, a situaÃ§Ã£o mostra **Aguardando revisÃ£o**: use **Abrir editor** ou **Editar com prompt**.
12. Use **Criar cÃ³pia** quando quiser adaptar uma versÃ£o sem tocar no projeto original.
13. Clique em **Aprovar e renderizar** e baixe o MP4 pelo prÃ³prio card do projeto.
14. Quando a situaÃ§Ã£o mudar para **Pronto para assistir**, o play aparece na capa e abre o MP4 final.

As duas escolhas ficam registradas no `BRIEF.md` e no `meta.json` como `conversation_style`, `speech_pace` e `voice_rate` antes da geraÃ§Ã£o do Ã¡udio. EdiÃ§Ãµes e regeneraÃ§Ãµes preservam o estilo e o ritmo do projeto.

### Fases, retomada e cancelamento

Cada trabalho mostra seu tipo, formato, tempo total, fase atual e quanto tempo foi gasto em cada etapa. A duraÃ§Ã£o da etapa ativa continua contando; as concluÃ­das preservam o tempo final. GeraÃ§Ã£o, cÃ³pia, ediÃ§Ã£o por prompt e renderizaÃ§Ã£o possuem trilhas prÃ³prias. Enquanto o trabalho estiver na fila ou em execuÃ§Ã£o, o botÃ£o **Cancelar** encerra o Codex, HyperFrames, navegador e FFmpeg associados ao processo.

A interface usa a atividade mais recente do gerador para evitar anunciar validaÃ§Ã£o enquanto as cenas ainda estÃ£o sendo construÃ­das. Um trabalho sÃ³ Ã© concluÃ­do quando o `index.html` contÃ©m uma composiÃ§Ã£o montada; o arquivo inicial vazio nÃ£o libera o editor.

O cancelamento preserva os arquivos produzidos atÃ© aquele momento para inspeÃ§Ã£o ou retomada. O histÃ³rico de trabalhos fica em memÃ³ria durante a sessÃ£o atual do servidor; ao reiniciar a aplicaÃ§Ã£o, a lista de jobs Ã© limpa, mas os projetos e arquivos permanecem em `output/content2video/`.

Quando um render falha ou Ã© cancelado, os arquivos vÃ¡lidos ficam como checkpoints em `.runtime/render-staging/`. Durante a mesma sessÃ£o do servidor, a aÃ§Ã£o **Continuar de onde parou** reutiliza esses arquivos e pula validaÃ§Ã£o, renderizaÃ§Ã£o ou CTA que jÃ¡ tenham sido concluÃ­dos. As fases puladas aparecem como **reutilizada** e nÃ£o ganham um novo tempo.

Esse Ã© o comportamento padrÃ£o: continuar aproveita o que jÃ¡ estÃ¡ pronto. Use **Refazer render completo** somente quando quiser descartar o checkpoint daquela tentativa e executar todas as fases novamente. Depois que o MP4 Ã© salvo corretamente em `output/content2video/<projeto>/renders/`, os checkpoints temporÃ¡rios sÃ£o removidos.

### Editar visualmente ou por prompt

- O play aparece na capa somente quando existe um MP4 pronto e reproduz diretamente o vÃ­deo final.
- **Abrir editor** abre o HyperFrames Studio para revisÃ£o e ediÃ§Ã£o direta.
- **Editar com prompt** altera o projeto atual. Escreva o que deseja mudar e, de preferÃªncia, o que deve ser preservado.
- Dentro de **Editar com prompt**, o atalho **Continuar de onde parou** conclui o material incompleto, preserva o que jÃ¡ estÃ¡ correto, corrige a validaÃ§Ã£o e prepara snapshots sem renderizar.
- **Criar cÃ³pia** duplica o projeto, exclui os renders antigos da cÃ³pia e aplica a instruÃ§Ã£o somente na nova pasta. A cÃ³pia recebe um nome como `<projeto>-copia` ou `<projeto>-copia-2`.

Exemplo de instruÃ§Ã£o:

```text
Retire a cena sobre preÃ§os, mantenha a voz e as cores atuais,
troque o CTA final e deixe o ritmo mais direto.
```

EdiÃ§Ãµes e cÃ³pias aceitam a troca de formato e a opÃ§Ã£o de CTA no mesmo painel. O agente atualiza composiÃ§Ã£o, briefing e metadados, mantÃ©m `pt-BR-FranciscaNeural` quando a saÃ­da Ã© brasileira e roda a validaÃ§Ã£o antes de liberar a revisÃ£o.

### Biblioteca de prompts para ediÃ§Ã£o

Copie um bloco para **Objetivo do vÃ­deo** ao criar uma direÃ§Ã£o ou para **Editar com prompt** em um vÃ­deo existente. No objetivo, ele orienta a nova produÃ§Ã£o; na ediÃ§Ã£o, altera o projeto atual.

**Trocar somente a direÃ§Ã£o visual**

```text
Mude somente a direÃ§Ã£o visual. Use uma estÃ©tica editorial premium, com fundo escuro,
tipografia forte, uma ideia dominante por quadro e movimento curto. Preserve fatos,
roteiro, duraÃ§Ã£o, voz e CTA. Evite neon, glassmorphism e cartÃµes em excesso.
```

**Melhorar legibilidade sem redesenhar**

```text
Preserve a identidade visual atual. Melhore contraste, hierarquia e respiro.
Quebre tÃ­tulos por sentido, mantenha-os dentro da Ã¡rea segura e dÃª tempo real de leitura.
NÃ£o altere roteiro, narraÃ§Ã£o, imagens ou duraÃ§Ã£o sem necessidade.
```

**Editorial cientÃ­fico**

```text
Use direÃ§Ã£o editorial cientÃ­fica: diagramas claros, dados com fonte visÃ­vel, paleta sÃ³bria
e tipografia precisa. Explique a relaÃ§Ã£o entre causa e efeito visualmente. Evite imagens
decorativas, jargÃ£o sem explicaÃ§Ã£o e aparÃªncia de apresentaÃ§Ã£o corporativa.
```

**Tecnologia sem neon**

```text
Crie uma estÃ©tica de tecnologia madura, com azul profundo, branco e um Ãºnico acento.
Use interfaces, fluxos e detalhes reais do produto. NÃ£o use neon, grades futuristas,
cÃ³digos aleatÃ³rios, robÃ´s genÃ©ricos ou brilho decorativo.
```

**Dados como protagonista**

```text
Transforme os nÃºmeros principais em uma narrativa visual. Mostre contexto, comparaÃ§Ã£o
e consequÃªncia; uma mÃ©trica por momento. Preserve a precisÃ£o e escreva a fonte no quadro.
Evite grÃ¡ficos 3D, eixos enganosos e contadores sem referÃªncia.
```

**Simplificar o movimento**

```text
Reduza o movimento ao necessÃ¡rio para orientar a atenÃ§Ã£o. Use entradas curtas, repouso
para leitura e transiÃ§Ãµes motivadas pelo conteÃºdo. Preserve layout e identidade.
Retire flutuaÃ§Ã£o contÃ­nua, parallax decorativo e animaÃ§Ãµes simultÃ¢neas.
```

**Fortalecer o gancho inicial**

```text
Reescreva apenas os primeiros 5 segundos para abrir com a consequÃªncia mais concreta
da matÃ©ria. FaÃ§a a imagem provar a frase. Preserve fatos, voz, estilo e restante do vÃ­deo.
NÃ£o use pergunta genÃ©rica nem promessa sensacionalista.
```

**Auditar Ã¡rea segura**

```text
Valide todas as manchetes no inÃ­cio, pico e fim de cada animaÃ§Ã£o depois que as fontes
estiverem carregadas. Em 9:16, mantenha largura mÃ¡xima de 85% e margens laterais de 7,5%.
Quebre por sentido antes de reduzir a fonte. Corrija qualquer pixel fora da Ã¡rea segura.
```

**Adaptar o formato corretamente**

```text
Adapte esta versÃ£o para 9:16. Recomponha cada cena para o novo quadro; nÃ£o apenas recorte
ou escale o layout horizontal. Preserve roteiro, voz, identidade e tempo de leitura.
Reposicione imagens e dados para aproveitar a leitura vertical.
```

**Reutilizar o estilo de outro projeto**

```text
Use como referÃªncia visual o projeto <nome-do-projeto>: paleta, tipografia, densidade,
tratamento de imagem e ritmo de movimento. NÃ£o copie conteÃºdo nem estrutura de cenas.
Preserve o roteiro e a voz deste vÃ­deo e registre a referÃªncia no briefing.
```

### CTA automÃ¡tico

**Adicionar CTA ARCKHÉ AI ao final** vem marcado por padrÃ£o na criaÃ§Ã£o, na ediÃ§Ã£o por prompt e na criaÃ§Ã£o de cÃ³pias. A escolha fica salva como `include_cta` no `meta.json` do projeto e aparece no card como **CTA no final** ou **Sem CTA**.

Ao clicar em **Aprovar e renderizar**, o sistema renderiza a composiÃ§Ã£o editÃ¡vel e, quando a opÃ§Ã£o estÃ¡ ativa, anexa um encerramento de 5,5 segundos adequado ao formato escolhido. O CTA nÃ£o Ã© inserido nas cenas editÃ¡veis: ele Ã© unido somente ao MP4 final. Assim, pode ser ligado ou desligado em uma ediÃ§Ã£o futura sem alterar o conteÃºdo do vÃ­deo.

Os arquivos reutilizados pelo render ficam em:

```text
output/content2video/ARCKHÉ-club-cta/renders/ARCKHÉ-club-cta.mp4
output/content2video/ARCKHÉ-club-cta/renders/ARCKHÉ-club-cta-16x9.mp4
```

Durante o render, a interface mostra separadamente **Renderizando vÃ­deo** e **Adicionando CTA**. Se o CTA estiver desmarcado, essa etapa Ã© ignorada.

O comando `npm run video:render -- <projeto>` tambÃ©m respeita `include_cta`. JÃ¡ o comando direto `npx hyperframes render` produz somente a composiÃ§Ã£o, sem fazer a uniÃ£o automÃ¡tica do CTA.

A interface nÃ£o exige login prÃ³prio. Ela foi feita para uso local ou em rede privada; nÃ£o a exponha diretamente Ã  internet sem adicionar autenticaÃ§Ã£o e HTTPS.

## Usar sem interface, pelo terminal

Veja os comandos disponÃ­veis:

```bash
npm run video -- --help
```

Crie um projeto a partir de uma URL. O Ãºltimo argumento, opcional, define o nome da pasta:

```bash
npm run video:create -- https://www.ARCKHÉ AI/ ARCKHÉ-club-promo
```

O comando cria `output/content2video/ARCKHÉ-club-promo/`, gera o material editÃ¡vel e valida a composiÃ§Ã£o, mas nÃ£o renderiza automaticamente. Depois:

```bash
npm run video:list
npm run video:check -- ARCKHÉ-club-promo
npm run video:preview -- ARCKHÉ-club-promo
npm run video:render -- ARCKHÉ-club-promo
```

O MP4 final fica em:

```text
output/content2video/<nome-do-projeto>/renders/<nome-do-projeto>.mp4
```

TambÃ©m Ã© possÃ­vel executar o HyperFrames diretamente dentro de qualquer vÃ­deo:

```bash
cd output/content2video/ARCKHÉ-club-promo
npx --yes hyperframes@0.8.20 check
npx --yes hyperframes@0.8.20 preview
npx --yes hyperframes@0.8.20 render --quality high --output renders/ARCKHÉ-club-promo.mp4
```

## OAuth da assinatura ou API

O padrÃ£o reutiliza a sessÃ£o OAuth jÃ¡ conectada no Codex CLI:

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

Nunca envie a chave ao Git. O `.gitignore` jÃ¡ exclui `.env` e variantes locais.

Essas duas opÃ§Ãµes controlam o agente que constrÃ³i o projeto. Nenhuma delas ativa geraÃ§Ã£o de clipes de vÃ­deo na `v1.06.00`.

## PadrÃµes configurÃ¡veis

O `.env.example` reÃºne idioma, voz, duraÃ§Ã£o, tolerÃ¢ncia, nota mÃ­nima, formato, resoluÃ§Ã£o, FPS, qualidade, pastas e endereÃ§os da interface. As regras editoriais executÃ¡veis tambÃ©m estÃ£o em `config/production-defaults.json` e `AGENTS.md`.

| ConfiguraÃ§Ã£o | PadrÃ£o |
|---|---|
| Idioma | `pt-BR` |
| Voz | `pt-BR-FranciscaNeural` via Edge TTS |
| DuraÃ§Ã£o | 60 s, faixa aceita de 42 a 78 s |
| Qualidade mÃ­nima | 8 |
| Formato | 9:16, 1080 Ã— 1920, 30 fps |
| Formato alternativo | 16:9, 1920 Ã— 1080, 30 fps |
| Render | MP4 em qualidade alta, apÃ³s aprovaÃ§Ã£o |

## Projetos de exemplo

- `output/content2video/ARCKHÉ-club-promo`: vÃ­deo do ARCKHÉ AI;
- `output/content2video/zuckerberg-anti-dolly-parton`: artigo em inglÃªs narrado com a mesma voz brasileira;
- `output/content2video/mudancas-compostas`: MVP original de aproximadamente 1 minuto.

Para validar um exemplo completo:

```bash
npm run video:check -- mudancas-compostas
ffprobe output/content2video/mudancas-compostas/renders/mudancas-compostas.mp4
```

## Estrutura

```text
app/                         interface e servidor local
config/                      padrÃµes de produÃ§Ã£o
docs/                        plano e relatÃ³rio do MVP
scripts/video.mjs            comandos de terminal
start.sh                     inicia o servidor em segundo plano
stop.sh                      encerra com seguranÃ§a a instÃ¢ncia iniciada
output/content2video/<projeto>/  fontes editÃ¡veis, mÃ­dia, snapshots e renders
.runtime/                    PID e log locais, ignorados pelo Git
.env.example                 configuraÃ§Ã£o segura de referÃªncia
```

## SeguranÃ§a e publicaÃ§Ã£o

- nÃ£o versionar `.env`, tokens, cookies ou credenciais;
- revisar direitos de uso das mÃ­dias capturadas da pÃ¡gina de origem;
- manter a interface restrita Ã  rede confiÃ¡vel enquanto estiver sem login;
- conferir manchetes na Ã¡rea segura e ouvir a narraÃ§Ã£o antes do render final.

## Versionamento

A versÃ£o exibida segue o formato `vMAJOR.RECURSO.CORREÃ‡ÃƒO`:

- `v1.01.00`: novo recurso entregue; incrementa RECURSO e reinicia CORREÃ‡ÃƒO em `00`;
- `v1.01.01`: correÃ§Ã£o de bug sem novo recurso; incrementa somente CORREÃ‡ÃƒO;
- `v2.00.00`: mudanÃ§a maior ou incompatÃ­vel; incrementa MAJOR e reinicia os demais campos.

Os campos RECURSO e CORREÃ‡ÃƒO sÃ£o exibidos com dois dÃ­gitos, mas ficam numericamente compatÃ­veis com o `package.json` (`1.1.1`, por exemplo).

## LicenÃ§a

Uso interno e educacional ARCKHÉ. Verifique os direitos do conteÃºdo-fonte e das mÃ­dias antes de distribuir cada vÃ­deo.

---

Projeto adaptado da comunidade ARCKHÉ TDS - Marca Arckhe