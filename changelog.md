# Changelog

## [2026-07-16] — v0.4.4

- A apresentação das partidas ganhou feedback de perigo, coleta, explosão, resultado de rodada e estado das equipes sem alterar as regras canônicas.
- Launcher, seleção de personagem, conta, guia, HUD e labs receberam camadas visuais modulares e responsivas.
- A arena `aurora-switchyard` entrou na rotação, elevando a biblioteca pública para dez temas.
- O Bot Evolution Arena v0.1 foi incluído como módulo privado, com registro de ações, evidências de rodada e gates explícitos de confirmação.
- A automação de melhorias corrige o bloqueio do `RLock` e centraliza a validação de frescor de modelos.
- Protótipos antigos, ledgers de auditoria incompletos e artefatos dependentes de localhost foram excluídos da linha canônica.

Relatório: `DocsDev/releases/release-v0.4.4.md`.

---

## [2026-07-14] — v0.4.3

- Bots passaram a avaliar melhor saturação, retorno e segurança de powerups, chutes e detonação remota.
- Combate ganhou feedback de bomba, pickup, chama, HUD, início e resultado de rodada.
- Online/Worker receberam correções de portal, jitter, reconnect, late join, deep routes e tick.
- Launcher, responsividade, acessibilidade, idioma e Como Jogar foram refinados.
- Telemetria, temas e lifecycle tiveram contratos corrigidos; 176/176 checks e audit com 0 vulnerabilidades.
- Lab local do TRAE foi arquivado e excluído por não estar pronto para produção.

Relatório: `DocsDev/releases/release-v0.4.3.md`.

---

## [2026-07-13] — v0.4.1

- Corrigida a prioridade de direção durante key repeat e ignoradas repetições órfãs.
- Restauradas limpeza de listeners e nova tentativa de playback no gerenciador de áudio.
- Reforçados retry/UUID de telemetria, fallback de sprites e testes de onboarding/Worker.
- Excluídos o protótipo Agent API revertido e o diretório interno `.swarm`.
- Release preparada localmente sem arte, push ou deploy.

Relatório: `DocsDev/releases/release-v0.4.1.md`.

---

## [2026-07-12] — v0.4.0

- Consolidadas 20 rodadas Trae de gameplay/bots sobre `v0.3.0`.
- Recuperadas correções órfãs e snapshots úteis de input, áudio, convite, mobile e Worker.
- Melhorados telegraph, pickup/HUD, drop pool, Sudden Death e prioridades dos bots.
- Corrigida a landing para 9 arenas/4 jogadores; adicionados safe areas, robots e sitemap.
- Worker ganhou cache de erro correto, arena ativa em memória e admin analytics sem leitura duplicada.
- Agent-First foi preservado como protótipo e adiado por riscos arquiteturais comprovados.
- Validação: 136/136 checks, build, audit, Wrangler dry-run e Chrome desktop/mobile.

Estado: publicado em produção nos dois domínios e validado por smoke test e paridade SHA-256 amostrada dos assets.

Relatório: `DocsDev/releases/release-v0.4.0.md`.

---

## [2026-07-10] - v0.3.0 Official Minor Release (Arenas, retomada online e combate mais legivel)

**Project:** AutoWebGame / BOMBA PvP  |  **Branch:** main  |  **State:** approved release

- Duas novas arenas: `tidal-foundry` e `ember-kiln`.
- Retomada segura de lobby/partida, cards de sala cheia/em andamento e lembretes de pronto.
- Personagem surpresa, pickup-chain guard, speed sparks, fuse curto visivel e bot revenge pressure.
- Landing/Como jogar mais acessiveis, copy comercial e recuperacao de bootstrap.
- Admin fail-closed, `ws` 8.21.0 e melhorias invisiveis de performance/qualidade.
- Validacao: build, audit de dependencias e 47/47 contratos focados.

Relatorio completo: `DocsDev/releases/release-v0.3.0.md`.

---

## [2026-07-08] - v0.2.5 Official Patch (Onboarding, QA e APIs mais rapidas)

**Project:** AutoWebGame / BOMBA  |  **Branch:** main  |  **State:** v0.2.5 release candidate

### PC vs GitHub at Release Time
- Remote latest release before patch: `v0.2.4`, published on 2026-07-08T18:42:01Z.
- `origin/main` before patch: `82222707698fbf6bbcc86ea869540e36c37d641d`.
- Local integration: selected clean post-`v0.2.4` Codex work from detached worktrees.
- Left out: direct `codex-swarm` merge and dirty worktrees `4f9a`/`58f1`.

