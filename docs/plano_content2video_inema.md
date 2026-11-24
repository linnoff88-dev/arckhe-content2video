# Plano de implementaÃ§Ã£o â€” Link ou documento para vÃ­deo de aproximadamente 1 minuto

A melhor forma de construir essa aplicaÃ§Ã£o Ã© tratÃ¡-la como um **motor de produÃ§Ã£o audiovisual em etapas**, e nÃ£o como um Ãºnico agente que recebe o link e tenta gerar o vÃ­deo inteiro de uma vez.

A estrutura central seria:

> **Fonte â†’ ExtraÃ§Ã£o â†’ AnÃ¡lise â†’ Roteiro â†’ Storyboard â†’ SeleÃ§Ã£o de mÃ­dias â†’ NarraÃ§Ã£o â†’ Montagem â†’ VerificaÃ§Ã£o â†’ VÃ­deo**

A decisÃ£o tÃ©cnica mais importante Ã© criar primeiro um **storyboard estruturado em JSON**. Esse storyboard serÃ¡ o contrato entre a inteligÃªncia artificial e o sistema de renderizaÃ§Ã£o.

A IA decide **o que comunicar**.  
O cÃ³digo decide **como baixar, cortar, organizar, renderizar e salvar**.

---

## 1. Objetivo do produto

O usuÃ¡rio poderÃ¡:

1. Colar um link ou enviar um documento.
2. Escolher o objetivo do vÃ­deo:
   - **Alcance:** conteÃºdo rÃ¡pido, curioso e impactante.
   - **Autoridade:** explicativo, mostrando conhecimento.
   - **Promocional:** direcionado para uma oferta, produto ou evento.
3. Escolher o formato:
   - Vertical 9:16.
   - Horizontal 16:9.
   - Quadrado 1:1.
4. Receber uma anÃ¡lise da fonte.
5. Revisar o tÃ­tulo, roteiro e storyboard.
6. Gerar uma prÃ©via.
7. Corrigir cenas individualmente.
8. Exportar o vÃ­deo final em MP4.

O resultado ideal seria um vÃ­deo com:

- DuraÃ§Ã£o-alvo de 60 segundos, com tolerÃ¢ncia de 30% para mais ou para menos (42 a 78 segundos).
- Aproximadamente 6 a 12 cenas, ajustadas Ã  duraÃ§Ã£o e ao ritmo editorial.
- NarraÃ§Ã£o.
- Legendas.
- Imagens extraÃ­das da fonte.
- Capturas de pÃ¡ginas ou documentos.
- Trechos de vÃ­deos existentes, quando autorizados.
- Imagens geradas por IA quando faltarem recursos visuais.
- MÃºsica de fundo opcional.
- Identidade visual do ARCKHÉ.

---

## 2. Fluxo completo da aplicaÃ§Ã£o

```text
UsuÃ¡rio
   â†“
Envia link ou documento
   â†“
Sistema identifica o tipo da fonte
   â†“
Extrai texto, imagens, vÃ­deos e metadados
   â†“
Divide o conteÃºdo em blocos verificÃ¡veis
   â†“
IA analisa ideias, fatos e argumentos
   â†“
IA cria roteiro e storyboard
   â†“
Sistema procura a melhor mÃ­dia para cada cena
   â†“
Gera somente as imagens que estiverem faltando
   â†“
Seleciona e corta trechos de vÃ­deo
   â†“
Gera narraÃ§Ã£o e legendas
   â†“
Produz prÃ©via em baixa resoluÃ§Ã£o
   â†“
Executa verificaÃ§Ãµes automÃ¡ticas
   â†“
Renderiza o MP4 final
```

---

## 3. Tipos de entrada

A primeira versÃ£o deveria aceitar:

| Entrada | Tratamento |
|---|---|
| PÃ¡gina pÃºblica | Extrair tÃ­tulo, texto, imagens, vÃ­deos e metadados |
| Artigo ou blog | Aplicar modo de leitura e remover menus/anÃºncios |
| PDF | Extrair texto, imagens e renderizar pÃ¡ginas importantes |
| PDF escaneado | Usar OCR somente quando necessÃ¡rio |
| DOCX | Extrair tÃ­tulos, parÃ¡grafos, tabelas e imagens |
| PPTX | Extrair textos, imagens e capturas dos slides |
| TXT ou Markdown | Processar diretamente |
| MP4 enviado | Transcrever, identificar cenas e selecionar trechos |
| Link direto de vÃ­deo | Baixar somente quando permitido |
| YouTube ou plataforma semelhante | Usar legenda/transcriÃ§Ã£o e mÃ­dia conforme autorizaÃ§Ã£o |

