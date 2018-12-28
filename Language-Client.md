# Language Client
## [vscode-go](https://github.com/Microsoft/vscode-go)

```json
{
    "go.useLanguageServer": true,

    "go.alternateTools": {
        "go-langserver": "bingo"
    },

    "go.languageServerFlags": ["--pprof", ":6060"],

    "go.languageServerExperimentalFeatures": {
        "format": true,
        "autoComplete": true
    }
}
```

## [coc.nvim](https://github.com/neoclide/coc.nvim)

Please reference [Language server](https://github.com/neoclide/coc.nvim/wiki/Language-servers#go)

## [LanguageClient-neovim](https://github.com/autozimu/LanguageClient-neovim)

```vim
let g:LanguageClient_rootMarkers = {
        \ 'go': ['.git', 'go.mod'],
        \ }

let g:LanguageClient_serverCommands = {
    \ 'go': ['bingo', '--mode', 'stdio', '--logfile', '/tmp/lspserver.log','--trace', '--pprof', ':6060'],
    \ }

```