### Summary of Changes Being Released
- Public `how-to-play.html` explains objective, controls, arena reading and first-match plan.
- Landing now links to the how-to-play guide.
- Commercial release smoke validates public promise, game route, legal pages, quick account, checkout, webhook-paid access, purchase copy and conversion telemetry.
- Worker public API routing now uses a precompiled dispatch table and has dedicated route-contract coverage.
- Release notes, JSON metadata and patch-card art were generated for the GitHub release.

### Multi-Agent Session Audit
- Codex / Ship commercial QA: tracked and integrated from detached worktree `7459d65`.
- Codex / How-to-play page: tracked and integrated from detached commits `72996ff` and `db07b4a`.
- Codex / Performance round 8: tracked and integrated from detached commits `5f9cec8` and `fcfa975`.
- Codex / codex-swarm: not integrated as a direct merge because it conflicts with current `main`.
- Claude, ZCode, Wispr Flow, OpenCode and Trae Work: no post-`v0.2.4` versioned AutoWebGame changes found in the inspected repo, branches, worktrees or `C:\Projetos\LucasOl`.

See `DocsDev/releases/release-v0.2.5.md` and `patchnotes.md` for the release notes and validation list.

---

## [2026-07-07] - v0.2.3 Official Patch (Danger, powerups e lobby solido)

**Project:** AutoWebGame / BOMBA  |  **Branch:** main  |  **State:** v0.2.3 release candidate

### PC vs GitHub at Release Time
- Remote latest release before patch: `v0.2.2`, published on 2026-07-07T02:29:41Z.
- `origin/main` before patch: `602b5d7e989a6c0238263b40252bee2853903694`.
- Local integration: `codex-swarm` through `eac1a60` plus i18n storage guard evidence from `1813b99`.
- Conflicts resolved locally in runtime, UI, docs and tests before release docs/art generation.

### Summary of Changes Being Released
- Danger adrenaline step gives vulnerable players a small burst when escaping imminent blast tiles.
- Bomb kick gameplay now includes hot fuse, crate crack and combo reward behavior.
- Short fuse, perfect start and shield breakaway add more readable tactical power-up feedback.
- Shield block and power-up collection gained richer SFX and anti-stack handling.
- Feedback dialog, username guidance, manual room-code entry and arena theme selection are clearer.
- UI/i18n/session storage and telemetry are guarded against blocked or partial browser APIs.
- Online input direction is sanitized at the authoritative latch boundary.
- Character roster loading rejects duplicated/truncated public manifests and falls back to the approved roster.
- Round-start and round-end overlays were preserved during integration and revalidated.

### Multi-Agent Session Audit
- CODEX/codex-swarm: tracked changes found across local `swarm/*` branches/worktrees and integrated.
- CODEX/i18n-storage-guard: dedicated test evidence integrated; runtime behavior covered by shared storage helper.
- Claude: no post-`v0.2.2` versioned repo changes found.
- ZCode: no post-`v0.2.2` versioned repo changes found.
- Wispr Flow: no post-`v0.2.2` versioned repo changes found.

See `DocsDev/releases/release-v0.2.3.md` and `patchnotes.md` for the release notes and validation list.

---

## [2026-07-06] - v0.2.2 Official Patch (Arena UX + lobby resilience)

**Project:** AutoWebGame / BOMBA  |  **Branch:** main  |  **State:** v0.2.2 release candidate

### PC vs GitHub at Release Time
- Local HEAD: 17 code commits ahead of `origin/main` before release docs/art generation.
- Remote latest release: `v0.2.1`, published on 2026-07-06T18:07:52Z.
- Local integration: post-`v0.2.1` `swarm/*` work was cherry-picked/combined into `main`; conflicts in overlays/scripts were resolved.

### Summary of Changes Being Released
- Local bot matches now support selectable 1/2/3 bot intensity.
- Round start cue, local result shortcuts and clearer next-action overlays improve match flow.
- Lobby setup actions now require a live socket, and invite copy/join handling is more resilient.
- Landing can show recent session context; local match chrome hides online-only controls.
- HUD now flags critical danger and recent power-up pickups.
- Input handling prevents browser scroll from game keys.
- Storage and telemetry tolerate blocked/partial localStorage.
- SFX rate limits prevent same-frame bomb/pickup stacking.
- Sprite arena theme runtime paths are fixed.

