# Schema

A fzf-based search command usually consists of below components:

* **Provider**: a shell command that can generate the lines list for (the left side of) the fzf binary.
* **Previewer**: a shell command that generate the content to preview the current line (on the left side) for (the right side of) the fzf binary.
* **Interaction**: an interactive key that user press and do something without quit the fzf binary, e.g. the `CTRL-U`/`CTRL-R` keys in `FzfxLiveGrep` to switch on restricted/unrestricted rg searching results.
* **Action**: a key that user press to quit fzf binary, and invoke its registered callback lua functions on selected lines, e.g. the `ENTER` keys in most of commands.
* Fzf options: other fzf options.

With this pattern, I hide all the details of constructing fzf command and interacting across different child processes with nvim editor, provide a friendly config layer to allow users to define any commands on their own needs.

Put all above components together, I name it **Pipeline**.

Let's defines this pattern more specifically.

## Context

A context is some data that passing to pipeline.

For example after launching the fzf binary command, we cannot get the current buffer's `bufnr` and current window's `winnr` by nvim API, since the **current** buffer/window is actually the terminal buffer/window that running the fzf binary. So we need to create a context before actually creating the fzf binary terminal buffer/window.

The default context contains below fields:

```lua
--- @class fzfx.PipelineContext
--- @field bufnr integer
--- @field winnr integer
--- @field tabnr integer

--- @alias fzfx.PipelineContextMaker fun():fzfx.PipelineContext
```

## Provider

A provider is usually a shell command that run and generate the lines for (the left side of) the fzf binary.

We have below types of providers:

* Plain provider: a simple shell command (as a string or a string list), run and generate the lines.
* Command provider: a lua function to run and generate the shell command (returns a string or a string list), then run it and generate the lines.
* List provider: a lua function to run and directly generate the lines.

We have below implementations:

```lua
--- @alias fzfx.PlainProvider string|string[]
--- @alias fzfx.CommandProvider fun(query:string?,context:fzfx.PipelineContext?):string?|string[]?
--- @alias fzfx.ListProvider fun(query:string?,context:fzfx.PipelineContext?):string[]?
--
--- @alias fzfx.Provider fzfx.PlainProvider|fzfx.CommandProvider|fzfx.ListProvider
--- @alias fzfx.ProviderType "plain"|"command"|"list"|"plain_list"|"command_list"
--- @enum fzfx.ProviderTypeEnum
local ProviderTypeEnum = {
  PLAIN = "plain",
  PLAIN_LIST = "plain_list",
  COMMAND = "command",
  COMMAND_LIST = "command_list",
  LIST = "list",
}
```

Note: the `query` parameter is the user input query in fzf prompt.

## Previewer

A previewer is usually a shell command that run and generate the preview content for (the right side of) the fzf binary.

We have below types of previewers:

* Command previewer: a lua function that read the current line and generate shell command as a string, then run and print the preview contents.
* List previewer: a lua function that read the current line and directly print the preview contents.
* Builtin previewer (todo): a nvim buffer that directly show the preview contents, not implemented yet. (I think the biggest benefits are nvim builtin highlightings and allow navigate to the buffer and edit it directly)

```lua
--- @alias fzfx.CommandPreviewer fun(line:string?,context:fzfx.PipelineContext?):string?
--- @alias fzfx.ListPreviewer fun(line:string?,context:fzfx.PipelineContext?):string[]?
--- @alias fzfx.BufferPreviewer fun(line:string?,context:fzfx.PipelineContext?):table?
--
--- @alias fzfx.Previewer fzfx.CommandPreviewer|fzfx.ListPreviewer|fzfx.BufferPreviewer
--- @alias fzfx.PreviewerType "command"|"command_list"|"list"|"buffer"
--- @enum fzfx.PreviewerTypeEnum
local PreviewerTypeEnum = {
  COMMAND = "command",
  COMMAND_LIST = "command_list",
  LIST = "list",
}
```

Note: the `BuiltinPreviewer` are not implemented yet.

## Interactions & Expect Actions

We have 2 types of actions:

