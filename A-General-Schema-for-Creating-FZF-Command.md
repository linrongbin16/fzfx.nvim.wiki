# Schema

A fzf-based plugin command usually come up with below components:

* Provider: a shell command that generate the lines list for fzf (e.g. lines on the left side).
* Previewer: a shell command that consumes the current line and show some details (e.g. preview window on the right side).
* Interaction: an interactive key that user press and do something without exiting fzf. (for example in `FzfxLiveGrep` press `CTRL-U` to view unrestricted searching results, press `CTRL-R` to view restricted results)
* Expect action: an expect key that user press to exit fzf, and do something in its registered callback functions (e.g. edit the selected files, checkout selected git branch).
* Fzf options: some other fzf options.

Using this schema/pattern/abstraction, I hide all the details of constructing fzf command and interacting across different child processes between nvim editor, provide a friendly config layer to allow users to define any commands on their own needs.

Let's defines this schema more specifically.

## Provider

A provider is usually a shell command that run and generate the lines list for fzf (e.g. things on the left side).
(When integrating with Neovim and lua, we can allow a lua function to generate the lines list directly)

We have 3 types of providers:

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

## Previewer

A previewer is a shell command that run and echo the preview content for fzf (e.g. preview content on the right side).

We have 3 types of previewers:

* Command previewer: a lua function that generate a shell command string to execute and echo details.
* List previewer: a lua function that directly generate a list of strings which are the contents of preview.
* Builtin previewer (todo): a nvim buffer & window, not implemented yet. (I think the biggest benefits can be allowing users to navigate to the buffer and edit it directly)

```lua
--- @alias CommandPreviewer fun(line:string?,context:PipelineContext?):string?
--- @alias ListPreviewer fun(line:string?,context:PipelineContext?):string[]?
--- @alias BuiltinPreviewer fun(line:string?,context:PipelineContext?):table?

--- @alias Previewer CommandPreviewer|ListPreviewer|BuiltinPreviewer
--- @alias PreviewerType "command"|"list"|"builtin"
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

## Simple User Command

For example, now I want to define a very simple command `FzfxLs` (just like type `ls -l` in terminal`), I could define it like:

```lua
local ProviderTypeEnum = require("fzfx.schema").ProviderTypeEnum
local PreviewerTypeEnum = require("fzfx.schema").PreviewerTypeEnum
local CommandFeedEnum = require("fzfx.schema").CommandFeedEnum
local ProviderConfig = require("fzfx.schema").ProviderConfig
local ProviderLineTypeEnum = require("fzfx.schema").ProviderLineTypeEnum
local PreviewerConfig = require("fzfx.schema").PreviewerConfig
local CommandConfig = require("fzfx.schema").CommandConfig
local InteractionConfig = require("fzfx.schema").InteractionConfig
local GroupConfig = require("fzfx.schema").GroupConfig

require('fzfx').setup({
  users = GroupConfig:make({
    commands = CommandConfig:make({
      name = 'FzfxLs',
      feed = CommandFeedEnum.ARGS, -- normal arguments, manual input from command line
      opts = { bang = true, nargs = '?', complete = 'dir', desc = 'ls -l' },
    }),
    providers = ProviderConfig:make({
      key = "omit",
      provider = "ls -1 --color=always", -- this will print files/directories line by line
    }),
    previewers = PreviewerConfig:make({
      previewer = function(line)
        if vim.fn.filereadable(line) > 0 -- current line is a file name
          return string.format("cat %s", line)
        elseif vim.fn.isdirectory(line) > 0 -- current line is a directory name
          return string.format("ls -1 --color=always -- %s", line)
        else
          return nil -- don't known what it is, cannot preview content
        end
      end,
      previewer_type = PreviewerTypeEnum.COMMAND,
    }),
    interactions = {
      go_upper = InteractionConfig:make({
        key = "ctrl-g",  -- use CTRL-G to goto upper directory
        interaction = function(line)
          os.execute("cd ..")
        end,
        reload_after_execute = true,
      }),
      cd = InteractionConfig:make({
        key = "ctrl-.",  -- use CTRL-. to cd into subdirectory
        interaction = function(line)
          if vim.fn.isdirectory(line) > 0 -- current line is a directory
            os.execute(string.format("cd %s", line))
          else
            print("error! %s is not a valid directory to cd!", line)
          end
        end
        reload_after_execute = true
      }),
    },
    actions = {
      ["esc"] = require("fzfx.actions").nop, -- press ESC to quit popup window and do nothing
      ["enter"] = require("fzfx.actions").edit, -- press ENTER to quit popup window and run vim command:
                                                -- `string.format('edit %s', line)`, this will open the file or directory.
    },
    fzf_opts = {
      "--no-multi",
      "--bind=ctrl-f:preview-half-page-down",
      "--bind=ctrl-b:preview-half-page-up",
    },
  })
})
```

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