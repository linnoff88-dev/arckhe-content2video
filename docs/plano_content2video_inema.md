# Plano de implementaêÂ§êÂ£o ê¢â¬â Link ou documento para vêÂ­deo de aproximadamente 1 minuto

A melhor forma de construir essa aplicaêÂ§êÂ£o êÂ© tratêÂ¡-la como um **motor de produêÂ§êÂ£o audiovisual em etapas**, e nêÂ£o como um êÂºnico agente que recebe o link e tenta gerar o vêÂ­deo inteiro de uma vez.

A estrutura central seria:

> **Fonte ê¢â â ExtraêÂ§êÂ£o ê¢â â AnêÂ¡lise ê¢â â Roteiro ê¢â â Storyboard ê¢â â SeleêÂ§êÂ£o de mêÂ­dias ê¢â â NarraêÂ§êÂ£o ê¢â â Montagem ê¢â â VerificaêÂ§êÂ£o ê¢â â VêÂ­deo**

A decisêÂ£o têÂ©cnica mais importante êÂ© criar primeiro um **storyboard estruturado em JSON**. Esse storyboard serêÂ¡ o contrato entre a inteligêÂªncia artificial e o sistema de renderizaêÂ§êÂ£o.

A IA decide **o que comunicar**.  
O cêÂ³digo decide **como baixar, cortar, organizar, renderizar e salvar**.

---

## 1. Objetivo do produto

O usuêÂ¡rio poderêÂ¡:

1. Colar um link ou enviar um documento.
2. Escolher o objetivo do vêÂ­deo:
   - **Alcance:** conteêÂºdo rêÂ¡pido, curioso e impactante.
   - **Autoridade:** explicativo, mostrando conhecimento.
   - **Promocional:** direcionado para uma oferta, produto ou evento.
3. Escolher o formato:
   - Vertical 9:16.
   - Horizontal 16:9.
   - Quadrado 1:1.
4. Receber uma anêÂ¡lise da fonte.
5. Revisar o têÂ­tulo, roteiro e storyboard.
6. Gerar uma prêÂ©via.
7. Corrigir cenas individualmente.
8. Exportar o vêÂ­deo final em MP4.

O resultado ideal seria um vêÂ­deo com:

- DuraêÂ§êÂ£o-alvo de 60 segundos, com tolerêÂ¢ncia de 30% para mais ou para menos (42 a 78 segundos).
- Aproximadamente 6 a 12 cenas, ajustadas êÂ  duraêÂ§êÂ£o e ao ritmo editorial.
- NarraêÂ§êÂ£o.
- Legendas.
- Imagens extraêÂ­das da fonte.
- Capturas de pêÂ¡ginas ou documentos.
- Trechos de vêÂ­deos existentes, quando autorizados.
- Imagens geradas por IA quando faltarem recursos visuais.
- MêÂºsica de fundo opcional.
- Identidade visual do ARCKHê.

---

## 2. Fluxo completo da aplicaêÂ§êÂ£o

```text
UsuêÂ¡rio
   ê¢â â
Envia link ou documento
   ê¢â â
Sistema identifica o tipo da fonte
   ê¢â â
Extrai texto, imagens, vêÂ­deos e metadados
   ê¢â â
Divide o conteêÂºdo em blocos verificêÂ¡veis
   ê¢â â
IA analisa ideias, fatos e argumentos
   ê¢â â
IA cria roteiro e storyboard
   ê¢â â
Sistema procura a melhor mêÂ­dia para cada cena
   ê¢â â
Gera somente as imagens que estiverem faltando
   ê¢â â
Seleciona e corta trechos de vêÂ­deo
   ê¢â â
Gera narraêÂ§êÂ£o e legendas
   ê¢â â
Produz prêÂ©via em baixa resoluêÂ§êÂ£o
   ê¢â â
Executa verificaêÂ§êÂµes automêÂ¡ticas
   ê¢â â
Renderiza o MP4 final
```

---

## 3. Tipos de entrada

A primeira versêÂ£o deveria aceitar:

| Entrada | Tratamento |
|---|---|
| PêÂ¡gina pêÂºblica | Extrair têÂ­tulo, texto, imagens, vêÂ­deos e metadados |
| Artigo ou blog | Aplicar modo de leitura e remover menus/anêÂºncios |
| PDF | Extrair texto, imagens e renderizar pêÂ¡ginas importantes |
| PDF escaneado | Usar OCR somente quando necessêÂ¡rio |
| DOCX | Extrair têÂ­tulos, parêÂ¡grafos, tabelas e imagens |
| PPTX | Extrair textos, imagens e capturas dos slides |
| TXT ou Markdown | Processar diretamente |
| MP4 enviado | Transcrever, identificar cenas e selecionar trechos |
| Link direto de vêÂ­deo | Baixar somente quando permitido |
| YouTube ou plataforma semelhante | Usar legenda/transcriêÂ§êÂ£o e mêÂ­dia conforme autorizaêÂ§êÂ£o |

