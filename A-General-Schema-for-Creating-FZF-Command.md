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

To create a user command in plugin's setup function, we need to define the command in `users` field.

Below is an example of two groups self-defined commands `FzfxFiles` and `FzfxLiveGrep`.

```lua
require('fzfx').setup({
    users = {
        files = {
            commands = {
                -- normal
                {
                    name = "FzfxFiles",
                    feed = "args",
                    opts = {
                        bang = true,
                        nargs = "?",
                        complete = "dir",
                        desc = "Find files",
                    },
                    default_provider = "restricted",
                },
                {
                    name = "FzfxFilesU",
                    feed = "args",
                    opts = {
                        bang = true,
                        nargs = "?",
                        complete = "dir",
                        desc = "Find files",
                    },
                    default_provider = "unrestricted",
                },
                -- visual
                {
                    name = "FzfxFilesV",
                    feed = "visual",
                    opts = {
                        bang = true,
                        range = true,
                        desc = "Find files by visual select",
                    },
                    default_provider = "restricted",
                },
                {
                    name = "FzfxFilesUV",
                    feed = "visual",
                    opts = {
                        bang = true,
                        range = true,
                        desc = "Find files unrestricted by visual select",
                    },
                    default_provider = "unrestricted",
                },
                -- cword
                {
                    name = "FzfxFilesW",
                    feed = "cword",
                    opts = {
                        bang = true,
                        desc = "Find files by cursor word",
                    },
                    default_provider = "restricted",
                },
                {
                    name = "FzfxFilesUW",
                    feed = "cword",
                    opts = {
                        bang = true,
                        desc = "Find files unrestricted by cursor word",
                    },
                    default_provider = "unrestricted",
                },
                -- put
                {
                    name = "FzfxFilesP",
                    feed = "put",
                    opts = {
                        bang = true,
                        desc = "Find files by yank text",
                    },
                    default_provider = "restricted",
                },
                {
                    name = "FzfxFilesUP",
                    feed = "put",
                    opts = {
                        bang = true,
                        desc = "Find files unrestricted by yank text",
                    },
                    default_provider = "unrestricted",
                },
            },
            providers = {
                restricted = {
                    key = "ctrl-r",
                    provider = "fd . -tf",
                },
                unrestricted = {
                    key = "ctrl-u",
                    provider = "fd . -tf -uu",
                },
            },
            previewers = {
                restricted = {
                    previewer = function(line)
                        return string.format("bat --style=numbers,changes --pager=never -- %s", line)
                    end,
                    previewer_type = "command",
                },
                unrestricted = {
                    previewer = function(line)
                        return string.format("bat --style=numbers,changes --pager=never -- %s", line)
                    end,
                    previewer_type = "command",
                },
            },
            actions = {
                ["esc"] = require("fzfx.actions").nop,
                ["enter"] = require("fzfx.actions").edit,
                ["double-click"] = require("fzfx.actions").edit,
            },
            fzf_opts = {
                "--multi",
                "--bind=ctrl-e:toggle",
                "--bind=ctrl-a:toggle-all"
                function()
                    return { "--prompt", vim.fn.fnamemodify(vim.fn.getcwd(), ":~:.") .. " > " }
                end,
            },
        },
        live_grep = {
            commands = {
                -- normal
                {
                    name = "FzfxLiveGrep",
                    feed = "args",
                    opts = {
                        bang = true,
                        nargs = "*",
                        desc = "Live grep",
                    },
                    default_provider = "restricted",
                },
                {
                    name = "FzfxLiveGrepU",
                    feed = "args",
                    opts = {
                        bang = true,
                        nargs = "*",
                        desc = "Live grep unrestricted",
                    },
                    default_provider = "unrestricted",
                },
                -- visual
                {
                    name = "FzfxLiveGrepV",
                    feed = "visual",
                    opts = {
                        bang = true,
                        range = true,
                        desc = "Live grep by visual select",
                    },
                    default_provider = "restricted",
                },
                {
                    name = "FzfxLiveGrepUV",
                    feed = "visual",
                    opts = {
                        bang = true,
                        range = true,
                        desc = "Live grep unrestricted by visual select",
                    },
                    default_provider = "unrestricted",
                },
                -- cword
                {
                    name = "FzfxLiveGrepW",
                    feed = "cword",
                    opts = {
                        bang = true,
                        desc = "Live grep by cursor word",
                    },
                    default_provider = "restricted",
                },
                {
                    name = "FzfxLiveGrepUW",
                    feed = "cword",
                    opts = {
                        bang = true,
                        desc = "Live grep unrestricted by cursor word",
                    },
                    default_provider = "unrestricted",
                },
                -- put
                {
                    name = "FzfxLiveGrepP",
                    feed = "put",
                    opts = {
                        bang = true,
                        desc = "Live grep by yank text",
                    },
                    default_provider = "restricted",
                },
                {
                    name = "FzfxLiveGrepUP",
                    feed = "put",
                    opts = {
                        bang = true,
                        desc = "Live grep unrestricted by yank text",
                    },
                    default_provider = "unrestricted",
                },
            },
            providers = {
                restricted = {
                    key = "ctrl-r",
                    provider = function(query)
                        local rg_cmd = string.format('rg --column -n --no-heading --color=always -S -- %s', utils.shellescape(query))
                        return vim.fn.executable("sleep") > 0 and ("sleep 0.1 && " .. rg_cmd) or rg_cmd
                    end,
                    provider_type = "command"
                },
                unrestricted = {
                    key = "ctrl-u",
                    provider = function(query)
                        local rg_cmd = string.format('rg --column -n --no-heading --color=always -S -uu -- %s', utils.shellescape(query))
                        return vim.fn.executable("sleep") > 0 and ("sleep 0.1 && " .. rg_cmd) or rg_cmd
                    end,
                    provider_type = "command"
                },
            },
            previewers = {
                restricted = {
                    previewer = function(line)
                        local filepath = vim.fn.split(line)[1]
                        return string.format("bat --style=numbers,changes --pager=never -- %s", filepath)
                    end,
                    previewer_type = "command",
                },
                unrestricted = {
                    previewer = function(line)
                        local filepath = vim.fn.split(line)[1]
                        return string.format("bat --style=numbers,changes --pager=never -- %s", filepath)
                    end,
                    previewer_type = "command",
                },
            },
            actions = {
                ["esc"] = require("fzfx.actions").nop,
                ["enter"] = require("fzfx.actions").edit_rg,
                ["double-click"] = require("fzfx.actions").edit_rg,
            },
            fzf_opts = {
                "--multi",
                "--bind=ctrl-e:toggle",
                "--bind=ctrl-a:toggle-all"
                { "--prompt", "Live Grep > " },
                { "--delimiter", ":" },
                { "--preview-window", "+{2}-/2" },
            },
        },
    }
})
```

