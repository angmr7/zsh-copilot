# zsh-copilot (Claude Code Edition)

Get AI-powered command suggestions directly in your shell using Claude Code CLI. Just press `Ctrl+Z` and get instant suggestions.

> **Note**: This is a modified version for users who already have a Claude Code subscription. It uses the `claude` CLI instead of direct API calls, so no additional API keys are needed.

## Credits

This plugin is based on [zsh-copilot](https://github.com/Myzel394/zsh-copilot) by [Myzel394](https://github.com/Myzel394). Original project available at [git.myzel394.app/Myzel394/zsh-copilot](https://git.myzel394.app/Myzel394/zsh-copilot).

## Requirements

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed and configured
- [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)

## Installation

### Manual Installation

```sh
git clone https://github.com/angmr7/zsh-copilot ~/.config/zsh-copilot
echo "source ~/.config/zsh-copilot/zsh-copilot.plugin.zsh" >> ~/.zshrc
```

### Oh My Zsh

```sh
git clone https://github.com/angmr7/zsh-copilot ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-copilot
```

Then add `zsh-copilot` to your plugins array in `.zshrc`:

```bash
plugins=(
    # your other plugins...
    zsh-autosuggestions
    zsh-copilot
)
```

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `ZSH_COPILOT_KEY` | Key binding to trigger suggestions | `^z` (Ctrl+Z) |
| `ZSH_COPILOT_SEND_CONTEXT` | Send context info (pwd, user, shell) to Claude | `true` |
| `ZSH_COPILOT_DEBUG` | Enable debug logging to `/tmp/zsh-copilot.log` | `false` |

## Usage

1. Start typing a command or describe what you want to do
2. Press `Ctrl+Z`
3. Get your suggestion!

Examples:
- Type `list files` → Press `Ctrl+Z` → Get `ls`
- Type `cd /tm` → Press `Ctrl+Z` → Get completion `p` (for `/tmp`)

## License

See original project for license information.
