# Content2Video ARCKHÉ

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Delegado: aplicaÃ§Ã£o Node.js local com interface web responsiva e dependÃªncias mÃ­nimas, escolhida para instalaÃ§Ã£o e teste rÃ¡pidos na rede local.

## Users

Uso pessoal do proprietÃ¡rio do projeto, em computador ou outro dispositivo conectado Ã  mesma rede local, para transformar links de sites e matÃ©rias em vÃ­deos curtos.

## Product Purpose

Receber uma URL, gerar roteiro, narraÃ§Ã£o e composiÃ§Ã£o visual, permitir revisÃ£o e ediÃ§Ã£o e entregar um MP4 pronto para publicaÃ§Ã£o.

## Positioning

Une geraÃ§Ã£o orientada por link, padrÃµes editoriais ARCKHÉ, ediÃ§Ã£o no HyperFrames e renderizaÃ§Ã£o local em um fluxo Ãºnico e visÃ­vel.

## Operating Context

A aplicaÃ§Ã£o roda em `192.168.2.99:3080`, reutiliza o OAuth salvo no Codex CLI por padrÃ£o, aceita OpenAI API opcional pelo `.env`, cria projetos locais dentro de `output/content2video/` e entrega arquivos em `renders/`.

## Capabilities and Constraints

- Sem login de usuÃ¡rios; acesso restrito Ã  rede local.
- Uma URL HTTP ou HTTPS inicia a geraÃ§Ã£o em 9:16 ou 16:9.
- DuraÃ§Ã£o alvo de 60 segundos, com tolerÃ¢ncia de 30%.
- PortuguÃªs brasileiro usa Edge TTS com `pt-BR-FranciscaNeural`.
- Formato padrÃ£o vertical 1080 Ã— 1920 a 30 fps.
- Nota mÃ­nima de qualidade: 8.
- A ediÃ§Ã£o visual Ã© feita no HyperFrames Studio.
- Um projeto pode ser editado por prompt ou duplicado e adaptado sem alterar o original.
- Jobs exibem fases e podem ser cancelados com preservaÃ§Ã£o dos arquivos jÃ¡ produzidos.
- A renderizaÃ§Ã£o final ocorre depois de aprovaÃ§Ã£o explÃ­cita.

## Brand Commitments

Nome Content2Video ARCKHÉ. Preservar o padrÃ£o editorial ARCKHÉ e a consistÃªncia de voz, tÃ­tulos e margens jÃ¡ definidos em `AGENTS.md` e `config/production-defaults.json`.

## Evidence on Hand

- Projetos HyperFrames locais em `output/content2video/`.
- VÃ­deo promocional ARCKHÉ e seus ativos em `output/content2video/ARCKHÉ-club-promo/`.
- Plano original em `docs/plano_content2video_ARCKHÉ.md`.
- Defaults executÃ¡veis em `config/production-defaults.json` e `.env`.

## Product Principles

- Um link deve iniciar o trabalho sem exigir conhecimento tÃ©cnico.
- O estado de cada etapa deve permanecer visÃ­vel.
- Editar, aprovar, renderizar e baixar devem ser aÃ§Ãµes inequÃ­vocas.
- Voz, idioma, duraÃ§Ã£o e Ã¡rea segura devem ser previsÃ­veis por padrÃ£o.
- Falhas devem explicar o problema e a recuperaÃ§Ã£o possÃ­vel.

## Accessibility & Inclusion

Interface responsiva, navegÃ¡vel por teclado, com foco visÃ­vel, contraste suficiente e estados que nÃ£o dependem apenas de cor.
