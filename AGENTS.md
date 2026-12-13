# AGENTS.md

Reinos da Unifor (UniKingDooms): roguelike de ação 2D top-down em Godot 4.7 + GDScript, para Windows.

Leia nesta ordem antes de qualquer ação:

1. `docs/STATE.md`: handoff da última sessão.
2. `docs/ai/workflow.md`: ciclo Claude + Codex e formato do handoff.
3. `docs/tech.md`: arquitetura, camadas, convenções. Respeite-as.
4. `docs/ai/testing.md`: comandos e loop de verificação.

Regras:

- Sem `docs/gameplan.md` não há código. Siga o pipeline da skill `make-game` (em `.agents/skills/`).
- Não edite `STATE.md`, `gameplan.md`, `tech.md` e ADRs sem confirmação, exceto o `STATE.md` ao fim da sessão.
- Uma mudança só está pronta depois do loop de `docs/ai/testing.md`.
- Ao fim de uma sessão com progresso, atualize a nota `Reinos da Unifor` no vault `SegundoCérebro` (`obsidian` CLI). O repositório é a fonte de verdade técnica.
