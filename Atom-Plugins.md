### Try these:
1. [20 Atom Packages](https://www.shopify.com/partners/blog/best-atom-packages-2017) as a starting point.
1. [10 Packages](https://www.sitepoint.com/10-essential-atom-add-ons/)
    Note: I use the themes referenced here.
    1. [Seti](https://atom.io/themes/seti-ui)
    1. [Monokai-Seti](https://atom.io/themes/monokai-seti)

### My Favorites

1. [Emmet](https://atom.io/packages/emmet)
1. [Atom-beautify](https://atom.io/packages/atom-beautify)
1. [Linter](https://atom.io/packages/linter)
    1. [linter-eslint](https://atom.io/packages/linter-eslint)
    1. [linter-scss-lint](https://atom.io/packages/linter-scss-lint)
    1. [linter-erb](https://atom.io/packages/linter-erb)
    1. [linter-rubocop](https://atom.io/packages/linter-rubocop)
    1. [linter-jshint](https://atom.io/packages/linter-jshint)
1. [Highlight-selected](https://atom.io/packages/highlight-selected)
1. Icons
    1. [File Icons](https://atom.io/packages/file-icons)
    1. [Seti-Icons](https://atom.io/packages/seti-icons)
1. [Open Recent](https://atom.io/packages/open-recent)
1. [Open In Browser](https://atom.io/packages/open-in-browser)
1. [Todo-Show](https://atom.io/packages/todo-show)
1. [Merge-conflicts](https://atom.io/packages/merge-conflicts)
1. [Toggle-Quotes](https://atom.io/packages/toggle-quotes)
1. [Markdown Preview Plus](https://atom.io/packages/markdown-preview-plus)
    1. Remove keybinding that are `ctrl-shift-m` by doing `cmd + .` and typing `ctrl-shift-m`. If emmet is using that keybinding, double click on emmet keybinding line to bring up config and delete that line. Restart atom. 
    1. Go to setting of Markdown Preview plus and check the ["Use GitHub.com style"](https://github.com/atom/markdown-preview/issues/295)

### Config
1. Show Indent Guide
     1. Go to Settings `Command + ,` Editor tab, check "Show Indent Guide"
1. Remove EOL invisibles, add this to Atom Config:
    ```
    editor:
        invisibles:
          eol: false
    ```