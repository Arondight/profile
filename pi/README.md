## pi

Pi coding agent configuration, tested with Pi 1.11.0, installed at `~/.pi/agent/`.

### Configuration files

- `agent/settings.json` — Default provider/model (`qwen-token-plan-cn` / `deepseek-v4.1-flash-1214`, thinking `max`), theme, notice and UI options, external editor (`vim`), `npm:pi-wakatime` package, and default tools (`read`, `bash`, `edit`, `write`, `grep`, `find`, `ls`, `codemode`, `tool_search`).
- `agent/keybindings.json` — TUI keybindings: `Enter`, `Shift+Enter` and `Ctrl+J` insert a newline; `Ctrl+Enter` and `Alt+S` submit. Some terminals cannot distinguish `Ctrl+Enter` (tmux may also need extended keys); use `Alt+S` as the fallback.

### Usage

Copy the contents of `agent/` into `~/.pi/agent/` (do not copy the directory itself, or it becomes `~/.pi/agent/agent/`):

```bash
cp -a pi/agent/. ~/.pi/agent/
```

`auth.json` and custom providers in `models.json` (such as `qwen-token-plan-cn`) are not included here and must be configured separately.
