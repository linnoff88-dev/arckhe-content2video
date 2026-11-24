# Roadmap do Content2Video

## ConvenÃ§Ã£o de versÃ£o

A versÃ£o pÃºblica usa `vMAJOR.RECURSO.CORREÃ‡ÃƒO`, comeÃ§ando em `v1.00.00`.

- RECURSO (`xx`) sobe quando uma funcionalidade Ã© entregue e CORREÃ‡ÃƒO volta a `00`.
- CORREÃ‡ÃƒO (`yy`) sobe a cada conserto sem mudanÃ§a funcional.
- MAJOR sÃ³ muda quando houver uma evoluÃ§Ã£o grande ou incompatÃ­vel; ao chegar em `v2`, os outros campos voltam a `00`.
- O `package.json` mantÃ©m a forma numÃ©rica equivalente, sem zeros Ã  esquerda, e a interface aplica a apresentaÃ§Ã£o com dois dÃ­gitos.

## PrÃ³ximos recursos

### VersÃµes mais avanÃ§adas

- [ ] Integrar provedores de vÃ­deo generativo e apresentadores.
  - Permitir escolher por cena entre HyperFrames, clipe de IA, avatar, imagem animada e mÃ­dia do usuÃ¡rio.
  - Registrar provedor, modelo, duraÃ§Ã£o, situaÃ§Ã£o e identificador externo de cada solicitaÃ§Ã£o.
  - Manter fallback para HyperFrames ou mÃ­dia local quando a geraÃ§Ã£o externa falhar.
  - Tratar autenticaÃ§Ã£o, limites, cancelamento, repetiÃ§Ã£o e falhas de cada provedor sem expor chaves na interface.

- [ ] Medir e mostrar o custo em crÃ©ditos de cada etapa da produÃ§Ã£o.
  - Exibir crÃ©ditos consumidos por fase e o total acumulado do trabalho.
  - Separar custos de geraÃ§Ã£o, mÃ­dia, voz, validaÃ§Ã£o, renderizaÃ§Ã£o e CTA quando o provedor fornecer esses dados.
  - Mostrar uma estimativa antes de iniciar e o custo real depois da conclusÃ£o.
  - Registrar os valores no histÃ³rico do trabalho para comparaÃ§Ã£o entre versÃµes e formatos.

- [x] Permitir cancelar uma geraÃ§Ã£o ou renderizaÃ§Ã£o em andamento pela interface.
  - O botÃ£o **Cancelar** aparece somente em trabalhos cancelÃ¡veis.
  - Processos filhos do Codex, HyperFrames, navegador e FFmpeg sÃ£o encerrados em grupo.
  - O estado final `cancelled` permanece separado de `failed`.
  - Os arquivos jÃ¡ produzidos sÃ£o preservados para inspeÃ§Ã£o ou retomada.
  - HÃ¡ confirmaÃ§Ã£o antes do cancelamento e fallback de encerramento forÃ§ado.
- [x] Exibir as fases de geraÃ§Ã£o, cÃ³pia, ediÃ§Ã£o e renderizaÃ§Ã£o.
- [x] Editar um projeto existente por prompt sem remover o editor visual.
- [x] Criar uma cÃ³pia adaptada por instruÃ§Ã£o, preservando o original.
- [x] Escolher entre os formatos 9:16 e 16:9.

Recursos entregues na versÃ£o `v1.01.00`.

### v1.02.00

- [x] Registrar o inÃ­cio e o fim de cada fase do trabalho.
- [x] Mostrar a duraÃ§Ã£o de cada etapa e o tempo total na interface.
- [x] Continuar atualizando o relÃ³gio da etapa ativa durante a produÃ§Ã£o.

### v1.03.00

- [x] Oferecer CTA ARCKHÉ AI opcional na criaÃ§Ã£o, ediÃ§Ã£o e cÃ³pia, marcado por padrÃ£o.
- [x] Salvar a preferÃªncia de CTA nos metadados de cada projeto.
- [x] Preparar encerramentos prÃ³prios para 9:16 e 16:9.
- [x] Anexar automaticamente o CTA ao final do MP4 aprovado, sem alterar a composiÃ§Ã£o editÃ¡vel.
- [x] Mostrar **Adicionando CTA** como etapa da renderizaÃ§Ã£o.
- [x] Documentar a arquitetura e deixar explÃ­cito que a versÃ£o atual nÃ£o integra geraÃ§Ã£o externa de clipes ou avatares.

### v1.04.00

- [x] Preservar checkpoints de renderizaÃ§Ã£o quando uma tentativa falhar ou for cancelada.
- [x] Permitir **Continuar de onde parou**, reutilizando validaÃ§Ã£o, render e CTA jÃ¡ concluÃ­dos.
- [x] Permitir **Refazer render completo** como escolha explÃ­cita.
- [x] Identificar na interface as fases reutilizadas.
- [x] Criar a pasta `renders/` antes de salvar o MP4 final.

### v1.05.00

- [x] Permitir escolher o jeito de falar na criaÃ§Ã£o: popular, natural ou tÃ©cnico.
- [x] Usar **Popular e simples** como padrÃ£o para facilitar a assimilaÃ§Ã£o pelo pÃºblico geral.
- [x] Permitir escolher ritmo de fala calmo, natural ou rÃ¡pido.
- [x] Registrar estilo, ritmo e taxa da voz no briefing e nos metadados antes do Ã¡udio.
- [x] Preservar estilo e ritmo nas ediÃ§Ãµes, cÃ³pias e regeneraÃ§Ãµes.

### v1.06.00

- [x] Trocar os seletores de estilo e ritmo por dropdowns compactos e acessÃ­veis.
- [x] Permitir informar um objetivo editorial alÃ©m do link de origem.
- [x] Usar o objetivo para orientar pÃºblico, recorte e mensagem sem inventar fatos fora da fonte.
- [x] Registrar o objetivo no briefing e nos metadados do projeto.

## CorreÃ§Ãµes entregues

### v1.01.01

- [x] Tornar o play da capa clicÃ¡vel para abrir a prÃ©via e revisÃ£o.
- [x] Renomear a aÃ§Ã£o visual para **Abrir editor**.
- [x] Adicionar os atalhos **Continuar de onde parou** e **Corrigir e validar** Ã  ediÃ§Ã£o por prompt.

### v1.01.02

- [x] Mostrar play somente quando existe MP4 pronto e reproduzir o arquivo diretamente.
- [x] Exibir a situaÃ§Ã£o do projeto: fase ativa, **Aguardando revisÃ£o** ou **Pronto para assistir**.

### v1.01.03

- [x] NÃ£o liberar editor, ediÃ§Ã£o, cÃ³pia ou render enquanto o projeto estiver em produÃ§Ã£o.
- [x] Derivar a fase visÃ­vel da atividade mais recente para nÃ£o anunciar validaÃ§Ã£o durante a criaÃ§Ã£o das cenas.
- [x] Recusar como concluÃ­da uma produÃ§Ã£o cujo `index.html` ainda seja apenas a composiÃ§Ã£o inicial vazia.
- [x] Evitar a falha de sandbox do Codex nas prÃ³ximas execuÃ§Ãµes autÃ´nomas.
