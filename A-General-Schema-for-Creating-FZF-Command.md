An idea comes up to my mind when I developing this plugin, there're quite similar patterns between different fzf commands:

A fzf command usually construct with below components:

* Provider: a shell command that generate the lines list for fzf (on the left side).
* Previewer: a shell command that consumes the current line and show some details (on the right side).
* Interactive key: some keys that user press and change the behavior without exiting fzf (e.g. the (un)restricted mode in live grep).
* Expect key: some keys that user press then exit fzf, invokes the registered callbacks function to consume the selected lines and do something. (e.g. edit the selected files, checkout selected git branch)
* Line processor: a lua function to pre-process the line generate from Provider, this is especially useful when we prepend an icon for files.
* Dynamic fzf options: the `--header`, the `--header-lines` etc.
* Static fzf options.

So actually I have submit a PR to try to extract an abstract layer to make the whole plugin in another way!

* Schema definition: https://github.com/linrongbin16/fzfx.nvim/pull/79/files#diff-7bb2ae499c54dd5fc61df37262ae8ae2e5408f2f5fa91b56e11f47d30244a3e0
* New `FzfxFiles` implementation: https://github.com/linrongbin16/fzfx.nvim/pull/79/files#diff-adddeed10c4cd94dda896daeb58bed83b45f7d3d5b3d146c87d3b2287d59b40d

But this work somehow will spend too much effort and re-writtens, only satisfy less than 5% users who are going to implement new fzf commands (include this plugin author, e.g. myself).

Finally I implemented it in [#102](https://github.com/linrongbin16/fzfx.nvim/pull/102), if I implement all the features and powerfull, dynamical abilities in this `general` command, it will take too much effort. So I only implement the basic parts in [#102](https://github.com/linrongbin16/fzfx.nvim/pull/102). But I will continue re-writing the existing fzfx commands with it, and thus keep improving it until it becomes the one in my design.