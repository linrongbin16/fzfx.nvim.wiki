# Abstraction/Schema/Pattern

A fzf-based plugin command usually come up with below components:

* Provider: a shell command that generate the lines list for fzf (e.g. lines on the left side).
* Previewer: a shell command that consumes the current line and show some details (e.g. preview window on the right side).
* Interaction: an interactive key that user press and do something without exiting fzf. (for example in `FzfxLiveGrep` press `CTRL-U` to view unrestricted searching results, press `CTRL-R` to view restricted results)
* Expect action: an expect key that user press to exit fzf, and do something in its registered callback functions (e.g. edit the selected files, checkout selected git branch).
* Fzf options: some other fzf options.

Using this abstraction/schema/pattern, we can allow users to define any commands on their own needs.

Let's defines this schema more specifically.

# Provider

A provider is usually a shell command that run and generate the lines list for fzf (e.g. things on the left side).
(When integrating with Neovim and lua, we can allow a lua function to generate the lines list directly)

We can have 3 types of providers:

* Plain provider: a simple command string to execute and generate the lines list for fzf.
* Command provider: a lua function to run and generate the command string, execute it and generate the lines.
* List provider: a lua function to run and directly generate the lines.

```lua
--- @class PipelineContext
--- @field bufnr integer
--- @field winnr integer
--- @field tabnr integer

--- @alias PlainProvider string?
--- @alias CommandProvider fun(query:string?,context:PipelineContext?):string?
--- @alias ListProvider fun(query:string?,context:PipelineContext?):string[]?

--- @alias Provider PlainProvider|CommandProvider|ListProvider
--- @alias ProviderType "plain"|"command"|"list"
```

Note:

1. The `query` parameter is the user input query content in fzf prompt.
2. The `context` parameter contains some information that cannot be get from the inside of this plugin. For example the buffer number, window number before this plugin start. This is especially useful for searching on current buffer, such as `FzfxGCommitsB` and `FzfxGBlameB`.


But this work somehow will spend too much effort and re-writtens, only satisfy less than 5% users who are going to implement new fzf commands (include this plugin author, e.g. myself).

Finally I implemented it in [#102](https://github.com/linrongbin16/fzfx.nvim/pull/102), if I implement all the features and powerfull, dynamical abilities in this `general` command, it will take too much effort. So I only implement the basic parts in [#102](https://github.com/linrongbin16/fzfx.nvim/pull/102). But I will continue re-writing the existing fzfx commands with it, and thus keep improving it until it becomes the one in my design.