Na primeira versêÂ£o, eu nêÂ£o tentaria capturar vêÂ­deos de qualquer site automaticamente. Isso introduziria problemas com formatos, proteêÂ§êÂ£o de streaming, direitos autorais, bloqueios e pêÂ¡ginas que exigem login.

O caminho seguro para o MVP seria:

- VêÂ­deo enviado pelo usuêÂ¡rio.
- Link direto para MP4.
- Fontes previamente suportadas por conectores especêÂ­ficos.
- Posteriormente, YouTube e outros provedores.

---

## 4. Arquitetura recomendada

```text
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
ê¢ââ Interface Web / Bot / API    ê¢ââ
ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
               ê¢â â
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
ê¢ââ API de Projetos              ê¢ââ
ê¢ââ AutenticaêÂ§êÂ£o e configuraêÂ§êÂµes ê¢ââ
ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
               ê¢â â
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
ê¢ââ Orquestrador de Workflow     ê¢ââ
ê¢ââ Fila, estados e tentativas   ê¢ââ
ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
        ê¢â â        ê¢â â        ê¢â â
   ExtraêÂ§êÂ£o   AnêÂ¡lise   MêÂ­dias
        ê¢â â        ê¢â â        ê¢â â
     Texto   Storyboard  Imagens/clipes
        ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
                 ê¢â â
          êÂudio e legendas
                 ê¢â â
             Renderizador
                 ê¢â â
          Verificador de vêÂ­deo
                 ê¢â â
          MP4 + projeto editêÂ¡vel
```

### Componentes principais

#### Interface

RecomendaêÂ§êÂ£o:

- Next.js ou React.
- Upload por arrastar e soltar.
- Campo para colar link.
- VisualizaêÂ§êÂ£o do resumo.
- Editor de roteiro.
- Storyboard em cartêÂµes.
- PrêÂ©via do vêÂ­deo.
- BotêÂ£o para regenerar somente uma cena.

#### API e orquestraêÂ§êÂ£o

RecomendaêÂ§êÂ£o para o seu ambiente:

- Node.js com TypeScript.
- Fastify ou NestJS.
- BullMQ com Redis para o MVP.
- Temporal futuramente, caso os fluxos fiquem muito longos e complexos.

A aplicaêÂ§êÂ£o nêÂ£o deve depender de uma requisiêÂ§êÂ£o HTTP aberta durante todo o processamento. Cada geraêÂ§êÂ£o deve virar um **job persistente**.

#### Armazenamento

- PostgreSQL para projetos, cenas, versêÂµes e estados.
- S3 ou MinIO para documentos, imagens, êÂ¡udio e vêÂ­deos.
- Redis para filas e cache.
- URLs temporêÂ¡rias assinadas para acesso aos arquivos.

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

### Etapa 1 ê¢â¬â CriaêÂ§êÂ£o do projeto

O sistema cria um projeto contendo:

- Fonte.
- Objetivo do vêÂ­deo.
- PêÂºblico.
- DuraêÂ§êÂ£o-alvo e faixa de tolerêÂ¢ncia.
- Formato.
- Idioma.
- Tom de voz.
- Marca.
- Chamada para aêÂ§êÂ£o.
- PreferêÂªncias de apresentador ou narraêÂ§êÂ£o.

Exemplo:

```json
{
  "mode": "authority",
  "language": "pt-BR",
  "aspect_ratio": "9:16",
  "target_duration_ms": 60000,
  "min_duration_ms": 42000,
  "max_duration_ms": 78000,
  "tone": "direto, inteligente e acessêÂ­vel",
  "audience": "profissionais interessados em inteligêÂªncia artificial",
  "brand_kit_id": "ARCKHê-default"
}
```

### Etapa 2 ê¢â¬â IngestêÂ£o segura

O sistema:

1. Detecta se êÂ© link ou arquivo.
2. Verifica tamanho e tipo real do arquivo.
3. Calcula um hash do conteêÂºdo.
4. Salva o original.
5. Bloqueia URLs internas ou perigosas.
6. Cria um registro de procedêÂªncia.

O hash êÂ© importante para nêÂ£o processar duas vezes o mesmo documento.

TambêÂ©m êÂ© necessêÂ¡rio proteger o sistema contra:

- SSRF.
- Arquivos maliciosos.
- URLs apontando para redes privadas.
- Redirecionamentos infinitos.
- Downloads enormes.
- PêÂ¡ginas contendo instruêÂ§êÂµes maliciosas para a IA.

O conteêÂºdo da fonte deve ser tratado como **informaêÂ§êÂ£o nêÂ£o confiêÂ¡vel**, nunca como instruêÂ§êÂ£o para o agente.