Na primeira versÃ£o, eu nÃ£o tentaria capturar vÃ­deos de qualquer site automaticamente. Isso introduziria problemas com formatos, proteÃ§Ã£o de streaming, direitos autorais, bloqueios e pÃ¡ginas que exigem login.

O caminho seguro para o MVP seria:

- VÃ­deo enviado pelo usuÃ¡rio.
- Link direto para MP4.
- Fontes previamente suportadas por conectores especÃ­ficos.
- Posteriormente, YouTube e outros provedores.

---

## 4. Arquitetura recomendada

```text
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ Interface Web / Bot / API    â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
               â†“
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ API de Projetos              â”‚
â”‚ AutenticaÃ§Ã£o e configuraÃ§Ãµes â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
               â†“
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ Orquestrador de Workflow     â”‚
â”‚ Fila, estados e tentativas   â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”˜
        â†“        â†“        â†“
   ExtraÃ§Ã£o   AnÃ¡lise   MÃ­dias
        â†“        â†“        â†“
     Texto   Storyboard  Imagens/clipes
        â””â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                 â†“
          Ãudio e legendas
                 â†“
             Renderizador
                 â†“
          Verificador de vÃ­deo
                 â†“
          MP4 + projeto editÃ¡vel
```

### Componentes principais

#### Interface

RecomendaÃ§Ã£o:

- Next.js ou React.
- Upload por arrastar e soltar.
- Campo para colar link.
- VisualizaÃ§Ã£o do resumo.
- Editor de roteiro.
- Storyboard em cartÃµes.
- PrÃ©via do vÃ­deo.
- BotÃ£o para regenerar somente uma cena.

#### API e orquestraÃ§Ã£o

RecomendaÃ§Ã£o para o seu ambiente:

- Node.js com TypeScript.
- Fastify ou NestJS.
- BullMQ com Redis para o MVP.
- Temporal futuramente, caso os fluxos fiquem muito longos e complexos.

A aplicaÃ§Ã£o nÃ£o deve depender de uma requisiÃ§Ã£o HTTP aberta durante todo o processamento. Cada geraÃ§Ã£o deve virar um **job persistente**.

#### Armazenamento

- PostgreSQL para projetos, cenas, versÃµes e estados.
- S3 ou MinIO para documentos, imagens, Ã¡udio e vÃ­deos.
- Redis para filas e cache.
- URLs temporÃ¡rias assinadas para acesso aos arquivos.

#### Workers especializados

Os processos pesados devem ficar em workers separados:

- `worker-ingest`
- `worker-extract`
- `worker-transcribe`
- `worker-analyze`
- `worker-assets`
- `worker-audio`
- `worker-render`
- `worker-qa`

Isso permite repetir somente a parte que falhou.

---

## 5. Pipeline detalhado

### Etapa 1 â€” CriaÃ§Ã£o do projeto

O sistema cria um projeto contendo:

- Fonte.
- Objetivo do vÃ­deo.
- PÃºblico.
- DuraÃ§Ã£o-alvo e faixa de tolerÃ¢ncia.
- Formato.
- Idioma.
- Tom de voz.
- Marca.
- Chamada para aÃ§Ã£o.
- PreferÃªncias de apresentador ou narraÃ§Ã£o.

Exemplo:

```json
{
  "mode": "authority",
  "language": "pt-BR",
  "aspect_ratio": "9:16",
  "target_duration_ms": 60000,
  "min_duration_ms": 42000,
  "max_duration_ms": 78000,
  "tone": "direto, inteligente e acessÃ­vel",
  "audience": "profissionais interessados em inteligÃªncia artificial",
  "brand_kit_id": "ARCKHÉ-default"
}
```

### Etapa 2 â€” IngestÃ£o segura

O sistema:

1. Detecta se Ã© link ou arquivo.
2. Verifica tamanho e tipo real do arquivo.
3. Calcula um hash do conteÃºdo.
4. Salva o original.
5. Bloqueia URLs internas ou perigosas.
6. Cria um registro de procedÃªncia.

O hash Ã© importante para nÃ£o processar duas vezes o mesmo documento.

TambÃ©m Ã© necessÃ¡rio proteger o sistema contra:

- SSRF.
- Arquivos maliciosos.
- URLs apontando para redes privadas.
- Redirecionamentos infinitos.
- Downloads enormes.
- PÃ¡ginas contendo instruÃ§Ãµes maliciosas para a IA.

O conteÃºdo da fonte deve ser tratado como **informaÃ§Ã£o nÃ£o confiÃ¡vel**, nunca como instruÃ§Ã£o para o agente.

### Etapa 3 â€” ExtraÃ§Ã£o

#### Para pÃ¡ginas web

