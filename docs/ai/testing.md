# Testes e verificação

`GODOT` = `"C:\Program Files (x86)\Steam\steamapps\common\Godot Engine\godot.windows.opt.tools.64.exe"`. Rode da raiz do projeto.

| Para | Comando |
| --- | --- |
| Jogar | F5 no editor, ou `GODOT --path .` |
| Smoke de boot | `GODOT --headless --path . --quit-after 60` |
| Importar assets | `GODOT --headless --path . --import` |
| Testes GUT | `GODOT --headless --path . -s addons/gut/gut_cmdln.gd -gconfig=res://.gutconfig.json` |
| Autoplay ponta a ponta | `GODOT --headless --path . -s tests/tools/autoplay.gd` |
| Build | `GODOT --headless --path . --export-release "Windows Desktop" builds/ReinosDaUnifor.exe` |

## Loop após cada mudança

1. GUT verde.
2. Smoke de boot sem `ERROR` / `SCRIPT ERROR`.
3. `GameState.state_to_text()` quando a mudança afetar estado.
4. Mudança visual ou de feel: playtest do usuário (F5), com uma pergunta focada.

Uma mudança só está pronta depois desse loop. Lógica pura (combos, dano, economia, reputação, save) tem teste GUT escrito antes.

## Armadilhas

- Scripts `-s` compilam antes dos autoloads: runners não usam tipos que dependem de `GameState`.
- Telas que pausam a árvore travam o `await` do GUT; rode o teste em `PROCESS_MODE_ALWAYS`.
- Headless não faz picking de mouse; cliques exigem janela.
- `user://` pode ser bloqueado em sandbox: use save isolado e caminho absoluto em `--log-file`.
- Não rode suítes concorrentes com o mesmo save temporário.
