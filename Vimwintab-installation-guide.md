Vimwintab installation guide
============================


[Go to main page](https://github.com/boson-joe/vimwintab/wiki#vimwintab-wiki)

This is a guide on installation of [vimwintab](https://github.com/boson-joe/vimwintab) Vim plugin.

Table of Contents
-----------------

* [Manual](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-installation-guide#manual)
* [Plugin manager](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-installation-guide#plugin-manager)

Manual
------

You can install the plugin by simply putting the files of the plugin in `plugin` folder in your `.vim` directory. One of the commands that could be used is `wget`. Type this in your terminal:

> wget https://github.com/boson-joe/vimwintab/blob/master/plugin/vimwintab.vim

Plugin manager
--------------

[**vim-plug**](https://github.com/junegunn/vim-plug)

If you are using **vim-plug** plugin manager, put the following into your vimrc:

    call plug#begin(...)
        ...
        Plug 'boson-joe/vimwintab'
        ...
    call plug#end()

Then save and re-source your vimrc, and make `:PlugInstall` command to install plugins.

-----
[Go up](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-installation-guide)