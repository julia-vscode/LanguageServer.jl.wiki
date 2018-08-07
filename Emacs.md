It is possible to use the Julia LanguageServer in Emacs using the [`lsp-mode`](https://github.com/emacs-lsp/lsp-mode) and the [`lsp-julia`](https://github.com/MartinWolke/lsp-julia) packages. 

## Installation
For this to work, you have to have a julia version >= 0.6 in your PATH as well as the `LanguageServer` package installed. The `LanguageServer` package can be installed by running
```julia
julia> Pkg.clone("https://github.com/JuliaEditorSupport/LanguageServer.jl")
```

Afterwards follow installation instructions from the [`lsp-julia` README](https://github.com/MartinWolke/lsp-julia/blob/master/README.md).

## Alternatives

- [A fork of `lsp-julia`](https://github.com/non-Jedi/lsp-julia) that adds support for installation via quelpa. It also includes several other general quality-of-life improvements. See commit log and [open PRs against original `lsp-mode`](https://github.com/MartinWolke/lsp-julia/pulls).