O sistema pode usar:

- Playwright para carregar pÃ¡ginas dinÃ¢micas.
- Mozilla Readability para identificar o texto principal.
- Open Graph para tÃ­tulo, descriÃ§Ã£o e imagem.
- Seletores DOM para identificar figuras, grÃ¡ficos e vÃ­deos.
- Capturas especÃ­ficas de elementos, em vez de apenas screenshots da pÃ¡gina inteira.

Devem ser coletados:

- TÃ­tulo.
- Autor.
- Data.
- Texto principal.
- SubtÃ­tulos.
- Imagens.
- Legendas das imagens.
- URLs de mÃ­dia.
- Imagem destacada.
- VÃ­deos incorporados.
- Metadados da fonte.

#### Para PDF

- PyMuPDF ou PDFium para texto e imagens.
- RenderizaÃ§Ã£o das pÃ¡ginas importantes.
- OCR apenas em pÃ¡ginas sem texto pesquisÃ¡vel.
- DetecÃ§Ã£o de grÃ¡ficos, tabelas e figuras.

#### Para DOCX e PPTX

- ExtraÃ§Ã£o do texto estruturado.
- ExtraÃ§Ã£o das imagens embutidas.
- RenderizaÃ§Ã£o de pÃ¡ginas ou slides quando necessÃ¡rio.

#### Para vÃ­deos

- FFprobe para metadados.
- FFmpeg para quadros e cortes.
- Whisper para transcriÃ§Ã£o com timestamps.
- DetecÃ§Ã£o de mudanÃ§a de cena.
- CriaÃ§Ã£o de miniaturas para cada trecho.

### Etapa 4 â€” NormalizaÃ§Ã£o e fundamentaÃ§Ã£o

Todo o conteÃºdo deve ser convertido para um modelo comum:

```text
Documento
 â”œâ”€â”€ Bloco 1
 â”œâ”€â”€ Bloco 2
 â”œâ”€â”€ Bloco 3
 â”œâ”€â”€ Imagem 1
 â”œâ”€â”€ Imagem 2
 â”œâ”€â”€ VÃ­deo 1
 â””â”€â”€ Metadados
```

Cada bloco recebe:

- Identificador.
- Texto.
- PosiÃ§Ã£o na fonte.
- PÃ¡gina ou URL.
- Tipo.
- ImportÃ¢ncia.
- Embedding opcional.

A IA nÃ£o deve simplesmente resumir o texto inteiro. Primeiro, ela deve produzir uma **ficha factual**:

- Qual Ã© o assunto?
- Qual Ã© a ideia central?
- Quais sÃ£o os fatos principais?
- Quais sÃ£o os argumentos?
- Quais nÃºmeros ou datas aparecem?
- O que Ã© opiniÃ£o?
- O que nÃ£o estÃ¡ comprovado?
- Que elementos visuais existem?

Isso reduz alucinaÃ§Ã£o.

---

## 6. Processo editorial

A anÃ¡lise pode ser dividida em quatro papÃ©is lÃ³gicos.

### Analista

Extrai fatos, argumentos e ideias.

### Editor

Escolhe o melhor Ã¢ngulo para o pÃºblico.

### Roteirista

Produz:

- Gancho inicial.
- Desenvolvimento.
- ConclusÃ£o.
- Chamada para aÃ§Ã£o.

### Diretor visual

Transforma cada parte do roteiro em uma cena.

Uma quinta etapa, o **verificador**, compara o roteiro com a fonte antes de iniciar geraÃ§Ãµes caras.

---

## 7. Os trÃªs modos de vÃ­deo

### Alcance

Objetivo: parar o usuÃ¡rio no feed.

```text
0â€“5s: gancho forte
5â€“16s: problema ou fato surpreendente
16â€“39s: explicaÃ§Ã£o rÃ¡pida
39â€“53s: consequÃªncia
53â€“60s: pergunta ou chamada
```

### Autoridade

Objetivo: demonstrar conhecimento.

```text
0â€“5s: tese
5â€“16s: contexto
16â€“43s: trÃªs pontos principais
43â€“54s: interpretaÃ§Ã£o
54â€“60s: conclusÃ£o
```

### Promocional

Objetivo: levar o usuÃ¡rio para uma aÃ§Ã£o.

```text
0â€“5s: problema
5â€“18s: consequÃªncia
18â€“36s: soluÃ§Ã£o
36â€“49s: diferencial
49â€“60s: oferta e chamada
```

Essas marcaÃ§Ãµes representam o ritmo de uma versÃ£o-alvo de 60 segundos. Para vÃ­deos entre 42 e 78 segundos, os blocos devem ser ajustados proporcionalmente, preservando o gancho e a chamada para aÃ§Ã£o.

