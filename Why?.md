There're already lots of great fuzzy find plugins in VIM/Neovim community:

* [fzf.vim](https://github.com/junegunn/fzf.vim)
* [fzf-lua](https://github.com/ibhagwan/fzf-lua)
* [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)

Why am I choosing to build another one?

There's actually no such big stories, the reasons are simple:

* I have used fzf for so long time, and collect some really great out-of-box configurations. I believe it can greatly help others as well.
* It's true that telescope has best feature, flexibility and community, but the internal sorter (based on plenary) is quite low performant, even installed with fzf-native extension, it's still laggy on big code base. I don't need a toy, I need real power beyond VSCode, Visual Studio and IntelliJ IDEA. fzf is the most performant finder and sorter by now.
* fzf.vim doesn't has icon and cannot dynamically passing raw rg options, while fzf-lua doesn't support Windows. I have tried to submit PR for fzf-lua to support Windows, but the code base is quite large and debugging on Windows is quite hard to me. Sorry I failed.

So it seems I'm on my own.

I have done some investigation, and I found that good news are:

* I can use `nvim` as a lua script interpreter, instead of writing shell script or Windows Command Prompt batch file. High-level language like lua have more accurate data types and help me get out of the dark hole of the shell escaping characters.
* I can even use nvim API and dynamically load `nvim-web-devicons` plugin in the `nvim` interpreter!
* Writing plugin with lua could help make better and stronger API signature, which potentially avoid many uncertain behaviors, and even give me more ideas on new features.

So I decide to have a try.