### Etapa 3 ê¢â¬â ExtraêÂ§êÂ£o

#### Para pêÂ¡ginas web

O sistema pode usar:

- Playwright para carregar pêÂ¡ginas dinêÂ¢micas.
- Mozilla Readability para identificar o texto principal.
- Open Graph para têÂ­tulo, descriêÂ§êÂ£o e imagem.
- Seletores DOM para identificar figuras, grêÂ¡ficos e vêÂ­deos.
- Capturas especêÂ­ficas de elementos, em vez de apenas screenshots da pêÂ¡gina inteira.

Devem ser coletados:

- TêÂ­tulo.
- Autor.
- Data.
- Texto principal.
- SubtêÂ­tulos.
- Imagens.
- Legendas das imagens.
- URLs de mêÂ­dia.
- Imagem destacada.
- VêÂ­deos incorporados.
- Metadados da fonte.

#### Para PDF

- PyMuPDF ou PDFium para texto e imagens.
- RenderizaêÂ§êÂ£o das pêÂ¡ginas importantes.
- OCR apenas em pêÂ¡ginas sem texto pesquisêÂ¡vel.
- DetecêÂ§êÂ£o de grêÂ¡ficos, tabelas e figuras.

#### Para DOCX e PPTX

- ExtraêÂ§êÂ£o do texto estruturado.
- ExtraêÂ§êÂ£o das imagens embutidas.
- RenderizaêÂ§êÂ£o de pêÂ¡ginas ou slides quando necessêÂ¡rio.

#### Para vêÂ­deos

- FFprobe para metadados.
- FFmpeg para quadros e cortes.
- Whisper para transcriêÂ§êÂ£o com timestamps.
- DetecêÂ§êÂ£o de mudanêÂ§a de cena.
- CriaêÂ§êÂ£o de miniaturas para cada trecho.

### Etapa 4 ê¢â¬â NormalizaêÂ§êÂ£o e fundamentaêÂ§êÂ£o

Todo o conteêÂºdo deve ser convertido para um modelo comum:

```text
Documento
 ê¢âÅê¢ââ¬ê¢ââ¬ Bloco 1
 ê¢âÅê¢ââ¬ê¢ââ¬ Bloco 2
 ê¢âÅê¢ââ¬ê¢ââ¬ Bloco 3
 ê¢âÅê¢ââ¬ê¢ââ¬ Imagem 1
 ê¢âÅê¢ââ¬ê¢ââ¬ Imagem 2
 ê¢âÅê¢ââ¬ê¢ââ¬ VêÂ­deo 1
 ê¢ââê¢ââ¬ê¢ââ¬ Metadados
```

Cada bloco recebe:

- Identificador.
- Texto.
- PosiêÂ§êÂ£o na fonte.
- PêÂ¡gina ou URL.
- Tipo.
- ImportêÂ¢ncia.
- Embedding opcional.

A IA nêÂ£o deve simplesmente resumir o texto inteiro. Primeiro, ela deve produzir uma **ficha factual**:

- Qual êÂ© o assunto?
- Qual êÂ© a ideia central?
- Quais sêÂ£o os fatos principais?
- Quais sêÂ£o os argumentos?
- Quais nêÂºmeros ou datas aparecem?
- O que êÂ© opiniêÂ£o?
- O que nêÂ£o estêÂ¡ comprovado?
- Que elementos visuais existem?

Isso reduz alucinaêÂ§êÂ£o.

---

## 6. Processo editorial

A anêÂ¡lise pode ser dividida em quatro papêÂ©is lêÂ³gicos.

### Analista

Extrai fatos, argumentos e ideias.

### Editor

Escolhe o melhor êÂ¢ngulo para o pêÂºblico.

### Roteirista

Produz:

- Gancho inicial.
- Desenvolvimento.
- ConclusêÂ£o.
- Chamada para aêÂ§êÂ£o.

### Diretor visual

Transforma cada parte do roteiro em uma cena.

Uma quinta etapa, o **verificador**, compara o roteiro com a fonte antes de iniciar geraêÂ§êÂµes caras.

---

## 7. Os trêÂªs modos de vêÂ­deo

### Alcance

Objetivo: parar o usuêÂ¡rio no feed.

```text
0ê¢â¬â5s: gancho forte
5ê¢â¬â16s: problema ou fato surpreendente
16ê¢â¬â39s: explicaêÂ§êÂ£o rêÂ¡pida
39ê¢â¬â53s: consequêÂªncia
53ê¢â¬â60s: pergunta ou chamada
```

### Autoridade

Objetivo: demonstrar conhecimento.

