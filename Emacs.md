## lsp-mode

It is possible to use the Julia LanguageServer in Emacs using the [`lsp-mode`](https://github.com/emacs-lsp/lsp-mode) and the [`lsp-julia`](https://github.com/non-Jedi/lsp-julia) packages. See the README of `lsp-julia` to get it working. It also might be helpful to look [at this discourse post from @ffevotte](https://discourse.julialang.org/t/emacs-based-workflow/19400/15) to get an idea of the capabilities available. 

## eglot

LanguageServer.jl can be easily used with eglot by installing the [`eglot-jl`](https://github.com/non-Jedi/eglot-jl) package from [melpa](https://melpa.org). It provides:

- completion via `completion-at-point`
- signatures and help at point via `eldoc` and `eglot-help-at-point`
- Variable/function renaming `eglot-rename`
- Jump to function definition via `xref-find-definitions`
- Jump to symbols via `imenu`

Not currently working:
- Smart refactoring like transforming single-line function into multi-line.
- Automatic buffer formatting.
- Linting.