Schema: A General Schema for Creating FZF Command

A fzf-based search command usually consists of below components:

* **Provider**: a shell command that can generate the lines list for (the left side of) the fzf binary.
* **Previewer**: a shell command that generate the content to preview the current line (on the left side) for (the right side of) the fzf binary.
* **Interaction**: an interactive key that user press and do something without quit the fzf binary, e.g. the `CTRL-U`/`CTRL-R` keys in `FzfxLiveGrep` to switch on restricted/unrestricted `rg` searching results.
* **Action**: a key that user press to quit fzf binary, and invoke its registered callback lua functions on selected lines, e.g. the `ENTER` keys in most of commands.
* **FzfOpt**: other fzf options.

With this pattern, I hide all the details of constructing fzf command and interacting across different child processes with nvim editor, provide a friendly config layer to allow users to define any commands on their own needs.

Put all above components together, I name it Pipeline.

Let's defines this pattern more specifically.

## Context

A context is some data that passing to pipeline.

After launching the fzf binary command, there's no way to get the current buffer's bufnr and current window's winnr by nvim API, since the current buffer/window is actually the terminal that running the fzf binary, not the buffer/file you're editing. So we need to create a context before actually creating the fzf binary terminal.