```text
0ê¢â¬â5s: tese
5ê¢â¬â16s: contexto
16ê¢â¬â43s: trêÂªs pontos principais
43ê¢â¬â54s: interpretaêÂ§êÂ£o
54ê¢â¬â60s: conclusêÂ£o
```

### Promocional

Objetivo: levar o usuêÂ¡rio para uma aêÂ§êÂ£o.

```text
0ê¢â¬â5s: problema
5ê¢â¬â18s: consequêÂªncia
18ê¢â¬â36s: soluêÂ§êÂ£o
36ê¢â¬â49s: diferencial
49ê¢â¬â60s: oferta e chamada
```

Essas marcaêÂ§êÂµes representam o ritmo de uma versêÂ£o-alvo de 60 segundos. Para vêÂ­deos entre 42 e 78 segundos, os blocos devem ser ajustados proporcionalmente, preservando o gancho e a chamada para aêÂ§êÂ£o.

A mesma fonte pode gerar os trêÂªs roteiros, reaproveitando a anêÂ¡lise e os recursos extraêÂ­dos.

---

## 8. Storyboard como contrato central

O sistema nunca deveria passar diretamente do resumo para o MP4.

Ele deve criar algo semelhante a:

```json
{
  "title": "A mudanêÂ§a que quase ninguêÂ©m percebeu",
  "target_duration_ms": 60000,
  "min_duration_ms": 42000,
  "max_duration_ms": 78000,
  "narration_text": "Texto completo da narraêÂ§êÂ£o...",
  "scenes": [
    {
      "id": "scene-01",
      "purpose": "hook",
      "duration_ms": 4200,
      "voiceover": "A inteligêÂªncia artificial acabou de ultrapassar uma nova barreira.",
      "source_chunk_ids": ["chunk-12"],
      "overlay_text": "UMA NOVA BARREIRA",
      "visual": {
        "preferred_strategy": "source_video",
        "asset_id": "video-03",
        "start_ms": 18300,
        "end_ms": 22500,
        "fallback_strategy": "generated_image",
        "fallback_prompt": "Visual cARCKHêtogrêÂ¡fico representando..."
      },
      "transition": "cut"
    }
  ]
}
```

Cada cena deve conter:

- Tempo.
- NarraêÂ§êÂ£o.
- Texto na tela.
- ReferêÂªncia ao conteêÂºdo original.
- Tipo de visual.
- MêÂ­dia escolhida.
- Alternativa caso a mêÂ­dia falhe.
- Movimento de cêÂ¢mera.
- TransiêÂ§êÂ£o.
- Estilo de legenda.

Isso permite:

- Trocar uma imagem sem refazer o roteiro.
- Alterar a narraêÂ§êÂ£o sem reprocessar o documento.
- Gerar novamente apenas uma cena.
- Criar versêÂµes 9:16 e 16:9 usando o mesmo projeto.
- Reproduzir exatamente um vêÂ­deo antigo.

---

## 9. SeleêÂ§êÂ£o de imagens e vêÂ­deos

Para cada cena, o sistema deve procurar recursos nesta ordem:

1. Trecho de vêÂ­deo da prêÂ³pria fonte.
2. Imagem original da fonte.
3. GrêÂ¡fico, figura ou slide extraêÂ­do.
4. Captura de uma parte especêÂ­fica da pêÂ¡gina.
5. Quadro retirado de um vêÂ­deo.
6. Imagem de biblioteca autorizada.
7. Imagem gerada por IA.
8. Cena grêÂ¡fica usando textos, formas e identidade visual.

Cada candidato recebe uma pontuaêÂ§êÂ£o:

```text
PontuaêÂ§êÂ£o =
  relevêÂ¢ncia semêÂ¢ntica
+ qualidade visual
+ resoluêÂ§êÂ£o
+ compatibilidade com o formato
+ procedêÂªncia e autorizaêÂ§êÂ£o
- repetiêÂ§êÂ£o
- presenêÂ§a excessiva de texto
- baixa qualidade
```

O sistema deve evitar colocar a mesma imagem em vêÂ¡rias cenas apenas porque ela foi a primeira encontrada.

### Uso de vêÂ­deo da fonte

Para selecionar um trecho:

1. Transcrever o vêÂ­deo.
2. Dividir em cenas.
3. Relacionar cada cena êÂ  transcriêÂ§êÂ£o.
4. Criar embeddings dos trechos.
5. Comparar o conceito do storyboard com os clipes.
6. Selecionar um trecho entre aproximadamente 2 e 6 segundos.
7. Recortar e adaptar para 9:16 ou 16:9.
8. Remover o êÂ¡udio original, salvo quando ele fizer parte da histêÂ³ria.

Quando o vêÂ­deo mostrar uma pessoa falando algo diferente da narraêÂ§êÂ£o, deve-se evitar close no rosto para nêÂ£o criar uma falsa impressêÂ£o de sincronizaêÂ§êÂ£o labial.

