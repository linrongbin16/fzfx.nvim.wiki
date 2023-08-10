There're already lots of great fuzzy find plugins in VIM/Neovim community:

* [fzf.vim](https://github.com/junegunn/fzf.vim)
* [fzf-lua](https://github.com/ibhagwan/fzf-lua)
* [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)

Why am I choosing to build another one?

There're no big stories, the reasons are simple:

* I have used fzf for many years, and I collect some really great out-of-box configurations. I believe it can help others as well.
* Telescope has best feature, flexibility and community, but its internal sorter (based on plenary) is not performant, even installed with fzf-native extension, it's still laggy 1~2 seconds on the big git repo that I am working on (belongs to the company I am working for), I cannot accept it. I need real power beyond VSCode, Visual Studio and IntelliJ IDEA. fzf is the most performant finder and sorter by now (with rg/fd/bat, it's the most powerful toolchain in global searching in my mind).
* fzf.vim doesn't has icon and cannot dynamically passing raw rg options, while fzf-lua doesn't support Windows. I have tried to submit PR for fzf-lua to support Windows, but the code base is quite large and debugging on Windows is quite hard to me. Sorry I failed.

But I didn't stop, because I love fzf and (neo)vim. I have done some investigation, and I found that good news are:

* I can use `nvim` as a lua script interpreter, instead of writing shell script or Windows Command Prompt batch file. High-level language like lua have more accurate data types and help me get out of the dark hole of the shell escaping characters.
* I can even use nvim API and dynamically load `nvim-web-devicons` plugin in the `nvim` interpreter! It brings possibility that showing icons just like telescope and fzf-lua, we all love icons.
* Writing plugin with lua could help make better and stronger API signature, which potentially avoid many uncertain behaviors, and even give me more ideas on new features.

So I decide to have a try.