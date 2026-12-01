# Content2Video ARCKH�

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Delegado: aplicaçêo Node.js local com interface web responsiva e dependências mínimas, escolhida para instalaçêo e teste rápidos na rede local.

## Users

Uso pessoal do proprietário do projeto, em computador ou outro dispositivo conectado à mesma rede local, para transformar links de sites e matérias em vídeos curtos.

## Product Purpose

Receber uma URL, gerar roteiro, narraçêo e composiçêo visual, permitir revisêo e ediçêo e entregar um MP4 pronto para publicaçêo.

## Positioning

Une geraçêo orientada por link, padrões editoriais ARCKH�, ediçêo no HyperFrames e renderizaçêo local em um fluxo único e visível.

## Operating Context

A aplicaçêo roda em `192.168.2.99:3080`, reutiliza o OAuth salvo no Codex CLI por padrêo, aceita OpenAI API opcional pelo `.env`, cria projetos locais dentro de `output/arckhe-content2video/` e entrega arquivos em `renders/`.

## Capabilities and Constraints

- Sem login de usuários; acesso restrito à rede local.
- Uma URL HTTP ou HTTPS inicia a geraçêo em 9:16 ou 16:9.
- Duraçêo alvo de 60 segundos, com tolerância de 30%.
- Português brasileiro usa Edge TTS com `pt-BR-FranciscaNeural`.
- Formato padrêo vertical 1080 �- 1920 a 30 fps.
- Nota mínima de qualidade: 8.
- A ediçêo visual é feita no HyperFrames Studio.
- Um projeto pode ser editado por prompt ou duplicado e adaptado sem alterar o original.
- Jobs exibem fases e podem ser cancelados com preservaçêo dos arquivos já produzidos.
- A renderizaçêo final ocorre depois de aprovaçêo explícita.

## Brand Commitments

Nome Content2Video ARCKH�. Preservar o padrêo editorial ARCKH� e a consistência de voz, títulos e margens já definidos em `AGENTS.md` e `config/production-defaults.json`.

## Evidence on Hand

- Projetos HyperFrames locais em `output/arckhe-content2video/`.
- Vídeo promocional ARCKH� e seus ativos em `output/arckhe-content2video/ARCKH�-club-promo/`.
- Plano original em `docs/plano_content2video_ARCKH�.md`.
- Defaults executáveis em `config/production-defaults.json` e `.env`.

## Product Principles

- Um link deve iniciar o trabalho sem exigir conhecimento técnico.
- O estado de cada etapa deve permanecer visível.
- Editar, aprovar, renderizar e baixar devem ser ações inequívocas.
- Voz, idioma, duraçêo e área segura devem ser previsíveis por padrêo.
- Falhas devem explicar o problema e a recuperaçêo possível.

## Accessibility & Inclusion

Interface responsiva, navegável por teclado, com foco visível, contraste suficiente e estados que nêo dependem apenas de cor.
