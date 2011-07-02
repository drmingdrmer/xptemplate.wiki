
## Trouble Shooting. Why not work?

If you have problems using XPT, this is a little guide to find out what's going wrongly.

First of all, Enter VIM.

* Check setting "compatible". In VIM, type:

        :set compatible?

    Make sure you get *"nocompatible"*. Or you need the following statement in you .vimrc:

        set nocompatible

* Check setting "filetype". In VIM, type:

        :filetype

    Make sure you get *"filetype detection:ON  plugin:ON ..."*. Or you need the following statement in you .vimrc:

        filetype plugin  on


* Check if XPTemplate has been rightly loaded. In VIM, type:

        :scriptnames

    You will get a list of scripts loaded. There should be some files of name started with "xpt", like this:

        97: /data/.../dist/plugin/xptemplate.vim
        98: /data/.../dist/plugin/xptemplate.conf.vim
        99: /data/.../dist/plugin/xptemplate.util.vim


    If not, you should check if you have XPT installed correctly.

    You *will* find some files of name "xpt.." in the ~/.vim/ folder(Unix-like OS) or in $VIMH/vimfiles/ folder(Windows). Like this:

        |-- plugin
        ...
        |   |-- xpopup.vim
        |   |-- xpreplace.vim
        |   |-- xptemplate.conf.vim
        ...


    Reference:

        :help 'runtimepath'

* Check key binding. Make sure you have a clear environment. In another word, nothing like *"let g:xpt..."* in you .vimrc file. In VIM, type:

        :imap <C-\>

    You will get something like this:

        i  <C-\>       * <C-R>=XPTemplateStart(0,{'k':'<C-\++'})<CR>

    This means your XPT should work well. Or check other of your plugins to see if there is a key-binding conflict. And you can solve it by adding the following statement into you .vimrc file to change XPT key-binding:

        let g:xptemplate_key = '<Tab>'

* Now type in *insert-mode*:

        Date<C-\>

    You will get current date.


## What else does xptemlate need to work

Nothing!

XPT is implemented purely with VIM script. Nothing else(like python) is needed but a single VIM 7.2.

XPT works also in VIM 7.0 too. But it's no as good as in VIM 7.2.


## How to install

Copy all folders in to your ~/.vim folder(on unix-like OS)


## How to reload snippets, after I changes snippet definition files(*.xpt.vim)?

    :XPTreload



## Do NOT like spaces in auto-completed brackets/braces

Spaces inside auto-completed brackets are controlled by XPT variable $SParg.

The Simplest way to disable spaces globally is to add following statements to .vimrc:

    let g:xptemplate_vars = "SParg="


With this setting, "(" results in "()" but not "(  )" by default.

## I need spaces in brackets/braces only for this language, not that

Assume you do need spaces in brackets for java( that you want "()" but not "(  )").

Create snippet file to defines your own preference:

    .vim/ftplugin/java/mine.xpt.vim

Add add following contents to this file:

    XPTemplate priority=personal
    XPTvar $SParg   ''


## I need only XPT to auto-complete "(","[" but not "{"

Add this to .vimrc:

    let g:xptemplate_brace_complete = '(['


Or you may just want to disable brackets complete:

    let g:xptemplate_brace_complete = ''



## Adjust space and line-break

Normally spaces and line-breaks are defined with *variable*.
Instead of rewrite snippet in your own coding style, modifying some *variable* values is the easiest way to adjust spaces and line-breaks.

For example by default "for" in C lang is :

    for ( i = 0; i < len; i++ ) {
        /* cursor */
    }

As snippet "for" defined as:

    for`$SPcmd^(`$SParg^`$FOR_SCOPE^`$VAR_PRE`i^`$SPop^=`$SPop^`0^; `i^`$SPop^<`$SPop^`len^; `i^++`$SParg^)`$BRloop^{
        `cursor^
    }

If you want to remove space after "for" and create a line-break before "{":

    for( i = 0; i < len; i++ )
    {
        /* cursor */
    }

Just add two variables into your *.vimrc* file:

    let g:xptemplate_vars = "BRloop=\n&SPcmd="



## Supertab support

You have also supertab installed? This is the way to try XPT first and then supertab commpletionn( You have to be smart enough to figure out where to put these configure codes. But actually ~/.vimrc is a good place. ):

    " avoid key conflict
    let g:SuperTabMappingForward = '<Plug>supertabKey'

    " if nothing matched in xpt, try supertab
    let g:xptemplate_fallback = '<Plug>supertabKey'

    " xpt uses <Tab> as trigger key
    let g:xptemplate_key = '<Tab>'

    " " use <tab>/<S-tab> to navigate through pum. Optional
    " let g:xptemplate_pum_tab_nav = 1

    " " xpt triggers only when you typed whole name of a snippet. Optional
    " let g:xptemplate_minimal_prefix = 'full'



## With popup menu opened, `<TAB>` doesn't trigger Snippe

By default if popup menu is opened and `<TAB>` is used as trigger key, a `<TAB>` key press does not  trigger a snippet, according to convention in many other application user use `<TAB>`.

If you always want to trigger snippet with `<TAB>` no matter popup menu opened or not, add these lines to your .vimrc:

    let g:xptemplate_key = '<Plug>triggerxpt'
    inoremap <Plug>closePUM <C-v><C-v><BS>
    imap <TAB> <Plug>closePUM<Plug>triggerxpt
    " let g:xptemplate_fallback = 'nore:<TAB>' " Optional. Use this only when you have no other plugin like SuperTab to handle <TAB>.

It first forces popup menu to close and then trigger snippet.

This fix issue that some plugin like AutoComplPop opens popup menu automatically.




## Set up personal info. XPT complains: "author is not set .."

You can set up your name and email for just one time, and use them everywhere, like that in a document comment block the name of the author(you) will be filled in.

Set up variable $author and $email in your .vimrc:

    let g:xptemplate_vars = "author=your_name&email=drdr.xp@gmail.com&..."


Thus "filehead" snippet of C language should result in:

    ...
     * @author : your_name | drdr.xp@gmail.com
    ...


## To browse snippets: Pop up menu, Drop down list

By default, if you want to see what snippet defined starting with "i", Press:

    i<C-r><C-\>

See also: help doc topic

    :help g:xptemplate_key_force_pum


## Extend XPTemplate. Write new snippets

First, do *NOT* touch any of the snippets supplied by XPTemplate.

***Where***:

Do all extending jobs in **personal** folder :

    <path_to_xpt>/personal/ftplugins/


It is meant for user-defined snippets.

It shares the same directory-structure with the XPT-snippet-folder.

Example personal-snippet-folder:

    |~personal/
    | |~ftplugin/
    | | |+_common/
    | | `~c/
    | |   |-c_ext.xpt.vim
    | |   `-c_new.xpt.vim
    ...


***How***:

* To create new snippet: Create *c_new.xpt.vim*. Fill it with new snippets.

* To override existing ones, Create *c_ext.xpte.vim* with *higher priority*. Put modified snippets into this file. For example an extended "*for*" snippet looks like:

        XPTemplate priority=lang-1
        XPTinclude
              \ _common/common

        XPT for " tips
        for (
            `i^ = 0;
            `i^ < `len^;
            ++`i
        )


The header line declares a higher priority than named priority "*lang*"( lower number means higher priority ):

    XPTemplate priority=lang-1

All snippets in this file override snippets in *XPT-snippet-folder/ftplugin/c/c.xpt.vim* which declares at priority "*lang*".

Without considering the **priority**, **Personal-snippet-folder** has no differences from **XPT-snippet-folder**.

References:

    :help xpt-write-snippet
    :help xpt-snippet-priority