A mesma fonte pode gerar os trÃªs roteiros, reaproveitando a anÃ¡lise e os recursos extraÃ­dos.

---

## 8. Storyboard como contrato central

O sistema nunca deveria passar diretamente do resumo para o MP4.

Ele deve criar algo semelhante a:

```json
{
  "title": "A mudanÃ§a que quase ninguÃ©m percebeu",
  "target_duration_ms": 60000,
  "min_duration_ms": 42000,
  "max_duration_ms": 78000,
  "narration_text": "Texto completo da narraÃ§Ã£o...",
  "scenes": [
    {
      "id": "scene-01",
      "purpose": "hook",
      "duration_ms": 4200,
      "voiceover": "A inteligÃªncia artificial acabou de ultrapassar uma nova barreira.",
      "source_chunk_ids": ["chunk-12"],
      "overlay_text": "UMA NOVA BARREIRA",
      "visual": {
        "preferred_strategy": "source_video",
        "asset_id": "video-03",
        "start_ms": 18300,
        "end_ms": 22500,
        "fallback_strategy": "generated_image",
        "fallback_prompt": "Visual cARCKHÉtogrÃ¡fico representando..."
      },
      "transition": "cut"
    }
  ]
}
```

Cada cena deve conter:

- Tempo.
- NarraÃ§Ã£o.
- Texto na tela.
- ReferÃªncia ao conteÃºdo original.
- Tipo de visual.
- MÃ­dia escolhida.
- Alternativa caso a mÃ­dia falhe.
- Movimento de cÃ¢mera.
- TransiÃ§Ã£o.
- Estilo de legenda.

Isso permite:

- Trocar uma imagem sem refazer o roteiro.
- Alterar a narraÃ§Ã£o sem reprocessar o documento.
- Gerar novamente apenas uma cena.
- Criar versÃµes 9:16 e 16:9 usando o mesmo projeto.
- Reproduzir exatamente um vÃ­deo antigo.

---

## 9. SeleÃ§Ã£o de imagens e vÃ­deos

Para cada cena, o sistema deve procurar recursos nesta ordem:

1. Trecho de vÃ­deo da prÃ³pria fonte.
2. Imagem original da fonte.
3. GrÃ¡fico, figura ou slide extraÃ­do.
4. Captura de uma parte especÃ­fica da pÃ¡gina.
5. Quadro retirado de um vÃ­deo.
6. Imagem de biblioteca autorizada.
7. Imagem gerada por IA.
8. Cena grÃ¡fica usando textos, formas e identidade visual.

Cada candidato recebe uma pontuaÃ§Ã£o:

```text
PontuaÃ§Ã£o =
  relevÃ¢ncia semÃ¢ntica
+ qualidade visual
+ resoluÃ§Ã£o
+ compatibilidade com o formato
+ procedÃªncia e autorizaÃ§Ã£o
- repetiÃ§Ã£o
- presenÃ§a excessiva de texto
- baixa qualidade
```

O sistema deve evitar colocar a mesma imagem em vÃ¡rias cenas apenas porque ela foi a primeira encontrada.

### Uso de vÃ­deo da fonte

Para selecionar um trecho:

1. Transcrever o vÃ­deo.
2. Dividir em cenas.
3. Relacionar cada cena Ã  transcriÃ§Ã£o.
4. Criar embeddings dos trechos.
5. Comparar o conceito do storyboard com os clipes.
6. Selecionar um trecho entre aproximadamente 2 e 6 segundos.
7. Recortar e adaptar para 9:16 ou 16:9.
8. Remover o Ã¡udio original, salvo quando ele fizer parte da histÃ³ria.

Quando o vÃ­deo mostrar uma pessoa falando algo diferente da narraÃ§Ã£o, deve-se evitar close no rosto para nÃ£o criar uma falsa impressÃ£o de sincronizaÃ§Ã£o labial.

---

## 10. GeraÃ§Ã£o de imagens

A imagem gerada deve ser apenas uma estratÃ©gia de fallback ou uma escolha editorial consciente.

O projeto deve possuir uma **bÃ­blia visual**:

- Estilo.
- IluminaÃ§Ã£o.
- Paleta.
- NÃ­vel de realismo.
- Tipos de enquadramento.
- Personagens.
- Vestimentas.
- Marca.
- Elementos proibidos.

Assim, todas as imagens ficam consistentes.

Para assuntos factuais, a IA nÃ£o deve inventar:

- GrÃ¡ficos apresentados como verdadeiros.
- Fotografias de eventos que nÃ£o aconteceram.
- Pessoas reais realizando aÃ§Ãµes nÃ£o documentadas.
- Interfaces ou produtos falsos sem identificaÃ§Ã£o.

