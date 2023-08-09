After deep dive into [fzf](https://github.com/junegunn/fzf) and [fzf.vim](https://github.com/junegunn/fzf.vim), I found fzf-based plugin is actually trying to integrate the go binary into (neo)vim, the architecture looks like:

<!-- ![fzfx-v1](https://github.com/linrongbin16/fzfx.nvim/assets/6496887/0d5de474-48bb-4db8-9612-78b1ba4bd81c) -->

![fzfx-v2](https://github.com/linrongbin16/fzfx.nvim/assets/6496887/bfc1740f-5d2e-4afb-af72-2f5b224b5c29)

And the key of this plugin is to interactive with shell and fzf.

## Interactive with Shell/FZF

To interactive with shell/fzf, the biggest issue I always try to avoid is the escaping characters. So my solution is using temporary file as input/output, and TCP channel (`serverstart`, `sockconnect`) (todo), and avoid sending any raw string texts through neovim API parameters. 