Vimwintab known issues
======================

[Go to main page](https://github.com/boson-joe/vimwintab/wiki#vimwintab-wiki)<br>
[Go to development](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-development#vimwintab-development)

This page describes knows issues currently present in the [plugin](https://github.com/boson-joe/vimwintab).

Here is the list of those:
--------------------------
* [Changing the layout cannot be caught](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-known-issues#changing-the-layout-cannot-be-caught).


Changing the layout cannot be caught].
-------------------------------------

If the layout of windows is changed, like with `:h CTRL-W_H`, `:h CTRL-W_r`, etc, the plugin won't notice that. Vim doesn't provide a uniformed way of checking when windows' dimensions are changed. Workarounds are used to catch resize, but catching such changes are much trickier. 

Know solutions encompass checking windows' dimensions once for a while, after some frequent action is done, or even make a separate custom processor/filter of every key pressed by the user (Vim doesn't provide a uniformed way of catching keystrokes). All of them seem to be way too computationally consuming.

The way the plugin tackles the problem now is by letting the user to redraw the bars with `:VWTRedraw`.

----- 
[Go up](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-known-issues#vimwintab-known-issues)