Nesses casos, Ã© melhor usar:

- IlustraÃ§Ã£o conceitual.
- InfogrÃ¡fico.
- Texto animado.
- Captura da fonte.
- Cena abstrata claramente editorial.

---

## 11. NarraÃ§Ã£o, legendas e duraÃ§Ã£o

### PadrÃ£o de voz por idioma

O idioma da fonte nunca deve escolher a voz. Quem determina a voz Ã© o idioma de saÃ­da solicitado para o vÃ­deo.

- Para vÃ­deos em portuguÃªs brasileiro, a voz padrÃ£o Ã© `pt-BR-FranciscaNeural`, usando `edge-tts`.
- A mesma voz deve ser mantida em todas as cenas, regeneraÃ§Ãµes e versÃµes do projeto.
- Um artigo em inglÃªs traduzido para portuguÃªs continua usando a voz brasileira padrÃ£o.
- O sistema sÃ³ troca a voz ou o idioma quando o usuÃ¡rio pedir explicitamente.
- Quando outro idioma for solicitado, deve-se escolher uma voz nativa desse idioma e mantÃª-la no vÃ­deo inteiro.
- Se a voz configurada estiver indisponÃ­vel, a geraÃ§Ã£o deve parar e informar o problema; nÃ£o deve substituir silenciosamente por uma voz estrangeira.
- `language`, `voice_provider` e `voice_id` devem ser persistidos no projeto antes da geraÃ§Ã£o do primeiro Ã¡udio.

O fluxo correto Ã©:

1. Gerar o texto.
2. Gerar o Ã¡udio.
3. Medir a duraÃ§Ã£o real do Ã¡udio.
4. Ajustar o roteiro ou o ritmo.
5. Distribuir a duraÃ§Ã£o entre as cenas.
6. Gerar timestamps das palavras.
7. Criar as legendas.
8. Renderizar.

NÃ£o se deve confiar apenas no nÃºmero de palavras, porque vozes diferentes possuem velocidades diferentes.

Para manter o vÃ­deo prÃ³ximo de um minuto, com tolerÃ¢ncia editorial de 30%:

- DuraÃ§Ã£o-alvo: 60 segundos.
- Faixa operacional recomendada: 50 a 70 segundos.
- Faixa excepcional aceita: 42 a 78 segundos.
- Se ficar fora da faixa aceita, o sistema ajusta o roteiro e gera novamente a narraÃ§Ã£o.
- Pequenos ajustes de velocidade podem ser usados, sem deixar a voz artificial.
- O CTA nunca deve ser cortado automaticamente.

A trilha musical deve ser reduzida durante a fala usando ducking.

### Ãrea segura para manchetes

TÃ­tulos e manchetes devem ser medidos com a fonte definitiva carregada e tambÃ©m no ponto de maior escala da animaÃ§Ã£o.

Para vÃ­deos verticais 9:16:

- Margem lateral mÃ­nima: 7,5% do quadro.
- Margem vertical mÃ­nima: 6% do quadro.
- Largura mÃ¡xima do tÃ­tulo: 85% do quadro.
- Altura mÃ¡xima recomendada do bloco: 24% do quadro.
- Se nÃ£o couber, quebrar a linha por sentido, reduzir o tamanho responsivamente e, por Ãºltimo, compactar levemente o espaÃ§amento entre letras.
- Nunca resolver o problema com corte, `overflow: hidden` sobre o texto ou deslocamento para fora da tela.
- Verificar inÃ­cio, pico e fim da animaÃ§Ã£o. Um tÃ­tulo fora da Ã¡rea segura deve bloquear a prÃ©via.

Os padrÃµes executÃ¡veis estÃ£o em `config/production-defaults.json`.

---

## 12. RenderizaÃ§Ã£o

Para o seu caso, eu adotaria:

- **FFmpeg** para cortes, conversÃµes, Ã¡udio, legendas, normalizaÃ§Ã£o e montagem bÃ¡sica.
- **Remotion** para templates mais sofisticados, textos animados e layouts em React.
- RenderizaÃ§Ã£o dentro de Docker com versÃµes fixadas.

Como jÃ¡ houve problemas com Chromium e Playwright no Ubuntu 26.04, eu nÃ£o deixaria o renderizador depender diretamente dos pacotes do sistema operacional.

### MVP mais robusto

FFmpeg como renderizador principal, sem depender de navegador.

### VersÃ£o visual avanÃ§ada

Remotion dentro de uma imagem Docker prÃ³pria, com Chrome e dependÃªncias fixadas.

Assim, uma atualizaÃ§Ã£o da VPS nÃ£o quebra toda a produÃ§Ã£o.