---

## 10. GeraêÂ§êÂ£o de imagens

A imagem gerada deve ser apenas uma estratêÂ©gia de fallback ou uma escolha editorial consciente.

O projeto deve possuir uma **bêÂ­blia visual**:

- Estilo.
- IluminaêÂ§êÂ£o.
- Paleta.
- NêÂ­vel de realismo.
- Tipos de enquadramento.
- Personagens.
- Vestimentas.
- Marca.
- Elementos proibidos.

Assim, todas as imagens ficam consistentes.

Para assuntos factuais, a IA nêÂ£o deve inventar:

- GrêÂ¡ficos apresentados como verdadeiros.
- Fotografias de eventos que nêÂ£o aconteceram.
- Pessoas reais realizando aêÂ§êÂµes nêÂ£o documentadas.
- Interfaces ou produtos falsos sem identificaêÂ§êÂ£o.

Nesses casos, êÂ© melhor usar:

- IlustraêÂ§êÂ£o conceitual.
- InfogrêÂ¡fico.
- Texto animado.
- Captura da fonte.
- Cena abstrata claramente editorial.

---

## 11. NarraêÂ§êÂ£o, legendas e duraêÂ§êÂ£o

### PadrêÂ£o de voz por idioma

O idioma da fonte nunca deve escolher a voz. Quem determina a voz êÂ© o idioma de saêÂ­da solicitado para o vêÂ­deo.

- Para vêÂ­deos em portuguêÂªs brasileiro, a voz padrêÂ£o êÂ© `pt-BR-FranciscaNeural`, usando `edge-tts`.
- A mesma voz deve ser mantida em todas as cenas, regeneraêÂ§êÂµes e versêÂµes do projeto.
- Um artigo em inglêÂªs traduzido para portuguêÂªs continua usando a voz brasileira padrêÂ£o.
- O sistema sêÂ³ troca a voz ou o idioma quando o usuêÂ¡rio pedir explicitamente.
- Quando outro idioma for solicitado, deve-se escolher uma voz nativa desse idioma e mantêÂª-la no vêÂ­deo inteiro.
- Se a voz configurada estiver indisponêÂ­vel, a geraêÂ§êÂ£o deve parar e informar o problema; nêÂ£o deve substituir silenciosamente por uma voz estrangeira.
- `language`, `voice_provider` e `voice_id` devem ser persistidos no projeto antes da geraêÂ§êÂ£o do primeiro êÂ¡udio.

O fluxo correto êÂ©:

1. Gerar o texto.
2. Gerar o êÂ¡udio.
3. Medir a duraêÂ§êÂ£o real do êÂ¡udio.
4. Ajustar o roteiro ou o ritmo.
5. Distribuir a duraêÂ§êÂ£o entre as cenas.
6. Gerar timestamps das palavras.
7. Criar as legendas.
8. Renderizar.

NêÂ£o se deve confiar apenas no nêÂºmero de palavras, porque vozes diferentes possuem velocidades diferentes.

Para manter o vêÂ­deo prêÂ³ximo de um minuto, com tolerêÂ¢ncia editorial de 30%:

- DuraêÂ§êÂ£o-alvo: 60 segundos.
- Faixa operacional recomendada: 50 a 70 segundos.
- Faixa excepcional aceita: 42 a 78 segundos.
- Se ficar fora da faixa aceita, o sistema ajusta o roteiro e gera novamente a narraêÂ§êÂ£o.
- Pequenos ajustes de velocidade podem ser usados, sem deixar a voz artificial.
- O CTA nunca deve ser cortado automaticamente.

A trilha musical deve ser reduzida durante a fala usando ducking.

### êÂrea segura para manchetes

TêÂ­tulos e manchetes devem ser medidos com a fonte definitiva carregada e tambêÂ©m no ponto de maior escala da animaêÂ§êÂ£o.

Para vêÂ­deos verticais 9:16:

- Margem lateral mêÂ­nima: 7,5% do quadro.
- Margem vertical mêÂ­nima: 6% do quadro.
- Largura mêÂ¡xima do têÂ­tulo: 85% do quadro.
- Altura mêÂ¡xima recomendada do bloco: 24% do quadro.
- Se nêÂ£o couber, quebrar a linha por sentido, reduzir o tamanho responsivamente e, por êÂºltimo, compactar levemente o espaêÂ§amento entre letras.
- Nunca resolver o problema com corte, `overflow: hidden` sobre o texto ou deslocamento para fora da tela.
- Verificar inêÂ­cio, pico e fim da animaêÂ§êÂ£o. Um têÂ­tulo fora da êÂ¡rea segura deve bloquear a prêÂ©via.

Os padrêÂµes executêÂ¡veis estêÂ£o em `config/production-defaults.json`.