From the example, we can see that a group of commands needs to define below fields:

```lua

--- @class GroupConfig
--- @field commands UserCommandConfig[]
--- @field providers table<PipelineName, ProviderConfig>
--- @field previewers table<PipelineName, PreviewerConfig>
--- @field actions table<ActionKey, Action>
--- @field interactions table<ActionKey, Interaction>?
--- @field fzf_opts FzfOpt[]

--- @type GroupConfig
{
    --- @type UserCommandConfig[]
    commands = ...,
    --- @type table<PipelineName, ProviderConfig>
    providers = ...,
    --- @type table<PipelineName, PreviewerConfig>
    previewers = ...,
    --- @type table<ActionKey, Action>
    actions = ...,
    --- @type table<ActionKey, Action>?
    interactions = ..., -- todo
    --- @type FzfOpt[]
    fzf_opts = ...,
}
```

- `commands`: user commands.
- `providers`: data sources, e.g. shell commands like `fd . -tf` to generate a lines list for fzf on the left side.
- `previewers`: data consumers, e.g. shell commands like `bat --style=numbers,changes` to read a line and generate preview window for fzf on the right side.
- `actions`: expect keys, e.g. user press these keys to exit fzf and optionally do somethings in callback functions.
- `interactions` (todo): interactive keys, e.g. user press these keys to do somethings without exiting fzf. The interactive keys binded to providers are used to switch on different data sources.
- `fzf_opts`: other fzf options.

You can also check more implementations at [config.lua](https://github.com/linrongbin16/fzfx.nvim/blob/main/lua/fzfx/config.lua).