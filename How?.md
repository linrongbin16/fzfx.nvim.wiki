After deep dive into [fzf](https://github.com/junegunn/fzf) and [fzf.vim](https://github.com/junegunn/fzf.vim), I found fzf-based plugin is actually trying to integrate the go binary into (neo)vim, the architecture looks like:

<!-- ![fzfx-v1](https://github.com/linrongbin16/fzfx.nvim/assets/6496887/0d5de474-48bb-4db8-9612-78b1ba4bd81c) -->

![fzfx-v2](https://github.com/linrongbin16/fzfx.nvim/assets/6496887/bfc1740f-5d2e-4afb-af72-2f5b224b5c29)

And the key of this plugin is to interactive with shell and fzf.

## Interactive with Shell/FZF

To interactive with shell/fzf, the biggest issue I always try to avoid is the escaping characters.

There're two solutions for now:

### Use `nvim` as a interpreter and execute lua scripts

It has below benefits:

1. Avoid running raw command line (e.g. `rg --column -n --no-heading -S -- {q}`), thus reduce the escaping characters.
2. Avoid writing shell scripts or Windows batch files. I'm always getting confused by the literal command and string data types.

### Setup socket server to do calculation for lua scripts executing from fzf

When starting this plugin, I will start a socket server on `127.0.0.1`, so any lua scripts executing from fzf can connect this server and ask server (e.g. the nvim editor you're using) to do some calculation.

For example, when we open the popup window with `FzfxBuffers` (todo) and use `CTRL-X` to delete a buffer, we can use `--bind=ctrl-x:execute-silent(nvim -l load_buffers.lua)+reload(nvim -l print_buffers.lua)` option to let fzf refresh the current opened buffers list without closing and restarting it.

> I have to thanks to [fzf-lua](https://github.com/ibhagwan/fzf-lua) and the author [ibhagwan](https://github.com/ibhagwan), I learned this from him.

So the architecture becomes to look like:

![fzfx-solution-v2](https://github.com/linrongbin16/fzfx.nvim/assets/6496887/2f199c28-1833-47cc-9f94-d39499d21ce3)