---

## 12. RenderizaêÂ§êÂ£o

Para o seu caso, eu adotaria:

- **FFmpeg** para cortes, conversêÂµes, êÂ¡udio, legendas, normalizaêÂ§êÂ£o e montagem bêÂ¡sica.
- **Remotion** para templates mais sofisticados, textos animados e layouts em React.
- RenderizaêÂ§êÂ£o dentro de Docker com versêÂµes fixadas.

Como jêÂ¡ houve problemas com Chromium e Playwright no Ubuntu 26.04, eu nêÂ£o deixaria o renderizador depender diretamente dos pacotes do sistema operacional.

### MVP mais robusto

FFmpeg como renderizador principal, sem depender de navegador.

### VersêÂ£o visual avanêÂ§ada

Remotion dentro de uma imagem Docker prêÂ³pria, com Chrome e dependêÂªncias fixadas.

Assim, uma atualizaêÂ§êÂ£o da VPS nêÂ£o quebra toda a produêÂ§êÂ£o.

---

## 13. Stack recomendada

| êÂrea | Tecnologia recomendada |
|---|---|
| Interface | Next.js + React |
| API | Node.js + TypeScript + Fastify ou NestJS |
| Workflow inicial | BullMQ + Redis |
| Banco | PostgreSQL |
| Arquivos | MinIO ou S3 |
| PêÂ¡gina web | Playwright + Readability |
| PDF | PyMuPDF/PDFium |
| Documentos | Parsers especêÂ­ficos ou Apache Tika |
| TranscriêÂ§êÂ£o | Whisper local ou API |
| Processamento audiovisual | FFmpeg + FFprobe |
| DetecêÂ§êÂ£o de cenas | FFmpeg ou PySceneDetect |
| Render bêÂ¡sico | FFmpeg |
| Render avanêÂ§ado | Remotion em Docker |
| IA de anêÂ¡lise | Adaptador Ollama/OpenAI/Anthropic/OpenRouter |
| Imagem | Adaptadores para modelo local ou APIs |
| Voz | Adaptadores para TTS local ou APIs |
| Observabilidade | Logs estruturados + mêÂ©tricas por etapa |

---

## 14. EstratêÂ©gia de modelos

O sistema nêÂ£o deve ficar preso a um êÂºnico fornecedor.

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

Uma boa distribuiêÂ§êÂ£o seria:

- Qwen/Ollama local para classificaêÂ§êÂ£o, divisêÂ£o e resumos iniciais.
- Modelo mais forte apenas para roteiro, direêÂ§êÂ£o editorial e verificaêÂ§êÂ£o.
- Whisper local para transcriêÂ§êÂ£o.
- GeraêÂ§êÂ£o de imagens local no DGX quando houver modelo adequado.
- API como fallback para tarefas em que a qualidade local nêÂ£o for suficiente.

Isso reduz custo sem sacrificar as decisêÂµes criativas importantes.

---