### Multi-Agent Session Audit
- CODEX/swarm: tracked changes found across local `swarm/*` branches/worktrees and integrated.
- Claude: no post-`v0.2.1` versioned repo changes found.
- ZCode: no post-`v0.2.1` versioned repo changes found.
- Wispr Flow: no post-`v0.2.1` versioned repo changes found.

See `DocsDev/releases/release-v0.2.2.md` and `patchnotes.md` for the release notes and validation list.

---

## [2026-07-06] - v0.2.1 Official Patch (Bot polish + utility drops)

**Project:** AutoWebGame / BOMBA  |  **Branch:** main  |  **State:** v0.2.1 release candidate

### PC vs GitHub at Release Time
- Local HEAD: 11 commits ahead of `origin/main` before push.
- Remote latest release: `v0.2.0`, published on 2026-06-22.
- Local integration: `codex-swarm` and `swarm/fix-stuck-input-on-hide-20260706-1700` fast-forwarded into `main` without conflicts.

### Summary of Changes Being Released
- Bots now target live active opponents, avoid spawn-protected targets, and make safer patrol decisions.
- Utility powerups (`shield-up`, `bomb-pass-up`, `kick-up`) now appear in crate drops and HUD/test coverage.
- Hidden-tab/blur input state is cleared so local controls do not stay latched.
- Character roster loading falls back to the approved TypeScript manifest if the public manifest fails.
- Server tick clock is monotonic across invalid or backward Worker time samples.
- Bomb explosion SFX now alternates variants.
- Landing page now includes local controls reference copy.
- CodeGraph inventory and swarm coordination docs were added.

### Multi-Agent Session Audit
- CODEX/codex-swarm: tracked changes found and integrated.
- Claude: no post-`v0.2.0` versioned repo changes found.
- ZCode: no post-`v0.2.0` versioned repo changes found.
- Wispr Flow: no post-`v0.2.0` versioned repo changes found.

See `DocsDev/releases/release-v0.2.1.md` and `patchnotes.md` for the release notes and validation list.

---

## [2026-06-07] - Safe Commit Sync (Multi-Agent + PC vs GitHub Research)

**Project:** AutoWebGame  |  **Branch:** main  |  **State:** grokassets-clean

### PC vs GitHub at Research Time
- Local HEAD: post 2026-06-02+clean safe
- Remote: matches
- Ahead/Behind: 0 committed; dirty = grokassets deletes + mds M
- 24h: no new commits, uncommitted cleanup + doc refresh

### Summary of Changes Being Committed
Global grokassets deduplication: removal of per-project brand/pitch-deck/social assets (28+ pitch bg svgs, guidelines, banners, youtube headers, illustrations). Updated patchnotes + changelog documenting the sweep and PC vs GH (synced).

Part of cross-project cleanup (see LojaSync, LUCA-AI, Kamui, Yume, ChessCam, cortex-pessoal, etc. for same pattern).

See patchnotes.md for details, research, multi-agent note.

### Files
- M changelog.md, patchnotes.md
- D grokassets/**/* (brand consolidation)

---
Prior entries (2026-06-02 safe and before) in git history.
<!-- 2026-06-07 safe sync -->

<!-- safe-commit-audit:2026-07-17 -->
## Snapshot detalhado — 2026-07-17

### Linha de base

- **Local:** `99a3de2f4310` em `main`, datado de 2026-07-16T10:34:17-03:00.
- **GitHub/upstream:** `99a3de2f4310` via `origin/main`; origin `https://github.com/LucasOl1337/AutoWebGame.git`.
- **Relação no momento da auditoria:** 0 atrás / 0 à frente.
- **Escopo:** commits e mudanças observados nas últimas 500 horas, com o estado não commitado preservado separadamente.

### Histórico de commits na janela de 500 horas

