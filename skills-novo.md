# Skills do projeto NOVO

Documentação base das skills do Claude Code disponíveis no projeto NOVO, um jogo em Unity para PC e celular.

Situação em 2026-12-24: **112 skills disponíveis**, das quais 7 já foram usadas. As outras estão instaladas para as próximas etapas.

**Conteúdo:** [O que é uma skill](#o-que-é-uma-skill) · [Origem e licença](#origem-e-licença) · [Skills já usadas](#skills-já-usadas) · [Catálogo](#catálogo) · [Cuidados](#cuidados)

## O que é uma skill

Uma skill é uma pasta com um arquivo `SKILL.md`, que ensina ao Claude um método de trabalho. Pode trazer também textos de apoio (`references/`) e programas (`scripts/`).

- **Uso automático:** o Claude lê a descrição de cada skill e abre a que combina com o pedido.
- **Uso manual:** digite `/nome-da-skill`. Nas que vêm de plugin, `/plugin:nome-da-skill`, por exemplo `/superpowers:brainstorming`.
- **Onde ficam:** as do projeto, em `.claude/skills/`; as de plugin são ativadas em `.claude/settings.json`.

## Origem e licença

| Grupo | Skills | Repositório | Licença | Instalação |
|---|---:|---|---|---|
| Game Studios | 54 | [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | MIT | pasta do projeto |
| Blender | 30 | [RobLe3/cc-blender-skill](https://github.com/RobLe3/cc-blender-skill) | MIT | pasta do projeto |
| Gamedev Skills | 4 | [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | Apache 2.0 | pasta do projeto |
| Ponytail | 3 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | MIT | pasta do projeto |
| Mobile Game UI | 1 | [ahmed1921/mobile-game-ui-skill](https://github.com/ahmed1921/mobile-game-ui-skill) | MIT | pasta do projeto |
| Music Skill | 1 | [owoevan-dev/music-skill](https://github.com/owoevan-dev/music-skill) | MIT; 3 scripts em GPL 3.0 | pasta do projeto (0.17.0) |
| SFX Skill | 1 | [owoevan-dev/sfx-skill](https://github.com/owoevan-dev/sfx-skill) | MIT | pasta acima do projeto (0.5.2) |
| Superpowers | 15 | [obra/superpowers](https://github.com/obra/superpowers) | MIT | plugin do projeto (7.1.0) |
| Ambition Lenses | 1 | [JamesFincher/ambition-lenses](https://github.com/JamesFincher/ambition-lenses) | MIT | plugin do projeto (1.1.1) |
| Unity | 1, com 38 guias | [Unity-Technologies/unity-agent-plugin](https://github.com/Unity-Technologies/unity-agent-plugin) | Unity Companion License | plugin do projeto (0.1.12-beta) |
| Reference to Game | 1 | [gokayfem/reference-to-game](https://github.com/gokayfem/reference-to-game) | MIT | plugin do usuário (0.1.0) |

## Skills já usadas

### `superpowers:using-superpowers`

- **Para que serve:** faz o Claude procurar a skill certa antes de responder ou agir.
- **Quando entra:** sozinha, no início de cada sessão.
- **Regra principal:** skills de processo (planejar, depurar) vêm antes das de execução. Pedidos diretos do usuário valem mais que qualquer skill.

### `superpowers:brainstorming`

- **Para que serve:** descobrir o que a pessoa quer, e por quê, antes de construir.
- **Quando usar:** ao criar algo novo ou mudar um comportamento.
- **Como funciona:**
  1. lê o que já existe, para não perguntar o que o projeto já responde;
  2. apresenta os caminhos possíveis, e a pessoa escolhe um;
  3. escreve o documento de design;
  4. pede a aprovação do documento;
  5. passa para a `writing-plans`.
- **Exceção:** pedidos pequenos e claros são feitos direto.

### `superpowers:writing-plans`

- **Para que serve:** transformar um design aprovado em plano de execução.
- **Quando usar:** em trabalhos de várias etapas, antes de mexer no código.
- **Como funciona:** define os arquivos e a função de cada um, divide o trabalho em tarefas que podem ser testadas sozinhas e descreve passos com resultado verificável.
- **Resultado:** um arquivo em `docs/superpowers/plans/AAAA-MM-DD-nome.md`. A execução fica com a `executing-plans` ou a `subagent-driven-development`.

### `ambition-lenses:ambition-lenses`

- **Para que serve:** elevar a qualidade do trabalho e evitar erros comuns de IA, como dar por pronto o que não foi testado ou inventar informações.
- **Quando usar:** no início de qualquer tarefa que não seja trivial.
- **Como funciona:** olha a tarefa por quatro lados: velocidade, objetivo final, profundidade técnica e ideias de outras áreas. Depois constrói em passos pequenos e confere cada um.
- **Limite:** o que é barato entra no trabalho; o que é caro é só oferecido.

### `ponytail`

- **Para que serve:** resolver o problema inteiro com o mínimo de código novo.
- **Quando usar:** em qualquer tarefa de código.
- **Como funciona:** para na primeira opção que resolve: não fazer, usar o que o projeto já tem, usar a linguagem ou a plataforma, usar uma dependência já instalada, escrever uma linha e, por último, escrever o mínimo.
- **Nunca corta:** validação, segurança, acessibilidade, proteção contra perda de dados e o que foi pedido.
- **Níveis:** `/ponytail lite`, `/ponytail full` (padrão) e `/ponytail ultra`. Para sair: "stop ponytail".

### `game-feel`

- **Para que serve:** dar peso e impacto às ações do jogo, com tremor de tela, pausa no golpe, movimentos suaves e recuo.
- **Quando usar:** quando a ação já funciona, mas parece fraca.
- **Como funciona:** cada evento recebe um nível, e o nível define a força do efeito.

| Nível | Tremor | Pausa no golpe | Partículas | Exemplos |
|---|:---:|:---:|:---:|---|
| Pequeno | 0,10–0,20 | nenhuma | 0–4 | passo, moeda |
| Médio | 0,30–0,50 | 0,04–0,06 s | 6–12 | golpe normal, coleta |
| Grande | 0,70–1,00 | 0,10–0,15 s | 20–40 | crítico, golpe de chefe, morte |

- **Acessibilidade:** o jogo deve permitir reduzir tremor, clarões e movimento de câmera.

### `mobile-game-ui`

- **Para que serve:** desenhar telas de jogo de celular e montá-las no Unity.
- **Quando usar:** em menus, telas de luta, coleção, loja, resultado e ícones.
- **Como funciona:** define o contexto, consulta as convenções do gênero, fixa o sistema visual, desenha ícones e movimento, faz um modelo em HTML e o confere. Só monta no Unity depois da aprovação.
- **Regras centrais:** uma ação principal por tela, cores com significado fixo, centro livre durante a luta e botões de pelo menos 44 pt.

## Catálogo

**✔** indica as já usadas. **Manual** indica as que só rodam quando a pessoa as chama.

### Planejamento e método de trabalho

**Superpowers** (chamar com `superpowers:` antes do nome)

| Skill | Para que serve |
|---|---|
| `using-superpowers` ✔ | Procurar a skill certa antes de agir |
| `brainstorming` ✔ | Entender o pedido e aprovar o design antes de construir |
| `writing-plans` ✔ | Escrever o plano de execução |
| `executing-plans` | Executar um plano na própria conversa |
| `subagent-driven-development` | Executar um plano com subagentes |
| `dispatching-parallel-agents` | Dividir tarefas independentes entre agentes |
| `test-driven-development` | Escrever o teste antes do código |
| `systematic-debugging` | Achar a causa de um erro antes de corrigir |
| `verification-before-completion` | Conferir de fato antes de dizer que está pronto |
| `requesting-code-review` | Pedir revisão do trabalho feito |
| `receiving-code-review` | Avaliar com rigor as críticas de uma revisão |
| `using-git-worktrees` | Trabalhar em uma cópia isolada do projeto |
| `finishing-a-development-branch` | Decidir como integrar um trabalho concluído |
| `writing-skills` | Criar e testar skills |
| `diagnosing-superpowers` | Descobrir por que uma sessão foi mal |

**Ambition Lenses e Ponytail**

| Skill | Para que serve |
|---|---|
| `ambition-lenses` ✔ | Elevar a qualidade e evitar erros comuns de IA (chamar com `ambition-lenses:`) |
| `ponytail` ✔ | Resolver com o mínimo de código |
| `ponytail-review` | Revisar uma mudança |
| `ponytail-audit` | Avaliar a qualidade do projeto inteiro |

### Estúdio de jogos (Game Studios)

**Início e direção**

| Skill | Para que serve |
|---|---|
| `start` | Orientar quem está começando |
| `next-step` | Dizer qual é o próximo passo |
| `brainstorm` | Encontrar e escolher um conceito de jogo |
| `prototype` | Criar um protótipo jogável para testar uma ideia |
| `vertical-slice` | Validar um trecho completo do jogo antes da produção |
| `setup-engine` | Definir o motor e a versão |
| `project-settings` | Ver ou mudar uma configuração do projeto |
| `project-stage-detect` | Descobrir em que etapa o projeto está |
| `gate-check` | Verificar se dá para avançar de etapa |
| `scope-check` | Detectar aumento de escopo |
| `cut` | Propor cortes para terminar o jogo |
| `adopt` | Avaliar um projeto existente e planejar a migração |

**Design**

| Skill | Para que serve |
|---|---|
| `map-systems` | Dividir o conceito em sistemas e ordenar o trabalho |
| `design-system` | Escrever o documento de um sistema |
| `quick-design` | Especificar uma mudança pequena |
| `design-review` | Revisar um documento de design |
| `review-all-gdds` | Procurar contradições entre todos os documentos |
| `consistency-check` | Achar valores conflitantes entre documentos |
| `propagate-design-change` | Achar decisões técnicas vencidas após mudar o design |
| `balance-check` | Achar problemas de equilíbrio e economia |
| `content-audit` | Comparar o conteúdo planejado com o feito |
| `reverse-document` | Escrever a documentação a partir do código |

**Arte e telas**

| Skill | Para que serve |
|---|---|
| `art-bible` | Definir a identidade visual |
| `asset-spec` | Especificar cada peça de arte |
| `asset-audit` | Conferir nomes, tamanhos e formatos dos arquivos |
| `ux-design` | Especificar telas e fluxos |
| `ux-review` | Revisar a especificação de telas |

**Arquitetura e código**

| Skill | Para que serve |
|---|---|
| `create-architecture` | Escrever o plano da arquitetura |
| `architecture-decision` | Registrar uma decisão técnica |
| `architecture-review` | Conferir se as decisões cobrem o design |
| `create-control-manifest` | Resumir as regras de código por sistema |
| `tech-debt` | Listar e priorizar dívidas técnicas |
| `perf-profile` | Medir o desempenho e achar gargalos |
| `security-audit` | Procurar falhas de segurança e trapaças |

**Testes e qualidade**

| Skill | Para que serve |
|---|---|
| `test-setup` | Preparar os testes automáticos |
| `test-helpers` | Criar apoio para os testes |
| `test-evidence-review` | Avaliar a qualidade dos testes |
| `test-flakiness` | Achar testes instáveis |
| `regression-suite` | Conferir se erros corrigidos têm teste |
| `qa-plan` | Planejar os testes de um ciclo |
| `smoke-check` | Fazer o teste rápido do essencial |
| `soak-test` | Testar sessões longas |
| `playtest-report` | Organizar os resultados de teste com jogadores |
| `bug-report` | Registrar um erro |
| `bug-triage` | Priorizar os erros abertos |

**Lançamento**

| Skill | Para que serve |
|---|---|
| `localize` | Preparar traduções |
| `release-checklist` | Conferir tudo antes de publicar |
| `launch-checklist` (manual) | Conferir o lançamento em todas as áreas |
| `day-one-patch` (manual) | Preparar a correção do dia do lançamento |
| `hotfix` (manual) | Fazer uma correção de emergência |
| `patch-notes` | Escrever as novidades para os jogadores |
| `write-changelog` | Escrever o histórico de mudanças |

**Manutenção das skills**

| Skill | Para que serve |
|---|---|
| `skill-test` | Validar uma skill |
| `skill-improve` | Melhorar uma skill e testar de novo |

### Sistemas de jogo e interface

| Skill | Grupo | Para que serve |
|---|---|---|
| `game-feel` ✔ | Gamedev Skills | Dar impacto às ações |
| `rpg` | Gamedev Skills | Atributos, experiência, dano, itens e missões |
| `save-systems` | Gamedev Skills | Salvar e carregar sem corromper o progresso |
| `unity-build-size` | Gamedev Skills | Reduzir o tamanho do jogo exportado |
| `mobile-game-ui` ✔ | Mobile Game UI | Desenhar telas de celular e montá-las no Unity |
| `reference-to-game` | Reference to Game | Criar um jogo a partir de referências (chamar com `reference-to-game:`) |

### Som

| Skill | Para que serve |
|---|---|
| `music-production` | Compor música instrumental original |
| `sound-effects` | Criar efeitos sonoros por camadas |

### Blender

**Produção geral**

| Skill | Para que serve |
|---|---|
| `text-to-blender` | Controlar o Blender por texto |
| `blender-pro-workflow` | Seguir a ordem de produção de uma cena |
| `blender-modeling` | Modelar |
| `blender-materials` | Criar materiais |
| `blender-uv-texturing` | Aplicar texturas |
| `blender-lighting` | Iluminar |
| `blender-cameras` | Posicionar e animar câmeras |
| `blender-animation` | Animar |
| `blender-rendering` | Renderizar |
| `blender-export` | Exportar para motores de jogo e outros formatos |
| `blender-skill-harmonizer` | Coordenar várias skills do Blender |

**Reconstrução a partir de imagens**

| Skill | Para que serve |
|---|---|
| `reference-to-3d` | Criar um modelo fiel a uma referência |
| `wireframe-to-3d` | Transformar um desenho técnico em modelo 3D |
| `mascot-logo-reconstruction` | Reconstruir mascotes e logotipos |
| `source-part-segmentation` | Separar as partes de uma imagem |
| `contour-to-mesh` | Criar a malha a partir do contorno |
| `orthographic-registration` | Alinhar as vistas de frente, lado, costas e topo |
| `multiview-constraint-solver` | Verificar se as vistas são compatíveis entre si |

**Texturas e efeitos**

| Skill | Para que serve |
|---|---|
| `atlas-uv-fitting` | Encaixar cada parte na sua área da textura |
| `closed-surface-uv-coverage` | Cobrir o modelo inteiro, com costas e laterais |
| `texture-driven-mesh-fitting` | Ajustar a malha ao contorno da textura |
| `texture-state-animation` | Animar a troca entre texturas |
| `orbital-hud-motion` | Animar círculos e auras em volta de um modelo |

**Conferência e correção**

| Skill | Para que serve |
|---|---|
| `reference-analysis-validator` | Medir a fidelidade à referência |
| `reference-look-calibration` | Igualar cores, luz e brilho aos da referência |
| `multiview-fit-loop` | Comparar e ajustar até todas as vistas baterem |
| `landmark-fit-repair` | Corrigir usando pontos marcados |
| `fit-repair-optimizer` | Ordenar as correções |
| `animation-quality-gate` | Aprovar ou recusar uma animação |
| `quality-refinement-autoloop` | Repetir o ciclo de melhoria quando o resultado é fraco |

### Unity

O plugin oficial tem uma única skill, `unity:using-unity`. Ela funciona como índice e abre um destes 38 guias, conforme o pedido:

| Área | Guias |
|---|---|
| Projeto e editor | `new-unity-project`, `unity-cli`, `unity-pipeline`, `unity-package-management`, `generate-editor-search-query`, `project-auditor-fixes`, `manage-cloud-build`, `build-gtk` |
| Jogo e física | `craft-game-floors`, `create-2d-physics`, `fix-3d-physics-collisions`, `initialize-ai-navigation`, `edit-terrain`, `create-xr` |
| Arte 2D | `configure-2d-pixel-perfect`, `create-tile-palette-or-rule-tiles`, `manage-sprite-atlas`, `sprite-editor`, `sprite-segment-3x3grid` |
| Telas e texto | `create-ui`, `optimize-text-mesh-pro`, `localize-unity-project` |
| Imagem e efeitos | `urp-postprocessing`, `migrate-birp-to-urp`, `shader-graph-create-custom-node`, `validate-urp-render-graph-renderer-feature` |
| Som e voz | `optimize-audio`, `route-audio-to-mixer-groups`, `setup-vivox-voice-chat` |
| Desempenho | `analyze-profiler-captures`, `optimize-web` |
| Online e venda | `build-live-game`, `build-multiplayer-game`, `implement-in-app-purchases`, `levelplay-unity-integration`, `instrument-game-telemetry` |
| Modelos técnicos (CAD) | `import-and-optimize-cad-models`, `transform-cli` |

## Cuidados

- **Nomes parecidos:** `brainstorm` (Game Studios) procura um conceito de jogo; `superpowers:brainstorming` esclarece qualquer pedido antes de construir.
- **GPL na `music-production`:** os scripts `surge_host.py`, `surgefx_host.py` e `vst3_host.py` são GPL 3.0. Podem ser usados como ferramenta no computador, mas o código deles não deve entrar em um jogo de código fechado.
- **Licença do plugin da Unity:** vale para projetos que dependem da Unity.
- **Materiais de terceiros:** a licença da skill não cobre os sons, modelos e imagens baixados com ela. Confira a licença de cada arquivo.
- **Fonte principal:** este documento é um resumo. Em caso de dúvida, vale o `SKILL.md` de cada repositório.