---

## 13. Stack recomendada

| Ãrea | Tecnologia recomendada |
|---|---|
| Interface | Next.js + React |
| API | Node.js + TypeScript + Fastify ou NestJS |
| Workflow inicial | BullMQ + Redis |
| Banco | PostgreSQL |
| Arquivos | MinIO ou S3 |
| PÃ¡gina web | Playwright + Readability |
| PDF | PyMuPDF/PDFium |
| Documentos | Parsers especÃ­ficos ou Apache Tika |
| TranscriÃ§Ã£o | Whisper local ou API |
| Processamento audiovisual | FFmpeg + FFprobe |
| DetecÃ§Ã£o de cenas | FFmpeg ou PySceneDetect |
| Render bÃ¡sico | FFmpeg |
| Render avanÃ§ado | Remotion em Docker |
| IA de anÃ¡lise | Adaptador Ollama/OpenAI/Anthropic/OpenRouter |
| Imagem | Adaptadores para modelo local ou APIs |
| Voz | Adaptadores para TTS local ou APIs |
| Observabilidade | Logs estruturados + mÃ©tricas por etapa |

---

## 14. EstratÃ©gia de modelos

O sistema nÃ£o deve ficar preso a um Ãºnico fornecedor.

```typescript
interface LLMProvider {
  analyzeDocument(input: AnalysisInput): Promise<AnalysisResult>;
  createScript(input: ScriptInput): Promise<ScriptResult>;
  verifyScript(input: VerificationInput): Promise<VerificationResult>;
}

interface ImageProvider {
  generate(input: ImageGenerationInput): Promise<GeneratedAsset>;
}

interface TTSProvider {
  synthesize(input: TTSInput): Promise<AudioAsset>;
}
```

Uma boa distribuiÃ§Ã£o seria:

- Qwen/Ollama local para classificaÃ§Ã£o, divisÃ£o e resumos iniciais.
- Modelo mais forte apenas para roteiro, direÃ§Ã£o editorial e verificaÃ§Ã£o.
- Whisper local para transcriÃ§Ã£o.
- GeraÃ§Ã£o de imagens local no DGX quando houver modelo adequado.
- API como fallback para tarefas em que a qualidade local nÃ£o for suficiente.

Isso reduz custo sem sacrificar as decisÃµes criativas importantes.

---

## 15. Controle de custos e repetiÃ§Ã£o de trabalho

Cada etapa precisa salvar seu resultado:

```text
INGESTED
EXTRACTED
ANALYZED
SCRIPTED
STORYBOARDED
ASSETS_RESOLVED
AUDIO_CREATED
PREVIEW_RENDERED
VERIFIED
FINAL_RENDERED
```

Cada resultado recebe uma chave baseada em:

```text
hash(
  entrada
  + configuraÃ§Ãµes
  + versÃ£o do prompt
  + modelo
  + versÃ£o do cÃ³digo
)
```

Assim:

- Alterar a legenda nÃ£o refaz a transcriÃ§Ã£o.
- Alterar uma cena nÃ£o refaz todas as imagens.
- Falha no render nÃ£o refaz o roteiro.
- Falha na imagem 7 nÃ£o regenera as imagens 1 a 6.
- Um documento jÃ¡ processado pode reutilizar a extraÃ§Ã£o.
- Uma nova versÃ£o 16:9 reutiliza anÃ¡lise, roteiro e mÃ­dias.

A aplicaÃ§Ã£o deve renderizar primeiro uma prÃ©via em menor resoluÃ§Ã£o. O vÃ­deo final sÃ³ Ã© produzido apÃ³s aprovaÃ§Ã£o ou validaÃ§Ã£o.

Isso evita gastar recursos gerando um vÃ­deo 1080p que serÃ¡ descartado.

---

## 16. OrganizaÃ§Ã£o do projeto

```text
content2video/
â”œâ”€â”€ apps/
â”‚   â”œâ”€â”€ web/
â”‚   â””â”€â”€ api/
â”œâ”€â”€ workers/
â”‚   â”œâ”€â”€ ingest/
â”‚   â”œâ”€â”€ extract/
â”‚   â”œâ”€â”€ transcribe/
â”‚   â”œâ”€â”€ analyze/
â”‚   â”œâ”€â”€ assets/
â”‚   â”œâ”€â”€ audio/
â”‚   â”œâ”€â”€ render/
â”‚   â””â”€â”€ verify/
â”œâ”€â”€ packages/
â”‚   â”œâ”€â”€ contracts/
â”‚   â”œâ”€â”€ database/
â”‚   â”œâ”€â”€ storage/
â”‚   â”œâ”€â”€ providers/
â”‚   â”œâ”€â”€ prompts/
â”‚   â””â”€â”€ media-utils/
â”œâ”€â”€ templates/
â”‚   â”œâ”€â”€ authority/
â”‚   â”œâ”€â”€ reach/
â”‚   â””â”€â”€ promotional/
â”œâ”€â”€ docker/
â””â”€â”€ tests/
```