- `99a3de2` — 2026-07-16T10:34:17-03:00 — **LucasOl1337** — chore: remove parallel workshop residue
- `590d57c` — 2026-07-16T10:25:46-03:00 — **LucasOl1337** — feat: consolidate canonical v0.4.4 release
- `88d4aa3` — 2026-07-16T09:27:52-03:00 — **LucasOl1337** — feat: publish continuous room canary until first round (#41)
- `4b5bc3d` — 2026-07-16T06:33:41-03:00 — **LucasOl1337** — test: wait for production preview rerender (#40)
- `28c44a5` — 2026-07-16T06:24:25-03:00 — **LucasOl1337** — feat: publish Arcane Citadel canonical arena (#40)
- `e9918e5` — 2026-07-16T03:34:45-03:00 — **LucasOl1337** — feat: publish canonical character selection (#39)
- `c3fa8dd` — 2026-07-16T02:15:08-03:00 — **LucasOl1337** — feat: complete canonical Launcher journeys (#38)
- `6e982d3` — 2026-07-16T00:58:07-03:00 — **LucasOl1337** — feat: publish canonical FrontendKernel launcher (#37)
- `1232655` — 2026-07-15T20:40:16-03:00 — **LucasOl1337** — feat: add canonical headless series runner (#36)
- `4112774` — 2026-07-15T19:49:35-03:00 — **LucasOl1337** — feat(bot-lab): prove deterministic headless rounds (#27)
- `af56003` — 2026-07-15T13:02:32-03:00 — **LucasOl1337** — docs: chart Bomba PvP reconstruction
- `1c7e826` — 2026-07-15T11:34:32-03:00 — **LucasOl1337** — docs(codegraph): record PBKDF2 compatibility fix
- `f415666` — 2026-07-15T11:33:17-03:00 — **LucasOl1337** — fix(auth): honor worker PBKDF2 limit
- `284cfba` — 2026-07-15T11:23:41-03:00 — **LucasOl1337** — docs(codegraph): refresh clean auth inventory
- `1ebe465` — 2026-07-15T11:19:08-03:00 — **LucasOl1337** — fix(auth): harden identity conflicts and throttling
- `96d6e91` — 2026-07-15T11:06:11-03:00 — **LucasOl1337** — feat(gameplay): add bomb kick impact feedback
- `82747a0` — 2026-07-15T10:50:42-03:00 — **LucasOl1337** — feat(auth): unify player and admin accounts
- `50e1139` — 2026-07-15T10:16:03-03:00 — **LucasOl1337** — feat(gameplay): show armed pickup chain in HUD
- `2c6bb53` — 2026-07-15T09:39:25-03:00 — **LucasOl1337** — feat(gameplay): show objective while paused
- `014cf43` — 2026-07-15T09:25:42-03:00 — **LucasOl1337** — test(bot): expose short fuse safety check
- `33704a0` — 2026-07-15T08:55:52-03:00 — **LucasOl1337** — test(gameplay): cover arena theme and fuse halo
- `e4983af` — 2026-07-15T08:55:15-03:00 — **LucasOl1337** — docs(coordination): record consolidated worktree state
- `5a4b05a` — 2026-07-15T08:55:13-03:00 — **LucasOl1337** — fix(audio): preserve accepted playback sequencing
- `818bd11` — 2026-07-15T08:55:12-03:00 — **LucasOl1337** — feat(runtime): extend game and worker integration
- `2f3d50f` — 2026-07-15T08:55:10-03:00 — **LucasOl1337** — feat(ui): refine combat presentation and guidance
- `9c11e17` — 2026-07-15T08:54:53-03:00 — **LucasOl1337** — feat(labs): add bot behavior diagnostics
- `6df3154` — 2026-07-15T08:54:51-03:00 — **LucasOl1337** — feat(bot): improve tactical targeting and survival
- `a8bd458` — 2026-07-15T08:54:49-03:00 — **LucasOl1337** — feat(lab): strengthen autonomous improvement control
- `b4fbc43` — 2026-07-15T08:52:55-03:00 — **LucasOl1337** — docs(ledger): consolidate staged gameplay records
- `b7fc150` — 2026-07-15T08:13:41-03:00 — **LucasOl1337** — docs(readme): clarify player objective
- `952ac7e` — 2026-07-15T06:51:04-03:00 — **LucasOl1337** — fix(crocodilo): preserve motion on invalid skill ticks
- `8eabdbc` — 2026-07-15T06:26:28-03:00 — **LucasOl1337** — fix(ranni): reject mismatched skill updates
- `262bedf` — 2026-07-15T06:12:25-03:00 — **LucasOl1337** — fix(nico): preserve velocity on invalid beam delta
- `7dbfb2c` — 2026-07-15T05:42:50-03:00 — **LucasOl1337** — fix(gameplay): standardize short fuse label
- `9207042` — 2026-07-15T05:28:45-03:00 — **LucasOl1337** — fix(gameplay): ignore invalid Crocodilo skill deltas
- `14fe1c9` — 2026-07-15T05:10:36-03:00 — **LucasOl1337** — fix(netcode): ignore duplicate input sequences
- `259bc52` — 2026-07-15T04:40:49-03:00 — **LucasOl1337** — fix(gameplay): recover invalid pickup chain state
- `a10cc8f` — 2026-07-15T04:24:45-03:00 — **LucasOl1337** — fix(gameplay): clarify short fuse effect label
- `e1b66f4` — 2026-07-15T04:06:42-03:00 — **LucasOl1337** — fix(gameplay): guard Killer Bee dash delta
- `675cfde` — 2026-07-15T03:51:16-03:00 — **LucasOl1337** — feat(onboarding): clarify round objective
- `8b9b884` — 2026-07-15T03:39:54-03:00 — **LucasOl1337** — feat(onboarding): clarify ultimate action
- `90f028e` — 2026-07-15T03:30:34-03:00 — **LucasOl1337** — fix(skills): ignore non-finite timer delta
- `55e55bf` — 2026-07-15T03:14:05-03:00 — **LucasOl1337** — fix(gameplay): guard Nico channel delta
- `c101d16` — 2026-07-15T02:54:09-03:00 — **LucasOl1337** — fix(gameplay): guard Ranni channel delta
- `dec6f25` — 2026-07-15T02:36:36-03:00 — **LucasOl1337** — feat(ux): clarify pause resume shortcut
- `242c485` — 2026-07-15T02:11:05-03:00 — **LucasOl1337** — fix(gameplay): guard pickup chain timer inputs
- `0bca628` — 2026-07-15T01:39:58-03:00 — **LucasOl1337** — feat(audio): alternate explosion variants deterministically
- `73f6107` — 2026-07-15T01:25:29-03:00 — **LucasOl1337** — fix(gameplay): preserve balanced speed drop pool
- `b978a42` — 2026-07-15T00:56:46-03:00 — **LucasOl1337** — feat(audio): distinguish crate break weight
- `0ec80dc` — 2026-07-15T00:46:57-03:00 — **LucasOl1337** — fix(skill): ignore nonpositive cooldown delta
- `b57d6ad` — 2026-07-15T00:10:36-03:00 — **LucasOl1337** — fix(audio): prioritize match win cue
- `08bf13e` — 2026-07-14T23:59:18-03:00 — **LucasOl1337** — fix(gameplay): guard crocodilo skill timing
- `58af56b` — 2026-07-14T23:35:38-03:00 — **LucasOl1337** — feat(audio): clarify match start cue
- `18e9d32` — 2026-07-14T23:22:39-03:00 — **LucasOl1337** — fix(gameplay): ignore nonpositive pickup-chain delta
- `1b37ed3` — 2026-07-14T23:09:44-03:00 — **LucasOl1337** — feat(ux): clarify double KO scoring outcome
- `b0b3d92` — 2026-07-14T22:53:57-03:00 — **LucasOl1337** — fix(gameplay): guard nico skill against invalid delta
- `a60845f` — 2026-07-14T22:38:42-03:00 — **LucasOl1337** — fix(gameplay): keep Killer Bee dash finite on zero tick
- `7504674` — 2026-07-14T21:54:00-03:00 — **LucasOl1337** — fix(bot): adapt BFS radius to speed level
- `45be8b5` — 2026-07-14T21:31:12-03:00 — **LucasOl1337** — feat(audio): vary crate break timbre
- `678d843` — 2026-07-14T21:12:04-03:00 — **LucasOl1337** — fix(render): fade player shadow after death
- … e mais 20 commit(s).

### Mudanças do working tree que compõem o próximo estado

#### Versionadas/modificadas

- Nenhuma mudança versionada pendente.

#### Novas/não rastreadas

- Nenhuma mudança não rastreada pendente.

### Decisões de reconciliação

- O histórico remoto foi pesquisado após atualização das refs; os hashes acima fixam a comparação usada neste documento.
- Commits remotos não serão sobrescritos por *force push*.
- Mudanças paralelas equivalentes são consideradas já absorvidas quando o conteúdo canônico contém a mesma intenção e testes iguais ou mais completos.
- Mudanças paralelas disjuntas devem ser integradas por commit/cherry-pick ou merge normal, mantendo autoria e evidência.
- Arquivos operacionais ou sensíveis detectados permanecem locais e são explicitamente excluídos do stage.

### Estado desta entrada

**Preparado para safe commit**, condicionado à revisão do stage, verificação de segredos, sincronização não destrutiva com o upstream e checks do repositório.
