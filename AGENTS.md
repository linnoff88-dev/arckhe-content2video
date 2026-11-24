# PadrÃ£o Content2Video ARCKHÉ

Estas regras valem para novos vÃ­deos deste repositÃ³rio. NÃ£o altere vÃ­deos existentes apenas para adequÃ¡-los ao padrÃ£o; faÃ§a isso somente quando o usuÃ¡rio pedir uma correÃ§Ã£o retroativa.

## Voz e idioma

- O idioma de saÃ­da, e nÃ£o o idioma da fonte, determina a voz da narraÃ§Ã£o.
- Para saÃ­da em portuguÃªs brasileiro, use sempre `edge-tts` com `pt-BR-FranciscaNeural`.
- Mantenha a mesma voz em todas as cenas, regeneraÃ§Ãµes e versÃµes de um projeto.
- Uma pÃ¡gina ou artigo em inglÃªs traduzido para portuguÃªs continua usando a voz brasileira padrÃ£o.
- SÃ³ troque o idioma ou a voz quando o usuÃ¡rio pedir explicitamente. Ao trocar o idioma, escolha uma voz nativa desse idioma e mantenha-a no vÃ­deo inteiro.
- Registre `language`, `voice_provider` e `voice_id` no briefing e nos metadados antes de gerar o Ã¡udio. NÃ£o use uma voz genÃ©rica ou estrangeira como fallback silencioso.

## Manchetes e tÃ­tulos

- Em 9:16, mantenha todo tÃ­tulo principal dentro de 7,5% de margem lateral e 6% de margem vertical. A largura mÃ¡xima Ã© 85% do quadro e a altura mÃ¡xima recomendada do bloco Ã© 24%.
- FaÃ§a o ajuste depois de `document.fonts.ready`; uma fonte substituta nÃ£o serve como prova de encaixe.
- Se o tÃ­tulo nÃ£o couber, nesta ordem: quebre a linha por sentido, reduza responsivamente o tamanho e compacte levemente o tracking. Nunca corte, esconda ou deixe texto escapar do quadro.
- Valide a caixa real do tÃ­tulo com `getBoundingClientRect()` no estado de maior escala da animaÃ§Ã£o, nÃ£o apenas no quadro parado.
- A auditoria deve incluir inÃ­cio, pico e fim de cada animaÃ§Ã£o de manchete. Qualquer pixel fora da Ã¡rea segura bloqueia a prÃ©via.

Os valores executÃ¡veis ficam em `config/production-defaults.json`.

## DiretÃ³rio de saÃ­da

- Todo projeto de vÃ­deo Ã© local e deve ser criado em `output/content2video/`.
- NÃ£o rastreie no Git o conteÃºdo de `videos/` nem de `output/content2video/`.
