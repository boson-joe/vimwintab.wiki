Vimwintab installation guide
============================


[Go to main page](https://github.com/boson-joe/vimwintab/wiki#vimwintab-wiki)

This is a guide on installation of [vimwintab](https://github.com/boson-joe/vimwintab) Vim plugin.

Table of Contents
-----------------

* [Requirements](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-installation-guide#requirements)
* [Manual](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-installation-guide#manual)
* [Plugin manager](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-installation-guide#plugin-manager)

Requirements
-----------

To make sure the plugin works properly, we suggest you to check that your Vim has version 8.2 or higher (`:echo v:version >= 802` should print out 1), has `popupwin` option set during compilation (`:echo has(\"popupwin\")` should print out 1), and `compatible` option is off (`:echo &compatible` should print out 0).


Manual
------

You can install the plugin by simply putting the files of the plugin in `plugin/` directory in your `.vim/` directory. One of the commands that could be used is `wget`. Type this in your terminal:

> wget https://github.com/boson-joe/vimwintab/blob/master/plugin/vimwintab.vim

To have documentation, do the same with files in `doc/` directory - you need to put them into `doc/` directory in your `.vim/` directory.

Plugin manager
--------------

You may find plugin managers convenient to install and manage plugins you want in your Vim, including **vimwintab**.

[**vim-plug**](https://github.com/junegunn/vim-plug)

If you are using **vim-plug** plugin manager, refer to their manual [here](https://github.com/junegunn/vim-plug#usage).

[**Vundle**](https://github.com/VundleVim/Vundle.vim)

**Vundle** plugin manager seems to require `filetype off`, which is desirable, though not required, to be `on` for **vimwintab** smooth operation, so we are not describing the procedure here.

[**Pathogen**](https://github.com/tpope/vim-pathogen)

If you are using **Pathogen** plugin manager, refer to their manual [here](https://github.com/tpope/vim-pathogen#installation).

-----
[Go up](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-installation-guide)