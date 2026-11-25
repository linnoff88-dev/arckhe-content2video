# Roadmap do Content2Video

## Convençêo de versêo

A versêo pública usa `vMAJOR.RECURSO.CORRE�?�fO`, começando em `v1.00.00`.

- RECURSO (`xx`) sobe quando uma funcionalidade é entregue e CORRE�?�fO volta a `00`.
- CORRE�?�fO (`yy`) sobe a cada conserto sem mudança funcional.
- MAJOR só muda quando houver uma evoluçêo grande ou incompatível; ao chegar em `v2`, os outros campos voltam a `00`.
- O `package.json` mantém a forma numérica equivalente, sem zeros à esquerda, e a interface aplica a apresentaçêo com dois dígitos.

## Próximos recursos

### Versões mais avançadas

- [ ] Integrar provedores de vídeo generativo e apresentadores.
  - Permitir escolher por cena entre HyperFrames, clipe de IA, avatar, imagem animada e mídia do usuário.
  - Registrar provedor, modelo, duraçêo, situaçêo e identificador externo de cada solicitaçêo.
  - Manter fallback para HyperFrames ou mídia local quando a geraçêo externa falhar.
  - Tratar autenticaçêo, limites, cancelamento, repetiçêo e falhas de cada provedor sem expor chaves na interface.

- [ ] Medir e mostrar o custo em créditos de cada etapa da produçêo.
  - Exibir créditos consumidos por fase e o total acumulado do trabalho.
  - Separar custos de geraçêo, mídia, voz, validaçêo, renderizaçêo e CTA quando o provedor fornecer esses dados.
  - Mostrar uma estimativa antes de iniciar e o custo real depois da conclusêo.
  - Registrar os valores no histórico do trabalho para comparaçêo entre versões e formatos.

- [x] Permitir cancelar uma geraçêo ou renderizaçêo em andamento pela interface.
  - O botêo **Cancelar** aparece somente em trabalhos canceláveis.
  - Processos filhos do Codex, HyperFrames, navegador e FFmpeg sêo encerrados em grupo.
  - O estado final `cancelled` permanece separado de `failed`.
  - Os arquivos já produzidos sêo preservados para inspeçêo ou retomada.
  - Há confirmaçêo antes do cancelamento e fallback de encerramento forçado.
- [x] Exibir as fases de geraçêo, cópia, ediçêo e renderizaçêo.
- [x] Editar um projeto existente por prompt sem remover o editor visual.
- [x] Criar uma cópia adaptada por instruçêo, preservando o original.
- [x] Escolher entre os formatos 9:16 e 16:9.

Recursos entregues na versêo `v1.01.00`.

### v1.02.00

- [x] Registrar o início e o fim de cada fase do trabalho.
- [x] Mostrar a duraçêo de cada etapa e o tempo total na interface.
- [x] Continuar atualizando o relógio da etapa ativa durante a produçêo.

### v1.03.00

- [x] Oferecer CTA ARCKH� AI opcional na criaçêo, ediçêo e cópia, marcado por padrêo.
- [x] Salvar a preferência de CTA nos metadados de cada projeto.
- [x] Preparar encerramentos próprios para 9:16 e 16:9.
- [x] Anexar automaticamente o CTA ao final do MP4 aprovado, sem alterar a composiçêo editável.
- [x] Mostrar **Adicionando CTA** como etapa da renderizaçêo.
- [x] Documentar a arquitetura e deixar explícito que a versêo atual nêo integra geraçêo externa de clipes ou avatares.

### v1.04.00

- [x] Preservar checkpoints de renderizaçêo quando uma tentativa falhar ou for cancelada.
- [x] Permitir **Continuar de onde parou**, reutilizando validaçêo, render e CTA já concluídos.
- [x] Permitir **Refazer render completo** como escolha explícita.
- [x] Identificar na interface as fases reutilizadas.
- [x] Criar a pasta `renders/` antes de salvar o MP4 final.

### v1.05.00

- [x] Permitir escolher o jeito de falar na criaçêo: popular, natural ou técnico.
- [x] Usar **Popular e simples** como padrêo para facilitar a assimilaçêo pelo público geral.
- [x] Permitir escolher ritmo de fala calmo, natural ou rápido.
- [x] Registrar estilo, ritmo e taxa da voz no briefing e nos metadados antes do áudio.
- [x] Preservar estilo e ritmo nas edições, cópias e regenerações.

### v1.06.00

- [x] Trocar os seletores de estilo e ritmo por dropdowns compactos e acessíveis.
- [x] Permitir informar um objetivo editorial além do link de origem.
- [x] Usar o objetivo para orientar público, recorte e mensagem sem inventar fatos fora da fonte.
- [x] Registrar o objetivo no briefing e nos metadados do projeto.

## Correções entregues

### v1.01.01

- [x] Tornar o play da capa clicável para abrir a prévia e revisêo.
- [x] Renomear a açêo visual para **Abrir editor**.
- [x] Adicionar os atalhos **Continuar de onde parou** e **Corrigir e validar** à ediçêo por prompt.

### v1.01.02

- [x] Mostrar play somente quando existe MP4 pronto e reproduzir o arquivo diretamente.
- [x] Exibir a situaçêo do projeto: fase ativa, **Aguardando revisêo** ou **Pronto para assistir**.

### v1.01.03

- [x] Nêo liberar editor, ediçêo, cópia ou render enquanto o projeto estiver em produçêo.
- [x] Derivar a fase visível da atividade mais recente para nêo anunciar validaçêo durante a criaçêo das cenas.
- [x] Recusar como concluída uma produçêo cujo `index.html` ainda seja apenas a composiçêo inicial vazia.
- [x] Evitar a falha de sandbox do Codex nas próximas execuções autônomas.
