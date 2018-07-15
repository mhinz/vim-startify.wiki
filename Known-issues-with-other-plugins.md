_If you find that Startify doesn't work very well with another plugin, create an issue for it. We'll work out a solution and add it here. Everyone is free to edit this site._

goyo
====

If you followed `:h startify-faq-17` to create a new Startify buffer for each new tab, you might run into issues when creating a new tab with goyo enabled. Add this condition instead:

```vim
autocmd BufEnter *
       \ if !exists('t:startify_new_tab') && empty(expand('%')) && !exists('t:goyo_master') | 
       \   let t:startify_new_tab = 1 |
       \   Startify |
       \ endif
```