* Interaction: bind a key to fzf command with `--bind` option, register a lua function with `execution` option (also see [archlinux fzf manual](https://man.archlinux.org/man/fzf.1.en) for full list of fzf options), when user press the key, execute this function without exiting fzf.
* Expect action: bind a key to fzf command with `--bind` and `--expect` option, register a lua function in the same way, user press the expect key to exit fzf, and do something in callback functions.

We also have a help message for an action, to remind user what keys he/she can press.

```lua
--- @alias ActionKey string
--- @alias ActionHelp string

--- @alias Interaction fun(line:string?):any
--- @alias Action fun(line:string[]|nil):any
```

## Pipeline

A pipeline defines the data flow: provider => switch key => previewer. The provider is the data producer, the previewer is the data consumer. And each pipeline has a unique name to identify it.

So a pipeline is constructed with:

```lua
--- @alias PipelineName string
--
--- @class Pipeline
--- @field name PipelineName
--- @field provider Provider
--- @field provider_type ProviderType
--- @field previewer Previewer
--- @field previewer_type PreviewerType
--- @field switch ActionKey?
--- @field help ActionHelp?
```

Note: this is only a concept, not actually implemented in this plugin.

## User Command & Fzf Options

There're still some essential components when we create a fzf-based plugin command:

1. User command options: the options that passing to [vim.api.nvim_create_user_command()](https://neovim.io/doc/user/api.html#nvim_create_user_command()) API.
2. User command feed types: what query content to feed, and how we feed to the user command. For example usually we feed the command with arguments, while we could also feed with visual selections, cursor word and yank text.
3. Fzf options: some other options for fzf command, e.g. `--multi`, `--bind=ctrl-e:toggle`, etc.
   * Dynamic fzf option: we can also use a lua function to dynamically generate the fzf option.

```lua
-- User Command Options & Feeds
--- @alias CommandOptKey "nargs"|"bang"|"complete"|"desc"|"range"
--- @alias CommandOptValue string|boolean
--- @alias CommandOpt table<CommandOptKey, CommandOptValue>

--- @alias CommandFeed "args"|"visual"|"cword"|"put"

-- Fzf Options
--- @alias PlainFzfOpt string
--- @alias PairFzfOpt string[]
--- @alias FunctionFzfOpt fun():PlainFzfOpt|PairFzfOpt

--- @alias FzfOpt PlainFzfOpt|PairFzfOpt|FunctionFzfOpt
```

# Create Command in Plugin Setup

To create a user command in plugin's setup function, we need to define the command in `users` field:

```lua
require('fzfx').setup({
  users = ...
})
```

The `users` field can have only 1 commands group, or multiple group.

## `GroupConfig`

From the example, we can see that a group of commands needs to define below fields:

```lua
--- @class GroupConfig
--- @field commands CommandConfig|CommandConfig[]
--- @field providers ProviderConfig|table<PipelineName, ProviderConfig>
--- @field previewers PreviewerConfig|table<PipelineName, PreviewerConfig>
--- @field actions table<ActionKey, Action>
--- @field interactions table<ActionKey, Interaction>?
--- @field fzf_opts FzfOpt[]
```

- `commands`: user commands, can be either 1 `CommandConfig` or a list of `CommandConfig`.
- `providers`: data sources, e.g. shell commands like `fd . -tf` to generate a lines list for fzf on the left side.
- `previewers`: data consumers, e.g. shell commands like `bat --style=numbers,changes` to read a line and generate preview window for fzf on the right side.
- `actions`: expect keys, e.g. user press these keys to exit fzf and optionally do somethings in callback functions.
- `interactions`: interactive keys, e.g. user press these keys to do somethings without exiting fzf. The interactive keys binded to providers are used to switch on different data sources.
- `fzf_opts`: other fzf options.

## `CommandConfig`

A command config is:

```lua
{
  --- @type string   the user command name
  name = ...,
  --- @type CommandFeed   the way to pass query to user command: normal args, visual selected, cursor word, yank text.
  feed = ...,
  --- @type table   the options directly passing to `vim.api.nvim_create_user_command` api as the 3rd parameters.
  opts = ...,
  --- @type string?   the default provider (data source) when start this command, you can set it to nil if there's only 1 data source.
  default_provider = nil,
}
```

## `ProviderConfig`

A provider config is:

```lua
{    
  --- @type string
  key = ...,
  --- @type Provider
  provider = ...,
  --- @type ProviderType?  by default "plain"
  provider_type = nil,
  --- @type ProviderLineType?  by default nil, it will help prepend icons if you set it to "file"
  line_type = nil,
  --- @type string?   by default nil, working with `line_type='file'`, it will help split the line (especially useful when parsing rg searching result lines, e.g. format in `{filename}:{lineno}:{column}:{text}`)
  line_delimiter = nil,
  --- @type integer?  by default nil, working with `line_type='file'`, it will help determine which split is the filename. (especially useful when parsing rg searching result lines, e.g. set `line_pos=1` to get the filename)
  line_pos = nil,
}
```

## PreviewerConfig

A previewer config is:

```lua
{
  --- @type Previewer   the previewer
  previewer = nil,
  --- @type PreviewerType   the previewer type
  previewer_type = nil,
}
```

## `InteractionConfig`

An interaction config is:

```lua
{
  --- @type ActionKey   The key to bind to fzf command
  key = ...,
  --- @type Interaction   The lua function to run, when user press the key
  interaction = ...,
  --- @type boolean    If reload query after run the interaction
  reload_after_execute = false,
}
```

## Config Definitions

Please see [schema.lua](https://github.com/linrongbin16/fzfx.nvim/blob/main/lua/fzfx/schema.lua) for complete types definitions.

## Create a Read-World Commands Group

Actually we allow user to define multiple groups, multiple commands inside a group and multiple data sources (just like `FzfxLiveGrep` and `FzfxFiles`).

Please see [config.lua](https://github.com/linrongbin16/fzfx.nvim/blob/main/lua/fzfx/config.lua).