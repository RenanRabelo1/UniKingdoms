# Fluxo Claude + Codex

Piloto iniciado em 2026-11-11. Registro dos resultados no vault: `SegundoCérebro/02-Projetos/Ativos/Piloto Claude+Codex.md`.

## Ciclo

1. **Claude: plano.** Análise, arquitetura, impactos e plano da feature.
2. **Codex: implementação.** Código, testes (GUT primeiro) e refactor, seguindo o plano.
3. **Claude: review.** Arquitetura, regras de negócio e edge cases.
4. **Codex: review final.** Testes, validação e `docs/STATE.md` atualizado.

Os papéis podem inverter por tarefa (Codex implementa, Claude revisa, ou o contrário). Quem escreve não é o único revisor.

## Handoff

- **Plano:** um arquivo por feature em `docs/milestones/` (formato dos milestones existentes), com critérios de aceite verificáveis, arquivos que serão tocados e o que fica fora de escopo.
- **Review:** lista de achados com arquivo, trecho, impacto e recomendação. Sem comentário só estético.
- **Estado:** `docs/STATE.md` é atualizado por quem encerra a sessão.

## Fontes de verdade

`docs/STATE.md` (handoff), `docs/gameplan.md` (jogo), `docs/tech.md` (arquitetura e convenções), `docs/ai/testing.md` (comandos), `docs/milestones/`, `docs/architectural-decisions/`, `docs/backlog.md`.
