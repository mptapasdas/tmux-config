# tmux config

Personal tmux configuration managed with [TPM](https://github.com/tmux-plugins/tpm).

## Plugins

- [niksingh710/minimal-tmux-status](https://github.com/niksingh710/minimal-tmux-status) — minimal status bar
- [tmux-plugins/tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect) — persist sessions across restarts
- [tmux-plugins/tpm](https://github.com/tmux-plugins/tpm) — plugin manager
- [christoomey/vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator) — seamless vim/tmux pane navigation

## Install

```bash
git clone https://github.com/tapasdas/tmux-config ~/.tmux-config
ln -sf ~/.tmux-config/.tmux.conf ~/.tmux.conf

# Install TPM
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# Start tmux, then press prefix + I to install plugins
```

## Key bindings

| Key | Action |
|-----|--------|
| `C-s` | Prefix |
| `prefix r` | Reload config |
| `prefix h/j/k/l` | Navigate panes |
| `v` (copy mode) | Begin selection |
| `y` (copy mode) | Copy selection |