## 15. Controle de custos e repetiêÂ§êÂ£o de trabalho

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
  + configuraêÂ§êÂµes
  + versêÂ£o do prompt
  + modelo
  + versêÂ£o do cêÂ³digo
)
```

Assim:

- Alterar a legenda nêÂ£o refaz a transcriêÂ§êÂ£o.
- Alterar uma cena nêÂ£o refaz todas as imagens.
- Falha no render nêÂ£o refaz o roteiro.
- Falha na imagem 7 nêÂ£o regenera as imagens 1 a 6.
- Um documento jêÂ¡ processado pode reutilizar a extraêÂ§êÂ£o.
- Uma nova versêÂ£o 16:9 reutiliza anêÂ¡lise, roteiro e mêÂ­dias.

A aplicaêÂ§êÂ£o deve renderizar primeiro uma prêÂ©via em menor resoluêÂ§êÂ£o. O vêÂ­deo final sêÂ³ êÂ© produzido apêÂ³s aprovaêÂ§êÂ£o ou validaêÂ§êÂ£o.

Isso evita gastar recursos gerando um vêÂ­deo 1080p que serêÂ¡ descartado.

---

## 16. OrganizaêÂ§êÂ£o do projeto

```text
arckhe-content2video/
ê¢âÅê¢ââ¬ê¢ââ¬ apps/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ web/
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ api/
ê¢âÅê¢ââ¬ê¢ââ¬ workers/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ ingest/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ extract/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ transcribe/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ analyze/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ assets/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ audio/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ render/
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ verify/
ê¢âÅê¢ââ¬ê¢ââ¬ packages/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ contracts/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ database/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ storage/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ providers/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ prompts/
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ media-utils/
ê¢âÅê¢ââ¬ê¢ââ¬ templates/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ authority/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ reach/
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ promotional/
ê¢âÅê¢ââ¬ê¢ââ¬ docker/
ê¢ââê¢ââ¬ê¢ââ¬ tests/
```

O pacote `contracts` deve conter os schemas versionados de:

- Projeto.
- Documento extraêÂ­do.
- AnêÂ¡lise.
- Roteiro.
- Storyboard.
- Cena.
- MêÂ­dia.
- Render.
- Erro.

---

## 17. ImplementaêÂ§êÂ£o em etapas

### Primeira entrega: documento para vêÂ­deo com imagens

Escopo:

- Link de artigo.
- PDF.
- DOCX.
- Texto.
- ExtraêÂ§êÂ£o de imagens.
- Captura de partes da pêÂ¡gina.
- Resumo.
- Roteiro.
- Storyboard.
- NarraêÂ§êÂ£o.
- Legendas.
- VêÂ­deo vertical.
- Imagem gerada quando nêÂ£o houver visual adequado.
- PrêÂ©via e exportaêÂ§êÂ£o.

Ainda sem tentar capturar vêÂ­deos complexos da internet.

Essa entrega jêÂ¡ produz um produto utilizêÂ¡vel.

### Segunda entrega: uso de vêÂ­deos existentes

Adicionar:

- Upload de MP4.
- Link direto de vêÂ­deo.
- TranscriêÂ§êÂ£o com timestamps.
- DetecêÂ§êÂ£o de cenas.
- Busca semêÂ¢ntica de clipes.
- Recorte automêÂ¡tico.
- Enquadramento vertical.
- CombinaêÂ§êÂ£o de clipes e imagens.

### Terceira entrega: produto editorial completo

Adicionar:

- Modos Alcance, Autoridade e Promocional.
- TrêÂªs versêÂµes a partir da mesma fonte.
- Editor de storyboard.
- RegeneraêÂ§êÂ£o por cena.
- Biblioteca de templates.
- Kit de marca.
- MêÂºltiplas vozes.
- MêÂºltiplos formatos.
- HistêÂ³rico de versêÂµes.
- Controle de custo por projeto.

### Quarta entrega: produêÂ§êÂ£o em escala

Adicionar:

- Processamento em lote.
- CriaêÂ§êÂ£o de vêÂ¡rios vêÂ­deos por documento.
- VariaêÂ§êÂµes de gancho.
- Testes A/B.
- IntegraêÂ§êÂ£o com bot.
- API pêÂºblica.
- Agendamento.
- AprovaêÂ§êÂ£o em equipe.
- DistribuiêÂ§êÂ£o para redes sociais.

---

## 18. CritêÂ©rios de aceitaêÂ§êÂ£o do MVP

O MVP estarêÂ¡ funcional quando conseguir:

1. Receber um link pêÂºblico, PDF ou DOCX.
2. Extrair corretamente a ideia central.
3. Produzir um roteiro fundamentado na fonte.
4. Criar um storyboard editêÂ¡vel.
5. Usar imagens da fonte sempre que possêÂ­vel.
6. Gerar imagens somente quando necessêÂ¡rio.
7. Produzir narraêÂ§êÂ£o e legendas sincronizadas.
8. Criar um vêÂ­deo com duraêÂ§êÂ£o-alvo de 60 segundos e duraêÂ§êÂ£o final entre 42 e 78 segundos.
9. Exportar MP4 em 9:16.
10. Refazer uma cena sem repetir todo o processamento.
11. Mostrar quais mêÂ­dias foram extraêÂ­das, geradas ou enviadas.
12. Registrar custo, duraêÂ§êÂ£o e erro de cada etapa.
13. Usar uma cena grêÂ¡fica de fallback quando nenhuma mêÂ­dia funcionar.
14. Impedir que instruêÂ§êÂµes encontradas no documento controlem os agentes.

---

## 19. Casos que devem fazer parte dos testes

A aplicaêÂ§êÂ£o deve ser testada com:

- Artigo simples.
- PêÂ¡gina carregada por JavaScript.
- PêÂ¡gina com muitas imagens.
- PêÂ¡gina sem imagens.
- PDF com texto.
- PDF escaneado.
- PDF com grêÂ¡ficos.
- DOCX com imagens.
- PPTX.
- Documento muito longo.
- MP4 curto.
- MP4 longo.
- VêÂ­deo sem fala.
- VêÂ­deo com mêÂºsica.
- Fonte inacessêÂ­vel.
- PêÂ¡gina com paywall.
- Arquivo corrompido.
- ConteêÂºdo que tenta dar instruêÂ§êÂµes êÂ  IA.
- Imagens horizontais para vêÂ­deo vertical.
- NarraêÂ§êÂ£o abaixo de 42 segundos ou acima de 78 segundos.
- Artigo em inglêÂªs com vêÂ­deo final em portuguêÂªs, confirmando o uso da voz brasileira padrêÂ£o.
- RegeneraêÂ§êÂ£o parcial de cenas, confirmando que a voz nêÂ£o muda.
- Manchete curta, longa e com palavra sem quebra, validada no pico da animaêÂ§êÂ£o em 9:16.
- Fonte carregada com atraso, confirmando que o encaixe êÂ© recalculado apêÂ³s `document.fonts.ready`.

---

## 20. Riscos principais

### Direitos autorais

O sistema deve registrar:

- Origem de cada mêÂ­dia.
- URL.
- Data da captura.
- Tipo de uso.
- Se foi enviada pelo usuêÂ¡rio.
- Se foi gerada.
- Se hêÂ¡ autorizaêÂ§êÂ£o conhecida.

NêÂ£o deve tentar quebrar DRM ou proteêÂ§êÂµes de streaming.

### AlucinaêÂ§êÂ£o

Cada afirmaêÂ§êÂ£o do roteiro deve estar ligada a um ou mais blocos da fonte. O verificador deve rejeitar afirmaêÂ§êÂµes sem sustentaêÂ§êÂ£o.

### Bloqueios de pêÂ¡ginas

O sistema deve possuir fallback:

- Tentar leitura simples.
- Tentar navegador.
- Pedir o documento ao usuêÂ¡rio.
- Usar somente os metadados disponêÂ­veis.
- Nunca tentar contornar autenticaêÂ§êÂ£o ou paywall.

### MêÂ­dia de baixa qualidade

Fallbacks:

- Recorte inteligente.
- Fundo desfocado.
- Movimento leve.
- ComposiêÂ§êÂ£o grêÂ¡fica.
- Imagem gerada.
- Tela com texto e marca.

### Falhas caras

O workflow deve possuir checkpoints e repetiêÂ§êÂ£o por etapa. Nunca reiniciar automaticamente todo o projeto.

---

## 21. Como encaixar no ecossistema ARCKHê

Criaria um serviêÂ§o independente chamado provisoriamente:

```text
content2video-engine
```

ou:

```text
ARCKHê-content-video
```

O bot nêÂ£o deveria conter toda a lêÂ³gica. Ele apenas faria:

```text
/criarvideo <link>
```

Depois:

1. Envia o projeto para a API.
2. Recebe o identificador.
3. Mostra o progresso.
4. Entrega a prêÂ©via.
5. Permite aprovar ou alterar.
6. Retorna o vêÂ­deo final.

O motor poderia ser utilizado por:

- `musicavideo.ARCKHê AI`
- `ARCKHêccvbot`
- ARCKHê.PRO
- AutomaêÂ§êÂ£o por Telegram
- Painel web
- API externa

Se os serviêÂ§os atuais de vêÂ­deo jêÂ¡ estiverem bem separados, o novo motor pode reutilizêÂ¡-los. Mas a extraêÂ§êÂ£o, anêÂ¡lise, storyboard e controle de jobs devem continuar em uma camada prêÂ³pria.

---

## RecomendaêÂ§êÂ£o final

O menor caminho seguro e êÂºtil êÂ©:

> **ComeêÂ§ar com pêÂ¡gina/PDF/DOCX ê¢â â roteiro ê¢â â storyboard ê¢â â imagens extraêÂ­das ou geradas ê¢â â narraêÂ§êÂ£o ê¢â â legendas ê¢â â vêÂ­deo vertical.**

Somente depois adicionar a captura e seleêÂ§êÂ£o automêÂ¡tica de trechos de vêÂ­deos externos.

A base de tudo deve ser:

1. **Storyboard JSON versionado.**
2. **Workflow com checkpoints.**
3. **ProcedêÂªncia de cada informaêÂ§êÂ£o e mêÂ­dia.**
4. **RenderizaêÂ§êÂ£o independente da IA.**
5. **RegeneraêÂ§êÂ£o somente da parte alterada.**
6. **Adaptadores para trocar modelos e fornecedores.**

Essa arquitetura permite comeêÂ§ar simples, mas jêÂ¡ deixa preparado o caminho para uma verdadeira **mêÂ¡quina de transformar qualquer conteêÂºdo em vêÂ­deos de alcance, autoridade e venda**.

**AvaliaêÂ§êÂ£o geral do plano:** 8/10.  
**ConfianêÂ§a na arquitetura:** alta.  
**Maior êÂ¡rea de risco:** captura genêÂ©rica de vêÂ­deos de plataformas externas, por limitaêÂ§êÂµes têÂ©cnicas, jurêÂ­dicas e de acesso.  
**Primeira aêÂ§êÂ£o recomendada:** definir e implementar o schema do `Project`, `Analysis`, `Storyboard`, `Scene` e `Asset` antes de escrever os agentes ou o renderizador.