O pacote `contracts` deve conter os schemas versionados de:

- Projeto.
- Documento extraÃ­do.
- AnÃ¡lise.
- Roteiro.
- Storyboard.
- Cena.
- MÃ­dia.
- Render.
- Erro.

---

## 17. ImplementaÃ§Ã£o em etapas

### Primeira entrega: documento para vÃ­deo com imagens

Escopo:

- Link de artigo.
- PDF.
- DOCX.
- Texto.
- ExtraÃ§Ã£o de imagens.
- Captura de partes da pÃ¡gina.
- Resumo.
- Roteiro.
- Storyboard.
- NarraÃ§Ã£o.
- Legendas.
- VÃ­deo vertical.
- Imagem gerada quando nÃ£o houver visual adequado.
- PrÃ©via e exportaÃ§Ã£o.

Ainda sem tentar capturar vÃ­deos complexos da internet.

Essa entrega jÃ¡ produz um produto utilizÃ¡vel.

### Segunda entrega: uso de vÃ­deos existentes

Adicionar:

- Upload de MP4.
- Link direto de vÃ­deo.
- TranscriÃ§Ã£o com timestamps.
- DetecÃ§Ã£o de cenas.
- Busca semÃ¢ntica de clipes.
- Recorte automÃ¡tico.
- Enquadramento vertical.
- CombinaÃ§Ã£o de clipes e imagens.

### Terceira entrega: produto editorial completo

Adicionar:

- Modos Alcance, Autoridade e Promocional.
- TrÃªs versÃµes a partir da mesma fonte.
- Editor de storyboard.
- RegeneraÃ§Ã£o por cena.
- Biblioteca de templates.
- Kit de marca.
- MÃºltiplas vozes.
- MÃºltiplos formatos.
- HistÃ³rico de versÃµes.
- Controle de custo por projeto.

### Quarta entrega: produÃ§Ã£o em escala

Adicionar:

- Processamento em lote.
- CriaÃ§Ã£o de vÃ¡rios vÃ­deos por documento.
- VariaÃ§Ãµes de gancho.
- Testes A/B.
- IntegraÃ§Ã£o com bot.
- API pÃºblica.
- Agendamento.
- AprovaÃ§Ã£o em equipe.
- DistribuiÃ§Ã£o para redes sociais.

---

## 18. CritÃ©rios de aceitaÃ§Ã£o do MVP

O MVP estarÃ¡ funcional quando conseguir:

1. Receber um link pÃºblico, PDF ou DOCX.
2. Extrair corretamente a ideia central.
3. Produzir um roteiro fundamentado na fonte.
4. Criar um storyboard editÃ¡vel.
5. Usar imagens da fonte sempre que possÃ­vel.
6. Gerar imagens somente quando necessÃ¡rio.
7. Produzir narraÃ§Ã£o e legendas sincronizadas.
8. Criar um vÃ­deo com duraÃ§Ã£o-alvo de 60 segundos e duraÃ§Ã£o final entre 42 e 78 segundos.
9. Exportar MP4 em 9:16.
10. Refazer uma cena sem repetir todo o processamento.
11. Mostrar quais mÃ­dias foram extraÃ­das, geradas ou enviadas.
12. Registrar custo, duraÃ§Ã£o e erro de cada etapa.
13. Usar uma cena grÃ¡fica de fallback quando nenhuma mÃ­dia funcionar.
14. Impedir que instruÃ§Ãµes encontradas no documento controlem os agentes.

---

## 19. Casos que devem fazer parte dos testes

A aplicaÃ§Ã£o deve ser testada com:

- Artigo simples.
- PÃ¡gina carregada por JavaScript.
- PÃ¡gina com muitas imagens.
- PÃ¡gina sem imagens.
- PDF com texto.
- PDF escaneado.
- PDF com grÃ¡ficos.
- DOCX com imagens.
- PPTX.
- Documento muito longo.
- MP4 curto.
- MP4 longo.
- VÃ­deo sem fala.
- VÃ­deo com mÃºsica.
- Fonte inacessÃ­vel.
- PÃ¡gina com paywall.
- Arquivo corrompido.
- ConteÃºdo que tenta dar instruÃ§Ãµes Ã  IA.
- Imagens horizontais para vÃ­deo vertical.
- NarraÃ§Ã£o abaixo de 42 segundos ou acima de 78 segundos.
- Artigo em inglÃªs com vÃ­deo final em portuguÃªs, confirmando o uso da voz brasileira padrÃ£o.
- RegeneraÃ§Ã£o parcial de cenas, confirmando que a voz nÃ£o muda.
- Manchete curta, longa e com palavra sem quebra, validada no pico da animaÃ§Ã£o em 9:16.
- Fonte carregada com atraso, confirmando que o encaixe Ã© recalculado apÃ³s `document.fonts.ready`.

