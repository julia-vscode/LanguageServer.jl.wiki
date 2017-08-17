It is possible to use the Julia LanguageServer in Emacs using the [`lsp-mode`](https://github.com/emacs-lsp/lsp-mode) and the [`lsp-julia`](https://github.com/MartinWolke/lsp-julia) packages. 

## Installation
For this to work, you have to have a julia version >= 0.6 in your PATH as well as the `LanguageServer` package installed. The `LanguageServer` package can be installed by running
```julia
julia> Pkg.clone("https://github.com/JuliaEditorSupport/LanguageServer.jl")
```
Next, download the [Emacs Speaks Statistics (ESS)](https://github.com/emacs-ess/ESS/wiki/Julia) package and set it up (as described in their [wiki](https://github.com/emacs-ess/ESS/wiki/Julia)). Clone both the [`lsp-mode`](https://github.com/emacs-lsp/lsp-mode) as well as the [`lsp-julia`](https://github.com/MartinWolke/lsp-julia) repository to suitable paths and add the following lines to your `.emacs` file: 
```emacs-lisp
(add-to-list 'load-path "<path to lsp-mode>")
(add-to-list 'load-path "<path to lsp-julia>")
(with-eval-after-load 'lsp-mode
    (require 'lsp-flycheck))
(require 'lsp-julia)
(require 'lsp-mode)
(add-hook 'ess-julia-mode-hook #'lsp-mode)
```
