Vimwintab customization guide
=============================

[Go to main page](https://github.com/boson-joe/vimwintab/wiki#vimwintab-wiki)<br>
[Go to User Guide](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-User-Guide#vimwintab-user-guide)<br>

This is a customization guide to the [**vimwintab**](https://github.com/boson-joe/vimwintab) Vim plugin.

Table of contents
-----------------

* [Description](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-customization-guide#description)
* [Variables](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-customization-guide#variables)
* [Change behavior during execution](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-customization-guide#change-behaviour-during-execution)

Description
-----------

The behavior of the plugin can be changed to your liking. There are to ways of doing it:
1) you can define global variables mentioned below in your vimrc file - that's how you can change the plugin's behavior permanently;
2) you can also use `:VWTChangeMode` command during plugin's execution to change its behavior on the fly. It takes a dictionary as an argument, see below what items you can use.

Variables
---------

To see these from Vim, start typing `:h g:wintab_` and then press `Tab` until you find a variable needed.

Here is a list of variables and their possible values that you can place in your vimrc file to change the plugin's behavior:

`g:wintab_mode`<br>
Defines a mode in which plugin operates. The following modes are supported:
* fullauto &emsp; - add a buffer to a window if the buffer is entered from this window.
* halfman &emsp;- add a buffer to a window if the new buffer is created from this window.
* fullman &emsp; - add a buffer to a window if user directly asks for that.<br>

Should be a string containing one of the modes names.<br>
Default - `"fullauto"`.

`g:wintab_go_to_new_tab`<br>
Defines whether need to go to a newly opened tab, or remain at the current one. 0 - no, non-0 - yes.<br>
Default - `0`.

`g:wintab_vim_startup`<br>
Defines whether plugin needs to catch layout upon Vim startup. 0 - no, non-0 - yes.<br>
Default - `1`.

`g:wintab_tab_left_border`
`g:wintab_tab_right_border`<br>
Define how borders of every tab would look like. Need to be a string.<br>
Default - `"<<"` and `">>"`.

`g:wintab_tab_space`<br>
Defines the width of space between tabs. You can make it negative, of course, but what's the point?<br>
Default - `1`.

`g:wintab_tab_blank`<br>
Defines how blank tabs (that shows that there are other tabs to the left or right of the bar that do not fit into it) would look like.<br>
Default - `"..."`.

`g:wintab_tab_hi_regular`
`g:wintab_tab_hi_selected`
`g:wintab_tab_hi_blank`<br>

Defines highlighting for different tabs. Should be a string containing the name of a highlight group<br>
Default - regular: `"Pmenu"`, selected: `"Search"`, blanks: `"Pmenu"`.

`g:wintab_resize_timer`<br>
Defines time in milliseconds when data structures will be updated and tabs redrawn after `HandleWinResize()` is called. Cannot resize without timer as Vim updates info about some windows with delay so it is hard to catch with au.<br>
Default - `20`.

Change behaviour during execution
---------------------------------

To change the plugin's behavior during execution, you could call `:VWTChangeMode` command and give it a single argument, which is a dict with the following possible keys and values:<br>
&emsp;    "mode"<br>mode of the plugin<br>
&emsp;    "new_tab"<br>if should go to a newly opened tab<br>
&emsp;    "left_b"<br>how left tab border should look like<br>
&emsp;    "right_b"<br>how right tab border should look like<br>
&emsp;    "tab_space"<br>width of space between tabs<br>
&emsp;    "tab_blank"<br>how tab blanks should look like<br>
&emsp;    "tab_hi_r"<br>highlight for regular tabs<br>
&emsp;    "tab_hi_s"<br>highlight for a selected tab<br>
&emsp;    "tab_hi_b"<br>highlight for blank tabs<br>
&emsp;    "resize_timer"<br>delay before resize<br>

You can also provide it with an empty dict. 

If some items are absent then the corresponding variables will be set to defaults or your defines, which are at place when plugin started up.

------
[Go up](https://github.com/boson-joe/vimwintab/wiki/Vimwintab-customization-guide#vimwintab-customization-guide)