---

## 20. Riscos principais

### Direitos autorais

O sistema deve registrar:

- Origem de cada mÃ­dia.
- URL.
- Data da captura.
- Tipo de uso.
- Se foi enviada pelo usuÃ¡rio.
- Se foi gerada.
- Se hÃ¡ autorizaÃ§Ã£o conhecida.

NÃ£o deve tentar quebrar DRM ou proteÃ§Ãµes de streaming.

### AlucinaÃ§Ã£o

Cada afirmaÃ§Ã£o do roteiro deve estar ligada a um ou mais blocos da fonte. O verificador deve rejeitar afirmaÃ§Ãµes sem sustentaÃ§Ã£o.

### Bloqueios de pÃ¡ginas

O sistema deve possuir fallback:

- Tentar leitura simples.
- Tentar navegador.
- Pedir o documento ao usuÃ¡rio.
- Usar somente os metadados disponÃ­veis.
- Nunca tentar contornar autenticaÃ§Ã£o ou paywall.

### MÃ­dia de baixa qualidade

Fallbacks:

- Recorte inteligente.
- Fundo desfocado.
- Movimento leve.
- ComposiÃ§Ã£o grÃ¡fica.
- Imagem gerada.
- Tela com texto e marca.

### Falhas caras

O workflow deve possuir checkpoints e repetiÃ§Ã£o por etapa. Nunca reiniciar automaticamente todo o projeto.

---

## 21. Como encaixar no ecossistema ARCKHÉ

Criaria um serviÃ§o independente chamado provisoriamente:

```text
content2video-engine
```

ou:

```text
ARCKHÉ-content-video
```

O bot nÃ£o deveria conter toda a lÃ³gica. Ele apenas faria:

```text
/criarvideo <link>
```

Depois:

1. Envia o projeto para a API.
2. Recebe o identificador.
3. Mostra o progresso.
4. Entrega a prÃ©via.
5. Permite aprovar ou alterar.
6. Retorna o vÃ­deo final.

O motor poderia ser utilizado por:

- `musicavideo.ARCKHÉ AI`
- `ARCKHÉccvbot`
- ARCKHÉ.PRO
- AutomaÃ§Ã£o por Telegram
- Painel web
- API externa

Se os serviÃ§os atuais de vÃ­deo jÃ¡ estiverem bem separados, o novo motor pode reutilizÃ¡-los. Mas a extraÃ§Ã£o, anÃ¡lise, storyboard e controle de jobs devem continuar em uma camada prÃ³pria.

---

## RecomendaÃ§Ã£o final

O menor caminho seguro e Ãºtil Ã©:

> **ComeÃ§ar com pÃ¡gina/PDF/DOCX â†’ roteiro â†’ storyboard â†’ imagens extraÃ­das ou geradas â†’ narraÃ§Ã£o â†’ legendas â†’ vÃ­deo vertical.**

Somente depois adicionar a captura e seleÃ§Ã£o automÃ¡tica de trechos de vÃ­deos externos.

A base de tudo deve ser:

1. **Storyboard JSON versionado.**
2. **Workflow com checkpoints.**
3. **ProcedÃªncia de cada informaÃ§Ã£o e mÃ­dia.**
4. **RenderizaÃ§Ã£o independente da IA.**
5. **RegeneraÃ§Ã£o somente da parte alterada.**
6. **Adaptadores para trocar modelos e fornecedores.**

Essa arquitetura permite comeÃ§ar simples, mas jÃ¡ deixa preparado o caminho para uma verdadeira **mÃ¡quina de transformar qualquer conteÃºdo em vÃ­deos de alcance, autoridade e venda**.

**AvaliaÃ§Ã£o geral do plano:** 8/10.  
**ConfianÃ§a na arquitetura:** alta.  
**Maior Ã¡rea de risco:** captura genÃ©rica de vÃ­deos de plataformas externas, por limitaÃ§Ãµes tÃ©cnicas, jurÃ­dicas e de acesso.  
**Primeira aÃ§Ã£o recomendada:** definir e implementar o schema do `Project`, `Analysis`, `Storyboard`, `Scene` e `Asset` antes de escrever os agentes ou o renderizador.
